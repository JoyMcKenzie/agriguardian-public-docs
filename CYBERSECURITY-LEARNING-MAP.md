# AgriGuardian: Cybersecurity Learning Map

**What this is:** a mapping between real work in this project and standard cybersecurity curriculum categories, so anyone learning cybersecurity can deliberately pick up work that builds the skills they're actually interested in, instead of picking backlog items at random. Not a repo document; a planning and recruiting artifact, same category as `PROJECT-MANAGEMENT-ROLE.md`.

---

## 1. Why this exists

Most cybersecurity learning happens through theory, labs, or capture-the-flag exercises: real concepts, but disconnected from an actual system with actual users and actual stakes. This project has what that gap usually can't be filled by: a live, real product where what you're learning maps directly onto a specific feature you can point to afterward. Closing that gap deliberately, rather than leaving it to chance, is the point of this document.

The categories below follow the NICE Cybersecurity Workforce Framework, a standard published by NIST (the National Institute of Standards and Technology, the US government body that sets widely used technical standards). NICE stands for the National Initiative for Cybersecurity Education, and its framework is the common vocabulary the cybersecurity field is organized around: the categories of work, the skills, and the roles. Because it is the shared standard, the vocabulary you have picked up, however it was learned, maps onto this project without translation.

## 2. Why writing code specifically matters for security understanding

You can't secure what you don't understand the mechanics of. A lot of security education approaches things from the outside, threat models, attack patterns, compliance checklists, without ever building the thing being protected. Writing real Tier 2 code closes a specific part of that gap:

- **Access control stops being an abstract principle.** Someone who's actually built a feature touching `RoleAssignment` or `PermissionGrant` understands why least privilege matters in a way reading the principle never quite delivers.
- **Real tradeoffs, not just rules.** This project has genuine security-versus-usability decisions already made and documented: device usage-pattern classification, GPS capture deliberately one-time rather than continuous, remote wipe deliberately not built because de-registration already solves the problem it would exist for. Reading those decisions teaches the reasoning; making a decision like that yourself, on your own feature, builds the judgment.
- **Firsthand exposure to how real bugs get introduced.** A well-established pattern in application security (AppSec) specifically: strong AppSec engineers often have real development backgrounds, because they've felt from the inside how a rushed deadline or an unclear spec produces the exact mistake a secure code review exists to catch.

**Where this isn't sufficient on its own, worth being honest about:** writing code builds systems literacy and defensive thinking, the "what am I protecting and how does it really work" half of security understanding. It doesn't by itself build adversarial thinking, how an attacker would actually try to break what you built. That's a different skill, developed through this project's GRC (governance, risk, and compliance) and vulnerability-management work instead (Section 3 below). Having both tracks available in one project, rather than only ever practicing one half, is a real strength of how this is structured.

## 3. The mapping

| NICE category | Real project work | Where |
|---|---|---|
| **Securely Provision: software development security** *(Plain: building the "who's allowed to do what" system correctly, in real code, not just describing it.)* | The permission-resolution algorithm, least-privilege enforcement, a real RBAC (role-based access control, permissions tied to a person's role) implementation rather than a diagram of one | `permissions/`, `BACKEND-ARCHITECTURE-PLANNING.md` Section 4, `GOVERNANCE.md` Section 3 (Team and Roles, Account Administration for People) |
| **Securely Provision: systems security architecture** *(Plain: how people log in safely, passwords, multi-factor, and keeping separate parts of the system genuinely separate.)* | Session and login: real password hashing, real MFA (multi-factor authentication, a second proof of identity beyond a password), structural session separation between App and Portal | `auth/`, `BACKEND-ARCHITECTURE-PLANNING.md` Section 9.5 |
| **Securely Provision: systems security architecture (Zero Trust)** *(Plain: never trusting a device or user automatically, always verifying, the modern "trust nothing by default" approach.)* | Vendor staff identity and conditional access via IdP (identity provider, a central service like Google Workspace or Okta that manages employee logins), real Zero Trust device-trust patterns | `BACKEND-ARCHITECTURE-PLANNING.md` Section 12.1, `INFRASTRUCTURE-OPEN-ITEMS.md`'s NIST 800-207 item |
| **Protect and Defend: vulnerability assessment and management** *(Plain: checking equipment against known security flaws using real public threat data.)* | Real NVD/CISA (the US government's public databases of known security vulnerabilities) feed integration, server-side vulnerability lookups | `integrations/`, `BACKEND-ARCHITECTURE-PLANNING.md` Section 9.8 |
| **Protect and Defend: DevSecOps / secure SDLC** *(Plain: building security checks into the coding process itself, so problems get caught automatically before they ship.)* | Required Bandit and pip-audit checks on every Tier 2 pull request, a real secure-SDLC (software development lifecycle, the full process of building and shipping code) gate worked inside, not read about | `CODING-STANDARDS.md` Section 6 |
| **Protect and Defend: audit and non-repudiation** *(Plain: keeping a permanent, tamper-proof record of who did what, so nothing can be denied or erased later.)* | Append-only audit log design, now explicitly Tier 1 specifically because of this | `audit/`, `GOVERNANCE.md` Section 3 (Oversight, Review, and Audit Trail) |
| **Oversee and Govern: cybersecurity management, legal and compliance** *(Plain: checking the product against real security laws and standards, and knowing when to bring in an outside expert.)* | Mapping real features against real frameworks (PCI-DSS, NIST 800-63, NIST 800-207), tracking what needs outside professional sign-off versus more internal work | `INFRASTRUCTURE-OPEN-ITEMS.md`, `GOVERNANCE.md` Section 6 (Escalation), the GRC role |
| **Oversee and Govern: risk management** *(Plain: judging which risks matter most and why, and rating them deliberately instead of guessing.)* | The domain map's own Tier 1/Tier 2 classification: a real risk-rating exercise, with the reasoning written down, not just the conclusion. Also the production hygiene-scoring weight research: mapping real severity factors (MFA absence, default logins) against actual device context, since the same finding shouldn't carry the same weight everywhere | `agriguardian-domain-map.html`, `GOVERNANCE.md` Section 3, `BACKEND-ARCHITECTURE-PLANNING.md` Section 13.3 |

## 4. How to use this

Once the Kanban board (`PROJECT-MANAGEMENT-ROLE.md`) exists, tag each backlog card with the NICE category or categories it practices, the same way cards already get tagged for approachability ("good first issue"). You can then filter for cards matching what you want to build right now, access control this month, vulnerability management next, rather than picking work unrelated to what you're trying to learn.

This tagging is a Project Management-track and GRC-track responsibility: GRC identifies which category a feature genuinely belongs to (using this map), Project Management applies the tag when the card is created.

## 5. The recruiting angle

This is worth stating plainly in `CONTRIBUTOR-PITCH.md`, not just implying it: anyone learning cybersecurity here isn't just writing code, they're practicing work aligned to the NICE Framework against a live system, with a real feature to point to afterward, not just an exercise. That's a genuinely different pitch than "come write some code," and it's honest, not a stretch, since every mapping above traces to something real already built or being built.

---

Last revised: 0711260920
