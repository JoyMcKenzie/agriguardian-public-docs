# AgriGuardian: Terms and Concepts

**What this is:** a plain-language reference for the terms, tools, and concepts used across this project's documents. If you hit a word or acronym somewhere and think "what is that, and why does it matter here," this is where to find a fuller answer than a one-line definition can give. Written for anyone, whatever your background; no prior technical knowledge assumed.

**How it is organized:** one alphabetical list, so you can jump straight to any term. Entries marked *Project-specific* mean something only inside AgriGuardian and cannot be looked up anywhere else. Everything else is standard across the technology and cybersecurity fields, explained plainly and anchored to where it actually shows up in this project.

**Scope rule:** this reference only covers terms that genuinely appear in this project's own documents. It is not a general cybersecurity dictionary. Every entry ends with where the term is actually used here, so it stays tied to real work.

**Maintenance rule:** this is a living document. When a new term is introduced in any project document, it gets an entry here in the same pass. As existing documents are updated, their terms get checked against this list and any gaps filled. A term is a shared element across documents, the same as a shared table or list, so it stays in sync the same way.

---

### API (application programming interface)

**What it is:** the defined way one piece of software talks to another. In this project, the three front ends never touch the database directly; they all make requests through the backend's API.

**Why it matters:** it is what keeps the backend as the single, controlled gateway to the data, so security and rules live in one place.

**Where it appears:** `BACKEND-ARCHITECTURE-PLANNING.md`, `INFRASTRUCTURE-BACKEND-API-SPEC.md`, `PROJECT-FILE-STRUCTURE.md`.

---

### AppSec (application security)

**What it is:** the practice of finding and preventing security flaws in software as it is built.

**Why it matters:** it is the discipline behind many of the project's Tier 1 rules and code-review requirements.

**Where it appears:** `CYBERSECURITY-LEARNING-MAP.md`, `CODING-STANDARDS.md`.

---

### Audit log and non-repudiation

**What it is:** a permanent, tamper-proof record of who did what and when. Non-repudiation is the property that means someone cannot later deny having done a recorded action.

**Why it matters:** for a security product, being able to prove what happened, and who did it, is essential. The record can never be quietly edited or erased.

**Where it appears:** a core design principle in `BACKEND-ARCHITECTURE-PLANNING.md` Section 1.1, the audit design, and `GOVERNANCE.md` Section 3.

---

### CI (continuous integration)

**What it is:** a service that automatically runs a project's checks (tests, security scans, formatting) on the project's own servers every time someone proposes a change. It runs on the shared infrastructure, not on the contributor's laptop, so its result cannot be skipped or bypassed.

**Why it matters:** it is the real enforcement point for the project's required checks. A contributor can skip a check on their own machine, but the CI run on a pull request cannot be bypassed, so nothing merges without passing. This is what lets newer contributors work safely on lower-risk code without a human catching every mistake first.

**Where it appears:** `CODING-STANDARDS.md` Section 6, `SECURITY-STANDARDS.md` Section 2.

---

### CVSS (Common Vulnerability Scoring System)

**What it is:** a standard way of rating how severe a security vulnerability is, on a numeric scale.

**Why it matters:** it gives a consistent, industry-recognized basis for deciding how much a given risk should count, rather than a made-up severity.

**Where it appears:** the planned hygiene-scoring work, `BACKEND-ARCHITECTURE-PLANNING.md` Section 13.

---

### GRC (governance, risk, and compliance)

**What it is:** the area of cybersecurity work concerned with rules, standards, and risk, rather than writing code. It covers checking a product against real regulations and deciding what needs outside expert sign-off.

**Why it matters:** it is a full contribution track in this project, one of the ways a nontechnical contributor does real, valued security work.

**Where it appears:** `GOVERNANCE.md`, `CYBERSECURITY-LEARNING-MAP.md`, and `INFRASTRUCTURE-OPEN-ITEMS.md`.

---

### IdP (identity provider)

**What it is:** a central service (like Google Workspace or Okta) that manages employee logins for an organization.

**Why it matters:** rather than building its own staff login system, AgriGuardian plans to use an established identity provider for its internal staff, which handles things like adding and removing employees and enforcing security centrally.

**Where it appears:** the Vendor Dashboard staff identity model, `BACKEND-ARCHITECTURE-PLANNING.md` Section 12.1.

---

### Issue (GitHub)

**What it is:** GitHub's built-in tool for raising something for discussion, a labeled note the whole project can see and respond to. Despite the name, an issue is not necessarily a problem; it is how anyone proposes a change, reports an error, or starts a conversation about the project.

**Why it matters:** it is the front door for suggestions from anyone, whether or not they write code, which makes it the main way a nontechnical contributor can take part.

