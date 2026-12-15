# Proposed technology stack — subject to team approval

This is a starting recommendation, not an already-made decision. It adapts the modular monorepo and clear frontend/backend/shared-contract boundaries from the uploaded NexteRaS technical reference while keeping Farm Share smaller.

| Layer | Proposed option | Reason |
|---|---|---|
| Frontend | Next.js App Router, React, TypeScript | Component-based UI, routing and shared TypeScript |
| Styling | Tailwind CSS | Fast responsive interface development |
| Backend | Python FastAPI, Pydantic | Clear REST API and validation; separate from frontend |
| Database | PostgreSQL (Supabase-hosted is an option) | Relational booking and availability data |
| Auth | Supabase Auth or backend-managed auth | Choose one after threat-model and workflow review |
| Media | Private object storage (e.g. Supabase Storage) | Equipment photos/videos without storing blobs in DB |
| Shared contracts | OpenAPI-generated TypeScript client or versioned schemas | Prevent frontend/backend drift |
| AI | Gemini or another provider behind a provider adapter | Avoid coupling the product to one model |
| Voice | Browser/mobile speech APIs or dedicated speech services | Validate language and device support before selection |
| Testing | Vitest/Playwright for web; pytest for API | Unit, integration and user-flow testing |
| CI | GitHub Actions | Automated lint, type checks and tests |

## Important architecture guidance
- Start as a modular monolith, not microservices.
- Keep AI calls on the server; never ship provider API keys to the browser.
- The AI assistant should call narrow backend tools/endpoints. It should not connect directly to the production database.
- Keep database migrations version-controlled.
- Define API contracts before parallel frontend/backend implementation.
- Do not add Redis, vector databases, Kubernetes, event buses or multiple workers unless a measured requirement justifies them.

## Stack decision checklist
Before implementation, agree on:
- Hosting and deployment targets.
- Supabase versus separately managed PostgreSQL/auth/storage.
- REST API conventions and API versioning.
- TypeScript/Python package and dependency management.
- Local development and test database strategy.
- Supported browsers and mobile strategy.
- Voice provider and target languages.
Record the final decision in `docs/decisions/DECISION_LOG.md`.
