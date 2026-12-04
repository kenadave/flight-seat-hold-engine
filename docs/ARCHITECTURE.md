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
3) eventual consistency on expiration : Post 10 min TTL the seat should be AVAILABLE in the inventory within 5s, even if the worker node crashes. "Even if the worker node crashes" is important here because need to track the internal clocks. Generally if node crashes, load balancer will get to know, but that is not the case here.

Performance and Latency
1) Seat Map Reads : p99 latency < 50ms under normal load and < 100ms in the flash sale scenario via in-memory caching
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
   The Redis and Lua scripts execution happen in single thread. Lua is scripting language. There is a built in Lua interpreter in Redis.

   Approach A: Without Lua Script. Two Separate Network calls ( Race Condition )
               user A tries to get a seat. Post 0.1ms user B also tries to get a seat. User A sets the seat as held and Redis does not check if User B also tries to hold the same seat.

   Approach B: Single Atomic Operation without Race condition:
               Instead of direct Redis command, there will be a Lua script where we will be checking if the seat is available or not. Until then other users will be waiting in queue in Redis RAM because Redis is single threaded.
