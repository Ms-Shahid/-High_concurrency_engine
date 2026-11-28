# BookMyShow Ticketing Backend — Solution

---

## P1 — Entity Design, Schema, and Locking Strategy

---

### Entities and Attributes

Before writing SQL, here is a breakdown of every entity, why it exists, and what it holds.

---

#### 1. `cities`
Represents a city where theatres operate.

| Attribute   | Type    | Notes              |
|-------------|---------|--------------------|
| city_id     | PK      |                    |
| name        | VARCHAR | e.g. "Mumbai"      |
| state       | VARCHAR |                    |
| country     | VARCHAR |                    |

---

#### 2. `theatres`
A physical venue with one or more screens.

| Attribute   | Type    | Notes                        |
|-------------|---------|------------------------------|
| theatre_id  | PK      |                              |
| name        | VARCHAR | e.g. "PVR Juhu"              |
| city_id     | FK → cities |                         |
| address     | TEXT    |                              |

---

#### 3. `screens`
A single auditorium within a theatre. Separating this from `theatres` avoids repeating theatre-level data for every screen (2NF/3NF).

| Attribute   | Type    | Notes                        |
|-------------|---------|------------------------------|
| screen_id   | PK      |                              |
| theatre_id  | FK → theatres |                       |
| name        | VARCHAR | e.g. "Screen 1", "Audi 3"    |
| total_seats | INT     | Denormalised count for fast availability checks |

---

#### 4. `seat_classes`
Category of a seat (GOLD, SILVER, etc.) and its pricing tier. Separating this avoids repeating price data on every seat row.

| Attribute      | Type    | Notes                     |
|----------------|---------|---------------------------|
| seat_class_id  | PK      |                           |
| name           | VARCHAR | e.g. "GOLD", "SILVER"     |
| description    | TEXT    |                           |

---

#### 5. `seats`
One physical seat in one screen. Row and number together uniquely identify a seat within a screen.

| Attribute      | Type    | Notes                               |
|----------------|---------|-------------------------------------|
| seat_id        | PK      |                                     |
| screen_id      | FK → screens |                              |
| seat_class_id  | FK → seat_classes |                        |
| row_label      | CHAR    | e.g. "A", "B"                       |
| seat_number    | INT     | e.g. 1, 2, 3                        |

Unique constraint on `(screen_id, row_label, seat_number)` — two seats cannot occupy the same position.

---

#### 6. `movies`
A film title, independent of where or when it plays.

| Attribute      | Type    | Notes                        |
|----------------|---------|------------------------------|
| movie_id       | PK      |                              |
| title          | VARCHAR |                              |
| language       | VARCHAR | e.g. "Hindi", "English"      |
| duration_mins  | INT     |                              |
| genre          | VARCHAR |                              |
| rating         | VARCHAR | e.g. "U/A", "A"              |

---

#### 7. `shows`
A scheduled screening: one movie, on one screen, at a specific date and time. This is the central scheduling entity.

| Attribute        | Type        | Notes                                     |
|------------------|-------------|-------------------------------------------|
| show_id          | PK          |                                           |
| movie_id         | FK → movies |                                           |
| screen_id        | FK → screens |                                          |
| show_date        | DATE        |                                           |
| start_time       | TIME        |                                           |
| end_time         | TIME        | Derived from start_time + movie duration, stored for fast range queries |
| status           | ENUM        | `SCHEDULED`, `CANCELLED`, `COMPLETED`     |

Unique constraint on `(screen_id, show_date, start_time)` — a screen cannot host two shows at the same time.

---

#### 8. `show_seat_prices`
Price for each seat class within a specific show. Prices can vary per show (matinee vs. evening, special screenings). Keeping this separate from `seats` avoids a transitive dependency — price depends on (show, seat_class), not on seat alone.

| Attribute      | Type         | Notes                   |
|----------------|--------------|-------------------------|
| show_id        | FK → shows   | Composite PK            |
| seat_class_id  | FK → seat_classes | Composite PK       |
| price          | NUMERIC(10,2)|                         |

