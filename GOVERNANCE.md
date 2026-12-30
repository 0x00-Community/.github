# 0x00 Community Governance Charter

> **Specification ID:** `0x00-SPEC-GOV-1.0` · **Full Handbook:** [`https://doc.0x00.community/governance/`](https://doc.0x00.community/governance/)

This charter defines the governance roles, commercial independence limits, repository lifecycle, ballot thresholds, and continuity rules across all [`0x00-Community`](https://github.com/0x00-Community) repositories and sites. Lowercase normative words (`must`, `must not`, `should`, `should not`, `may`) carry their IETF BCP 14 meanings under RFC 2119 and RFC 8174.

## §1 Natural-Person Roles & Employer Independence

Governance authority belongs only to identifiable natural persons signed in via GitHub OAuth. Automated agents, bots, and shared team accounts hold zero governance standing. Every Reviewer, Maintainer, Project Lead, Technical Committee, and Core Team seat stays bound to the person who earned it. When a role holder changes employers or graduates, their seat stays with them personally; a former institution cannot name a replacement or demand removal.

| Role | Qualification | Core Authority & Duty |
| --- | --- | --- |
| **Contributor** | GitHub-verified individual submitting an RFC, issue, review, or DCO-signed commit. | Retains copyright in original work and follows [`CONTRIBUTING.md`](./CONTRIBUTING.md) and [`CODE_OF_CONDUCT.md`](./CODE_OF_CONDUCT.md). |
| **Maintainer** | Individual listed in root `MAINTAINERS` for one or more subsystem paths. | Reviews within status SLAs (`72h` Supported / `7d` Maintained), reverts regressions, and preserves author credit. |
| **Project Lead / BDFL** | Founding author or appointed lead maintainer of an admitted repository. | Guides internal architecture and `-rc` freezes within root `CHARTER.md`; joins the Technical Committee at `REC` `1.0.0+`. |
| **Champion** | Technical Committee member or Maintainer guiding a Class A RFC. | Checks domain relevance, resolves design objections, and opens the 7-day Final Comment Period (`FCP`). |
| **Technical Committee** | All active Core Team members plus the sitting Project Lead of every `REC` `1.0.0+` repository. | Votes on Class A RFCs, repository admissions, `EXP` 30-day reviews, `1.0.0` graduations, deadlocks, and conduct appeals. |
| **Core Team** | Founding systems architects responsible for cross-project contracts, security, legal policy, and trademarks. | Controls repository creation locks, license and double-blind filings, `rfc-bulk-approved` waivers, and written vetoes. |

On any Technical Committee ballot, members employed by or affiliated with the same external company (founding Core Team members excluded) cap at `1/3` of valid non-abstaining votes. Excess votes from one employer bloc scale down proportionally to `1/3`. Every sitting Technical Committee member lists their current commercial employer and primary project sponsors in the public governance roster and updates changes within 14 calendar days. Ballot rights pause while a disclosure is missing or inaccurate.

## §2 Core Team, Technical Committee & Emeritus Status

Adding or removing a Core Team member takes a 100% unanimous vote of all sitting Core Team members. Technical Committee seats come only from active leadership of a graduated `REC` `1.0.0+` repository or Core Team service. `0x00` grants zero honorary, advisory, or sponsor seats.

A Technical Committee member moves automatically to non-voting `Emeritus` status after 180 consecutive calendar days without authored DCO commits, line-by-line `Reviewed-by:` audits, or substantive RFC reviews across `0x00` repositories and `/forum/rfcs`. Emeritus members do not count toward active quorum. They may regain ballot rights after resuming active maintenance for 30 calendar days with Technical Committee confirmation.

## §3 Unincorporated Status & Direct Sponsorship

`0x00` and `0x00 Community` form an unincorporated open-source technical collective. They do not form an incorporated foundation, corporate entity, partnership, employment agency, trust, or pooled bank account. Compute grants, hardware loans, and event funding stay separate from technical governance and never buy seats, merge rights, vetoes, or vendor sub-communities. Chip, GPU, and accelerator support lives inside mainline repositories behind vendor-neutral traits.

`0x00` holds no pooled community bank account. Outside support for CI and test hardware runs through direct hardware loans or direct cloud-bill payment. Providers appear in public acknowledgments with zero closed-source or exclusivity strings attached. Developer event prizes are paid directly to individual winners by each event's operating host with statutory tax withholding. Anyone who designs problems, sets scoring rubrics, reviews code, or judges outcomes—along with immediate members of their team or lab—is ineligible for cash prizes in that event. Scoring rubrics freeze in public before an event opens, entrants can verify scores and appeal through public issues, and all winning entries ship as reproducible open-source code.

## §4 Repository Lock, Domain Scope & Four-State Lifecycle

Direct repository creation and unapproved repository transfers into `0x00-Community` are locked. Every new or transferred repository requires an `Accepted` Class A RFC on [`https://0x00.community/forum/rfcs`](https://0x00.community/forum/rfcs). Admitted repositories must focus on core systems software and foundational toolchains—compilers, language runtimes, garbage collectors, GPU drivers, AI accelerator toolchains, and core systems infrastructure—with a clear standalone scope or concrete technical synergy with existing public `0x00-Community` projects. Personal daily utilities and upstream transitive helper libraries stay in personal namespaces.

| Track | Version & Marker | Entry & Operating Rules | Exit or Sunset Rule |
| --- | --- | --- | --- |
| **`ED` Editor's Draft** | Pre-repo RFC | Lives only on `/forum/rfcs`; zero public repository under `0x00-Community`. | Advances to `EXP` or `REC` via Class A vote, or closes. |
| **`EXP` Experimental** | `0.x`, `[Experimental]` prefix | Top-of-README experimental banner plus root `TODO.md` `1.0.0` graduation checklist. Reviewed every 30 days. | `>= 30d` zero graduation progress triggers warning; `90d` stagnation or `180d` ungraduated triggers archival or transfer out unless extended unanimously. |
| **`REC` Recommendation** | `1.0.0+` SemVer 2.0.0 | Frozen root `CHARTER.md` and `MAINTAINERS`; `Stable` contracts carry zero-regression protection. | Breaking `2.0.0+` shifts require a Class A RFC plus coordinated downstream updates during `-rc` freeze. |
| **`RET` Retired / Attic** | Read-only archive | Unshipped `0.x` repos strip `0x00` branding if moved out. Shipped `1.0.0+` repos never delete tags or repos. | Shipped `1.0.0+` repos stay archived in `The 0x00 Attic` with a top-of-README `[RETIRED / ATTIC]` notice and migration guide. |

## §5 Final Comment Period, Voting Gates & Written Veto

Once design questions on a Class A RFC settle, its Champion posts a proposed `Accept`, `Reject`, or `Postpone` disposition to open a 7-calendar-day Final Comment Period (`FCP`). Passing a standard Class A RFC or revoking stewardship requires clearing four gates when `FCP` closes. First, at least 50% of active sitting Technical Committee members (excluding Emeritus and with at least 2 Core Team members) cast a `+1 Approve`, `-1 Reject`, or `0 Abstain` ballot. Second, any single external employer bloc caps at `<= 1/3` of valid non-abstaining votes under §1. Third, effective `+1 Approve` weight reaches at least `2/3` of valid non-abstaining `Approve + Reject` votes. Fourth, zero valid written Core Team vetoes remain open.

Core Team members hold a single-vote veto over admissions, cross-stack contracts, security invariants, and legal or trademark boundaries. Pocket vetoes without reasons are invalid. A valid veto must appear in writing on the RFC thread before `FCP` ends, cite concrete technical, security, or legal grounds, and state what changes would lift it. Material amendments to `GOVERNANCE.md` or `CONTRIBUTING.md` require a 14-calendar-day `FCP`, `>= 3/4` Technical Committee supermajority approval, and zero Core Team vetoes. All vote tallies, written vetoes, and `rfc-bulk-approved` waivers stay in the permanent public record.

## §6 Project Lead Autonomy, Revocation & Orderly Quit

Within root `CHARTER.md` and `0x00` specifications, the Project Lead and Maintainers hold final technical say over internal data structures, module boundaries, trade-offs, and PR merges. Invariants and measured benchmarks settle disputes rather than comment volume. Each project team owns its own documentation, release cadence, and adoption; `0x00` provides neutral governance and catalog indexing rather than traffic or commercial users.

After a 7-day written warning and reply window, the Technical Committee may revoke stewardship by a §5 vote for three causes. First is unilaterally breaking a `REC` `1.0.0+` public contract. Second is leaving a repository unattended for 90 consecutive calendar days with broken builds or unanswered security reports. Third is repeatedly bypassing branch protection, cross-review, or DCO checks. A Project Lead who prefers an unapproved incompatible rewrite may step down via written `Quit` notice. They must never delete, wipe, break, or redirect the existing `1.0.0+` repository. That repository stays intact in `0x00-Community`, and any external fork must strip all `0x00` branding.

## §7 Write-Access Hygiene, Continuity & Full Specification Index

Repository write permissions are granted on sustained patch and review merit. To limit dormant-account supply-chain risk, any account with zero commits, zero formal reviews, and zero governance ballots across 180 consecutive calendar days reverts automatically to read-only access. Historical and Emeritus credit remains intact. If a `REC` `1.0.0+` repository's sole Project Lead becomes unreachable due to an emergency during a 0-day embargo or cross-stack blocker, the Core Team acts within 72 hours. It appoints an Acting Maintainer to ship urgent fixes until handover completes.

Consult the standalone specification site for full operational rules. Governance lives at [`/governance/`](https://doc.0x00.community/governance/), repository lifecycles and hardware tiers live at [`/lifecycle/`](https://doc.0x00.community/lifecycle/), and RFC templates live at [`/rfc-process/`](https://doc.0x00.community/rfc-process/). Organizational rules live at [`/organizations/`](https://doc.0x00.community/organizations/), and licensing and trademark rules live at [`/licensing/`](https://doc.0x00.community/licensing/).
