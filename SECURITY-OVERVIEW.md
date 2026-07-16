# AgriGuardian: Security overview

**What this is:** a public, plain-language summary of how AgriGuardian approaches security. It is a signal of what exists and how the project thinks, not the full detail. The complete threat model and security standards are maintained in the project's backend repository and shared with contributors.

**Audience:** anyone wanting to understand AgriGuardian's security posture before they have access to the full project, prospective contributors, mentors, and anyone evaluating the project.

---

## The short version

AgriGuardian is a security product, so security is treated as part of the design from the start, not something added later. Even at this early, pre-launch stage, the project maintains a real threat model and a defined set of security standards. This document describes them at a high level. The full versions are kept in the private backend repository, where invited contributors can read them.

## How security is approached

- **Designed in, not bolted on.** The core design principles, least privilege, non-repudiation through an audit trail, defense in depth, fail-safe defaults, and live permission checks, are built into the architecture itself. (See the project README and, for contributors, `BACKEND-ARCHITECTURE-PLANNING.md`.)
- **A real threat model.** The project maintains a threat model using STRIDE, a standard framework for systematically identifying threats. It covers the highest-stakes areas: how people prove who they are, how the three surfaces (App, Portal, Vendor Dashboard) are kept separate, how payments are handled, how the audit trail is protected, and how AgriGuardian's own staff access the system. It is honest about what is not yet solved, current gaps are named rather than hidden. The full model is maintained for contributors.
- **Defined security standards.** The project has a written set of security controls for anyone writing or reviewing code: automated security scanning on every change, required human review for security-critical work, strict rules for handling secrets, and encryption requirements. Each control is marked by whether it is enforceable now or still planned, so the standards reflect the real state of the build. The full standards are maintained for contributors.
- **A vulnerability disclosure policy.** If you believe you have found a security vulnerability, `SECURITY.md` explains how to report it privately and what to expect. That policy is public and applies now.

## An honest note on stage

AgriGuardian is in active development and does not yet have a production system serving real users. The security work described here is genuine and done from the design stage, but it is a foundation being built, not a finished, battle-tested system. The project describes its security honestly rather than overstating it, which is itself part of taking security seriously.

## For contributors

The full threat model (`THREAT-MODEL.md`) and full security standards (`SECURITY-STANDARDS.md`) are maintained in the backend repository. They are shared with contributors rather than published in full, so that the detailed map of the system's assets and current gaps stays with the people building and protecting it, not with the general public. Working through them is also real learning material on the security and Governance, Risk, and Compliance (GRC) tracks.

---

Last revised: 0711261534
