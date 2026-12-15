# Team workflow and ownership

## People and responsibilities

| Teammate | Primary ownership | Main deliverables |
|---|---|---|
| Javali | Frontend | Web/mobile UI, screens, accessibility, client-side validation, API consumption |
| Ravi | Backend and database | API, domain logic, data model, migrations, authorization, storage integration |
| Naresh | AI integration | Chithra assistant, AI provider adapter, voice/language integration, AI safety and evaluation |

## Shared responsibilities
- Product decisions and farmer validation: all three.
- API contracts: proposed by Ravi, reviewed by Javali and Naresh.
- Integration testing: all three for their boundaries.
- Documentation and demo readiness: all three.
- Security/privacy decisions: all three, with backend enforcement owned by Ravi.

## Main-lobby workflow
1. Each teammate opens the same GitHub repository but starts Antigravity in their owned folder:
   - Javali: `apps/web/`
   - Ravi: `apps/api/` (and separately inspect `supabase/` when needed)
   - Naresh: `ai/chithra/`
2. Root `AGENTS.md` provides shared project rules. The role-specific `AGENTS.md` provides local instructions.
3. Each teammate pastes their role master prompt into their own Antigravity conversation. The prompt must identify the teammate and owned path.
4. The agent first reads the project context and current code. It must not scaffold over existing work without inspection.
5. Work happens on a branch named `feat/<short-description>`, `fix/<short-description>` or `docs/<short-description>`.
6. Changes are pushed and proposed through a pull request. No direct pushes to `main`.
7. Shared contract changes require coordination and a PR note describing affected consumers.

## Suggested GitHub branch protection
- Protect `main`.
- Require pull requests.
- Require at least one teammate review where practical.
- Require CI checks before merge.
- Do not force-push to `main`.

## Handoff format
Every task handoff should state:
- Goal and scope.
- Files changed.
- API/schema/contract changes.
- Commands and tests run, with actual results.
- Known limitations and unverified assumptions.
- Next action and owner.

## Important limitation
Separate folders and Antigravity conversations create organizational boundaries, not hard security boundaries. GitHub permissions, branch protection and code review are needed to enforce collaboration rules.