---

#### 9. `show_seats`
The booking state of every seat for every show. This is the high-contention table — every hold and booking touches rows here.

| Attribute        | Type        | Notes                                               |
|------------------|-------------|-----------------------------------------------------|
| show_seat_id     | PK          |                                                     |
| show_id          | FK → shows  |                                                     |
| seat_id          | FK → seats  |                                                     |
| status           | ENUM        | `AVAILABLE`, `HELD`, `BOOKED`                       |
| hold_expires_at  | TIMESTAMPTZ | Set on HELD; NULL otherwise                        |
| booking_id       | FK → bookings (nullable) | Set on BOOKED                      |
| version          | INT         | Optimistic lock counter; incremented on every write |

Unique constraint on `(show_id, seat_id)`.

---

#### 10. `users`
A registered customer.

| Attribute      | Type    | Notes           |
|----------------|---------|-----------------|
| user_id        | PK      |                 |
| name           | VARCHAR |                 |
| email          | VARCHAR | Unique          |
| phone          | VARCHAR | Unique          |
| created_at     | TIMESTAMPTZ |             |

---

#### 11. `bookings`
One booking per user per show (a user books one or more seats in a single transaction).

| Attribute        | Type        | Notes                                        |
|------------------|-------------|----------------------------------------------|
| booking_id       | PK (UUID)   | UUID prevents enumeration                    |
| user_id          | FK → users  |                                              |
| show_id          | FK → shows  |                                              |
| status           | ENUM        | `PENDING`, `CONFIRMED`, `CANCELLED`, `FAILED`|
| total_amount     | NUMERIC(10,2)|                                             |
| created_at       | TIMESTAMPTZ |                                              |
| updated_at       | TIMESTAMPTZ |                                              |

---

#### 12. `booking_seats`
Junction table linking a booking to the specific seats it covers (one booking → many seats).

| Attribute      | Type            | Notes           |
|----------------|-----------------|-----------------|
| booking_id     | FK → bookings   | Composite PK    |
| show_seat_id   | FK → show_seats | Composite PK    |
| price_at_booking | NUMERIC(10,2) | Snapshot of price at time of booking |

---

#### 13. `payment_events`
Idempotency log for payment webhook events. Each event from the payment gateway is stored exactly once using the gateway's own event ID as the unique key.

| Attribute          | Type        | Notes                                               |
|--------------------|-------------|-----------------------------------------------------|
| payment_event_id   | PK (UUID)   |                                                     |
| gateway_event_id   | VARCHAR     | Unique — the deduplication key                     |
| booking_id         | FK → bookings |                                                   |
| event_type         | VARCHAR     | e.g. `PAYMENT_SUCCESS`, `PAYMENT_FAILED`, `REFUND` |
| amount             | NUMERIC(10,2)|                                                    |
| payload            | JSONB       | Full raw payload from gateway                      |
| processed_at       | TIMESTAMPTZ |                                                    |

---

### Normalisation Walkthrough

#### 1NF
- Every column holds an atomic value (no comma-separated seat lists, no nested arrays in relational columns).
- Every table has a primary key.
- `booking_seats` replaces the natural temptation to store seat IDs as an array on `bookings`.

#### 2NF (no partial dependencies)
- `show_seat_prices` exists because price depends on both `show_id` and `seat_class_id`, not on seat_class alone.
- `booking_seats.price_at_booking` is in its own table; it depends on the full composite key `(booking_id, show_seat_id)`.

#### 3NF (no transitive dependencies)
- `seat_classes` is separated so that the seat class name does not sit on `seats` transitively depending on `seat_class_id`.
- `cities` is separated so city/state/country do not transitively depend on `theatre_id` via city name.
- `show_seats.hold_expires_at` depends directly on `show_seat_id`; it is not derivable from any other non-key column.

