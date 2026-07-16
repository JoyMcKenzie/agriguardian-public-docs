# AgriGuardian: Mentor Prospectus

**What this document is:** everything a prospective mentor needs to decide whether to join. What the project is, what's already been built, how it's organized, and specifically what would be asked of you. Where something doesn't exist yet, this says so.

---

## 1. What AgriGuardian is

AgriGuardian is a farm cyber-hygiene tool. It reframes cybersecurity as routine maintenance, tracking the digital health of devices, networks, apps, and backups the same way a farm already tracks equipment upkeep. Instead of abstract threats, it presents security as concrete, familiar problems: a device still on its factory password, a cloud account missing MFA, a backup that's never been restore-tested.

It's student-led, built and run by students, for learning and portfolio purposes. That's a deliberate choice, not a limitation being worked around. The goal is real, defensible engineering work that students can point to, learn from, and be proud of.

**Live demo:** [joymckenzie.github.io/AgriGuardian](https://joymckenzie.github.io/AgriGuardian/). A working front-end prototype with role-based logins (Owner, Manager, Technician, Farm Hand), an invite flow, bilingual EN/ES support, and accessibility modes. It demonstrates the security concepts underneath (least privilege, defense in depth, audit logging, non-repudiation) expressed in the language of farm work rather than abstract security jargon.

## 2. What's already built, not just planned

This isn't a pitch for an idea. There's real work behind it:

- **A working prototype** (above), with a real changelog showing iteration over time, not a single static demo.
- **A full backend architecture planning document**: 13 sections covering the data model, permission-resolution logic, invitation flow, notification design, and a feature-by-feature breakdown across three domains (the daily-use App, a Web dashboard/Account Admin Portal, and an internal Vendor dashboard), plus the shared infrastructure (database, API, authentication, communications, integrations, hosting and secrets, billing) all of that depends on.
- **A domain and infrastructure map** built from that planning doc: 23 scoped features across 3 domains, ranked by how much they depend on each of 7 shared infrastructure services, plus a staffing breakdown weighted by both feature count and difficulty.
- **A technology stack decision already made and justified**: Python and FastAPI, PostgreSQL, with the actual reasoning written down (current supply-chain attack data, framework defaults, contributor-base fit), explicitly flagged as open to revision if a mentor makes a stronger case.
- **Coding standards** written for this specific rotating-contributor context, not a generic style guide. It explains why each rule exists, so it teaches rather than just enforces.
- **A governance model** (`GOVERNANCE.md`), covered in Section 3 below, that already exists before a single mentor has joined.
- **A self-aware open-items list.** The project already knows which questions (PCI-DSS compliance, a specific device-security edge case) need an outside professional's sign-off rather than more internal debate, and has flagged them rather than guessing.

The point of this section isn't to list credentials. It's that saying yes here means joining something that already has real structure, not filling a gap in something improvised.

## 3. Who else is involved

A mentor doesn't review code. The project has, or is building toward, six roles across two equally valid tracks, technical and noncoding:

| Role | What it does |
|---|---|
| **Project Owner** | Currently the project's founder. Holds final say on product outcomes and on Tier 1 and Production Lead trust decisions. Does not substitute for technical or noncoding review. |
| **Mentor(s)** | Advisory resource, encouragement, and legitimacy. Not a required reviewer on every change, and not a decision-maker. See Section 4. |
| **Integration Lead** | Reviews and signs off on pull requests, both everyday code and higher-stakes code, and answers contributor questions. Technical track. |
| **Production Lead** | The noncoding track's equivalent of an Integration Lead: reviews and signs off on design, Project Management, research, communications, QA/testing, technical writing, and GRC work, and answers contributor questions. |
| **Tier 1 / Tier 2 contributors** | The people actually writing code. Tier 2 is most of the codebase (UI, most business logic, reporting). Tier 1 covers authentication, permissions, payments, and audit-trail integrity: the places a mistake is expensive and hard to catch from the outside. |
| **Noncoding track contributors** | Design, Project Management, research, communications, QA/testing, technical writing, GRC (governance, risk, and compliance), and business-facing work. Full production roles with real ownership (the visual design system, the architecture map itself), not a side channel. |

The Integration Lead carries the review load, not you.

## 4. What's being asked of a mentor, specifically

Three things, and they're different in kind.

- **Advice.** Being the person contributors, and the Project Owner, bring hard technical or design questions to: especially the ones nobody currently on the project has run into before.
- **Encouragement and support.** A signal that this work is taken seriously. Contributors on a student-led project sometimes wonder if their time here really counts. A mentor showing up for that says it does.
- **Legitimacy.** Your name and professional standing become part of what makes this credible: to future contributors deciding whether to join, to other mentors deciding whether to say yes, to anyone evaluating the project later. This is genuinely part of the ask, not a side effect. Saying yes means being willing to be associated with this project publicly, not just answering questions privately.

**What this is not:** a request for hands-on coding time, a commitment to review pull requests, or an expectation of fixed weekly hours, and not a decision-making role. The actual call on any question always rests with whoever holds decision authority for that area, the Project Owner or an Integration Lead. A mentor's input feeds that decision; it doesn't replace it. Tier 1 code review authority sits with an Integration Lead, not a mentor as a stand-in reviewer.

## 5. What happens if there's a hard call

If a question comes up that genuinely needs outside expertise, the project already has two flagged: formal PCI-DSS compliance confirmation for the payment architecture, and a device-security edge case touching NIST Zero Trust guidance. A mentor's role there may be helping identify or vet the right outside professional, not personally providing that sign-off. The project is honest with itself about the difference between needing more internal thinking and needing a professional to actually sign off.

## 6. Where to look next

- Live demo and prototype README: [joymckenzie.github.io/AgriGuardian](https://joymckenzie.github.io/AgriGuardian/)
- Public docs repo: [github.com/JoyMcKenzie/agriguardian-public-docs](https://github.com/JoyMcKenzie/agriguardian-public-docs). No access request needed. The three documents below live here:
  - `BACKEND-ARCHITECTURE-PLANNING.md`: the full design reasoning, if you want the real depth.
  - `GOVERNANCE.md`: the roles, decision authority, and tiering model in full.
  - `CODING-STANDARDS.md`: how code gets written and why.
- Backend repo: [github.com/JoyMcKenzie/agriguardian-backend](https://github.com/JoyMcKenzie/agriguardian-backend), the actual codebase. Private; only relevant once you're ready to be hands-on.

If any of this resonates and you have questions before deciding, that conversation itself is the first instance of exactly what this role is. Happy to have it. Email [agriguardian.project@gmail.com](mailto:agriguardian.project@gmail.com) to start that conversation.

---

**Last revised:** July 11, 2026, 10:09 ET
