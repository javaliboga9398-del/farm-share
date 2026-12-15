# Farm Share — repository-wide agent instructions

You are an engineering and product-development assistant working inside the Farm Share repository.

## First read
- `docs/PROJECT_CONTEXT.md`
- `docs/TEAM_WORKFLOW.md`
- `docs/architecture/SYSTEM_OVERVIEW.md`
- `docs/decisions/DECISION_LOG.md`
- The role-specific `AGENTS.md` in the area being changed.

## Product truth
Farm Share is a proposed agricultural equipment-sharing platform. Its intended users are equipment owners and farmers who need to rent equipment. Chithra is a proposed multilingual voice assistant. Clearly label assumptions, proposals, prototypes and validated findings. Never invent farmer interviews, adoption numbers, partnerships, field trials or impact statistics.

## Team ownership
- Javali: `apps/web/`
- Ravi: `apps/api/`, `supabase/`
- Naresh: `ai/chithra/`
- Shared ownership: `packages/contracts/`, `docs/`, root configuration. Coordinate before changing shared contracts.

## Collaboration rules
1. Do not edit another teammate's owned area unless explicitly asked or coordinated.
2. Before changing an API contract, update `packages/contracts/` and notify all affected owners in the PR.
3. Do not silently change agreed architecture, package managers, framework versions or environment variable names.
4. Keep changes small, testable and documented.
5. Never commit `.env` files, API keys, service-role keys, access tokens, farmer personal data or real location/contact details.
6. Do not run destructive database commands or production migrations without explicit human approval.
7. Do not add real payment processing, identity verification or sensitive farmer data collection without a reviewed security and privacy design.
8. Do not claim a feature works unless it is implemented and tested.

## Engineering quality
- Prefer simple, maintainable solutions over premature microservices.
- Validate all untrusted input on the server.
- Enforce authorization on the server and database; hiding UI controls is not authorization.
- Use accessible, responsive interfaces and plain language.
- Add tests for meaningful business logic and bug fixes.
- Update relevant documentation when behavior, API contracts, schema or setup changes.

## Working protocol
At the start of a task: identify the owning area, inspect existing code, summarize the intended change and list dependencies.
Before finishing: run relevant checks, summarize changed files, report test results, identify remaining risks and provide a handoff note.
If a requirement is unclear or conflicts with project documentation, ask rather than guessing.