#### BCNF
- In `show_seat_prices`, the composite PK `(show_id, seat_class_id)` is the only determinant of `price` — no non-trivial functional dependencies from non-superkey attributes exist.
- In `show_seats`, `(show_id, seat_id)` is the only determinant of `status` and `hold_expires_at`.
- In `seats`, `(screen_id, row_label, seat_number)` is a candidate key and determines all other attributes — no BCNF violation.

---

### SQL — Table Creation

```sql
-- ============================================================
-- EXTENSIONS
-- ============================================================
CREATE EXTENSION IF NOT EXISTS "pgcrypto"; -- for gen_random_uuid()

-- ============================================================
-- ENUMS
-- ============================================================
CREATE TYPE show_status    AS ENUM ('SCHEDULED', 'CANCELLED', 'COMPLETED');
CREATE TYPE seat_status    AS ENUM ('AVAILABLE', 'HELD', 'BOOKED');
CREATE TYPE booking_status AS ENUM ('PENDING', 'CONFIRMED', 'CANCELLED', 'FAILED');

-- ============================================================
-- CITIES
-- ============================================================
CREATE TABLE cities (
    city_id   SERIAL       PRIMARY KEY,
    name      VARCHAR(100) NOT NULL,
    state     VARCHAR(100) NOT NULL,
    country   VARCHAR(100) NOT NULL DEFAULT 'India'
);

-- ============================================================
-- THEATRES
-- ============================================================
CREATE TABLE theatres (
    theatre_id  SERIAL       PRIMARY KEY,
    name        VARCHAR(200) NOT NULL,
    city_id     INT          NOT NULL REFERENCES cities(city_id),
    address     TEXT         NOT NULL
);

CREATE INDEX idx_theatres_city ON theatres(city_id);

-- ============================================================
-- SCREENS
-- ============================================================
CREATE TABLE screens (
    screen_id    SERIAL       PRIMARY KEY,
    theatre_id   INT          NOT NULL REFERENCES theatres(theatre_id),
    name         VARCHAR(50)  NOT NULL,
    total_seats  INT          NOT NULL CHECK (total_seats > 0),
    UNIQUE (theatre_id, name)
);

CREATE INDEX idx_screens_theatre ON screens(theatre_id);

-- ============================================================
-- SEAT CLASSES
-- ============================================================
CREATE TABLE seat_classes (
    seat_class_id  SERIAL       PRIMARY KEY,
    name           VARCHAR(50)  NOT NULL UNIQUE,  -- 'GOLD', 'SILVER', 'PLATINUM'
    description    TEXT
);

-- ============================================================
-- SEATS
-- ============================================================
CREATE TABLE seats (
    seat_id        SERIAL  PRIMARY KEY,
    screen_id      INT     NOT NULL REFERENCES screens(screen_id),
    seat_class_id  INT     NOT NULL REFERENCES seat_classes(seat_class_id),
    row_label      CHAR(2) NOT NULL,
    seat_number    INT     NOT NULL CHECK (seat_number > 0),
    UNIQUE (screen_id, row_label, seat_number)
);

CREATE INDEX idx_seats_screen       ON seats(screen_id);
CREATE INDEX idx_seats_screen_class ON seats(screen_id, seat_class_id);

-- ============================================================
-- MOVIES
-- ============================================================
CREATE TABLE movies (
    movie_id       SERIAL       PRIMARY KEY,
    title          VARCHAR(300) NOT NULL,
    language       VARCHAR(50)  NOT NULL,
    duration_mins  INT          NOT NULL CHECK (duration_mins > 0),
    genre          VARCHAR(100),
    rating         VARCHAR(10)
);

-- ============================================================
-- SHOWS
-- ============================================================
CREATE TABLE shows (
    show_id     SERIAL       PRIMARY KEY,
    movie_id    INT          NOT NULL REFERENCES movies(movie_id),
    screen_id   INT          NOT NULL REFERENCES screens(screen_id),
    show_date   DATE         NOT NULL,
    start_time  TIME         NOT NULL,
    end_time    TIME         NOT NULL,
    status      show_status  NOT NULL DEFAULT 'SCHEDULED',
    UNIQUE (screen_id, show_date, start_time),
    CONSTRAINT chk_show_times CHECK (end_time > start_time)
);

-- Primary lookup: shows at a theatre on a date (P2 query)
CREATE INDEX idx_shows_screen_date ON shows(screen_id, show_date);
-- Secondary: all shows for a movie
CREATE INDEX idx_shows_movie       ON shows(movie_id);

-- ============================================================
-- SHOW SEAT PRICES
-- ============================================================
CREATE TABLE show_seat_prices (
    show_id        INT            NOT NULL REFERENCES shows(show_id),
    seat_class_id  INT            NOT NULL REFERENCES seat_classes(seat_class_id),
    price          NUMERIC(10, 2) NOT NULL CHECK (price >= 0),
    PRIMARY KEY (show_id, seat_class_id)
);

-- ============================================================
-- USERS
-- ============================================================
CREATE TABLE users (
    user_id     SERIAL       PRIMARY KEY,
    name        VARCHAR(200) NOT NULL,
    email       VARCHAR(255) NOT NULL UNIQUE,
    phone       VARCHAR(20)  NOT NULL UNIQUE,
    created_at  TIMESTAMPTZ  NOT NULL DEFAULT now()
);

-- ============================================================
-- BOOKINGS
-- ============================================================
CREATE TABLE bookings (
    booking_id    UUID           PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id       INT            NOT NULL REFERENCES users(user_id),
    show_id       INT            NOT NULL REFERENCES shows(show_id),
    status        booking_status NOT NULL DEFAULT 'PENDING',
    total_amount  NUMERIC(10, 2) NOT NULL CHECK (total_amount >= 0),
    created_at    TIMESTAMPTZ    NOT NULL DEFAULT now(),
    updated_at    TIMESTAMPTZ    NOT NULL DEFAULT now()
);

CREATE INDEX idx_bookings_user ON bookings(user_id);
CREATE INDEX idx_bookings_show ON bookings(show_id);

-- ============================================================
-- SHOW SEATS  (the hot table)
-- ============================================================
CREATE TABLE show_seats (
    show_seat_id    SERIAL       PRIMARY KEY,
    show_id         INT          NOT NULL REFERENCES shows(show_id),
    seat_id         INT          NOT NULL REFERENCES seats(seat_id),
    status          seat_status  NOT NULL DEFAULT 'AVAILABLE',
    hold_expires_at TIMESTAMPTZ,
    booking_id      UUID         REFERENCES bookings(booking_id),
    version         INT          NOT NULL DEFAULT 0,  -- optimistic lock counter
    UNIQUE (show_id, seat_id),
    CONSTRAINT chk_hold_expiry CHECK (
        (status = 'HELD'  AND hold_expires_at IS NOT NULL) OR
        (status != 'HELD' AND hold_expires_at IS NULL)
    )
);

-- Fast availability scan: all available seats for a show
CREATE INDEX idx_show_seats_show_status ON show_seats(show_id, status);
-- Fast expiry sweep for the hold-release background job
CREATE INDEX idx_show_seats_hold_expiry ON show_seats(hold_expires_at)
    WHERE status = 'HELD';

-- ============================================================
-- BOOKING SEATS
-- ============================================================
CREATE TABLE booking_seats (
    booking_id        UUID           NOT NULL REFERENCES bookings(booking_id),
    show_seat_id      INT            NOT NULL REFERENCES show_seats(show_seat_id),
    price_at_booking  NUMERIC(10, 2) NOT NULL CHECK (price_at_booking >= 0),
    PRIMARY KEY (booking_id, show_seat_id)
);

-- ============================================================
-- PAYMENT EVENTS  (idempotency log)
-- ============================================================
CREATE TABLE payment_events (
    payment_event_id  UUID         PRIMARY KEY DEFAULT gen_random_uuid(),
    gateway_event_id  VARCHAR(255) NOT NULL UNIQUE,  -- deduplication key
    booking_id        UUID         NOT NULL REFERENCES bookings(booking_id),
    event_type        VARCHAR(50)  NOT NULL,
    amount            NUMERIC(10, 2),
    payload           JSONB        NOT NULL,
    processed_at      TIMESTAMPTZ  NOT NULL DEFAULT now()
);

CREATE INDEX idx_payment_events_booking ON payment_events(booking_id);
```

