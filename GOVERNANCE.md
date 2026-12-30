# 0x00 Community Governance & Lifecycle

> **Specification ID:** `0x00-SPEC-GOV-1.0` · **Community Covenant:** [`https://doc.0x00.community/`](https://doc.0x00.community/) · **Full Chapter:** [`https://doc.0x00.community/governance/`](https://doc.0x00.community/governance/)

0x00 Community exists to build the software infrastructure of the future. The founders are responsible for getting things moving and for setting the example. Our [Community Covenant](https://doc.0x00.community/) binds core members first, and everyone else after them. Lowercase `must`, `must not`, `should`, `should not`, and `may` carry their IETF BCP 14 meanings under RFC 2119 and RFC 8174.

## §1 Natural-Person Roles & Single Committee

Governance authority belongs only to identifiable natural persons signed in via GitHub OAuth. Automated agents, bots, and shared team accounts hold zero governance standing, and all tokens stay read-only on `/forum/rfcs`. `0x00` runs one single public, real-name **Committee** with zero separate upper board, zero personal single-vote veto, and zero honorary or sponsor seats:

| Role | Qualification | Core Authority & Duty |
| --- | --- | --- |
| **Contributor** | GitHub-verified individual submitting an RFC, issue, review, or DCO-signed commit. | Retains copyright in original work and follows [`CONTRIBUTING.md`](./CONTRIBUTING.md) and [`CODE_OF_CONDUCT.md`](./CODE_OF_CONDUCT.md). |
| **Maintainer** | Individual listed in root `MAINTAINERS` for one or more subsystem paths. | Reviews code, keeps `main` green, preserves author credit, and answers within the §5 14/30/90-day ladder. |
| **Project Lead** | Founding author or appointed lead maintainer of an admitted repository. | Decides direction and design within founding scope and runs `-rc` release freezes. |
| **Champion** | Committee member or Maintainer guiding a Class A RFC through discussion and `FCP`. | Checks project scope, coordinates open design questions, and starts the Final Comment Period. |
| **Committee** | Inaugural founding core members plus maintainers admitted by `>= 2/3` Committee vote after bringing a project to `1.0` or sustaining cross-repo review. | Votes in public with concrete reasons on RFCs, project admissions, revocations, covenant edits, brand rules, and conduct appeals. |

Every Reviewer, Maintainer, Project Lead, and Committee seat binds solely to the natural person who earned it. When someone changes jobs or graduates, their seat stays with them personally; a former employer or lab cannot name a replacement or demand removal. A Committee member moves automatically to non-voting `Emeritus` status after 180 consecutive calendar days without DCO commits, code reviews, or reasoned RFC ballots. Emeritus members do not count toward active quorum and may regain voting status after 30 days of renewed maintenance confirmed by the Committee.

Every active Committee member discloses their current commercial employer or primary project sponsor in the public governance roster and updates changes within 14 calendar days. Voting pauses while disclosure is missing. On any ballot, non-founding members employed by or affiliated with the same external company cap at `1/3` of valid non-abstaining votes. Excess weight from one employer scales down proportionally.

## §2 Reasoned Public Ballots

Every Committee decision on project admissions, incompatible RFCs, revocations, or covenant amendments runs in public on [`https://0x00.community/forum/rfcs`](https://0x00.community/forum/rfcs). Each voting member casts `+1 Approve`, `-1 Reject`, or `0 Abstain` under their own GitHub account alongside concrete technical or governance reasons. Reasonless votes do not count. Loudness, seniority, and financial sponsorship are not reasons. Members with a personal, employment-line, or lab conflict recuse.

| Decision Class | Active Quorum | FCP Window | Approval Threshold |
| --- | --- | --- | --- |
| **Routine Class A RFC & Project Admission** | `> 50%` of non-recused active members | `>= 7` calendar days | `>= 2/3` of valid non-abstaining `Approve + Reject` weight after the `1/3` single-employer cap. |
| **Amending Covenant, Brand Rules or Revoking a Project** | `> 50%` of non-recused active members | `>= 14` calendar days | `>= 3/4` of valid non-abstaining weight; unanimous `100%` if fewer than 4 non-recused active members exist. |

All vote tallies, published reasons, recusals, and `rfc-bulk-approved` grants remain in the permanent public archive.

## §3 Unincorporated Status, Direct Support & Events

`0x00` and `0x00 Community` form an unincorporated open-source collective with zero pooled bank account, corporate entity, or foundation status. Hardware and cloud support for CI runs through direct machine loans or direct cloud-bill payment listed in public acknowledgments with zero closed-source or exclusivity conditions. Hardware backends live inside mainline repositories behind vendor-neutral interfaces rather than vendor sub-communities.

Developer event prizes are paid directly to individual winners by each event's operating host with statutory tax withholding. Anyone who designs problems, sets scoring rubrics, reviews entries, or judges outcomes cannot claim cash prizes in that event, nor can immediate members of their team or lab. Scoring rubrics freeze in public before an event opens, entrants can verify scores and appeal in public issues, and all winning entries ship as reproducible open-source code. Organizations must never set `0x00` PR counts or merged-commit totals as employee KPIs or course quotas.

## §4 Three Repository Classes & 0.x / 1.0+ Lifecycle

Direct repository creation, forks, and unapproved transfers into `0x00-Community` are locked. Three repository rules apply across the organization:

| Repository Class | Policy |
| --- | --- |
| **1. Official Top-Level Projects** | Builds software infrastructure of the future—compilers, runtimes, memory managers, drivers, and foundational tools—that stands on its own. Must pass a Class A RFC answering three questions: why it exists, what it will not do, and what counts as `1.0`. Core members' projects go through the exact same vote. |
| **2. Extracted Sub-Modules** | Gets a standalone `0x00-Community` repository only if it independently answers the three `1.0` founding questions, exposes a standalone public contract, carries dedicated maintenance, and passes its own Admission RFC; otherwise keep it inside the parent repository workspace. |
| **3. Temporary Forks & Personal Helpers** | `0x00` never takes in transitive dependencies, and personal utilities stay on personal GitHub accounts. Temporary upstream forks parked briefly for build fixes are not official projects, carry zero `0x00` badges, and are removed once upstream merges or replaces them. |

Before `1.0` (`EXP` `0.x`), authors label the repository `[Experimental]` with a root `TODO.md` milestone list and are free to tear designs up and start again. Experimental projects run in **renewable 6-month cycles** with **monthly progress checks**. Steady work renews cleanly into the next cycle instead of forcing a premature `1.0`. Stalling for **60 to 90 consecutive days** or missing cycle review with nobody pushing forward triggers exit. When a **`0.x` project exits**, it strips `0x00` branding and **transfers back in full to the original author's personal GitHub account**.

Shipping **`1.0.0` (`REC`)** freezes root `CHARTER.md` and `MAINTAINERS` as a promise to users; even the author cannot break it alone. Incompatible `2.0+` changes require an RFC and downstream adaptation. If an author steps down (`Quit`) or abandons a `1.0+` project, the **`1.0+` repository, commit history, and signed releases stay permanently in `0x00-Community`**—handed to a successor maintainer or archived read-only in `The 0x00 Attic`. Any outside rewrite strips `0x00` branding and applies again as a new project.

## §5 Responsiveness Ladder, Access Hygiene & Continuity

Within founding scope, the author and team decide direction and design, while keeping external contributions moving under three timers in [`/maintainers/`](https://doc.0x00.community/maintainers/). After **14 days** of silence on a substantive PR or reproducible regression, contributors may nudge the Committee. After **30 days** without posted leave delegation, the Committee requires appointing an active co-maintainer. After **90 days** unmaintained, the Committee publishes reasons, hears the author's reply, and revokes status by `>= 3/4` vote.

Repository write accounts inactive for 180 consecutive days revert automatically to read-only access until active work resumes. If a `1.0+` repository's sole lead becomes unreachable during an emergency 0-day embargo or cross-project blocker, the Committee appoints an Acting Maintainer within 72 hours. Full specifications live at [`https://doc.0x00.community`](https://doc.0x00.community) across [`/lifecycle/`](https://doc.0x00.community/lifecycle/), [`/rfc-process/`](https://doc.0x00.community/rfc-process/), and [`/licensing/`](https://doc.0x00.community/licensing/).
