# High Concurrency Ticketing Engine

A BookMyShow-scale ticketing backend designed to handle thousands of concurrent seat bookings without double-booking or lost holds.

---

## Problem

A movie ticketing platform must let thousands of users compete for the same seats simultaneously. Three things must hold true at all times:

1. No two users can book the same seat for the same show.
2. A seat held by a user is released automatically if payment doesn't complete.
3. Payment confirmations from the gateway are processed exactly once, even if the webhook fires multiple times.

This project designs the PostgreSQL schema and locking strategy to enforce all three.

---

## Repository Structure

```
.
├── README.md        ← you are here
├── requirements.md  ← original assignment brief
└── solution.md      ← full entity design, SQL, and locking strategy
```

---

## Domain Model

The schema covers 13 tables across five layers:

```
Geography       cities → theatres → screens
Catalogue       movies, seat_classes, seats
Scheduling      shows, show_seat_prices
Booking         show_seats ← bookings ← booking_seats
Idempotency:     users, payment_events
```

### Entity Summary

| Table | Purpose |
|---|---|
| `cities` | City where a theatre operates |
| `theatres` | Physical venue; belongs to a city |
| `screens` | Auditorium inside a theatre |
| `seat_classes` | Category of seat: SILVER, GOLD, PLATINUM |
| `seats` | Individual physical seat in a screen |
| `movies` | Film title, language, duration |
| `shows` | A screening: one movie on one screen at a date/time |
| `show_seat_prices` | Price per seat class per show (varies by show) |
| `show_seats` | Booking state of every seat for every show — the hot table |
| `users` | Registered customer |
| `bookings` | A user's booking for a show |
| `booking_seats` | Seats covered by a booking (junction table) |
| `payment_events` | Idempotency log for payment gateway webhooks |

### Entity Relationship Overview

```
cities
  └── theatres
        └── screens
              ├── seats (seat_classes)
              └── shows (movies)
                    ├── show_seat_prices (seat_classes)
                    └── show_seats ──────────────────── bookings (users)
                                                              └── booking_seats
                                                              └── payment_events
```

---

## Normalisation

The schema satisfies 1NF through BCNF. Here is the reasoning for each form.

### 1NF — Atomic values, no repeating groups
Every column holds one value. Seats in a booking are not stored as a comma-separated list or array on `bookings` — they live in `booking_seats`, one row per seat.

### 2NF — No partial dependencies on a composite key
`show_seat_prices` exists because a ticket price depends on both the show and the seat class — not on either alone. Putting price on the `seats` table would create a partial dependency.

`booking_seats.price_at_booking` depends on the full composite key `(booking_id, show_seat_id)`, not just one part of it.

### 3NF — No transitive dependencies
`seat_classes` is a separate table so the class name does not sit on `seats` transitively via `seat_class_id`.

`cities` is separate so city name, state, and country do not appear on `theatres` transitively via a city name string.

`show_seats.hold_expires_at` depends directly on the seat's booking state, not on any other non-key attribute.

### BCNF — Every determinant is a candidate key
In `show_seat_prices`, the composite PK `(show_id, seat_class_id)` is the only determinant of `price`.

In `show_seats`, `(show_id, seat_id)` is the only determinant of `status` and `hold_expires_at`.

In `seats`, `(screen_id, row_label, seat_number)` is a candidate key and determines all other attributes.

---

## Concurrency and Locking Strategy

The `show_seats` table is the focal point of all contention. Every seat selection, hold, and booking touches rows in this table. Three mechanisms are layered to handle concurrent access.

### Layer 1 — Redis (fast gate, self-expiring)

Before touching the database, the application attempts to acquire a Redis key for each requested seat:

```
SET seat_hold:{show_id}:{seat_id}  {user_id}  NX  EX 600
```

- `NX` makes this atomic: only the first caller wins.
- `EX 600` means the key expires in 10 minutes automatically — no background cleanup needed.
- If any seat's key returns `nil`, the hold is rejected immediately without any DB round-trip.

Redis absorbs the majority of contention. Only requests that pass the Redis gate proceed to the database.

### Layer 2 — Pessimistic Locking (correctness guarantee)

For the seat hold transaction, the application uses `SELECT FOR UPDATE` to lock the exact rows:

```sql
BEGIN;

SELECT show_seat_id, status, hold_expires_at
FROM   show_seats
WHERE  show_id = $1 AND seat_id = ANY($2::int[])
FOR UPDATE;

-- validate all seats are AVAILABLE, then:

UPDATE show_seats
SET    status = 'HELD', hold_expires_at = now() + INTERVAL '10 minutes', version = version + 1
WHERE  show_id = $1 AND seat_id = ANY($2::int[]);

INSERT INTO bookings (...) VALUES (...);

COMMIT;
```

The row-level lock means a second concurrent transaction targeting the same seat waits until the first commits, then reads the already-updated `HELD` status and fails validation cleanly. Double-booking is structurally impossible.

For "any available seat" flows (where the user does not pick a specific seat), `SKIP LOCKED` avoids queuing:

```sql
SELECT show_seat_id FROM show_seats
WHERE show_id = $1 AND status = 'AVAILABLE'
ORDER BY show_seat_id LIMIT $2
FOR UPDATE SKIP LOCKED;
```

Rows already locked by another transaction are skipped rather than waited on, eliminating contention at the cost of best-available rather than user-chosen seat selection.

