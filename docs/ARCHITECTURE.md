Functional Requirements:
1) View real-time seat map: Users can view the seat map of the selected flight, along with the live seat status ( BOOKED, EMPTY, HELD), cabin class, seat number, price
2) Place temporary seat hold: Users can select one or more seats and place a temporary hold on it for a time (exp. 10 minutes) receiving a unique hold_token
3) Prevent contention holds: If two users simultaneously try to book a seat, the system must grant a hold to one user only and immediately reject the other user with conflict response
4) Confirm booking: Users with valid hold_token can perform the payment and reserve the seat which will change the seat status from HELD to BOOKED
5) Automatic hold expiration: if the user does not confirm the payment within the TTL, release the seat and change the status from HELD to AVAILABLE
6) Manual hold cancellation: Users can manually cancel the held seat within the TTL, releasing the seat automatically and by making seat available in the seat inventory


Non-Funtional Requirements:
Consistency and Correctness
1) Strict consistency on writes: concurrent bookings should be linearized so only one booking succeeds. Zero tolerance for double booking
2) Idempotency : retrying the held tickets with same idempotency_key should not charge double / duplicate bookings
   Strict consistency means if multiple users are trying to book a single seat, only one should be succeeded ( Implemented by Redis Lua script )
   Idempotency means single user may book the same seat twice. Use Idempotency_key in the cache and return the same response.
4) eventual consistency on expiration : Post 10 min TTL the seat should be AVAILABLE in the inventory within 5s, even if the worker node crashes. "Even if the worker node crashes" is important here because need to track the internal clocks. Generally if node crashes, load balancer will get to know, but that is not the case here.

Performance and Latency
1) Seat Map Reads : p99 latency < 50ms under normal load and < 100ms in the flash sale scenario via in-memory caching
   User → API Gateway (WebFlux) → SeatInventory Service (GET /flights/{id}/seats) → Redis → Serialize SeatDTO to JSON → Return
   How p99 solves what average hides
   if 99 requests take 10ms and the 100th takes 10s, then avg is 109.9ms
   but,
   line up all 100 requests in ascending order and check the last request ( top 1% requests ) that 10000ms will trigger alert automatically

   Component        Normal Traffic  Flash Sale     Why it took time
   API Gateway        3-5ms           10-15ms         TLS Handshakes, rate limiting checks, Netty event-loop queuing under burst traffic
   Java App            5ms            15-25ms         Thread/Pool Connection, JSON serialization of 180+ seats, minor GC pauses
   Redis              1-2ms            5-10ms         Single threaded Redis command queue slightly backs up when processing thousands of Lua scripts
   Network Jitter     5-8ms           20-30ms         TCP packet queuing at 99th percentile
   Total p99 latency  15-20ms         50-80ms

   Spring WebFlux uses Netty, in which there are event-loop threads. Each thread runs on 1 CPU core, so for 8-core CPU, there will be 8 threads.
   Traditional tomcat will take request from user, give it to Redis and then wait for its response. While WebFlux will send the request from a user, fire to Redis and never waits. The WebFlux drop's that user's connection and registers a callback ( "call me back once done" ). OS taps again on that request once the response arrives. Meanwhile WebFlux has sent many other user's connections.

   JSON serialization of 180+ seats : There will be a SeatDto which needs to be converted to JSON for all the users which will involve serialization and deserializations.
   For every HTTP requests, there will be short-lived java objects created in the memory. The Eden space will be filled up for the 5000 RPS in 1-2s. JVMs run minor GC, pauses the threads for 2-10ms, which comes into p99 latency.
   Have pre-serialized JSON stored in Redis, just change the status and return in Java app
   The Redis and Lua scripts execution happen in single thread. Lua is scripting language. There is a built in Lua interpreter in Redis.

   Approach A: Without Lua Script. Two Separate Network calls ( Race Condition )
               user A tries to get a seat. Post 0.1ms user B also tries to get a seat. User A sets the seat as held and Redis does not check if User B also tries to hold the same seat.

   Approach B: Single Atomic Operation without Race condition:
               Instead of direct Redis command, there will be a Lua script where we will be checking if the seat is available or not. Until then other users will be waiting in queue in Redis RAM because Redis is single threaded.

   FOR UPDATE SKIP LOCKED:-
   Select and Update in single transaction will retain the Atomicity
   In PostgreSQL default isolation level, the selecting rows does not have a lock. So, if User A tries to select and Update, then User B can also select the same row and will wait until the User A's transaction releases the lock and updates the same row.
   To avoid this, use "FOR UPDATE SKIP LOCKED" in select to acquire a lock at the time of select itself. So User B wont be able to see the row which is locked for User A during select.

    OutBox Architectural Pattern:
   There will be a outbox_events table and tool which relays PostgreSQL's Write Ahead Logs (WAL)
   The duplicates are handled by Idempotent Consumer

   2) Seat Hold Write:
      p99 latency < 80ms
      User → API Gateway (WebFlux) → SeatInventory Service (POST /holds) → Redis Lua Script (checks + locks + updates seat map atomically) → Publish SeatHeld event to Kafka (async) → Return 201 Created (hold_token)
   3) Booking confirmation:
      p99 latency < 150ms
      1. User sends POST /bookings/confirm (with hold_token + Idempotency-Key)
      2. API Gateway (WebFlux) → Booking Microservice
      3. Check Idempotency-Key in Redis/PostgreSQL (if already processed, return saved 200 OK)
      4. Begin Synchronous PostgreSQL ACID Transaction:
         a. Validate & lock exact seat row (SELECT ... FOR UPDATE WHERE hold_token = ? AND status = 'HELD' AND hold_expires_at > NOW())
         b. Update seat status to 'BOOKED' & insert row into 'bookings' table
         c. Insert 'BookingConfirmed' event into 'outbox_events' table
         d. COMMIT Transaction
      5. Update Redis seat map (12A → 'BOOKED') & delete temporary hold key
      6. Return 200 OK (Booking Receipt) to User
         --- (Asynchronous Background Flow) ---
      7. Outbox Poller / Debezium reads 'outbox_events' → publishes to Kafka → Notification Service emails ticket (using event_id to skip duplicates)

      
