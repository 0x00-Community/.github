# Code of Conduct

> **Specification ID:** `0x00-SPEC-COC-1.0` · **Full Chapter:** [`https://doc.0x00.community/code-of-conduct/`](https://doc.0x00.community/code-of-conduct/)

You are free to point out flaws in code and designs directly across [`0x00-Community`](https://github.com/0x00-Community). Personal attacks, harassment, and privacy leaks have no place here.

## §1 Principles & Scope

Low-level software breaks real machines when data races, memory bugs, swallowed errors, or sloppy wire formats slip past review. We judge code, benchmarks, protocols, and designs on testable evidence and engineering quality. At the same time, everyone can work without personal attacks, harassment, or retaliation regardless of age, disability, ethnicity, gender identity, experience level, nationality, appearance, race, or religion.

These rules cover all `0x00-Community` GitHub Issues, Pull Requests, commit messages, and reviews, along with `0x00.community` and `doc.0x00.community`. They also cover community events and any public venue where someone speaks in an official `0x00` role.

## §2 Direct Technical Critique

You may criticize a design directly, and you may not attack a person. Comments aimed at code, measured numbers, or written rules rather than someone's character or background are welcome and protected:

| Aspect | Protected Direct Critique | Personal Attack (Not Allowed) |
| --- | --- | --- |
| **Aimed At** | Code diff, lock order, benchmark setup, error path, or covenant clause. | Author's intelligence, schooling, identity, or personal worth. |
| **Review Comment** | *"This lock order deadlocks when `flush()` races `close()`. Rejecting for now; switch to single-owner cleanup or show why it cannot race."* | *"Only a clueless amateur would write locking code this dumb."* |
| **Closing a PR** | *"Closing under CONTRIBUTING §3–§4: empty `catch {}` on I/O path and submitter could not explain the state machine."* | Mocking, insulting, or piling on a contributor in threads or on social media. |

Maintainers regularly point out concurrency bugs or missing error paths under [`/coding-standards/`](https://doc.0x00.community/coding-standards/), turn down unbenchmarked speedup claims, and revert `1.0+` regressions under [`/testing/`](https://doc.0x00.community/testing/) §4. Closing oversized diffs or patches the submitter cannot explain is normal project upkeep too. Running `0.x` inactivity transfers or `1.0+` revocation votes under [`GOVERNANCE.md`](./GOVERNANCE.md) §4–§5 does not break this Code of Conduct either.

## §3 What Is Not Allowed

Doxxing, harassment, discrimination, threats, fabrication, and deliberate sabotage are not allowed. Do not aim insults, slurs, discriminatory attacks, sexualized content, or unwelcome sexual attention at individuals or groups. Do not post, threaten to post, or dig up private details (`doxxing`) such as home addresses, phone numbers, ID numbers, private emails, or private messages without permission. Do not repeatedly reopen closed PRs or issues to badger maintainers, flood threads, send abusive DMs, or organize vote brigades. Do not fake benchmark numbers, hide unfair test flags to mislead reviewers, or send deliberate bug-injection patches banned under [`/researchers/`](https://doc.0x00.community/researchers/) §5.

## §4 Reporting & Cooling Down

Report conduct issues with links, commit hashes, or timestamps via a private ticket at [`https://0x00.community/forum/tickets/new`](https://0x00.community/forum/tickets/new) or `conduct@0x00.community`. Copy `security@0x00.community` as well if hidden bug injection is involved. We keep reporters confidential, and retaliating against good-faith reporters draws Level 2 or Level 3 action. Anyone named in a report, or sharing a direct reporting line or lab group with someone involved, steps aside from the case file, discussion, and vote.

When a technical disagreement gets heated without crossing into discrimination, privacy leaks, or threats, try cooling things down first. Ask the person to edit out the sharp remark in thread, apologize, and steer the talk back to code and numbers before reaching for account bans.

## §5 Actions & 14-Day Appeals

| Level | When It Applies | What Happens |
| --- | --- | --- |
| **Level 1: Warning** | One-off sharp personal remark during a technical debate, or minor disruption after a reminder. | Private written note naming the rule crossed and asking to remove or edit the remark. |
| **Level 2: 30-Day Suspension** | Repeat issue after a warning, badgering maintainers, or access-token misuse. | 30-day pause on GitHub and Forum write access, active tokens revoked, and merge or voting rights paused for 30 days. Ban evasion moves to Level 3. |
| **Level 3: Permanent Ban** | Doxxing, severe or repeated harassment, faked benchmarks, or academic bug injection. | Permanent ban across all `0x00` GitHub orgs, sites, and events, with immediate removal from maintainer or Committee roles and a lab-wide ban for bug-injection studies. |

Anyone suspended or permanently banned may appeal once in writing within 14 calendar days via `conduct@0x00.community` or a private ticket. Include factual corrections or new evidence in the appeal. Uninvolved, unconflicted Committee members review the case from scratch and reply in writing within 14 calendar days.
