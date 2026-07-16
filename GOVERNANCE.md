# AgriGuardian Governance

**Status:** Living document. Companion to `BACKEND-ARCHITECTURE-PLANNING.md` and `CODING-STANDARDS.md`.
**Audience:** Every contributor, student or otherwise.
**Scope:** This document defines the project's roles, decision authority, and how access moves between tracks and tiers. `CODING-STANDARDS.md` Section 6 covers required security tooling (Bandit, pip-audit, etc.); secure coding practices, secrets handling, and encryption requirements would live in a dedicated technical security-standards document if one gets written later. This document answers a different question: who decides what, and who's trusted with which access.

**This is a student-led, student-focused project, and this is its governance model.** Who holds what authority, how trust and access get earned. Every part of it exists to make real, defensible learning and portfolio work possible, not to imitate corporate process for its own sake. Where something adds friction, it's because that friction protects the chance to learn and build something real, not because process is the point.

---

## 1. Why a tiered review model exists at all

This project has a rotating student contributor base: no fixed cohorts, no guaranteed continuity, and a wide range of experience levels. That's a strength for learning and portfolio value, but it means the codebase will regularly have contributors who are excellent at the feature they're building and new to the specific risks of authentication, permissions, or payment handling. A single flat review process, "anyone can merge anything once someone looks at it," doesn't match that reality: it either bottlenecks everything on one person, or it lets a well-intentioned mistake into exactly the code where a mistake is most expensive.

The tiered model exists to solve a specific problem: **let contributors move fast and learn on most of the codebase, while keeping a small, clearly-defined set of high-stakes code under closer review**, without that closer review requiring one person to personally read every line forever. It's the same reasoning behind `BACKEND-ARCHITECTURE-PLANNING.md`'s core principles (Section 1.1), least privilege, defense in depth, fail-safe defaults, applied to the humans reviewing the system, not just the system itself.

**Using AI to help write code is encouraged, alongside traditional hands-on coding.** This project treats AI-assisted development as a real, current skill worth practicing, not a shortcut to police. The tiering and review process in this document apply identically regardless of how a change was written: an AI-assisted Tier 1 pull request gets exactly the same Integration Lead review as a fully hand-written one; the review exists to verify the code, not to interrogate how it was produced. The one expectation is the same one that applies to any contributor: the person submitting a change owns it and can explain why it's correct, whether they typed every line or worked with an assistant to get there.

---

## 2. The roles

**Default rule:** if any role in this section is unfilled, its authority and responsibilities fall to the Project Owner by default.

### 2.1 Mentor(s)

**What they are:** working professionals in the industry, acting as an advisory resource, not a full-time reviewer and not a manager.

**What they provide:**
- **Advice.** Real-world perspective on how something might or might not work in practice, and technical direction on how a problem could be approached. A mentor points toward a solution and flags what to watch out for; resolving it stays the project's own work, not the mentor's. This extends to the Project Owner, not just other contributors.
- **Encouragement and support.** A signal that this work is taken seriously, for contributors and the Project Owner alike.

**What they are not:** a required reviewer on pull requests or deliverables, someone expected to have hands-on time in the work day to day, or a decision-maker on the project's behalf. A mentor advises; the actual call stays with whoever holds decision authority for that area: the Project Owner for product outcomes and Tier 1 trust decisions, an Integration Lead for technical sign-off, a Production Lead for noncoding sign-off.

*A separate reference list of useful mentor specialties (network/cloud architecture, cybersecurity engineering, business continuity, etc.) may live in its own document as the project's needs become clearer. Not needed here yet.*

### 2.2 Contributor tracks

There are two equally valid ways to contribute here: technical and noncoding. Both are real entry points for learning, both carry real ownership, both get reviewed with real rigor. Neither is the main track with the other as an add-on; each has its own review layer, its own path to more responsibility, and its own room to grow.

#### 2.2.1 Technical track

The tiering applies to *code changes*, not to people permanently. The same contributor can open a Tier 2 pull request one week and a Tier 1 pull request the next, once they've earned that access (Section 4).

- **Tier 2.** Everything not listed under Tier 1 (Section 3). Reviewed by an Integration Lead. This is where everyone starts, and it's real, substantial engineering work, not busywork carved off to keep you away from the code that matters. It's also meant to be a safe space to learn: making mistakes here is expected, not penalized, that's genuinely how everyone gets better. The automated checks and a real reviewer catch things before they matter, so you can try, get it wrong, and learn from it without real consequences.
- **Tier 1.** Authentication, permissions/roles, and payments (Section 3). Gated by Integration Lead sign-off. Not off-limits forever; it's earned (Section 4).

