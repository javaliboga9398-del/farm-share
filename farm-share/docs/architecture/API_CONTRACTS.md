# API contracts — working draft

The contract is intentionally incomplete until the backend and frontend agree on workflows.

## Proposed endpoint groups
- `GET /health` — service health.
- `GET /equipment` — search/list equipment using filters such as type, area and availability.
- `GET /equipment/{equipment_id}` — listing details.
- `POST /equipment` — create listing (authenticated owner).
- `PATCH /equipment/{equipment_id}` — update own listing.
- `GET /equipment/{equipment_id}/availability` — availability view.
- `POST /bookings` — request a booking.
- `GET /bookings/{booking_id}` — booking details visible to authorized participants.
- `PATCH /bookings/{booking_id}/status` — permitted status transition.
- `POST /assistant/sessions` — create Chithra session (if needed).
- `POST /assistant/messages` — send user message to assistant (if needed).

## Contract rules
- Use consistent JSON naming (decide camelCase or snake_case and document it).
- Include pagination for list endpoints.
- Validate dates, prices, identifiers and ownership server-side.
- Return structured errors with stable error codes.
- Do not return private owner/renter details to unrelated users.
- A booking request is not a confirmed booking until the server validates availability and records the state transition.
- AI suggestions are advisory; booking actions require explicit user confirmation.

## Status
Draft only. Ravi owns API implementation; Javali and Naresh review consumer needs before contracts are frozen.
