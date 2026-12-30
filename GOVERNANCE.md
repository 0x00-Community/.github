# 0x00 Community Governance & Lifecycle

> **Specification ID:** `0x00-SPEC-GOV-1.0` · **Community Covenant:** [`https://doc.0x00.community/`](https://doc.0x00.community/) · **Full Chapter:** [`https://doc.0x00.community/governance/`](https://doc.0x00.community/governance/)

0x00 Community exists to rebuild systems and developer infrastructure from the ground up through deep original engineering rather than thin third-party wrappers. The founders are responsible for getting things moving and for setting the example. Our [Community Covenant](https://doc.0x00.community/) binds core members first, and everyone else after them. Lowercase `must`, `must not`, `should`, `should not`, and `may` carry their IETF BCP 14 meanings under RFC 2119 and RFC 8174.

## §1 Natural-Person Roles, Merit Ladder & Single Committee

Governance authority belongs only to identifiable natural persons signed in via GitHub OAuth. Automated agents, bots, and shared team accounts hold zero governance standing, and all tokens stay read-only on `/forum/rfcs`. `0x00` runs one single public, real-name **Committee** with zero separate upper board, zero personal single-vote veto, and zero honorary or sponsor seats:

| Role | Qualification | Core Authority & Duty |
| --- | --- | --- |
| **Contributor** | GitHub-verified individual submitting an RFC, issue, review, or DCO-signed commit. | Retains copyright in original work and follows [`CONTRIBUTING.md`](./CONTRIBUTING.md) and [`CODE_OF_CONDUCT.md`](./CODE_OF_CONDUCT.md). |
| **Maintainer** | Individual listed as Reviewer `R:` or Maintainer `M:` in root `MAINTAINERS`. | Reviews code, keeps `main` green, protects contributor credit, and answers within the §5 14/30/90-day ladder. |
| **Project Lead** | Founding author or appointed lead maintainer of an admitted repository. | Decides direction and design within founding scope and runs `-rc` release freezes. |
| **Champion** | Non-author Committee member or Maintainer guiding a Class A RFC through discussion and `FCP`. | Checks project scope, coordinates open design questions, and starts the Final Comment Period. |
| **Committee** | Inaugural founding core members plus maintainers admitted by `>= 2/3` Committee vote after bringing a project to `1.0` or sustaining cross-repo review. | Votes in public with concrete reasons on RFCs, admissions, revocations, member removals, covenant edits, brand rules, and appeals. |

Advancement rests strictly on landed commits and substantive code reviews rather than titles or seniority. Contributors who consistently land clean patches and verify peers' diffs may be nominated as subsystem Reviewers `R:` in `MAINTAINERS`. Reviewers who sustain subsystem review and bug triage across a full evaluation cycle advance to Maintainers `M:` with merge rights. Every seat binds solely to the natural person who earned it and stays with them when changing jobs or graduating. A Committee member moves automatically to non-voting `Emeritus` status after 180 consecutive calendar days without DCO commits, code reviews, or reasoned RFC ballots. They may regain voting rights after 30 days of renewed maintenance confirmed by the Committee.

No member holds a lifetime exemption; founding members follow the exact same rule. Every active Committee member discloses their current commercial employer, research lab, or primary sponsor in the public roster and updates changes within 14 days. Voting pauses while disclosure is missing. Once `>= 6` active members sit on the Committee, members sharing an external company or research lab cap at `1/3` of valid non-abstaining votes. Excess weight scales down proportionally for everyone alike. While the Committee has `< 6` active members, all affiliations stay disclosed in public. Any vote involving external commercial interests then requires at least 1 yes vote from an unconflicted member, or `100%` unanimity with a published interest note if all active members share that affiliation. Any member may resign to `Emeritus` or ordinary member status by public notice. An active member who seriously breaches the Community Covenant or persistently abuses authority may be removed after a 14-day public notice and reply window. Removal requires a `>= 3/4` reasoned vote of uninvolved active members, or `100%` unanimity if fewer than 4 exist.

## §2 Reasoned Public Ballots & Recusal Split

Every Committee ballot runs in public on [`https://0x00.community/forum/rfcs`](https://0x00.community/forum/rfcs). Each voting member casts `+1 Approve`, `-1 Reject`, or `0 Abstain` under their own GitHub account alongside concrete technical or governance reasons. Reasonless votes do not count, and loudness, seniority, or sponsorship are not reasons.

On disciplinary actions, conduct appeals, project revocations, member removals, event prizes, or motions involving external commercial interests, the person involved and anyone sharing a direct employment reporting line or lab group must recuse. On purely technical or open-source project admission Class A RFCs, the proposal author cannot serve as `Champion` and casts no ballot on their own proposal. Other Committee members from the same team or lab may vote in public with concrete technical reasons once their affiliation is disclosed.

| Decision Class | Active Quorum | FCP Window | Approval Threshold |
| --- | --- | --- | --- |
| **Routine Class A RFC & Project Admission** | `> 50%` of non-recused active members | `>= 7` calendar days | `>= 2/3` of valid non-abstaining `Approve + Reject` weight after §1 affiliation rules. |
| **Covenant, Brand, Project Revocation or Member Removal** | `> 50%` of non-recused active members | `>= 14` calendar days | `>= 3/4` of valid non-abstaining weight; unanimous `100%` if fewer than 4 eligible active members exist. |

All vote tallies, published reasons, recusals, and `rfc-bulk-approved` grants remain in the permanent public archive.

## §3 Unincorporated Status, Direct Support & Events

`0x00` and `0x00 Community` form an unincorporated open-source collective with zero pooled bank account, corporate entity, or foundation status. Hardware and cloud support for CI runs through direct machine loans or direct cloud-bill payment listed in public acknowledgments with zero closed-source or exclusivity conditions. Hardware backends live inside mainline repositories behind vendor-neutral interfaces rather than vendor sub-communities.

Developer event prizes are paid directly to individual winners by each event's operating host with statutory tax withholding. Anyone who designs problems, sets scoring rubrics, reviews entries, or judges outcomes cannot claim cash prizes in that event, nor can immediate members of their team or lab. Scoring rubrics freeze in public before an event opens, entrants can verify scores and appeal in public issues, and all winning entries ship as reproducible open-source code. Organizations must never set `0x00` PR counts or merged-commit totals as employee KPIs or course quotas.

## §4 Three Repository Classes, Stack Synergy & 0.x / 1.0+ Lifecycle

Direct repository creation, forks, and unapproved transfers into `0x00-Community` are locked. Three repository rules apply across the organization:

| Repository Class | Policy |
| --- | --- |
| **1. Official Top-Level Projects** | Rebuilds systems and developer infrastructure through deep original engineering; thin glue or UI wrappers around third-party tools are rejected. Must either fill a missing core piece of the `0x00` stack or build deeply on existing `0x00` engines and feed back into them, while passing a Class A RFC answering why it exists, what it will not do, and what counts as `1.0`. Core members' projects pass the exact same vote. |
| **2. Extracted Sub-Modules** | Gets a standalone `0x00-Community` repository only if it independently answers the three `1.0` founding questions, exposes a standalone public contract, carries dedicated maintenance, and passes its own Admission RFC; otherwise keep it inside the parent repository workspace. |
| **3. Temporary Forks & Isolated Helpers** | `0x00` never takes in transitive dependencies, and isolated general-purpose utility wheels with no `0x00` stack synergy stay on personal GitHub accounts. Temporary upstream forks parked briefly for build fixes are excluded from `/projects/`, carry zero `0x00` badges, must link a tracking GitHub Issue, and are reviewed every 6 months with their consumer repo for cleanup once upstream merges or replaces them. |

Before `1.0` (`EXP` `0.x`), authors label the repository `[Experimental]` with a root `TODO.md` milestone list and are free to tear designs up and start again. Experimental projects run in **renewable 6-month cycles** with **monthly progress checks**. Steady work renews cleanly into the next cycle instead of forcing a premature `1.0`. Stalling for **60 to 90 consecutive days** or missing cycle review with nobody pushing forward triggers exit. When a **`0.x` project exits**, it strips `0x00` branding and **transfers back in full to the original author's personal GitHub account**.

Graduating to **`1.0.0` (`REC`)** freezes root `CHARTER.md` and requires at least **2 active maintainers with no direct reporting-line dependency** in root `MAINTAINERS` who can independently review code and cut releases. Even the author cannot break a `1.0` promise alone or self-merge on `1.0+`. Incompatible `2.0+` changes require an RFC and downstream adaptation. If an author steps down (`Quit`) or abandons a `1.0+` project, the **`1.0+` repository, commit history, and signed releases stay permanently in `0x00-Community`**, handed to a successor maintainer or archived read-only in `The 0x00 Attic`. Any outside rewrite strips `0x00` branding and applies again as a new project.

## §5 Responsiveness Ladder, Leave Pauses & Continuity

Within founding scope, the author and team decide direction and design while keeping external contributions moving under [`/maintainers/`](https://doc.0x00.community/maintainers/). After **14 days** of silence on a substantive PR or reproducible regression, contributors may nudge the Committee. After **30 days** outside a posted leave window, the Committee requires appointing an active co-maintainer. After **90 days** unmaintained, the Committee publishes reasons, hears the author's reply, and revokes status by `>= 3/4` vote. A maintainer may post a planned leave window of up to **45 calendar days** in advance in a pinned Issue or `MAINTAINERS` for vacation, exams or thesis defense, or health reasons. The 14-day and 30-day timers pause during that window, while co-maintainers or the Committee cover urgent P0 or security issues.

Repository write accounts inactive for 180 consecutive days revert automatically to read-only access until active work resumes. If a `1.0+` repository's sole active maintainer becomes unreachable during an emergency 0-day embargo or cross-project blocker, the Committee appoints an Acting Maintainer within 72 hours. Full specifications live at [`https://doc.0x00.community`](https://doc.0x00.community).
