Flyway is a database schema version-control and migration tool. Instead of manually running CREATE TABLE commands in pgAdmin or letting Hibernate auto-generate tables (ddl-auto: update, which is unsafe in production), you store sequential SQL files inside src/main/resources/db/migration/ (for example, V1__init_seat_schema.sql, V2__add_outbox_table.sql).
• How it works: Every time Spring Boot starts up, Flyway checks a metadata table (flyway_schema_history) in PostgreSQL, sees which versioned SQL scripts have not run yet, and executes them automatically in exact numerical order.
• Why it matters: It guarantees your local Docker database, your Testcontainers integration tests, and any cloud environment share the exact same table schemas, indexes, and constraints.


How Virtual Threads work. Tomcat creates a fresh, unpooled Java 21 virtual thread per incoming HTTP request. When the code runs CPU logic, the JVM mounts the virtual thread onto a real OS carrier thread; the moment it blocks on Redis, PostgreSQL, or Kafka I/O, the JVM unmounts it to heap memory so the OS carrier thread immediately serves other requests.

flights table:
flightId, origin, destination, aircraft, departure_time, created_at, seats
arrival_time is skipped here because the seat-inventory microservice only cares about the seat status until the flight is departed.


seats table:
seat_id, flight_id, seat_number, status, seat_type, cabin_class, hold_token, hold_expires_at, price_cents,updated_at

bookings table:
seat_id, flight_id, user_id, status, price_paid, booking_ref, updated_at, payment_mode, hold_token, idempotency_key, 



What Is a UUID Primary Key?
• Universally Unique Identifier (128-bit ID): Instead of auto-incrementing integers (1, 2, 3...), a UUID looks like 550e8400-e29b-41d4-a716-446655440000.
• Why it fits distributed systems:
	• Zero coordination: Your Java app or database can generate globally unique IDs independently without hitting a central database sequence bottleneck.
	• Security (Non-enumerable): Users cannot guess the next seat_id or booking_id in an API URL by incrementing a number (101 → 102).
	• Compact storage: PostgreSQL stores UUID as a native 16-byte binary value (not a 36-character string), making lookups and indexes fast.
flight_id wont be a UUID, but the business key which is universally used.


Indeces are dervied from the select queries:
Query1: Seat Map filter: where status = 'AVAILABLE' and flight_id = ? and cabin_class = ?
Query2: Expired Hold Sweeper: where status = 'HELD' and hold_expires_at < NOW()

The composite index column will have the highest selectivity / equality first. Because the indeces are arranged in B-Tree which are sorted from left to right. 
The equality will start on the left to eliminate a big range of rows. The range will be on right.

in JPA, @Version is an explicit contract: "Only commit this transaction when the data I read at the start is not modified by someone else"
Why @Version Throws OptimisticLockingFailureException on 0 Rows. Hibernate appends AND version = ? to UPDATE statements. If another transaction modified the seat first, 0 rows match and Hibernate throws an exception to immediately roll back the transaction—preventing downstream side effects (like deleting Redis keys or emitting false Kafka events) from executing.


Steps performed:
1) Download all dependencies mentioned in build.gradle
2) Write docker-compose.yml and run docker compose up -d. Make sure the Docker engine is running in Docker desktop.
3) Run docker compose ps to check the status of the containers
4) virtual threads are enabled in src/main/resources/application.yml
5) add below files under src/main/resources/db/migration:
   V1__init_seat_schema.sql
   V2__seed_sample_flight.sql
6) Check how user_id is generated and also check how @Version is behaving
