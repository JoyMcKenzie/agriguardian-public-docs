# AgriGuardian: Contributor Pitch

**Who this is for:** students, self-taught contributors, and career pivoters who want to do real work on a real product, whether that's writing code or contributing in design, Project Management, research, communications, QA/testing, technical writing, or GRC, not a toy assignment or a solo portfolio project nobody else will ever touch.

---

## 1. What you'd actually be building

AgriGuardian is a farm cyber-hygiene tool. It tracks the digital health of devices, networks, apps, and backups the way a farm already tracks equipment upkeep. The working prototype is live: [joymckenzie.github.io/AgriGuardian](https://joymckenzie.github.io/AgriGuardian/). Log in as any of five demo roles and see the real thing before you write a line of code.

The prototype proved the concept. The current work is building the real backend and SaaS version behind it: accounts, roles, permissions, the daily-use farmer-facing App itself (not just the prototype version), a full Web dashboard (Account Admin Portal), and an internal Vendor dashboard, all sitting on a shared Python/FastAPI and PostgreSQL backend. This is greenfield, real-architecture work, not "add a button to an existing app."

## 2. Why this is different from a class project

- **It's scoped like a real product, not a homework assignment.** There's a full architecture planning document covering the data model, permission logic, invitation flow, and a feature-by-feature breakdown: 23 features across three domains (App, Portal, Vendor dashboard), each tagged with exactly which shared infrastructure it depends on. You're not guessing what to build; you're picking up a real, already-scoped piece of it.
- **Your work will be reviewed like it matters, because it does.** Everything goes through real review before it's considered done, whether that's automated checks plus a human reviewer for code, or a Production Lead's sign-off for noncoding work. That's what makes this something you can point to later and say it was reviewed and shipped, not something you made alone with nobody else ever seeing it.
- **There's a real path to more responsibility, not a flat structure.** See Section 3.
- **It's portfolio-real.** A student-led project with a live demo, a real architecture doc, and a real review process is a genuinely different thing to show an employer than a tutorial you followed.
- **If you're studying cybersecurity, this maps to what you're learning.** Access control, authentication, vulnerability management, audit and non-repudiation, Zero Trust, GRC, this project's real work lines up against the standard categories of the NICE Cybersecurity Workforce Framework. See `CYBERSECURITY-LEARNING-MAP.md` for the specific mapping (and `TERMS-AND-CONCEPTS.md` if any of these terms are new to you). You're not just writing code; you're practicing framework-aligned work against a live system, with a real feature to point to afterward.

## 3. Two ways to contribute

There are two equally valid tracks here, technical and noncoding. Both are real entry points for learning, both carry real ownership, both get reviewed with real rigor. Neither is the main track with the other as an add-on.

### 3.1 Technical track

Contributions split into two tiers. Which tier a change falls under is about the code, not about you personally.

- **Tier 2: most of the codebase.** UI screens, most business logic, reporting, accessibility, internationalization, most of the App, Portal, and Vendor surfaces. This is where everyone starts, and it's real, substantial engineering work, not busywork carved off to keep you away from the code that matters. It's also meant to be a safe space to learn: making mistakes here is expected, not penalized, that's genuinely how everyone gets better. The automated checks and a real reviewer catch things before they matter, so you can try, get it wrong, and learn from it without real consequences.
- **Tier 1: authentication, permissions, payments, and audit-trail integrity.** The places a mistake is expensive and hard to catch from the outside. This isn't off-limits forever. It's earned.

**The path from Tier 2 to Tier 1:** consistent, high-quality Tier 2 contributions, reviewed and merged without the automated checks catching avoidable mistakes, until an Integration Lead signs off on your readiness and the Project Owner makes the final call on extending that trust. It's a judgment call based on your actual track record, not a quiz or a time-served requirement. Reaching Tier 1 is a real marker of trust, worth naming specifically in an interview.

**Integration Leads** review pull requests and answer questions. Their job is to catch things and keep the codebase coherent, not to gatekeep.

**Standards exist so review is fast and fair, not arbitrary.** Formatting and linting are automated, so nobody argues about style in review. Type hints and tests are required because a rotating contributor base means the codebase itself, not any one person's memory, has to remember every edge case.

### 3.2 Noncoding track

Design, Project Management, research, communications, QA/testing, technical writing, GRC (governance, risk, and compliance), and business-facing work are full production roles here, not a side channel.

This is a growth space too. You don't need to walk in with these skills already mastered, whatever the specific area. Come ready to work hard, learn, and improve. The same principle that makes Tier 2 a safe place to learn applies here.

- A design contributor owns real deliverables: the visual design system, the style guide.
- A Project Management-track contributor owns real planning artifacts.
- QA/testing here means manual and exploratory testing, test plans, and cross-browser/platform verification, real, currently unowned work. Writing automated tests stays with whoever builds the feature, on the technical track.
- A technical writer owns support and reference documentation for what's actually built: help content, in-app copy, API docs, working closely with the technical track as features ship.
- Same review rigor, same portfolio value as the technical track, different kind of work.

**The path to more responsibility here mirrors the technical track exactly:** consistent, high-quality contributions, reviewed and accepted without avoidable mistakes, until a Production Lead signs off on your readiness and the Project Owner makes the final call on extending that trust.

**Production Leads** review noncoding work and answer questions, the direct equivalent of an Integration Lead for this track. Their job is to catch things and keep the work coherent across disciplines, not to gatekeep.

## 4. Who else is here to help

**Mentors**, working industry professionals, are available as an advisory resource for the harder questions, on either track. They advise; they don't hold sign-off authority on your work, and you won't be reporting to them daily.

## 5. Getting started

- Try the [live demo](https://joymckenzie.github.io/AgriGuardian/) first. See what you'd be building the real version of.
- Public docs repo: [github.com/JoyMcKenzie/agriguardian-public-docs](https://github.com/JoyMcKenzie/agriguardian-public-docs). No access request needed. Read these before you decide anything:
  - `BACKEND-ARCHITECTURE-PLANNING.md`: the full design reasoning.
  - `GOVERNANCE.md`: the tracks, tiers, roles, and how access is earned.
  - `CODING-STANDARDS.md`: how code gets written here and why (technical track).
  - `CYBERSECURITY-LEARNING-MAP.md`: if you're learning cybersecurity, how this project's real work maps to what you're studying.
- Backend repo: [github.com/JoyMcKenzie/agriguardian-backend](https://github.com/JoyMcKenzie/agriguardian-backend), where the real code lives. Private; request access once you're ready to start contributing.
- Technical track: pick a Tier 2 feature from the breakdown, open a draft pull request early, and get feedback on direction before you've written everything. That's encouraged here, not a sign of being unprepared.
- Noncoding track: reach out about what's currently needed in design, Project Management, research, communications, QA/testing, technical writing, or GRC, and start from there.

**Questions before you dive in?** Email [agriguardian.project@gmail.com](mailto:agriguardian.project@gmail.com). That's the channel for "I'm interested" or "is this right for me," especially if you're not on GitHub yet. For suggestions or changes to the project itself, open an issue on GitHub instead (see `CONTRIBUTING.md`).

---

**Last revised:** July 11, 2026, 10:33 ET