**Integration Leads** hold checks-and-balances authority over Tier 1 and Tier 2 code. Sign-off, not necessarily authorship. An Integration Lead may fix small things directly, but that's incidental to the role. The core of it:

- **Sign-off authority** on Tier 2 pull requests, and on Tier 1 pull requests, the actual technical gate. Nothing above this layer re-reviews the code itself; the Project Owner's authority is over product outcomes, not a second technical check.
- **`BACKEND-ARCHITECTURE-PLANNING.md` is the standard to review against.** Alignment with this project's actual settled decisions, not a personal or alternative architecture someone would otherwise default to.
- **Cross-cutting awareness of parallel work.** Catching where two contributors' changes will collide before it surfaces as a merge conflict or a production bug, since no one else on the project is positioned to see across all of it at once.
- **Bringing a mentor in when something is genuinely outside settled project decisions.** This is asking for perspective, not handing off the decision. The call still rests with the Project Owner or within the Integration Lead's own sign-off scope; a mentor's job here is input, same as everywhere else in this document.
- Does not gate or review noncoding deliverables. That's a Production Lead's role, Section 2.2.2.

**Why this role matters:** it's the one place technical judgment on Tier 1 code lives, separate from the Project Owner's product-outcome authority (Section 2.1).

#### 2.2.2 Noncoding track

Design, Project Management, research, communications, QA/testing, technical writing, GRC (governance, risk, and compliance), and business-facing work are full production roles, not a side channel; they plug into the same structure as the technical track, not a separate lightweight one.

This is a growth space too. You don't need to walk in with these skills already mastered, whatever the specific area. Come ready to work hard, learn, and improve. The same principle that makes Tier 2 a safe place to learn applies here.

- A design contributor's work (see `PALETTE.md`, `style-guide.html`) gets reviewed for consistency and quality the same way code does.
- A Project Management-track contributor's planning artifacts (e.g., the architecture/domain map) get the same scrutiny a Tier 2 code review would get.
- A GRC-track contributor's natural home is `INFRASTRUCTURE-OPEN-ITEMS.md`'s Expert-tagged items and the outside-professional escalation path in Section 6, mapping features against real frameworks and helping identify who to bring in.
- **QA/testing here means manual and exploratory testing, test plan documentation, and cross-browser/platform verification** (a real, currently unowned gap: `BACKEND-ARCHITECTURE-PLANNING.md` Sections 9.11 and 9.12 are explicitly deferred and undecided). It does not include writing automated tests; per `CODING-STANDARDS.md` Section 7, that stays with whoever writes the feature, reviewed by an Integration Lead.
- **A technical writer's natural home is support and reference documentation for what's actually built**: App and Portal help content, in-app copy, and API documentation for the backend, distinct from the project's own governance and planning documents. Works closely with the technical track to document features accurately as they ship. **Includes real Spanish localization of user-facing resources** (help content, user guides), not just the in-app UI string system already covered by `BACKEND-ARCHITECTURE-PLANNING.md` Section 9.10. AI translation alone risks missing real cultural and regional nuance; native-speaker review is the actual quality bar here, ties directly to the bilingual contributor engagement already noted in that section.

**Production Leads** hold checks-and-balances authority over noncoding deliverables, the direct equivalent of an Integration Lead for the noncoding track. Sign-off, not necessarily authorship. A Production Lead may contribute directly, but that's incidental to the role. The core of it:

- **Sign-off authority** on noncoding deliverables: design system changes, Project Management artifacts, research findings, communications work, QA/testing reports, GRC compliance mappings. Nothing above this layer re-reviews the work itself; the Project Owner's authority is over product outcomes, not a second review.
- **`BACKEND-ARCHITECTURE-PLANNING.md` and this document are the standard to review against.** Alignment with what's actually been decided, not personal preference.
- **Cross-cutting awareness of parallel work across disciplines.** Catching where a design decision conflicts with a Project Management timeline, or where a GRC finding affects communications, before it becomes a real conflict.
- **Bringing a mentor in when something is genuinely outside settled project decisions.** Same as an Integration Lead: asking for perspective, not handing off the decision.
- Does not gate or review code. That stays an Integration Lead's alone.

**Why this role matters:** it's the one place noncoding work gets the same real review rigor as code, so neither track functions as an afterthought to the other.

---

## 3. What counts as Tier 1

Tier 1 is deliberately narrow: it's the code where a mistake is expensive, hard to detect from the outside, or affects every farm at once, not "anything that seems important."

