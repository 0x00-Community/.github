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
target_repos: [] # [] for new idea or admission; ["0x00-Community/<repo>"] when bound
created: YYYY-MM-DD
fcp_ends: null # YYYY-MM-DDTHH:MM:SSZ, >= 7 days (>= 14 days for Covenant/Brand/Revocation/Removal)
supersedes: null
superseded_by: null
---

# RFC-0000: <Proposal Title>

## Summary
<!-- Maximum 150 words. State plainly what is proposed, what problem it solves, and what changes.
An RFC can be just an idea; it needs neither an existing implementation nor a repository to belong to. -->

## §1. Three Founding Questions & Stack Synergy (Required for New or Extracted Repositories)
1. **Why this project exists:** <Deep original systems engineering role; confirm it is not a thin wrapper around third-party tools and explain how it fills a missing core 0x00 piece or builds deeply on existing 0x00 engines>
2. **What it will not do:** <Explicit non-goals; confirm zero isolated general-purpose utility wheels or transitive dependency intake>
3. **What counts as 1.0:** <Concrete contract, test, and two-maintainer milestones required before 1.0.0>

## §2. Technical Design & Public Contracts
### §2.1 Architecture & Ownership Boundaries
### §2.2 Public Interfaces, Wire Formats & Error Semantics
### §2.3 Safety, Concurrency & Resource Bounds

## §3. Compatibility, Downstream Impact & Security
<!-- Breaking 2.0+ RFCs on 1.0+ base repos must list affected downstream 0x00 repos and migration steps. -->

## §4. Alternatives Considered
1. **Alternative A `<name>`:** <Concrete technical reason not chosen>
2. **Alternative B `Keep in parent workspace or personal account`:** <Why a standalone change or repo is needed>

## §5. Stage & Maintainer Commitment
- **Target Stage:** `EXP (0.x, renewable 6-month cycle; solo lead allowed)` or `REC (1.0.0+ frozen CHARTER.md; >= 2 independent active maintainers required)`
- **Proposed Maintainers:** `@<lead-handle>` (plus `@<independent-maintainer-2>` required for `REC` `1.0.0+`)
- **SPDX License (default Apache-2.0):** `Apache-2.0`
- **Human Sign-Off:** Submitted personally by GitHub-verified real people bound by the 0x00 Community Covenant.
