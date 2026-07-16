# Contributing to AgriGuardian

**Status:** Living document. Companion to `GOVERNANCE.md` and `CODING-STANDARDS.md`. This document covers the practical steps: suggesting a change, getting set up, and submitting work.
**Audience:** Every contributor, student or otherwise.

---

## 1. Before you start

- Read `BACKEND-ARCHITECTURE-PLANNING.md` for the real design reasoning behind this project.
- Read `GOVERNANCE.md` to understand the tiering model (Tier 1 vs Tier 2) and how identity verification works for your situation, whether you have a student email or not.
- Read `CODING-STANDARDS.md` for how code gets written here.

## 2. Suggesting a change or reporting a problem

You don't need to write code to contribute a suggestion. If you spot an error, have an idea, or want to propose a change to any document or feature, open an **issue** on the repository. An issue is just GitHub's built-in tool for raising something for discussion: a labeled note the whole project can see and respond to, not a sign that anything is wrong. It's the front door for suggestions from anyone, whether or not you write code.

If you want to propose a specific edit yourself, you can open a **pull request** (a proposed change others can review before it's accepted). If your idea isn't fully formed yet, an issue is the right place to start the conversation. Both terms are explained further in `TERMS-AND-CONCEPTS.md`.

## 3. Getting set up

**Status: placeholder.** The backend repo structure is scaffolded (`backend/`, `app/`, `portal/`, `vendor/`, `shared/`), but no real dependencies or setup scripts exist yet, per `PROJECT-FILE-STRUCTURE.md`'s own current status. Once real backend implementation begins, this section needs concrete steps: cloning the repo, installing Python dependencies, running the pre-commit hooks (Black, Ruff, mypy, Bandit, pip-audit) locally, and running the test suite. Until then, setup help comes directly from the Project Owner.

## 4. Identity verification

Per `GOVERNANCE.md` Section 6, every contributor needs to be a real, attributable person. If you have a current student email, that's your onboarding step. If you don't (self-taught, career pivoter, professional), there's an equally valid alternate path: same roles, same opportunities, just a different way to confirm who you are.

## 5. Picking something to work on

Start with a Tier 2 feature from the domain breakdown in `BACKEND-ARCHITECTURE-PLANNING.md`. Tier 1 work (authentication, permissions, payments, audit-trail integrity, per `GOVERNANCE.md` Section 3) is earned through a track record on Tier 2 work, or through judgment demonstrated elsewhere; see `GOVERNANCE.md` Section 4 for both paths.

## 6. Commits and pull requests

- Commit messages describe *what changed and why*, not just what file was touched: `"Add farm-scoped filter to device list query"` rather than `"update devices.py"`.
- Every pull request description answers: what does this change, why, and what did you test. Reviewers (and future contributors reading history later) shouldn't have to reverse-engineer intent from a diff alone.
- Draft/work-in-progress PRs are welcome and encouraged, specifically because this is a learning environment; opening a PR early to get feedback on direction is a good habit, not a sign of being unprepared.
- Every merged change that touches `backend/`, `app/`, `portal/`, `vendor/`, or `shared/` gets a `CHANGELOG.md` entry as part of the same change, not a follow-up.
- Never commit real personal information (legal names, addresses, phone numbers, signatures), signed contributor agreements, private contact details, or actual financial or business specifics to tracked files. Anything like that belongs only in the git-ignored `docs/private/` folder, never in a file that gets pushed.

## 7. Who reviews your work

Per `GOVERNANCE.md`: an Integration Lead reviews and signs off on your pull request, Tier 2 or Tier 1. Mentors are available as an advisory resource for hard questions; they don't hold sign-off authority.

---

*See `GOVERNANCE.md` for the full tiering and review model, and `CODING-STANDARDS.md` for how code should be written once you're ready to submit.*

---

**Last revised:** July 11, 2026, 10:09 ET