| Area | Why it's Tier 1 |
|---|---|
| Team and Roles (App, Section 9.4) | Creates and revokes RoleAssignments and PermissionGrants directly, the same data the permission-resolution algorithm depends on (`BACKEND-ARCHITECTURE-PLANNING.md` Section 4). |
| Session and Login (App, Section 9.5) | Password hashing, MFA, session handling, device binding, step-up re-auth: the authentication mechanism itself. A bug here can silently grant access it shouldn't. |
| Subscription and Billing (Portal, Section 11.2) | Real payment processing and PCI-DSS scope (`BACKEND-ARCHITECTURE-PLANNING.md` Section 13.4). |
| Account Administration for People (Portal, Section 11.4) | Grants and revokes PermissionGrants for any person, same risk class as 9.4, on the Portal side. |
| Oversight, Review, and Audit Trail (Portal, Section 11.6) | The audit trail is what makes non-repudiation (`BACKEND-ARCHITECTURE-PLANNING.md` Section 1.1) real. If its integrity can't be trusted, that principle doesn't hold. |
| Staff Identity and Access Model (Vendor, Section 12.1) | AgriGuardian staff access across every farm's data: the highest blast radius in the system if misconfigured. |

| Area | Why it's Tier 2 |
|---|---|
| Dashboard, Devices and Network, Apps and Backups view (App, Sections 9.1-9.3) | Operational screens built on top of the permission checks Tier 1 already enforces; a mistake here is a display or workflow bug, not an access-control failure. |
| Alerts, Reports and Audit, Vulnerability Checks, Accessibility, Internationalization, Responsive Layout, Browser and Platform Support (App, Sections 9.6-9.12) | Presentation, notification, and usability work with no path to unauthorized access or financial exposure. |
| Farm Identity and Account Settings, Business Apps and Accounts, Notification Routing (Portal, Sections 11.1, 11.3, 11.5) | Account-facing UI and data entry; requires an authenticated session but doesn't itself grant or revoke access. |
| Client Roster and Service-Level Management, Implementation Specialist Operations, Third-Party Risk Monitoring and Alert Relay (Vendor, Sections 12.2-12.4) | Vendor-side operations built on top of the access the Tier 1 identity model (12.1) already governs. |

Tier 2 also includes everything not named in either table above: most business logic and frontend surfaces across App, Portal, and Vendor. It's still reviewed, still has to pass the automated checks in `CODING-STANDARDS.md` Section 6, and still matters; it's just not gated behind Integration Lead sign-off.

If it's genuinely unclear which tier a change falls under, treat it as Tier 1 until an Integration Lead says otherwise. The cost of an unnecessary extra review is much lower than the cost of an under-reviewed change to auth or payments.

---

## 4. How someone becomes an Integration Lead

There's no single default way into this role. Section 4.1 and Section 4.2 describe two paths that can lead there. Either way, the Project Owner makes the final call on placing someone in the role.

### 4.1 Through a track record on this project

Tier 1 access is earned through demonstrated judgment on Tier 2 work, not title, seniority, or time spent on the project. The path:

1. **Consistent, high-quality Tier 2 contributions.** Reviewed pull requests, no history of the automated checks (Bandit, mypy, etc. per `CODING-STANDARDS.md` Section 6) catching avoidable mistakes.
2. **An Integration Lead is willing to sign off on the contributor being ready.** A judgment call from someone who has been reviewing that contributor's work directly, not a checklist.
3. **The Project Owner makes the final call on extending that trust**, informed by the Integration Lead's sign-off rather than re-reviewing the contributor's technical history from scratch. A mentor can be asked for their read on a genuinely hard case, but the decision stays the Project Owner's.

### 4.2 Through judgment demonstrated elsewhere

This path verifies judgment already proven outside this project, through prior work, research, or independent projects, without requiring a Tier 2 track record here first:

1. **The candidate's background is reviewed.** The specific experience, coursework, work history, or portfolio genuinely relevant to reviewing code at this level.
2. **A mentor can be asked for their read on whether the background is genuinely relevant.** Advisory input, not the deciding vote.
3. **The Project Owner makes the final call** on placing the candidate into the Integration Lead role.
4. **Identity verification per Section 7 still applies.** This path substitutes for a Tier 2 track record, not for confirming who the person actually is.

---

## 5. How someone becomes a Production Lead

The same structure as Section 4, applied to the noncoding track. There's no single default way in; either path leads there, and the Project Owner makes the final call on placing someone in the role.

### 5.1 Through a track record on this project

Production Lead trust is earned through demonstrated judgment on noncoding work, not title, seniority, or time spent on the project. The path:

1. **Consistent, high-quality contributions** in design, Project Management, research, communications, QA/testing, technical writing, or GRC, reviewed and accepted without avoidable mistakes.
2. **A Production Lead is willing to sign off on the contributor being ready.** A judgment call from someone who has been reviewing that contributor's work directly, not a checklist.
3. **The Project Owner makes the final call on extending that trust**, informed by the Production Lead's sign-off rather than re-reviewing the contributor's history from scratch. A mentor can be asked for their read on a genuinely hard case, but the decision stays the Project Owner's.

