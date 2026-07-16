# AgriGuardian Backend

## Project Status & Legal Notice

This is an independently developed project by Joy McKenzie. All Rights Reserved. See the `LICENSE` file for full terms.

---

## What it is

This is the real system behind AgriGuardian, a farm cyber-hygiene product in active development. AgriGuardian reframes cybersecurity as routine maintenance, tracking the digital health of devices, networks, apps, and backups the same way a farm already tracks equipment upkeep.

This is more than a student exercise. The working prototype already proved the concept; this is where the real system gets built, genuine accounts, roles, permissions, and three distinct surfaces on a shared backend, scoped like a real product rather than a homework assignment. It's being built alongside a contributor program designed so that students, self-taught contributors, and career pivoters do real, reviewed work on a live system, not busywork carved off to keep them away from what matters.

## Current status

AgriGuardian is in the planning and design stage. The major decisions for the real version, how it's built, how accounts and permissions work, and what each part of the product will do, are documented in detail in the project's planning documents. Actual construction of the real system hasn't started yet.

## Structure

AgriGuardian is organized as one shared backend that handles all the data and logic, with three separate front ends built on top of it: the everyday App for farm workers, a Web Portal for account administration, and an internal Dashboard for AgriGuardian's own staff. The full planned layout, folder by folder, is in `PROJECT-FILE-STRUCTURE.md`.

The complete backend design, the architecture, the security model, and the reasoning behind each decision, is documented in full in `BACKEND-ARCHITECTURE-PLANNING.md`, which is maintained in the project's backend repository and shared with contributors.

## Planned features

- **App**: the everyday tool farm workers use to track and fix the security of their devices, networks, apps, and backups, with role-based access, plain-language guidance, and English/Spanish support.
- **Web Portal**: where a farm manages its account, billing, team, and settings, with a full record of who changed what.
- **Vendor Dashboard**: the internal tool AgriGuardian staff use to support farms, track them as clients, and monitor for new threats. No access to any farm without it being logged.

A working prototype of the App is live to try: [joymckenzie.github.io/AgriGuardian](https://joymckenzie.github.io/AgriGuardian/). It previews the concept and feel of the real thing, and is a front-end demo only, not the full system this repo builds.

The full list of features for each part is in `BACKEND-ARCHITECTURE-PLANNING.md`, a living document updated as the project evolves.

## Design principles

- **Least privilege**: people can only see and touch what their role actually needs, nothing more.
- **Non-repudiation**: every important action is recorded, who did it, when, and why, so nothing is unaccountable later.
- **Defense in depth**: security is built into the structure itself, not just bolted on at the surface.
- **Fail-safe defaults**: if something isn't clearly allowed, it's denied.
- **Live permission checks**: access is always checked against who you are right now, never an out-of-date snapshot.

Full reasoning for each in `BACKEND-ARCHITECTURE-PLANNING.md`.

## Progress

AgriGuardian is actively developed, with new design and planning work happening regularly. The complete, detailed history of every change lives in `CHANGELOG.md`.

---

Last revised: 0711261446
