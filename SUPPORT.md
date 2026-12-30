# Support & Issue Routing

`0x00-Community` keeps architecture proposals, open-ended questions, verified defect reports, and private security disclosures on separate channels so repository issue trackers stay focused on reproducible engineering work.

| Request Type | Channel | Required Preparation |
| --- | --- | --- |
| **Architecture, New Repos & Breaking Changes (`Class A`)** | [`https://0x00.community/forum/rfcs`](https://0x00.community/forum/rfcs) | Draft in a web browser using [`RFC_TEMPLATE.md`](./RFC_TEMPLATE.md); read [`https://doc.0x00.community/rfc-process/`](https://doc.0x00.community/rfc-process/). |
| **Usage Questions, Build Help & Design Discussions** | [`https://0x00.community/forum`](https://0x00.community/forum) | Include exact project version, target OS/ISA, and plain-text command output. |
| **Verified Engineering Bugs & Regressions (`Class B`)** | Target repository **GitHub Issues** | Run the five-step clean-baseline check and include all four required diagnostic items per [`https://doc.0x00.community/regressions/`](https://doc.0x00.community/regressions/). |
| **Unpatched Security Vulnerabilities** | GitHub **Report a vulnerability** or `security@0x00.community` | Never post in public Issues, PRs, or Forum threads; follow [`SECURITY.md`](./SECURITY.md). |
| **Code of Conduct & Account Tickets** | [`https://0x00.community/forum/tickets/new`](https://0x00.community/forum/tickets/new) or `conduct@0x00.community` | Include direct links, commit hashes, or timestamps per [`CODE_OF_CONDUCT.md`](./CODE_OF_CONDUCT.md). |

Before opening a GitHub Issue on any `0x00-Community` repository, confirm the problem reproduces on unmodified upstream `main` or the latest active `1.x` release. Search open and closed issues for the top stack frame or error code first. Attach a standalone minimal reproducer with raw plain-text logs rather than terminal screenshots or AI-generated crash summaries. Full contributor onboarding and troubleshooting specifications live at [`https://doc.0x00.community/getting-started/`](https://doc.0x00.community/getting-started/).