### 5.2 Through judgment demonstrated elsewhere

This path verifies judgment already proven outside this project, through prior work, research, or independent projects, without requiring a track record here first:

1. **The candidate's background is reviewed.** The specific experience, work history, or portfolio genuinely relevant to reviewing this kind of work at this level.
2. **A mentor can be asked for their read on whether the background is genuinely relevant.** Advisory input, not the deciding vote.
3. **The Project Owner makes the final call** on placing the candidate into the Production Lead role.
4. **Identity verification per Section 7 still applies.** This path substitutes for a track record here, not for confirming who the person actually is.

---

## 6. Escalation

If an Integration Lead or Production Lead is unsure about a decision, or any contributor hits a question nobody on the project has answered before, the path is: bring in a mentor for their read on it. A mentor's input feeds whoever holds decision authority for that area, the Project Owner, an Integration Lead within their sign-off scope, or a Production Lead within theirs. It isn't itself the decision.

Some questions are flagged in `BACKEND-ARCHITECTURE-PLANNING.md`'s open items (see `INFRASTRUCTURE-OPEN-ITEMS.md`) as needing an outside compliance or security professional specifically, not a mentor's read. PCI-DSS sign-off and the Shared-device-Portal-access question are the current examples. These need a professional's formal sign-off, not more internal discussion; a mentor's role there may be helping identify or vet that outside expert rather than resolving the question themselves.

---

## 7. Contributor identity verification

The same non-repudiation principle that runs through this whole project (`BACKEND-ARCHITECTURE-PLANNING.md` Section 1.1) applies to the humans contributing, not just the code they write. Every actor should be a real, attributable person: no anonymous or pseudonymous contributors at any tier or track.

**Identity verification is the Project Owner's responsibility, not a mentor's.** A mentor can be asked to recommend how to verify a specific case, but doesn't perform or own the verification.

**Verification is tiered to match the stakes of what access it unlocks:**

| Level | Verification | Why this level |
|---|---|---|
| Tier 1 / Tier 2 contributors, and noncoding track contributors | Student email address at onboarding | Cheap, low-friction confirmation of institutional affiliation, the same pattern used by GitHub's Student Developer Pack and most campus-org tooling. Matches the relatively low stakes of starting out. |
| Integration Lead, Production Lead | Student email (where applicable), plus a brief live intro confirmed by the Project Owner before review/sign-off authority is granted | Either role can gate other contributors' access to Tier 1 or Production Lead status, a meaningfully bigger trust grant than contributing work, and email alone isn't enough weight for it. |
| Alternate path: self-taught contributors, career pivoters, and anyone else without a current institutional email | A real, attributable identity the Project Owner can verify (real name, a reviewable GitHub history, a LinkedIn or equivalent, or a brief live intro) | A different onboarding step, not a different tier of opportunity. See below. |

**This alternate path leads to the exact same roles, at the exact same tiers, with no ceiling.** A self-taught contributor or career pivoter without a `.edu` email is not a second-class contributor working toward a lesser track. They can go through either track, earn Tier 1 access or Production Lead status through the identical paths described in Sections 4 and 5, on identical merit. The only thing that differs is *how* identity gets confirmed at onboarding, because a student email simply doesn't exist for this group.

**What this does and doesn't guarantee, worth being honest about:** a student email confirms institutional access at the time of signup. It doesn't confirm continued enrollment, and it doesn't verify the person behind the inbox beyond "has access to it." It's a floor against casual bad-faith signups, not a ceiling on trust. That's why Integration Lead- and Production Lead-level access both add a live intro on top rather than relying on email verification alone.

**Where records live:** verification details (which email was used, when, who confirmed an alternate-path contributor's identity) go in `docs/private/`, gitignored, never committed to the public repo, alongside contributor agreements and mentor contact info.

**Current status:** not yet implemented as a formal onboarding step. Worth putting in place before the contributor base grows past whoever the founding team already knows personally.

---

## 8. Where this stands today

- **Project Owner:** currently the project's founder, holding final say on product outcomes and on Tier 1 and Production Lead trust decisions (Sections 2.1, 4, 5), and owning contributor identity verification (Section 7).
- **Mentor:** open.
- **Integration Lead:** open.
- **Production Lead:** open.
- **Technical track contributors (Tier 1 / Tier 2):** open.
- **Noncoding track contributors:** open.

See `CONTRIBUTING.md` for how to get set up and submit a first change. It also covers what must never be committed to the repository (real personal information, signed agreements, private contact details), all of which stays only in the git-ignored `docs/private/` folder.

---

**Last revised:** July 10, 2026, 21:10 ET
