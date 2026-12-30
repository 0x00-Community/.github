# 0x00 Community Organization Defaults

This repository holds the default community health files and reusable pull-request checks for the [`0x00-Community`](https://github.com/0x00-Community) GitHub organization. Every public repository under `0x00-Community` inherits these defaults automatically unless it defines a repository-specific file at the same path.

The Community Covenant and the full four-volume, sixteen-chapter specification suite live at [`https://doc.0x00.community`](https://doc.0x00.community). Proposals and Committee ballots run in public on [`https://0x00.community/forum/rfcs`](https://0x00.community/forum/rfcs), and project discussions live on [`https://0x00.community`](https://0x00.community).

## Default Files & Workflows

| Path | Spec ID | Scope |
| --- | --- | --- |
| [`GOVERNANCE.md`](./GOVERNANCE.md) | `0x00-SPEC-GOV-1.0` | Merit promotion ladder, single Committee with equal `1/3` affiliation caps and removal rules, stack-synergy admission, two-maintainer `1.0`, and `<= 45`-day leave pauses. |
| [`CONTRIBUTING.md`](./CONTRIBUTING.md) | `0x00-SPEC-CONTRIB-1.0` | Class A/B routing, human DCO 1.1 and credit protection, `0.x` solo vs. `1.0+` cross-review, per-repo comment rules, binary ABIs vs. wire protocols, and EN/ZH bug reports. |
| [`SECURITY.md`](./SECURITY.md) | `0x00-SPEC-SEC-1.0` | Hostile input trust boundaries, private reporting channels, five-item PoC reports, 48h/7d response timers, 90-day embargoes, and research safe harbor. |
| [`CODE_OF_CONDUCT.md`](./CODE_OF_CONDUCT.md) | `0x00-SPEC-COC-1.0` | Protected direct technical critique, prohibited conduct, confidential reporting, conflict recusal, three sanction levels, and 14-day independent appeals. |
| [`SUPPORT.md`](./SUPPORT.md) | `N/A` | Routing table for Class A RFCs, open-ended questions, clean-baseline EN/ZH bug reports, and private security or conduct reports. |
| [`RFC_TEMPLATE.md`](./RFC_TEMPLATE.md) | `0x00-SPEC-RFC-1.0` | Copy-paste Markdown template for Class A proposals filed on `https://0x00.community/forum/rfcs`. |
| [`.github/workflows/pr-guard.yml`](./.github/workflows/pr-guard.yml) | `0x00-SPEC-GUARD-1.0` | Reusable GitHub Actions check enforcing human DCO 1.1, zero AI attribution, linear history, zero binary blobs, and track-aware `500 / 1,200`-line rules (`EXP` warning, `REC` hard block). |

## Enabling `0x00 PR Guard` in a Repository

Create `.github/workflows/pr-guard.yml` in any `0x00-Community` repository with the ten-line caller workflow below. By default (`track: auto`), repositories with a root `CHARTER.md` run in `REC` (`1.0+`) blocking mode while `0.x` repositories without `CHARTER.md` emit a reviewer warning above `500 / 1,200` lines:

```yaml
name: 0x00 PR Guard
on:
  pull_request:
    types: [opened, synchronize, reopened, edited, labeled, unlabeled]
permissions:
  contents: read
  pull-requests: read
jobs:
  guard:
    uses: 0x00-Community/.github/.github/workflows/pr-guard.yml@main
```
