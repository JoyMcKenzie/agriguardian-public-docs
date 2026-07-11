# AgriGuardian: Project Management Role

**Status:** Living document.  
**Reports to:** Project Owner.

---

## Summary

Runs the project's backlog, status reporting, and contributor coordination using a pull-based (Kanban) workflow suited to a rotating, volunteer contributor base. Makes trade-offs and risks visible; does not decide priority, scope, or access on its own.

## Key responsibilities

- Maintain the backlog as a Kanban board (GitHub Projects, backed by GitHub Issues): To Do, In Progress, Review, Done.
- Break down features from `BACKEND-ARCHITECTURE-PLANNING.md` and the domain map into individual backlog cards.
- Label cards by approachability (e.g., "good first issue") so new or less experienced contributors can self-select appropriate work.
- Propose backlog sequencing to the Project Owner, accounting for staffing pressure per the roles-weighted-by-effort breakdown.
- Publish a written status update on a regular, loose cadence (weekly default, adjusted to real activity level): what shipped, what's in progress, what's blocked.
- Maintain a risk and blockers log, distinct from `INFRASTRUCTURE-OPEN-ITEMS.md`'s deferred design questions: contributors gone quiet, overlapping work, undiscovered dependencies.
- Match interested Tier 1/2 contributors to open backlog cards based on fit.
- Flag to the Project Owner and Integration Lead when a contributor's track record suggests Tier 1 readiness (per `GOVERNANCE.md` Section 4); does not grant that access.
- Keep `PROJECT-TRACKER.md` current as documents are approved, edited, or created.

## Decision authority (RACI)

*"PM" below refers to this Project Management role specifically, used as a table abbreviation only; spelled out everywhere else in this document.*

| Decision | Responsible | Accountable | Consulted | Informed |
|---|---|---|---|---|
| Backlog sequencing / priority | PM | Project Owner | Integration Lead | Contributors |
| Scope or trade-off changes | PM (surfaces cost) | Project Owner | Integration Lead | Contributors |
| Matching a contributor to a task | PM | PM | | Project Owner |
| Flagging Tier 1 readiness | PM | Project Owner, Integration Lead | Integration Lead | Contributor |
| Status reporting | PM | PM | | Project Owner, contributors |
| Risk and blocker identification | PM | Project Owner | Integration Lead | Contributors |

This role is Accountable only for matching contributors to tasks and for the reports themselves, coordination and communication, not decisions about the project's actual direction, scope, or access.

## Why Kanban, not sprints

Scrum assumes a stable team committing to fixed cycles. That assumption breaks with volunteer, rotating contributors: a two-week sprint commitment falls apart the moment someone's school or work schedule changes, which happens often and isn't anyone's fault. Kanban is pull-based instead: work sits as discrete cards, a contributor pulls one when they actually have time, and nobody is on the hook for a date they didn't control. This is the same reason most large open-source projects with volunteer contributors (Kubernetes, Rust, and most others) run this way rather than Scrum.

Two practices that pair with it here:
- **Rolling wave planning:** near-term backlog items are detailed; anything further out stays loosely defined until it's actually close, since detailed long-range planning is wasted effort when who'll do it is unknown.
- **Async-first status:** written updates on a loose cadence, not synchronous meetings, since contributors are rarely in the same timezone or schedule.

## Where this fits in the existing structure

Noncoding production role, per `GOVERNANCE.md` Section 2.2.2, alongside design, research, communications, QA/testing, technical writing, and GRC. Same review rigor as code, from a Production Lead, the noncoding track's equivalent of an Integration Lead. Does not gate code, does not hold sign-off authority, does not need an escalation path for disagreement, since nothing here is an authority relationship: every RACI row above keeps the Project Owner (and, for technical calls, the Integration Lead) Accountable, not this role.

Same identity-verification and onboarding principles apply as everywhere else in the project: a current student email, or the equally valid alternate path for self-taught contributors and career pivoters, per `GOVERNANCE.md` Section 7. No ceiling either way.

## Success looks like

- The Kanban board reflects reality: cards move when work actually happens, not on a schedule nobody's held to.
- Status reports let the Project Owner make trade-off decisions without having to reconstruct project state from scratch.
- New contributors can find an approachable first task without needing to ask.
- Risks and blockers surface early enough to matter, not after the fact.

## Getting started

Read `GOVERNANCE.md` for the project's roles and tiering, and `BACKEND-ARCHITECTURE-PLANNING.md` for the design reasoning behind the domain map. From there, set up the GitHub Projects board, seed it with Tier 2 features from the domain map, and read `PROJECT-TRACKER.md` end to end, the fastest way to understand exactly where the whole project currently stands.

---

**Last revised:** July 9, 2026, 20:20 ET