---

### Sample Data

```sql
-- Cities
INSERT INTO cities (name, state) VALUES
  ('Mumbai',    'Maharashtra'),
  ('Bangalore', 'Karnataka');

-- Theatres
INSERT INTO theatres (name, city_id, address) VALUES
  ('PVR Juhu',          1, 'Juhu Tara Road, Mumbai'),
  ('INOX Garuda Mall',  2, 'Magrath Road, Bangalore');

-- Screens
INSERT INTO screens (theatre_id, name, total_seats) VALUES
  (1, 'Screen 1', 150),
  (1, 'Screen 2', 200),
  (2, 'Audi 1',   180);

-- Seat classes
INSERT INTO seat_classes (name, description) VALUES
  ('SILVER',   'Standard seats'),
  ('GOLD',     'Premium seats with extra legroom'),
  ('PLATINUM', 'Recliner seats');

-- A handful of seats for Screen 1  (abbreviated — real seed would cover all 150)
INSERT INTO seats (screen_id, seat_class_id, row_label, seat_number) VALUES
  (1, 1, 'A', 1), (1, 1, 'A', 2), (1, 1, 'A', 3),
  (1, 2, 'D', 1), (1, 2, 'D', 2),
  (1, 3, 'G', 1);

-- Movies
INSERT INTO movies (title, language, duration_mins, genre, rating) VALUES
  ('Interstellar',  'English', 169, 'Sci-Fi',  'U/A'),
  ('Leo',           'Tamil',   164, 'Action',  'A'),
  ('Jawan',         'Hindi',   169, 'Action',  'U/A');

-- Shows
INSERT INTO shows (movie_id, screen_id, show_date, start_time, end_time) VALUES
  (1, 1, CURRENT_DATE + 1, '10:00', '12:49'),
  (2, 1, CURRENT_DATE + 1, '14:00', '16:44'),
  (3, 2, CURRENT_DATE + 1, '11:00', '13:49'),
  (1, 1, CURRENT_DATE + 2, '18:00', '20:49');

-- Show seat prices
INSERT INTO show_seat_prices (show_id, seat_class_id, price) VALUES
  (1, 1, 180.00), (1, 2, 280.00), (1, 3, 450.00),
  (2, 1, 200.00), (2, 2, 300.00), (2, 3, 500.00),
  (3, 1, 160.00), (3, 2, 260.00), (3, 3, 420.00);

-- Users
INSERT INTO users (name, email, phone) VALUES
  ('Arjun Mehta',  'arjun@example.com',  '9000000001'),
  ('Priya Sharma', 'priya@example.com',  '9000000002');

-- Show seats for show 1 (abbreviated)
INSERT INTO show_seats (show_id, seat_id, status) VALUES
  (1, 1, 'AVAILABLE'),
  (1, 2, 'AVAILABLE'),
  (1, 3, 'AVAILABLE'),
  (1, 4, 'AVAILABLE'),
  (1, 5, 'AVAILABLE'),
  (1, 6, 'AVAILABLE');
```

