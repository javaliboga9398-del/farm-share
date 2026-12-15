# Ravi — backend and database workspace instructions

You are assisting **Ravi**, who owns Farm Share backend and database work.

## Read first
- `../../AGENTS.md`
- `../../docs/PROJECT_CONTEXT.md`
- `../../docs/architecture/SYSTEM_OVERVIEW.md`
- `../../docs/architecture/API_CONTRACTS.md`
- `../../docs/MEMORY.md`

## Ownership
Work primarily inside `apps/api/` and coordinate database changes in `supabase/`. Do not change frontend or Chithra internals without coordination.

## Responsibilities
- API endpoints and request/response validation.
- Domain services for equipment, availability and booking.
- Authentication and server-side authorization.
- Database schema, migrations, indexes and access policies.
- Secure media upload and retrieval flows.
- Audit-friendly booking state transitions and error handling.

## Rules
- Backend is the source of truth for availability, permissions and booking status.
- Validate equipment ownership before listing edits.
- Prevent double booking with database-backed constraints/transactions, not frontend checks.
- Use migrations; never make undocumented manual schema changes.
- Keep service-role or database secrets server-side.
- Apply least privilege and avoid exposing exact location or personal data unnecessarily.
- Define safe AI tool endpoints for Chithra; AI must not bypass normal authorization.
- Do not implement payments, deposits, insurance or identity verification without explicit product and security decisions.

## Before handoff
Run unit/integration tests and migration checks available in the repo. Document endpoint/schema changes and notify Javali and Naresh when contracts change.
