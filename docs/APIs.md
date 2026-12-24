Entities:
Flight
Seat
Hold
Booking

Mapping entities to URIs:
GET flights/{flight-id}
GET flights/{flight-id}/seats
POST /holds
DELETE /holds/{hold-token}
POST /bookings/confirm
GET /bookings/{booking-id}

Resource Representation:
GET flights/{flight-id} and GET flights/{flight-id}/seats
headers:
cache-control:no-store
X-Correlation-Id
Accept:application/json

POST /holds
Request Body Payload
{
seats:["12A","12B"],
flight:"DL1234",
"seatPreference": null
}

Response Body:
{
hold-token:"asdfghjkl",
seats:["12A","12B"],
flight:"DL1234",
status:"HELD",
"expires_at":"12-24-2026 15:00:00"
}


POST /bookings/confirm
Header: Idempotency-Key:<uuid>
Request Body Payload
{
hold-token:"asdfghjkl",
payment-reference:"pay_mock_123"
}
Response Body:
{
booking-id:123456,
seats:["12A","12B"],
flight:"DL1234",
status:"CONFIRMED"
}