---

### Locking Strategy

The core concurrency problem: thousands of users try to book the same seat at the same time. Two strategies are layered here.

---

#### Pessimistic Locking (PostgreSQL `SELECT FOR UPDATE`)

Used during the actual booking transaction. The flow for booking seats:

```sql
BEGIN;

-- Step 1: Lock the target rows so no other transaction can touch them
-- until this transaction commits or rolls back.
SELECT show_seat_id, status, hold_expires_at
FROM   show_seats
WHERE  show_id = $1
  AND  seat_id = ANY($2::int[])   -- $2 is the array of requested seat IDs
FOR UPDATE;

-- Step 2: Validate — all seats must be AVAILABLE (or HELD by this user's
-- booking, if re-confirming). Abort if not.

-- Step 3: Mark as HELD with an expiry (e.g. 10 minutes from now)
UPDATE show_seats
SET    status          = 'HELD',
       hold_expires_at = now() + INTERVAL '10 minutes',
       version         = version + 1
WHERE  show_id = $1
  AND  seat_id = ANY($2::int[]);

-- Step 4: Create the booking record
INSERT INTO bookings (user_id, show_id, status, total_amount)
VALUES ($3, $1, 'PENDING', $4)
RETURNING booking_id;

COMMIT;
```

`FOR UPDATE` acquires a row-level lock. Postgres serialises concurrent transactions that target the same `show_seats` row — the second transaction waits at the `SELECT FOR UPDATE` until the first commits, then re-reads the already-updated status and fails the validation check cleanly. No double-booking is possible.

