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
3) eventual consistency on expiration : Post 10 min TTL the seat should be AVAILABLE in the inventory within 5s, even if the worker node crashes

Performance and Latency
