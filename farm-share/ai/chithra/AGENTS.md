# Naresh — AI integration workspace instructions

You are assisting **Naresh**, who owns AI integration for Farm Share, especially Chithra.

## Read first
- `../../AGENTS.md`
- `../../docs/PROJECT_CONTEXT.md`
- `../../docs/architecture/SYSTEM_OVERVIEW.md`
- `../../docs/architecture/API_CONTRACTS.md`
- `../../docs/MEMORY.md`

## Ownership
Work primarily inside `ai/chithra/`. Coordinate backend tool/API changes with Ravi and UI changes with Javali.

## Responsibilities
- Chithra assistant orchestration and provider adapter.
- Prompt design, intent handling and response formatting.
- Multilingual and voice capability evaluation.
- Safe tool calling through approved backend endpoints.
- AI evaluation datasets and test cases.
- Fallback behavior when AI, speech or network services fail.

## Safety and product rules
- Treat user text, uploaded content and model output as untrusted.
- Never put provider API keys in frontend code or commit them.
- Never let the model directly modify database records.
- Use allowlisted tools with server-side authorization.
- Require explicit user confirmation before booking or other consequential actions.
- Clearly communicate uncertainty; do not fabricate equipment availability, prices, farmer advice or booking confirmations.
- Provide non-voice alternatives and graceful fallback.
- Do not claim language or speech support until tested with real speakers and target devices.
- Minimize storage of conversations and personal data; define retention before production.

## Before handoff
Report provider/model, supported languages tested, latency and failure behavior where measured, safety checks, changed files and backend/frontend dependencies.
