---
rfc: 0000
title: "<Concise Imperative or Noun-Phrase Title>"
author:
  - "<Full Name, @github-handle>"
champion: "<Non-Author Committee or Maintainer Handle, @github-handle>"
status: Draft # Draft | Discussion | FCP | Accepted | Rejected | Postponed | Implemented | Withdrawn
type: Standards-Track # Standards-Track | Admission | Process | Covenant
track: EXP # EXP for 0.x Experimental Stage | REC for 1.0.0+ Contract Stage
area: runtime # compiler | runtime | gc | gpu | ai | infrastructure | governance
target_repos: [] # [] for a new idea or repo; ["0x00-Community/<repo>"] when targeting an existing repo
created: YYYY-MM-DD
fcp_ends: null # YYYY-MM-DDTHH:MM:SSZ, >= 7 days (>= 14 days for Covenant/Brand/Revocation/Removal)
supersedes: null
superseded_by: null
---

# RFC-0000: <Proposal Title>

## Summary
<!-- Under 150 words. State plainly what you propose, what problem it solves, and what interfaces change.
An RFC can start as a plain idea before any implementation or repository exists. -->

## §1. Three Founding Questions & Ecosystem Fit (For New or Extracted Repos)
1. **Why this project exists:** <Core low-level job built from the ground up. Explain why it is not glue or a UI shell around third-party tools, and how it fills a missing foundational piece or builds on existing 0x00 engines>
2. **What it will not do:** <Explicit non-goals; confirm no unrelated general-purpose helpers or transitive dependencies are bundled in>
3. **What counts as 1.0:** <Public interfaces, test coverage, and the two independent maintainers needed before 1.0.0>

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
- **Target Stage:** `EXP (0.x, renewable 6-month cycle; solo lead allowed)` or `REC (1.0.0+ frozen CHARTER.md; >= 2 independent active maintainers)`
- **Maintainers:** `@<lead-handle>` (add `@<independent-maintainer-2>` when applying for `REC` `1.0.0+`)
- **SPDX License (default Apache-2.0):** `Apache-2.0`
- **Human Submission:** Submitted in person by a GitHub-linked member under the 0x00 Community Covenant.
