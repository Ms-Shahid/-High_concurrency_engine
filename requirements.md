Brief
Scenario
BookMyShow is a ticketing platform where you book tickets for a movie show. For a given theatre, the app shows the next 7 dates. Once you pick a date, you see the list of all shows running at that theatre on that date, along with their show timings (see attached screenshot for reference UI).



What will you build?
A BookMyShow-scale ticketing backend where thousands of users compete for the same seats. Seat-level locking prevents double-booking, holds release automatically on a timer, and payment webhooks are processed idempotently. At the end you prove it all with a load test you design yourself.



Skills you will gain
Pessimistic vs optimistic locking trade-offs

Seat locking and timed holds with Redis

Idempotent payment webhook handling

Indexing and query optimization at scale

Load and concurrency testing

Burst handling with queues



Tasks
P1 — List down all the entities, their attributes, and the table structures for the scenario above. Write the SQL queries required to create these tables, along with a few sample entries. Ensure the tables follow 1NF, 2NF, 3NF, and BCNF rules - and that the schema and locking strategy hold up under high concurrency (no double-booked seats, no lost holds).

P2 — Write a query to list all the shows on a given date at a given theatre, along with their respective show timings.