### Layer 3 — Optimistic Locking (low-contention updates)

The `version` column on `show_seats` acts as an optimistic lock token for lower-contention updates such as confirming a booking after payment:

```sql
-- Read
SELECT show_seat_id, status, version FROM show_seats WHERE show_seat_id = $1;

-- Write only if version hasn't changed
UPDATE show_seats
SET status = 'BOOKED', booking_id = $2, version = version + 1, hold_expires_at = NULL
WHERE show_seat_id = $1 AND version = $3;

-- 0 rows updated → conflict detected → retry or error
```

If two transactions read `version = 5` and both try to write, only the first succeeds (sets version to 6). The second updates 0 rows and can retry or surface a conflict.

### Hold Expiry

Holds expire through two paths:

| Path | Mechanism |
|---|---|
| Redis key | Expires automatically via `EX 600`; no action needed |
| DB `show_seats` row | A background job runs every ~60 seconds: `UPDATE show_seats SET status = 'AVAILABLE', hold_expires_at = NULL WHERE status = 'HELD' AND hold_expires_at < now()` |

A partial index on `show_seats(hold_expires_at) WHERE status = 'HELD'` keeps this sweep fast regardless of table size.

---

## Idempotent Payment Webhooks

Payment gateways may deliver the same event more than once due to retries. The `payment_events` table's `UNIQUE` constraint on `gateway_event_id` is the deduplication key:

```sql
BEGIN;

INSERT INTO payment_events (gateway_event_id, booking_id, event_type, amount, payload)
VALUES ($1, $2, $3, $4, $5)
ON CONFLICT (gateway_event_id) DO NOTHING;

-- If 0 rows inserted, this is a duplicate — stop here.
-- Otherwise, update the booking:

UPDATE bookings
SET status = CASE WHEN $3 = 'PAYMENT_SUCCESS' THEN 'CONFIRMED' ELSE 'FAILED' END,
    updated_at = now()
WHERE booking_id = $2 AND status = 'PENDING';

COMMIT;
```

`ON CONFLICT DO NOTHING` combined with the `AND status = 'PENDING'` guard means the webhook is processed exactly once and cannot overwrite a final booking state.

---

## Key Indexes

| Index | Table | Columns | Purpose |
|---|---|---|---|
| `idx_shows_screen_date` | `shows` | `(screen_id, show_date)` | P2 query: shows at a theatre on a date |
| `idx_show_seats_show_status` | `show_seats` | `(show_id, status)` | Available seat scan for a show |
| `idx_show_seats_hold_expiry` | `show_seats` | `hold_expires_at` WHERE `status = 'HELD'` | Background expiry sweep |
| `idx_seats_screen_class` | `seats` | `(screen_id, seat_class_id)` | Seat lookup by class within a screen |
| `idx_bookings_user` | `bookings` | `user_id` | User booking history |

---

## P2 Query — Shows at a Theatre on a Date

```sql
SELECT
    m.title          AS movie_title,
    m.language,
    m.duration_mins,
    s.show_id,
    s.show_date,
    s.start_time,
    s.end_time,
    s.status         AS show_status,
    sc_silver.price  AS price_silver,
    sc_gold.price    AS price_gold,
    sc_platinum.price AS price_platinum,
    COUNT(*) FILTER (WHERE ss.status = 'AVAILABLE') AS available_seats
FROM       shows            s
JOIN       screens          scr ON scr.screen_id = s.screen_id
JOIN       theatres         t   ON t.theatre_id  = scr.theatre_id
JOIN       movies           m   ON m.movie_id    = s.movie_id
LEFT JOIN  show_seats       ss  ON ss.show_id    = s.show_id
LEFT JOIN  show_seat_prices sc_silver
    ON sc_silver.show_id = s.show_id
   AND sc_silver.seat_class_id = (SELECT seat_class_id FROM seat_classes WHERE name = 'SILVER')
LEFT JOIN  show_seat_prices sc_gold
    ON sc_gold.show_id = s.show_id
   AND sc_gold.seat_class_id = (SELECT seat_class_id FROM seat_classes WHERE name = 'GOLD')
LEFT JOIN  show_seat_prices sc_platinum
    ON sc_platinum.show_id = s.show_id
   AND sc_platinum.seat_class_id = (SELECT seat_class_id FROM seat_classes WHERE name = 'PLATINUM')
WHERE  t.theatre_id = :theatre_id
  AND  s.show_date  = :show_date
  AND  s.status     = 'SCHEDULED'
GROUP BY
    m.title, m.language, m.duration_mins,
    s.show_id, s.show_date, s.start_time, s.end_time, s.status,
    sc_silver.price, sc_gold.price, sc_platinum.price
ORDER BY s.start_time;
```

**Returns per show:** movie title, language, duration, timings, per-class prices, and live available seat count.

**Performance:** `idx_shows_screen_date` on `(screen_id, show_date)` lets Postgres resolve the theatre → screens → shows join with an index scan. The `status = 'SCHEDULED'` filter removes cancelled and completed shows early. For very high read throughput, the `available_seats` aggregate can be replaced by a denormalised counter column on `shows`, decremented transactionally with each booking.

---

## Full Solution

See [`solution.md`](./solution.md) for the complete SQL (`CREATE TABLE`, `CREATE INDEX`, sample `INSERT` statements) and the full locking strategy with annotated code.
