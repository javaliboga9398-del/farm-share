# Farm Share

**Community-based agricultural equipment sharing for small and marginal farmers.**

Farm Share is a proposed platform that connects agricultural equipment owners with farmers who need affordable, timely access to machinery. It combines equipment discovery, transparent listings, advance booking and a multilingual voice assistant named **Chithra**.

> Project status: concept / validation / MVP planning. Do not describe proposed capabilities as already implemented or field-validated.

## Team
- **Javali** — Frontend
- **Ravi** — Backend and database
- **Naresh** — AI integration (Chithra)

## Repository map
- `apps/web/` — frontend application (Javali)
- `apps/api/` — backend API and business logic (Ravi)
- `ai/chithra/` — AI assistant integration (Naresh)
- `packages/contracts/` — shared API contracts and types
- `supabase/` — database migrations, policies and seed data (Ravi)
- `docs/` — product, research, architecture and decision records
- `.agents/` — Antigravity rules, role agents, skills and workflows

## Before implementation
The proposed baseline stack is documented in `docs/architecture/TECH_STACK_PROPOSAL.md`. It is a proposal inspired by the modular architecture in the team's NexteRaS reference document, not a final decision. Confirm choices in `docs/decisions/` before building around them.

## Getting started
1. Read `docs/PROJECT_CONTEXT.md` and `docs/TEAM_WORKFLOW.md`.
2. Read the role-specific `AGENTS.md` for the workspace you own.
3. Copy `.env.example` to `.env.local` and fill local values. Never commit secrets.
4. Agree on the tech stack and API contracts before parallel implementation.
5. Work on a feature branch and open a pull request into `main`.

## Current stage
The immediate goal is to validate the problem with farmers and map Farm Share to the official Tata Young Social Innovator Challenge problem statement. See `docs/research/PROBLEM_VALIDATION.md`.

## Important
This repository is a scaffold. It intentionally does not claim that authentication, payments, maps, AI voice, equipment verification, booking or notifications are implemented.