**Where it appears:** `CONTRIBUTING.md` Section 2.

---

### Kanban

**What it is:** a way of managing work using a board of cards that move through columns (like "to do," "in progress," "done"), so everyone can see the state of every task.

**Why it matters:** it is how the project plans to organize its backlog, including tagging cards so contributors can find work matching what they want to learn.

**Where it appears:** `PROJECT-MANAGEMENT-ROLE.md`, `CYBERSECURITY-LEARNING-MAP.md`.

---

### KMS (key management service)

**What it is:** a secure system for storing and controlling access to sensitive secrets like encryption keys and credentials.

**Why it matters:** sensitive credentials should never sit in plain files; a key management service is the standard way to hold them safely.

**Where it appears:** the planned secrets-vault design, flagged in `INFRASTRUCTURE-DATABASE-SCHEMA.md` and `INFRASTRUCTURE-OPEN-ITEMS.md`.

---

### Least privilege

**What it is:** the principle that people should have only the access their role actually needs, and nothing more.

**Why it matters:** if an account is compromised, the damage is limited to what that account could do. Broad, unnecessary access turns a small breach into a large one.

**Where it appears:** a core design principle in `BACKEND-ARCHITECTURE-PLANNING.md` Section 1.1.

---

### Managed and Self-Serve

*Project-specific term: means something only inside AgriGuardian.*

**What it is:** the two ways a farm can use AgriGuardian. Managed means AgriGuardian staff help set things up and support the farm directly. Self-Serve means the farm runs its own account. A farm can move between the two over time.

**Why it matters:** it shapes what the Vendor Dashboard needs to do and how support works.

**Where it appears:** `BACKEND-ARCHITECTURE-PLANNING.md` Section 12.

---

### MFA (multi-factor authentication)

**What it is:** proving who you are with more than just a password, usually a second step like a code sent to your phone.

**Why it matters:** a password alone can be stolen or guessed. A second factor means a stolen password is not enough on its own to get in.

**Where it appears:** the App and Portal login design, `BACKEND-ARCHITECTURE-PLANNING.md` Section 9.5.

---

### NIST and the NICE Framework

**What it is:** NIST is the National Institute of Standards and Technology, the US government body that publishes widely used technical standards. The NICE Framework (National Initiative for Cybersecurity Education) is its standard catalog of cybersecurity work, skills, and roles.

**Why it matters:** it is the shared vocabulary the cybersecurity field is organized around, so the project can map its real work to categories a learner will recognize, however they learned them.

**Where it appears:** `CYBERSECURITY-LEARNING-MAP.md`, and referenced in `CONTRIBUTOR-PITCH.md`.

---

### NVD (National Vulnerability Database) and CISA (Cybersecurity and Infrastructure Security Agency)

**What it is:** the US government's public sources of known security vulnerabilities. NVD is a database of them; CISA is the federal agency that publishes alerts and guidance.

**Why it matters:** AgriGuardian checks farm equipment against these real, authoritative sources rather than inventing its own list of what is risky.

**Where it appears:** the vulnerability-check feature, `BACKEND-ARCHITECTURE-PLANNING.md` Section 9.8.

---

### OCR (optical character recognition)

**What it is:** technology that reads text from an image, for example, extracting a serial number from a photo of an equipment sticker.

**Why it matters:** it lets a farm add equipment by photographing a label instead of typing everything, though the project deliberately makes people verify what it reads, since it can misread characters.

**Where it appears:** the device-entry feature, `BACKEND-ARCHITECTURE-PLANNING.md` Section 9.

---

### PCI-DSS (Payment Card Industry Data Security Standard) and SAQ A (Self-Assessment Questionnaire A)

**What it is:** PCI-DSS is the security standard every business handling credit card data must follow. SAQ A is its lightest-burden level, available when a business never touches raw card data itself.

**Why it matters:** by using a payment provider's hosted system so card numbers never reach AgriGuardian's own servers, the project keeps its compliance burden at the lightest level by design.

**Where it appears:** the payments design, `BACKEND-ARCHITECTURE-PLANNING.md` Section 13, and `INFRASTRUCTURE-OPEN-ITEMS.md`.

---

### Pre-commit hook

**What it is:** an automatic check that runs on a contributor's own computer right before a commit is saved, and blocks the commit if the check fails. It uses a built-in feature of Git (the version-control system) together with a standard open-source tool that manages these checks; the project supplies a small configuration file listing which checks to run. The project does not build the checking tools itself; it wires up existing ones.

**Why it matters:** it gives a contributor fast feedback, catching a problem the moment they try to commit, rather than later. It works alongside CI: the pre-commit hook is the early, convenient catch on your own machine, and CI is the enforced catch that cannot be skipped.