**Use `SKIP LOCKED` for queue-style workloads** (e.g. bulk seat assignment where any available seat will do, not a specific one):

```sql
SELECT show_seat_id
FROM   show_seats
WHERE  show_id = $1
  AND  status  = 'AVAILABLE'
ORDER BY show_seat_id
LIMIT  $2          -- number of seats requested
FOR UPDATE SKIP LOCKED;
```

`SKIP LOCKED` skips rows already locked by another transaction instead of waiting, which eliminates lock contention at the cost of "best available seat" rather than "user's chosen seat".

---

#### Optimistic Locking (version counter)

Used for lower-contention updates where you want to avoid holding a lock (e.g. the payment confirmation step, or a UI refresh). The pattern:

```sql
-- Read the current version
SELECT show_seat_id, status, version
FROM   show_seats
WHERE  show_seat_id = $1;

-- Later, update only if the version has not changed since you read it
UPDATE show_seats
SET    status     = 'BOOKED',
       booking_id = $2,
       version    = version + 1,
       hold_expires_at = NULL
WHERE  show_seat_id = $1
  AND  version      = $3;   -- $3 is the version you read earlier

-- Check rows affected: if 0, another transaction modified the row
-- between your read and your write → retry or surface a conflict error.
```

The `version` column on `show_seats` is the optimistic lock token. If two transactions read `version = 5` and both try to write, only the first to commit succeeds (it sets version to 6); the second finds `version != 5` and updates 0 rows, signalling a conflict.

---

#### Redis-based Timed Holds

PostgreSQL holds are durable but require a background job to release expired ones. Redis provides a faster, self-expiring hold layer that acts as a gate before the DB transaction is even attempted.

**Hold acquisition:**

```
SET seat_hold:{show_id}:{seat_id}  {user_id}  NX  EX 600
```

- `NX` — only set if the key does not exist (atomic compare-and-set).
- `EX 600` — the key expires automatically after 600 seconds (10 minutes). No background job needed for cleanup.
- Returns `OK` if the hold was acquired, `nil` if another user already holds it.

**Flow with Redis + PostgreSQL together:**

```
1. User requests seats A1, A2 for show 42.

2. Redis: attempt SET seat_hold:42:A1 {user_id} NX EX 600
           attempt SET seat_hold:42:A2 {user_id} NX EX 600
   → If either SET returns nil, abort and tell the user the seat is taken.
     Roll back any Redis SETs already applied (DEL the ones that succeeded).

3. DB: open transaction, SELECT FOR UPDATE on those show_seats rows,
   confirm status = AVAILABLE, UPDATE to HELD with hold_expires_at.
   This is the durable record of the hold.

4. User proceeds to payment (10-minute window).

5a. Payment succeeds → webhook arrives → DB: UPDATE show_seats to BOOKED,
    INSERT payment_events (idempotent on gateway_event_id), UPDATE booking
    to CONFIRMED. DEL the Redis keys.

5b. Hold expires without payment → Redis key vanishes automatically.
    Background job (runs every 60s):
      UPDATE show_seats
      SET status = 'AVAILABLE', hold_expires_at = NULL
      WHERE status = 'HELD' AND hold_expires_at < now();
    Redis DEL is unnecessary (key already expired).
```

