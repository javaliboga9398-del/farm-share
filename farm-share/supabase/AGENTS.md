# Database workspace instructions — Ravi

Read the root `AGENTS.md` and `docs/architecture/SYSTEM_OVERVIEW.md`.

- Store schema changes as ordered SQL migrations.
- Add appropriate constraints, indexes and access policies.
- Treat row-level security as defense in depth, not a substitute for backend authorization.
- Never commit production credentials or real farmer personal data.
- Test migrations on a disposable/local database before proposing deployment.
- Coordinate schema changes with API and frontend owners.
