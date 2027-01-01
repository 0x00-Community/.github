# 0x00 Community Organization Defaults

Default community health files and reusable pull-request checks for [`0x00-Community`](https://github.com/0x00-Community) live in this repository. Every public repository under `0x00-Community` inherits these files automatically unless it keeps a repository-specific file at the same path.

Read the Community Covenant and the full four-volume, sixteen-chapter handbook at [`https://doc.0x00.community`](https://doc.0x00.community). Proposals and Committee votes run in public on [`https://0x00.community/forum/rfcs`](https://0x00.community/forum/rfcs), and project and sub-community discussions sit on [`https://0x00.community`](https://0x00.community).

## Default Files & Workflows

| Path | Spec ID | Scope |
| --- | --- | --- |
| [`GOVERNANCE.md`](./GOVERNANCE.md) | `0x00-SPEC-GOV-1.0` | Community roles, single Committee with `1/3` vote caps and removal rules, four repo categories (with `[App]` rules), sub-communities, incubation grants, and `<= 45`-day break notes. |
| [`CONTRIBUTING.md`](./CONTRIBUTING.md) | `0x00-SPEC-CONTRIB-1.0` | Class A/B routing, human DCO 1.1 and contributor credit, `0.x` solo vs. `1.0+` cross-review, per-repo comment rules, binary vs. wire formats, and EN/ZH bug reports. |
| [`SECURITY.md`](./SECURITY.md) | `0x00-SPEC-SEC-1.0` | Untrusted input boundaries, private reporting channels, five-item bug reports, 48h/7d response times, 90-day disclosure windows, and safe harbor. |
| [`CODE_OF_CONDUCT.md`](./CODE_OF_CONDUCT.md) | `0x00-SPEC-COC-1.0` | Direct technical critique is protected, what is not allowed, confidential reports, recusal, three action levels, and 14-day independent appeals. |
| [`SUPPORT.md`](./SUPPORT.md) | `N/A` | Where to send Class A RFCs, usage questions, clean-baseline EN/ZH bug reports, and private security or conduct reports. |
| [`RFC_TEMPLATE.md`](./RFC_TEMPLATE.md) | `0x00-SPEC-RFC-1.0` | Copy-paste Markdown template for Class A proposals filed on `https://0x00.community/forum/rfcs`. |
| [`.github/workflows/pr-guard.yml`](./.github/workflows/pr-guard.yml) | `0x00-SPEC-GUARD-1.0` | Reusable GitHub Actions check for human DCO 1.1, no AI co-author lines, linear history, no binary archives, and stage-aware `500 / 1,200`-line limits (`EXP` notice, `REC` block). |

## Enabling `0x00 PR Guard` in a Repository

Add `.github/workflows/pr-guard.yml` to any `0x00-Community` repository using the ten-line caller workflow below. Under the default `track: auto` setting, repositories with a root `CHARTER.md` block diffs above `500 / 1,200` lines (`REC` `1.0+`). Experimental `0.x` repositories without `CHARTER.md` print a reviewer warning instead:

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