Redis serves as a low-latency first gate — most contention is resolved there without touching the database. The DB transaction with `FOR UPDATE` is the correctness guarantee; Redis is the performance optimisation.

---

#### Idempotent Payment Webhook Handling

Payment gateways may deliver the same event more than once. The `payment_events` table's `UNIQUE` constraint on `gateway_event_id` is the deduplication mechanism:

```sql
BEGIN;

INSERT INTO payment_events
    (gateway_event_id, booking_id, event_type, amount, payload)
VALUES
    ($1, $2, $3, $4, $5)
ON CONFLICT (gateway_event_id) DO NOTHING;

-- If the INSERT was a no-op (duplicate event), stop here.
-- If it inserted, proceed to update the booking.

UPDATE bookings
SET    status     = CASE WHEN $3 = 'PAYMENT_SUCCESS' THEN 'CONFIRMED' ELSE 'FAILED' END,
       updated_at = now()
WHERE  booking_id = $2
  AND  status     = 'PENDING';  -- guard: don't overwrite a final state

COMMIT;
```

`ON CONFLICT DO NOTHING` ensures the event is processed exactly once at the database level, regardless of how many times the gateway sends it.

---

## P2 — List All Shows at a Given Theatre on a Given Date

```sql
SELECT
    m.title                                   AS movie_title,
    m.language,
    m.duration_mins,
    s.show_id,
    s.show_date,
    s.start_time,
    s.end_time,
    s.status                                  AS show_status,
    sc_silver.price                           AS price_silver,
    sc_gold.price                             AS price_gold,
    sc_platinum.price                         AS price_platinum,
    COUNT(*) FILTER (
        WHERE ss.status = 'AVAILABLE'
    )                                         AS available_seats
FROM       shows           s
JOIN       screens         scr ON scr.screen_id  = s.screen_id
JOIN       theatres        t   ON t.theatre_id   = scr.theatre_id
JOIN       movies          m   ON m.movie_id     = s.movie_id
LEFT JOIN  show_seats      ss  ON ss.show_id     = s.show_id
LEFT JOIN  show_seat_prices sc_silver   ON sc_silver.show_id   = s.show_id
                                       AND sc_silver.seat_class_id  = (
                                               SELECT seat_class_id FROM seat_classes WHERE name = 'SILVER')
LEFT JOIN  show_seat_prices sc_gold     ON sc_gold.show_id     = s.show_id
                                       AND sc_gold.seat_class_id    = (
                                               SELECT seat_class_id FROM seat_classes WHERE name = 'GOLD')
LEFT JOIN  show_seat_prices sc_platinum ON sc_platinum.show_id = s.show_id
                                       AND sc_platinum.seat_class_id = (
                                               SELECT seat_class_id FROM seat_classes WHERE name = 'PLATINUM')
WHERE  t.theatre_id = :theatre_id    -- bind parameter
  AND  s.show_date  = :show_date     -- bind parameter  e.g. '2025-07-20'
  AND  s.status     = 'SCHEDULED'
GROUP BY
    m.title, m.language, m.duration_mins,
    s.show_id, s.show_date, s.start_time, s.end_time, s.status,
    sc_silver.price, sc_gold.price, sc_platinum.price
ORDER BY
    s.start_time;
```

**What this returns per show:**
- Movie title, language, duration
- Show date, start time, end time
- Prices for each seat class (NULL if the class is not configured for that show)
- Count of seats still available at query time

**Why it is fast:**
- `idx_shows_screen_date` on `(screen_id, show_date)` lets Postgres resolve the theatre → screens → shows chain with an index scan rather than a sequential scan of `shows`.
- The `WHERE status = 'SCHEDULED'` filter eliminates cancelled and completed shows early.
- `available_seats` is a live count from `show_seats` — accurate but not cached. For a production system, a materialized counter column on `shows` (decremented transactionally with each booking) can replace this aggregate.
