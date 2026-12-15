# System overview

## Proposed logical architecture

```text
Farmer / Equipment Owner
        |
        v
Frontend application (apps/web)  <---->  Chithra UI (ai/chithra)
        |                                      |
        | HTTPS JSON API                       | AI/voice requests
        v                                      v
Backend API (apps/api)  <--------------> AI service adapter
        |
        +---- Authentication / authorization
        |
        +---- Equipment, listing, availability, booking services
        |
        +---- Database and object storage
                    |
                    v
             PostgreSQL / Supabase
```

## Repository boundaries
- `apps/web`: presentation and user interaction. It must not contain secret keys or privileged database access.
- `apps/api`: authoritative business rules, validation, authorization and API endpoints.
- `packages/contracts`: shared request/response schemas and API documentation.
- `ai/chithra`: AI orchestration and provider-specific code behind a narrow interface. The backend remains authoritative for user permissions and booking state.
- `supabase`: SQL migrations, indexes, policies and seed data.

## Core domain concepts (initial proposal)
- User / Profile
- EquipmentListing
- EquipmentMedia
- AvailabilitySlot
- BookingRequest
- BookingStatus
- Location (minimize precision where possible)
- Conversation / AssistantSession (only if needed)

These are conceptual entities, not a finalized database schema.

## Trust boundaries
- Browser input is untrusted.
- AI output is untrusted and must be validated.
- The backend owns booking rules and permissions.
- Never expose database service-role credentials to the browser.
- AI must not bypass backend authorization or write directly to production data.
- Use least-privilege access and retain only necessary personal data.

## MVP sequence (suggested)
1. Validate the problem and operating model with farmers.
2. Build a clickable or low-fidelity prototype.
3. Implement basic owner listings and renter discovery.
4. Add availability and booking request flow.
5. Pilot with a small, consented group.
6. Add Chithra only where testing shows it reduces friction.
7. Expand payments, verification, logistics or advanced AI only after validation.
