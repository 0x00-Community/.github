# Code of Conduct

> **Specification ID:** `0x00-SPEC-COC-1.0` · **Full Handbook:** [`https://doc.0x00.community/code-of-conduct/`](https://doc.0x00.community/code-of-conduct/)

This Code of Conduct keeps collaboration across [`0x00-Community`](https://github.com/0x00-Community) harassment-free and high-trust while protecting direct, evidence-based technical criticism.

## §1 High Technical Bar & Respect for People

Systems software breaks real workloads when data races, memory corruption, silent error drops, or fragile wire contracts slip into mainline. We uphold two standards together. Code, benchmarks, protocols, and design claims are judged solely on testable evidence, invariants, and engineering quality. Every natural-person participant is treated with professional respect—free from personal attacks, identity-based harassment, and retaliation—regardless of age, disability, ethnicity, gender identity or expression, experience level, nationality, personal appearance, race, or religion.

This policy applies across all `0x00-Community` GitHub Issues, Pull Requests, commit messages, and reviews. It also covers all pages on `0x00.community` and `doc.0x00.community`, official developer events, and any venue where someone speaks in an official `0x00` role.

## §2 Protected Direct Technical Criticism

Polite phrasing never hides a systems defect. When directed at code, measured numbers, or specification clauses rather than a person's character or identity, five classes of review are explicitly protected. First: reviewers may point out data races, memory leaks, lock-order deadlocks, redundant wrappers, or unhandled error paths under [`/coding-standards/`](https://doc.0x00.community/coding-standards/) and [`/concurrency/`](https://doc.0x00.community/concurrency/). Second: reviewers may reject an RFC or PR based on reproducible `P50` and `P99` latency, throughput, peak memory, or binary-size measurements. Third: maintainers may demand an immediate `git revert` when a commit breaks a `1.0.0+` `Stable` contract, build target, or test baseline under [`/regressions/`](https://doc.0x00.community/regressions/). Fourth: maintainers may close untested bulk code drops, unbenchmarked micro-optimizations, generated filler, noise churn, or PRs over `500 / 1,200` lines under [`CONTRIBUTING.md`](./CONTRIBUTING.md) §4 and §6. Fifth: the Technical Committee may run `EXP` `0.x` 30-day reviews, 180-day sunset archival, or stewardship revocation ballots under [`GOVERNANCE.md`](./GOVERNANCE.md) §4 and §6.

| Dimension | Protected Technical Criticism | Prohibited Personal Attack |
| --- | --- | --- |
| **Target** | Code diff, lock ordering, benchmark setup, error path, or charter clause. | Author's intelligence, background, identity, or personal worth. |
| **Review Comment** | *"This lock order deadlocks when `flush()` races `drop()`. Rejecting; switch to single-owner teardown or prove lock freedom."* | *"Only an incompetent amateur would write locking code this stupid."* |
| **Closure Note** | *"Closing under CONTRIBUTING §6: empty `catch {}` on I/O path and 940 net production lines with no approved RFC."* | Mocking, insulting, or dogpiling a contributor in threads or external social media. |

## §3 Prohibited Conduct

Four categories of conduct are forbidden across all `0x00` spaces. First, never direct insults, slurs, discriminatory attacks, sexualized imagery, or unwelcome sexual attention toward any person or group. Second, never publish, threaten to publish, or harvest private personal data such as home addresses, phone numbers, ID numbers, private emails, or private messages without consent. Third, never repeatedly reopen closed PRs or issues to badger maintainers, flood threads, send abusive direct messages, or brigade governance ballots. Fourth, never fabricate benchmark numbers, hide reproduction modifiers to mislead reviewers, or submit intentional vulnerability-probing patches forbidden under [`/researchers/`](https://doc.0x00.community/researchers/) §5.

## §4 Private Reporting, Recusal & Restorative De-escalation

Report violations privately with concrete URLs, commit hashes, or timestamps by emailing `conduct@0x00.community` or opening a private ticket at [`https://0x00.community/forum/tickets/new`](https://0x00.community/forum/tickets/new). Copy `security@0x00.community` if covert vulnerability injection is involved. Reporter identities stay confidential, and retaliation against good-faith reporters draws Level 2 or Level 3 action. Any moderator, maintainer, committee member, or Core Team member named in a report recuses completely from the case. Anyone sharing a direct employment reporting line or lab group with an involved party recuses from case access, deliberation, and ballots as well.

Maintainers have a duty to protect code quality and review signal. Sometimes a heated technical exchange crosses into sharp non-malicious phrasing without hitting identity harassment, private-data leaks, or threats. Reviewers start with restorative de-escalation: ask the participant to retract the remark in thread, apologize, and return discussion to technical invariants before escalating to account blocks.

## §5 Three-Tier Enforcement, 14-Day Appeals & Annual Transparency

| Tier | Trigger | Action & Governance Consequence |
| --- | --- | --- |
| **Level 1: Written Warning** | Isolated heated personal remark in a technical dispute or minor process disruption after notice. | Private written warning citing the clause breached, with removal or edit of the offending post. |
| **Level 2: 30-Day Freeze** | Repeat offense after warning, badgering maintainers, or access-token abuse. | 30-calendar-day freeze on GitHub and Forum write access, token revocation, and 30-day pause on merge and ballot rights. Evading a freeze escalates to Level 3. |
| **Level 3: Permanent Ban** | Doxxing, severe or sustained harassment, benchmark fabrication, or academic vulnerability poisoning. | Permanent ban across all `0x00` GitHub orgs, sites, and events; immediate removal from all maintainer or committee roles (plus lab-wide ban for academic poisoning). |

Anyone subject to a Level 2 or Level 3 action may file one written appeal within 14 calendar days via `conduct@0x00.community` or a private ticket citing factual errors or new evidence. An independent panel of at least 3 non-conflicted Technical Committee members reviews the record. The panel includes at least 1 non-conflicted Core Team member, excludes original decision-makers, and returns a final written decision within 14 calendar days. The Technical Committee publishes an anonymized annual enforcement summary listing total reports, categories, recusals, and outcomes per tier.
