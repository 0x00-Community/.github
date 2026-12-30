# 0x00 Community Organization Defaults

This repository holds the default community health files and reusable pull-request checks for the [`0x00-Community`](https://github.com/0x00-Community) GitHub organization. Every public repository under `0x00-Community` inherits these defaults automatically unless it defines a repository-specific file at the same path.

The full four-volume, twenty-seven-chapter specification handbook lives at [`https://doc.0x00.community`](https://doc.0x00.community). Architecture proposals and governance ballots run on [`https://0x00.community/forum/rfcs`](https://0x00.community/forum/rfcs), and project discussions live on [`https://0x00.community`](https://0x00.community).

## Default Files & Workflows

| Path | Spec ID | Scope |
| --- | --- | --- |
| [`GOVERNANCE.md`](./GOVERNANCE.md) | `0x00-SPEC-GOV-1.0` | Natural-person roles, `1/3` single-employer ballot cap, direct sponsorship rules, `ED / EXP / REC / RET` lifecycle, 7-day `FCP` voting, and continuity. |
| [`CONTRIBUTING.md`](./CONTRIBUTING.md) | `0x00-SPEC-CONTRIB-1.0` | Class A and Class B routing, natural-person DCO 1.1, SSH/OpenPGP signing, zero AI attribution, `500 / 1,200`-line patch caps, and pre-PR checks. |
| [`SECURITY.md`](./SECURITY.md) | `0x00-SPEC-SEC-1.0` | Hostile input trust boundaries, private vulnerability channels, five-item PoC reports, 48h/7d response timers, 90-day embargoes, and safe harbor. |
| [`CODE_OF_CONDUCT.md`](./CODE_OF_CONDUCT.md) | `0x00-SPEC-COC-1.0` | High technical bar paired with respect for people, protected technical criticism, conflict recusal, three-tier enforcement, and 14-day appeals. |
| [`SUPPORT.md`](./SUPPORT.md) | — | Routing table for architecture RFCs, design questions, clean-baseline bug reports, and private security disclosures. |
| [`RFC_TEMPLATE.md`](./RFC_TEMPLATE.md) | `0x00-SPEC-RFC-1.0` | Copy-paste Markdown template for Class A proposals filed on `https://0x00.community/forum/rfcs`. |
| [`.github/workflows/pr-guard.yml`](./.github/workflows/pr-guard.yml) | `0x00-SPEC-GUARD-1.0` | Reusable GitHub Actions check enforcing linear history, human DCO 1.1, zero AI attribution, zero binary blobs, and `500 / 1,200`-line limits. |

## Enabling `0x00 PR Guard` in a Repository

Create `.github/workflows/pr-guard.yml` in any `0x00-Community` repository with the ten-line caller workflow below:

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
