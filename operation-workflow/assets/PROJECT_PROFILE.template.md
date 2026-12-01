# Project Profile — OWP v1.2.0

Copy this template into the individual project as `PROJECT_PROFILE.md`. Fill only relevant fields; leave unknown items explicitly **TBD / not authorized**. Do not store secrets. This file is project-specific; it does not change the OWP Core.

## Identity and goal

- Project name / objective / intended users / MVP scope:
- Owner and designated **Operation** chat/agent:
- Implementation agent(s) and IDE/runtime:
- Default implementation model(s) by agent/environment (optional; for Codex, suggested initial default: GPT-6.2 Sol, subject to confirmed availability and owner override):
- Model selection preferences, reasoning defaults, cost constraints and permitted overrides (optional):
- Human language (default Persian) / agent language (default English) / repo documentation, commits, comments and UI language conventions:

## Sources and baseline

- Repository URL / local workspace path / authoritative issue tracker:
- Development reference branch / release branch / generated deploy refs / merge strategy:
- Required repository instructions / architecture & decision records / schema & API docs:
- Roadmap/status/acceptance evidence / changelog locations:
- Current revision, open issue/PR links and checkpoint date (refresh at milestones):

## Technical and operational constraints

- Stack, runtime versions, dependencies, architecture and approved conventions:
- Local test environment, isolated DB/services, CI checks and required target-engine tests:
- Staging/production environments, access limits, release triggers, backups, rollback, migration and monitoring requirements:
- Security, privacy, localization, performance, cost and platform constraints:
- Direct, delegated or hybrid execution constraints; permitted environments and review requirements (if applicable):

## Authorization matrix

Record who can act, and under what explicit or standing approval. Related actions may be approved together with individually identified permissions, conditions and stop points. Unknown = no write authority. The baseline OWP safety rules still apply.

| Action | Authorized role / conditions |
| --- | --- |
| Read-only inspection / fetch / local branch creation or switch | TBD |
| Implementation and local tests | TBD |
| Edit repository docs / issue or PR metadata / progress | TBD |
| Commit / push to feature branch | TBD |
| Create PR / mark Ready / close issue | TBD |
| Merge to development or release branch | TBD |
| Deploy to staging / production (including automatic triggers) | TBD |
| Delete local branch or temp outputs / delete remote branch / alter data | TBD |

## Acceptance and tracking

- Gate for scoped implementation, independent review, CI, Ready, merge, deployment and owner acceptance:
- Progress source/template; checklist denominator, treatment of partial items and update cadence:
- Project-specific stop conditions, high-risk actions and explicit exceptions (scope/date/owner):
- Current next task / remaining blockers / link to latest handoff:

Keep this profile short. Put evolving technical decisions and detailed implementation history in their existing authoritative documents rather than duplicating them here.
