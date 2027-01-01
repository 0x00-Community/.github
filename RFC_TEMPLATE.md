---
rfc: 0000
title: "<Concise Imperative or Noun-Phrase Title>"
author:
  - "<Full Name, @github-handle>"
champion: "<Non-Author Committee or Maintainer Handle, @github-handle>"
status: Draft # Draft | Discussion | FCP | Accepted | Rejected | Postponed | Implemented | Withdrawn
type: Standards-Track # Standards-Track | Admission | Sub-Community | Incubation-Grant | Process | Covenant
track: EXP # EXP for 0.x Experimental Stage | REC for 1.0.0+ Contract Stage
area: runtime # compiler | runtime | gc | gpu | ai | infrastructure | app | governance
target_repos: [] # [] for a new idea, repo, or sub-community; ["0x00-Community/<repo>"] when targeting an existing repo
created: YYYY-MM-DD
fcp_ends: null # YYYY-MM-DDTHH:MM:SSZ, >= 7 days (>= 14 days for Covenant/Brand/Revocation/Sub-Community-Removal/Removal)
supersedes: null
superseded_by: null
---

# RFC-0000: <Proposal Title>

## Summary
<!-- Under 150 words. State plainly what you propose, what problem it solves, and what interfaces or boundaries change.
An RFC can start as a plain idea before any implementation or repository exists. -->

## §1. Three Founding Questions & Ecosystem Fit (For New Repos, Apps or Sub-Communities)
1. **Why it exists & base fit:** <For base projects: core low-level job built from scratch and how it fills a missing piece or builds on 0x00 engines. For `[App]` repos: the 0x00 base project and version it runs on, plus upstream repo, OSI license, and base commit if ported. For outside developer sub-communities: maintainers, public entry URL, and open-source core code or 0x00 base integration>
2. **What it will not do:** <Explicit non-goals. Confirm no unrelated helpers or project/app transitive dependencies move into 0x00-Community, and no unrelated closed-source product community is attached>
3. **What counts as 1.0 or active operation:** <For code repos: public interfaces, tests, and two independent maintainers before 1.0.0. For sub-communities or grants: maintenance cadence and public milestones>

## §2. Technical Design & Public Interfaces
### §2.1 Architecture & Module Boundaries
### §2.2 Public APIs, Wire Formats & Error Handling
### §2.3 Memory Safety, Concurrency & Resource Limits

## §3. Compatibility, Downstream Impact & Security
<!-- Breaking 2.0+ RFCs on 1.0+ base repos list affected downstream 0x00 repos and migration steps. -->

## §4. Alternatives Considered
1. **Option A `<name>`:** <Concrete technical reason it was not chosen>
2. **Option B `Keep in parent workspace or personal account`:** <Why a standalone change or repo is worth it>

## §5. Stage & Maintainer Plan
- **Target Stage:** `EXP (0.x, renewable 6-month cycle; solo lead allowed)`, `REC (1.0.0+ frozen CHARTER.md; >= 2 independent active maintainers)`, or `Sub-Community / Grant`
- **Maintainers:** `@<lead-handle>` (add `@<independent-maintainer-2>` when applying for `REC` `1.0.0+`)
- **SPDX License (default Apache-2.0):** `Apache-2.0`
- **Human Submission:** Submitted in person by a GitHub-linked member under the 0x00 Community Covenant.