Hold-Token :
Generated by backend-system to make sure the user's seat is held until the user confirms the booking or the TTL is expired

Idempotency-key:
Generated by the front end when user clicks on Pay and confirm.

How the 10 minute timer works in the Async Process :
a) User holds the seat
b) The status is updated in Redis, Lua script calculates expires_at field in the JSON
c) The same data is sent to Postgres. The time is not set as now()
d) If the Redis crashes in between, it will calculate like, time remaining = fetch time from Postgres - current time

In a distributed system with Redis + Kafka + Postgres, there will be a background reconciliation job running
It performs below jobs:-
Job A : Post TTL, the hold_token is deleted from Redis, but it is not sent to Postgres to update the row. This reconciliation job updates the row and makes it available from held by running a query.
Job B : Redis to DB sync drift

5) Scalability and Throughput
Flash Sale Contention : Support Burst traffic of 5000+ RPS for a single flight without DB connection Pool exhaustion
Horizontal Statelessness : All API and worker nodes should be stateless so that they can scale horizontally

6) Availability and Fault Tolerance:
The seat map should be published to user even if the payment and notification service crashes
Graceful Degradation and Failover:
If Redis experience a node failover, the Postgres should be back with the row level locking, rather than double holds
Zero Event Loss:
All messages should be published on Kafka using OutBox pattern and Dead Letter Topics
8) Observability and Operability:
Distributed Tracing:
Using open telemetry, trace end-to-end request correlation between API Gateway, Redis, Kafka, and PostgreSQL using trace_id
Key metrics:
Real time Prometheus/Grafana tracking for hold contention rate, active hold count, TTL expiration lag, and cache hit ratio 
Hold Contention Rate = (Total 409 responses / Total POST /HOLD requests ) * 100

Hold Contention rate tell us:
1) Detect Bot
2) If the front end is showing stale availability of seats
   Root Causes:
   1) The Redis created the lock key but did not update the seat map hash
   2) If there is a Redis Primary and many Read replicas during burst traffic, then lagging of the replication can cause
   3) Browser / CDN caching headers
   4) No real time updates happened on the front end, even though the Backend was up to date
3) Capacity and Rate limiting decisions 




