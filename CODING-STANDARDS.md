# AgriGuardian Coding Standards

**Status:** Living document. Companion to `BACKEND-ARCHITECTURE-PLANNING.md` and `GOVERNANCE.md`. `SECURITY-STANDARDS.md` covers the security controls in full (secure coding practices, secrets handling, encryption requirements); where this document references a security control below, that document defines it.
**Audience:** Every contributor, student or otherwise. Written to explain *why* each rule exists, not just state it.
**Stack this document assumes:** Python + FastAPI (backend), PostgreSQL (database), decided in `BACKEND-ARCHITECTURE-PLANNING.md`, Section 14, for reasons documented there. If that decision changes, this document changes with it.

---

## 1. Why standards exist here at all

On a project with contributors rotating in and out organically (no fixed semester cohorts, no guaranteed continuity from one contributor to the next), consistency is what keeps the codebase readable for the *next* person, not just the person writing it today. None of these rules are about taste; each one either prevents a category of bug, makes review faster, or lowers the bar for a new contributor to get oriented.

---

## 2. Formatting: automated, not debated

- **Formatter: [Black](https://black.readthedocs.io/).** Runs automatically before every commit (via pre-commit hook, see Section 6). Nobody hand-formats code, and nobody argues about spacing, quote style, or line length in review; Black decides, once, for everyone. This matters more here than on a typical team specifically because contributors will have learned Python from different courses, textbooks, and bootcamps, each with slightly different habits.
- **Linter: [Ruff](https://docs.astral.sh/ruff/).** Catches unused imports, undefined variables, common anti-patterns, and enforces PEP 8 beyond what Black covers. Fast enough to run on every save in an editor, not just at commit time.
- **Line length:** 100 characters (Black's config, not the PEP 8 default of 79), a deliberate, common modern adjustment; 79 is frequently too cramped for descriptive variable names, which this project prefers over terse ones (see Section 4).

## 3. Type hints: required on all new code

- Every function signature (parameters and return type) gets a type hint. Every FastAPI request/response model is a Pydantic model with explicit field types (this is also a security control, formalized in `SECURITY-STANDARDS.md` Section 3).
- **Why, given Python doesn't require this:** type hints are checked by `mypy` (Section 6) before code merges, catching an entire category of mistake, passing the wrong shape of data into a function, before it ever reaches a running server. This is the same protection TypeScript gives Node projects; Python gets it as an opt-in layer instead of a built-in one.
- Untyped code (missing hints, or hints of `Any` used to bypass checking) does not pass review, except in narrow, explicitly-commented cases where a hint is genuinely impossible to express.

## 4. Naming and readability

- Descriptive names over short ones. `farm_id` and `active_role_assignment`, not `fid` and `ara`. A contributor reading this code for the first time, which will happen often, given the rotating-contributor model, shouldn't need tribal knowledge to guess what a variable holds.
- `snake_case` for functions, variables, and file names; `PascalCase` for classes and Pydantic models, standard Python (PEP 8) convention, enforced by Ruff.
- No abbreviations invented for this project specifically. If a concept needs a name, use the same term the planning doc uses (`RoleAssignment`, `PermissionGrant`, `HandoffEvent`, etc.), so the code's vocabulary matches `BACKEND-ARCHITECTURE-PLANNING.md`'s vocabulary exactly and someone can cross-reference between the design doc and the implementation without a mental translation step.

## 5. Project structure

This mirrors `PROJECT-FILE-STRUCTURE.md` exactly, translated to Python file extensions per the Section 13 stack decision:

```
backend/
  src/
    db/
      schema/          # table definitions, one file per domain (farms.py, persons.py,
                        # roles_permissions.py, devices.py, invitations.py, audit.py,
                        # billing.py, vendor.py)
      migrations/
    auth/               # login.py, step_up.py, device_binding.py, vendor_sso.py
    permissions/        # resolve.py, the permission-resolution logic from
                        # BACKEND-ARCHITECTURE-PLANNING.md Section 4
    api/                # HTTP layer, grouped by domain (auth, farms, persons,
                        # roles-permissions, devices, invitations, business-accounts,
                        # billing, notifications, audit, vendor)
    integrations/       # nvd-cisa/, stripe/, sms/
    audit/              # log.py, append-only writer called from every domain above
    shared/             # cross-domain types/utils internal to backend
  tests/                # mirrors the src/ structure
```

- **Route handlers stay thin.** A FastAPI route function validates input (via Pydantic) and calls into that domain's own business logic; it does not contain that logic directly. Within each `api/{domain}/` module, keep route definitions and business logic in separate files so the logic is testable without spinning up the API.
- **The `permissions/` module is the single source of truth for the permission-resolution algorithm** (`BACKEND-ARCHITECTURE-PLANNING.md` Section 4). No route or integration re-implements a permission check inline; everything calls into this module. One place to get it right, one place to review carefully, one place to fix if something's wrong.

## 6. Required automated checks (run on every change, before merge)

| Tool | Purpose |
|---|---|
| Black | Auto-formatting |
| Ruff | Linting, PEP 8 |
| mypy | Type checking |
| Bandit | Security linting; formalized in `SECURITY-STANDARDS.md` Section 2 |
| pip-audit | Dependency vulnerability scanning; formalized in `SECURITY-STANDARDS.md` Section 2 |
| pytest | Test suite |

All six run automatically via pre-commit hooks locally and CI on every pull request. None of these are "nice to have"; a pull request that fails any of them does not merge, regardless of who submitted it. This is what lets students contribute freely on lower-risk code (Tier 2, `GOVERNANCE.md` Sections 2.3 and 3) without every mistake needing a human to catch it first.

## 7. Testing

- New business logic needs a corresponding test before merge. This isn't about hitting a coverage percentage; it's that a rotating contributor base means nobody can rely on personally remembering every edge case, and the test suite is the project's actual memory of "this must always be true."
- Anything in `permissions/` needs tests covering both the allow case and the deny case explicitly; a permission check that's only ever tested for "does the right person get access" and never for "does the wrong person get denied" is an incomplete test.

---

*Commit and pull request conventions live in `CONTRIBUTING.md`, since they're about the contribution process, not the code itself. See `GOVERNANCE.md` for the tiered-review model (which code needs Integration Lead sign-off before merge, and where mentors advise rather than decide) and `CONTRIBUTING.md` for how to get set up and submit your first change.*

---

**Last revised:** July 11, 2026, 14:30 ET
