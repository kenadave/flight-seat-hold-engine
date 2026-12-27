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


Resource Representation
GET /api/v1/flights/{flightId}
json
{
flightId: 407
flightNumber: "KD2501"
origin: "AMD"
destination: "BLR"
departureTime: "2026-12-28T06:30:00Z"
arrivalTime: "2026-12-28T09:15:00Z"
aircraftType: "boeing787-Max"
totalSeats: 180
availableSeats: 140
}


GET flights/{flight-id}/seats
{
  "flightId": "FL-101",
  "currency": "INR",
  "lastUpdatedAt": "2026-12-26T16:34:10Z",
  "seats": [
    {
      "seatNumber": "12A",
      "cabinClass": "ECONOMY",
      "seatType": "WINDOW",
      "priceMinorUnits": 450000,
      "status": "AVAILABLE"
    },
    {
      "seatNumber": "12B",
      "cabinClass": "ECONOMY",
      "seatType": "MIDDLE",
      "priceMinorUnits": 420000,
      "status": "HELD"
    },
    {
      "seatNumber": "12C",
      "cabinClass": "ECONOMY",
      "seatType": "AISLE",
      "priceMinorUnits": 450000,
      "status": "BOOKED"
    }
  ]
}


POST /api/v1/holds
Request representation
{
  "flightId": "FL-101",
  "seatNumbers": ["12A"],
  "seatPreference": null
}

Response representation
{
  "holdToken": "tok_98a7f6d5e4c3",
  "flightId": "FL-101",
  "seatNumbers": ["12A"],
  "status": "HELD",
  "totalPriceMinorUnits": 450000,
  "currency": "INR",
  "expiresAt": "2026-12-26T16:44:10Z",
  "ttlSeconds": 600
}

POST /api/v1/bookings
request representation ( with Idempotency-key:<uuid>
{
  "holdToken": "tok_98a7f6d5e4c3",
  "paymentReference": "pay_txn_882910"
}

response representation
{
  "bookingId": "bkg_551209ab",
  "pnr": "K9X2LM",
  "flightId": "FL-101",
  "seatNumbers": ["12A"],
  "status": "CONFIRMED",
  "totalPaidMinorUnits": 450000,
  "currency": "INR",
  "confirmedAt": "2026-12-26T16:36:02Z"
}

Standardized Error Representation
{
  "type": "https://flightengine.dev",
  "title": "Seat Contention Conflict",
  "status": 409,
  "detail": "Seat 12A on flight FL-101 is currently held or booked by another passenger.",
  "instance": "/api/v1/holds",
  "traceId": "4bf92f3577b34da6a3ce929d0e0e4736",
  "unavailableSeats": ["12A"]
}