**Where it appears:** `CODING-STANDARDS.md` Section 6, `SECURITY-STANDARDS.md` Section 2.

---

### Pull request (GitHub)

**What it is:** a proposed change to the project's files that others can review before it is accepted. Someone makes their edits, opens a pull request, and reviewers can read, discuss, and approve it before it becomes part of the project.

**Why it matters:** it is how every actual change gets in, with a built-in review step, so nothing lands without someone signing off on it.

**Where it appears:** `CONTRIBUTING.md` Sections 2 and 6, `GOVERNANCE.md`.

---

### RACI (Responsible, Accountable, Consulted, Informed)

**What it is:** a simple way of laying out who is Responsible, Accountable, Consulted, and Informed for a given task or decision.

**Why it matters:** it makes ownership clear, so it is obvious who does the work, who signs off, and who just needs to be kept in the loop.

**Where it appears:** `GOVERNANCE.md` and `PROJECT-MANAGEMENT-ROLE.md`.

---

### RBAC (role-based access control)

**What it is:** giving people permissions based on their role, rather than setting them one by one for each person. A "Manager" role carries a defined set of abilities; assign someone that role and they get exactly those.

**Why it matters:** it keeps access organized and predictable, and it makes "least privilege" (giving people only what their job needs) practical to enforce.

**Where it appears:** the permission system, `BACKEND-ARCHITECTURE-PLANNING.md` Section 4, `GOVERNANCE.md` Section 3.

---

### Secure SDLC and DevSecOps

**What it is:** SDLC stands for software development lifecycle, the whole process of building and shipping software. A secure SDLC (also called DevSecOps) builds security checks into that process so problems are caught automatically, rather than bolted on at the end.

**Why it matters:** it is why every code contribution runs automated security checks before it can be merged.

**Where it appears:** `CODING-STANDARDS.md` Section 6, `CYBERSECURITY-LEARNING-MAP.md`.

---

### SLA (service-level agreement)

**What it is:** a defined expectation for how quickly or reliably something will be done, for example, how fast a support request will be answered.

**Why it matters:** several of the project's operational processes need a real response-time commitment rather than a vague "soon."

**Where it appears:** flagged as needed in `STANDARD-OPERATING-PROCEDURES-TRACKING.md`.

---

### Surfaces (App, Portal, Vendor Dashboard)

*Project-specific term: means something only inside AgriGuardian.*

**What it is:** AgriGuardian has one shared backend with three separate front ends, each called a "surface." The App is the everyday tool farm workers use. The Web Portal is where a farm manages its account, billing, and team. The Vendor Dashboard is the internal tool AgriGuardian's own staff use to support farms.

**Why it matters:** keeping them separate is a security decision, not just an organizational one. A farm worker and an AgriGuardian staff member log in through genuinely different paths, so a problem on one surface does not automatically reach the others.

**Where it appears:** `BACKEND-ARCHITECTURE-PLANNING.md` (Sections 9, 11, 12), `PROJECT-FILE-STRUCTURE.md`, and the backend `README.md`.

---

### Tier 1 and Tier 2

*Project-specific term: means something only inside AgriGuardian.*

**What it is:** the project's way of sorting contribution work by how much risk a mistake would carry. Tier 1 is high-stakes work where an error could compromise real security (authentication, permissions, the audit trail, anything touching payments). Tier 2 is lower-risk work where a mistake is recoverable and visible (most interface and communications work).

**Why it matters:** it decides who can work on what, and how much review is required. Tier 1 work needs more experience and closer review; Tier 2 is where newer contributors do real, meaningful work safely. The split is what lets the project hand real responsibility to people still building their skills without putting the serious parts at risk.

**Where it appears:** throughout `GOVERNANCE.md`, `CODING-STANDARDS.md`, and `BACKEND-ARCHITECTURE-PLANNING.md`, and it drives how backlog work gets assigned.

---

### WebAuthn

**What it is:** a modern standard for logging in using a device itself (a phone or security key) as proof of identity, often with a fingerprint or face scan, instead of a typed code.

**Why it matters:** it is more secure and harder to steal than passwords or texted codes, and it is the basis for binding a login to a specific trusted device.

**Where it appears:** the device-security model, `BACKEND-ARCHITECTURE-PLANNING.md` Section 9.5.

---

### Zero Trust

**What it is:** a security approach that never automatically trusts a device or user, and verifies every time, rather than assuming anything inside the network is safe.

**Why it matters:** it is the modern standard for protecting sensitive internal systems, and it is why staff access is treated more strictly than farm-user access.

**Where it appears:** the staff access model, `BACKEND-ARCHITECTURE-PLANNING.md` Section 12.1, and the NIST 800-207 item in `INFRASTRUCTURE-OPEN-ITEMS.md`.

---

Last revised: 0711261330
