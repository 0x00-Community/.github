# 0x00 Community Governance & Lifecycle

> **Specification ID:** `0x00-SPEC-GOV-1.0` · **Community Covenant:** [`https://doc.0x00.community/`](https://doc.0x00.community/) · **Full Chapter:** [`https://doc.0x00.community/governance/`](https://doc.0x00.community/governance/)

0x00 Community builds low-level systems and developer infrastructure from the ground up rather than wrapping existing tools in glue or UI shells. The founders are responsible for getting things moving and setting the example. Our [Community Covenant](https://doc.0x00.community/) binds core members first, and everyone else after them. Lowercase `must`, `must not`, `should`, `should not`, and `may` follow their IETF BCP 14 meanings under RFC 2119 and RFC 8174.

## §1 Community Roles & Single Committee

Governance roles belong only to real people signed in via GitHub OAuth. Automated agents, bots, and shared team accounts hold no governance rights, and all tokens stay read-only on `/forum/rfcs`. `0x00` runs one public, real-name **Committee** with no upper board, no personal veto, and no honorary or sponsor seats:

| Role | Who They Are | What They Do |
| --- | --- | --- |
| **Contributor** | GitHub-verified person opening an RFC, issue, review, or DCO-signed commit. | Keeps copyright in original work and follows [`CONTRIBUTING.md`](./CONTRIBUTING.md) and [`CODE_OF_CONDUCT.md`](./CODE_OF_CONDUCT.md). |
| **Maintainer** | Person listed as Reviewer `R:` or Maintainer `M:` in root `MAINTAINERS`. | Reviews code, keeps `main` green, preserves contributor credit, and answers within the §5 14/30/90-day windows. |
| **Project Lead** | Founding author or lead maintainer of an admitted repository. | Sets technical direction within agreed scope and runs `-rc` stabilization before releases. |
| **Champion** | Non-author Committee member or Maintainer guiding a Class A RFC through review. | Checks project scope, helps settle open design questions, and starts the Final Comment Period. |
| **Committee** | Founding core members plus maintainers voted in by `>= 2/3` after bringing a project to `1.0` or doing sustained cross-repo review. | Votes in public with concrete reasons on RFCs, admissions, revocations, member removals, covenant edits, brand rules, and appeals. |

Becoming a reviewer or maintainer depends on the code you land and the reviews you do, not on titles or seniority. Contributors who regularly submit clean patches and helpful reviews can be nominated as Reviewers `R:` in `MAINTAINERS`. Reviewers who help carry subsystem reviews and bug fixes across a full review cycle move up to Maintainers `M:` with merge access. Every seat stays with the person who earned it when they change jobs or graduate. A Committee member moves to non-voting `Emeritus` status after 180 consecutive days without DCO commits, code reviews, or reasoned RFC votes. They regain voting rights after 30 days of active maintenance confirmed by the Committee.

Everyone follows the same rules, with no lifetime exemptions for founders. Active Committee members list their current employer, research lab, or primary sponsor in the public roster and update it within 14 days of any change. Voting pauses while disclosure is out of date. Once `>= 6` active members sit on the Committee, members from the same company or lab cap at `1/3` of valid non-abstaining votes, scaled down proportionally if exceeded. When `< 6` active members sit on the Committee, affiliations stay public and outside commercial motions need at least 1 yes vote from an unconflicted member. If `< 4` eligible members exist or everyone shares that affiliation, the motion takes `100%` unanimity and a public interest note. Any member may step down to `Emeritus` or regular member status by public notice. An active member who seriously breaks the Community Covenant or repeatedly abuses their role may be removed after a 14-day public notice and reply window. Removal takes a `>= 3/4` reasoned vote of uninvolved active members, or `100%` unanimity when `< 4` uninvolved active members exist.

## §2 Public Votes & Recusal

All Committee votes happen in public on [`https://0x00.community/forum/rfcs`](https://0x00.community/forum/rfcs). Each member votes `+1 Approve`, `-1 Reject`, or `0 Abstain` from their own GitHub account with concrete technical or governance reasons. Votes without reasons do not count. Loudness, seniority, and money do not count as reasons.

On conduct cases, appeals, project revocations, member removals, event prizes, or outside commercial motions, the person involved, direct managers or reports, and labmates step aside. On technical or project-admission Class A RFCs, the author cannot act as `Champion` or vote on their own proposal. Colleagues from the same team or lab may still vote in public on concrete technical grounds once their tie is disclosed.

| Motion Type | Active Quorum | FCP Window | Pass Threshold |
| --- | --- | --- | --- |
| **Standard Class A RFC & Repo Admission** | `> 50%` of non-recused active members | `>= 7` calendar days | `>= 2/3` of valid non-abstaining weight after §1 affiliation caps. |
| **Covenant, Brand, Revocation or Removal** | `> 50%` of non-recused active members | `>= 14` calendar days | `>= 3/4` of valid non-abstaining weight; `100%` unanimity when `< 4` eligible active members exist. |

Vote tallies, written reasons, recusals, and `rfc-bulk-approved` large-PR approvals stay in the public archive.

## §3 Legal Status, Sponsorship & Events

`0x00` and `0x00 Community` form an unincorporated open-source group with no shared community bank account, corporate entity, or foundation status. Outside CI and test hardware support runs through direct machine loans or direct cloud-bill payments credited in public without closed-source or exclusivity strings. Hardware backends live inside mainline repositories behind vendor-neutral interfaces rather than separate vendor sub-communities.

Contest hosts pay prizes directly to individual winners with statutory tax withholding. Anyone who writes tasks, sets scoring rules, reviews entries, or judges results, along with immediate team or lab members, cannot claim cash prizes in that event. Scoring rules are published before launch, public issues stay open for score checks and appeals, and all winning code ships as reproducible open source. Companies, agencies, and courses must not set `0x00` PR counts or commit totals as staff KPIs or class quotas.

## §4 What Repos Belong Here & 0.x / 1.0+ Stages

Ordinary members cannot create, fork, or transfer repositories directly into `0x00-Community`. Three repository categories apply across the organization:

| Category | How We Run It |
| --- | --- |
| **1. Official Top-Level Projects** | Builds low-level systems and developer infrastructure from the ground up; projects that merely wrap third-party tools in glue or UI shells are not accepted. Must fill a missing foundational piece in `0x00` or build directly on existing `0x00` engines and runtimes, while passing a Class A RFC answering why build it, what it will not do, and what counts as `1.0`. Core members' projects pass the same vote. |
| **2. Extracted Sub-Modules** | Gets its own `0x00-Community` repo only when it answers the three `1.0` questions on its own, keeps a standalone public interface, has dedicated maintainers, and passes its own Admission RFC; otherwise keep it inside the parent workspace. |
| **3. Temporary Forks & Personal Helpers** | `0x00` does not take in transitive dependencies, and unrelated general-purpose helpers stay on personal GitHub accounts. A third-party fork parked briefly for a build fix stays off `/projects/`, carries no `0x00` badges, links a tracking GitHub Issue, and is reviewed every 6 months with its consumer repo for removal once upstream merges or replaces it. |

Before `1.0` (`EXP` `0.x`), authors mark `[Experimental]` with a root `TODO.md` plan and can tear designs down and rebuild freely. At `1.0+`, each core contract slot settles on one mainline implementation. During `0.x`, a proposal trying a genuinely different underlying architecture may run side by side after passing a Class A RFC, and measured results decide which reaches `1.0`. Experimental projects run in **6-month review cycles** with **monthly progress check-ins**. Steady work renews cleanly into the next cycle without rushing a fake `1.0`. Sitting idle for **60 to 90 consecutive days** or ending a cycle with nobody driving it triggers exit. When a **`0.x` project exits**, `0x00` branding comes off and the repository **transfers back in full to the original author's personal GitHub account**.

Moving up to **`1.0.0` (`REC`)** locks root `CHARTER.md` and requires at least **2 active maintainers with no direct reporting-line tie** in root `MAINTAINERS` who can review code and cut releases independently. Even the author cannot break a `1.0` promise alone or self-merge on `1.0+`. Breaking `2.0+` changes need an RFC and downstream migration work. When an author steps down or abandons a `1.0+` project, the **`1.0+` repository, commit history, and signed tags stay in `0x00-Community`**, handed to a successor maintainer or archived read-only in `The 0x00 Attic`. Any outside rewrite drops `0x00` branding and applies from scratch if returning later. Pre-existing `0x00-Community` repositories skip retroactive admission votes and finish classification within a **60-day transition window**.

## §5 Response Windows, Deadlocks, Licenses & Access

Within agreed scope, the author and team decide direction and design while keeping external contributions moving under [`/maintainers/`](https://doc.0x00.community/maintainers/). On `1.0+`, if maintainers disagree on an internal technical choice inside `CHARTER.md` for 7 days, the Project Lead makes the design call. If the sole co-maintainer declines to review over that disagreement, a domain-qualified Committee member may check code quality, safety invariants, and public interfaces, while disputes over crossing `CHARTER.md` go to `/forum/rfcs`. After **14 days** with no reply on a real PR or reproducible regression, contributors can ping the Committee. After **30 days** outside a posted break, the Committee asks to add an active co-maintainer. After **90 days** unmaintained, the Committee posts reasons, hears any reply, and revokes status by a `>= 3/4` vote. Maintainers may post a break note up to **45 calendar days** ahead of time in a pinned Issue or `MAINTAINERS` for vacation, exams, thesis defense, or health. The 14-day and 30-day clocks pause during that break while co-maintainers or the Committee cover urgent security or build breaks.

New core engines, runtimes, compilers, libraries, and SDKs default to `Apache-2.0` or approved `MIT`/`BSD-3-Clause` leaf licenses, while `GPL-2.0-only` stays isolated to OS kernel modules behind permissive UAPI headers. Base engines, libraries, and SDKs do not take in `GPL-3.0` or `AGPL-3.0` code. Standalone top-of-stack product suites with no reverse dependencies from permissive repos may use OSI-approved `AGPL-3.0-only` by Class A RFC vote. Non-OSI licenses (`SSPL`, `BSL`, `Elastic License`, `Commons Clause`) are excluded across the organization under [`/licensing/`](https://doc.0x00.community/licensing/). Write access on accounts inactive for 180 consecutive days drops back to read-only until active work resumes. If a `1.0+` repo's sole active maintainer goes unreachable during an unpatched critical vulnerability or cross-repo blocker, the Committee names an acting maintainer within 72 hours. Full chapters sit at [`https://doc.0x00.community`](https://doc.0x00.community).
