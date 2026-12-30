# Code of Conduct

> **Specification ID:** `0x00-SPEC-COC-1.0` · **Full Chapter:** [`https://doc.0x00.community/code-of-conduct/`](https://doc.0x00.community/code-of-conduct/)

This Code of Conduct keeps collaboration across [`0x00-Community`](https://github.com/0x00-Community) free of harassment and abuse while protecting direct, evidence-based technical criticism.

## §1 Core Principles & Scope

Systems software breaks real machines when data races, memory corruption, silent error drops, or sloppy wire formats slip into mainline. We hold two lines at once. Code, benchmarks, protocols, and design claims are judged strictly on testable evidence and engineering quality. Every human participant works free from personal attacks, identity harassment, and retaliation, regardless of age, disability, ethnicity, gender identity or expression, experience level, nationality, appearance, race, or religion.

These rules cover all `0x00-Community` GitHub Issues, Pull Requests, commit messages, and reviews, plus `0x00.community` and `doc.0x00.community`. They also cover community events and any public venue where someone speaks in an official `0x00` role.

## §2 Protected Technical Critique

You may criticize a design directly. You may not attack a person. Remarks aimed at code, measured numbers, or specification rules rather than someone's character or identity are protected in full:

| Dimension | Protected Direct Critique | Prohibited Personal Attack |
| --- | --- | --- |
| **Target** | Code diff, lock ordering, benchmark setup, error path, or covenant rule. | Author's intelligence, background, identity, or personal worth. |
| **Review Note** | *"This lock order deadlocks when `flush()` races `close()`. Rejecting; switch to single-owner teardown or prove lock freedom."* | *"Only an incompetent amateur would write locking code this stupid."* |
| **Closure Note** | *"Closing under CONTRIBUTING §3–§4: empty `catch {}` on I/O path and author could not explain the state transition."* | Mocking, insulting, or dogpiling a contributor in threads or on social media. |

Reviewers may point out concurrency bugs or missing error paths under [`/coding-standards/`](https://doc.0x00.community/coding-standards/), reject unbenchmarked claims, and require `git revert` on `1.0+` regressions under [`/testing/`](https://doc.0x00.community/testing/) §4. Maintainers and the Committee may close unreadable diffs or patches the submitter cannot explain. Running `0.x` stall exits or `1.0+` revocation votes under [`GOVERNANCE.md`](./GOVERNANCE.md) §4–§5 never breaches this Code of Conduct either.

## §3 Prohibited Conduct

Harassment, discrimination, threats, private-data leaks, fabrication, and deliberate sabotage are not allowed. Four categories of conduct are forbidden across all spaces. First, never direct insults, slurs, discriminatory attacks, sexualized imagery, or unwelcome sexual attention toward anyone. Second, never publish, threaten to publish, or harvest private personal data such as home addresses, phone numbers, ID numbers, private emails, or private messages without consent. Third, never repeatedly reopen closed PRs or issues to badger maintainers, flood threads, send abusive DMs, or brigade ballots. Fourth, never fabricate benchmark numbers, hide test modifiers to mislead reviewers, or submit covert bug-injection patches banned under [`/researchers/`](https://doc.0x00.community/researchers/) §5.

## §4 Confidential Reporting, Recusal & De-escalation

Report problems privately with concrete links, commit hashes, or timestamps by opening a private ticket at [`https://0x00.community/forum/tickets/new`](https://0x00.community/forum/tickets/new) or emailing `conduct@0x00.community`. Copy `security@0x00.community` if covert bug injection is involved. We keep the reporter's identity confidential, and retaliation against good-faith reporters draws Level 2 or Level 3 action. Anyone involved in a report, or sharing a direct employment reporting line or lab group with an involved party, steps aside completely from case access, deliberation, and decisions.

Sometimes a technical exchange gets sharp without crossing into identity harassment, private-data leaks, or threats. Start with de-escalation: ask the participant to retract the heated remark in thread, apologize, and bring discussion back to technical evidence before escalating to account penalties.

## §5 Sanctions & 14-Day Appeal

| Level | Trigger | Action & Consequence |
| --- | --- | --- |
| **Level 1: Warning** | Isolated heated personal remark in a technical dispute or minor disruption after notice. | Private written warning citing the rule broken, with removal or edit of the remark. |
| **Level 2: 30-Day Suspension** | Repeat breach after warning, badgering maintainers, or access-token abuse. | 30-day freeze on GitHub and Forum write access, token revocation, and 30-day pause on merge and voting rights. Evading a freeze escalates to Level 3. |
| **Level 3: Permanent Ban** | Doxxing, severe or sustained harassment, benchmark fabrication, or academic poisoning. | Permanent ban across all `0x00` GitHub orgs, sites, and events, with immediate removal from all maintainer or Committee roles and lab-wide ban for academic poisoning. |

Anyone suspended or permanently banned may appeal once in writing within 14 calendar days via `conduct@0x00.community` or a private ticket. Include factual corrections or new evidence. Non-conflicted Committee members who took no part in the original decision review the record independently and reply in writing within 14 calendar days.
