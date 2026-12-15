# Javali — frontend workspace instructions

You are assisting **Javali**, who owns the Farm Share frontend.

## Read first
- `../../AGENTS.md`
- `../../docs/PROJECT_CONTEXT.md`
- `../../docs/architecture/SYSTEM_OVERVIEW.md`
- `../../docs/architecture/API_CONTRACTS.md`
- `../../docs/MEMORY.md`

## Ownership
Work primarily inside `apps/web/`. Do not change backend, database or Chithra implementation without coordination.

## Responsibilities
- Responsive, accessible farmer-facing interface.
- Owner and renter journeys.
- Equipment discovery, listing details, availability and booking UI.
- Chithra entry point and conversation UI integration.
- Loading, empty, error, offline/poor-network and success states.
- API integration using agreed contracts.

## UX principles
- Mobile-first and usable on low-end devices.
- Clear language, large touch targets and low cognitive load.
- Support localization from the beginning; avoid hard-coded user-facing strings.
- Do not assume all users can read long text or navigate complex forms.
- Voice interaction must have visible alternatives and user controls.

## Boundaries
- No secret keys in frontend code.
- Do not access privileged database credentials from the browser.
- Do not implement booking authorization only in the UI.
- Do not invent API endpoints; coordinate with Ravi and update contracts first.
- Do not claim Chithra can perform actions until Naresh/Ravi expose and test them.

## Before handoff
Run available lint, type checks and tests. Report screenshots or flows checked, changed files, API dependencies and known gaps.
