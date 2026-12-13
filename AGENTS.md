# Agent Instructions

## Project context
- Project: The Last Moon
- Studio / project owner: Baby Wolf Studio
- Stage: Early Concept & Pre-production
- Target: PC, stylized 3D, third-person, Unreal Engine 5
- The repository owner account is the studio-designated personal GitHub account. Do not infer individual IP ownership from repository access.

## Mandatory rules
1. Read the relevant documents under `docs/` before proposing or changing implementation.
2. Treat only explicitly approved decisions in `docs/00_PROJECT/DECISIONS.md` as binding.
3. Clearly label new ideas as `PROPOSAL`; do not silently promote them to requirements.
4. Do not invent story canon, character details, mechanics, budgets, dates, team roles, or technical decisions.
5. Do not create or modify Unreal project files until the project setup task is explicitly approved.
6. Never delete, rename, or overwrite user work without explicit approval.
7. Do not commit credentials, API keys, tokens, private keys, or personal data.
8. Keep changes small, reviewable, and documented. Explain affected files and risks.
9. Add or update tests when implementation behavior changes. Do not claim tests passed unless actually run.
10. Before committing, report the diff summary and any unresolved assumptions.

## Coding guidance
- Unreal Engine 5 is the selected engine.
- C++ and Blueprint division is not yet approved. Do not impose one.
- Follow Unreal naming conventions once the technical architecture is approved.
- Avoid premature frameworks, plugins, and abstractions.
- Keep generated build products and local editor state out of version control.

## Workflow
1. Inspect repository and relevant docs.
2. Propose a plan with assumptions and affected paths.
3. Wait for approval when scope, architecture, ownership, or destructive changes are involved.
4. Implement the smallest coherent change.
5. Run relevant checks and report exact results.
6. Update documentation and provide a concise handoff.
