# Contributing to 0x00 Community

> **Specification ID:** `0x00-SPEC-CONTRIB-1.0` · **Full Chapter:** [`https://doc.0x00.community/contributing/`](https://doc.0x00.community/contributing/)

This guide defines change routing, human DCO 1.1 sign-off and contributor credit protection, AI draft and comprehension rules, track-aware `500 / 1,200`-line patch rules, and `0.x` versus `1.0+` review gates across [`0x00-Community`](https://github.com/0x00-Community).

## §1 Class A vs. Class B Routing & Working Language

| Class | Covered Changes | Entry Point | Pre-Merge Gate |
| --- | --- | --- | --- |
| **Class A Architectural, Breaking & Governance** | Top-level or extracted module repository admission; `EXP -> REC` `1.0.0` graduation; breaking changes to `1.0.0+` `Stable` contracts; cross-repo contract changes; `rfc-bulk-approved` waivers on `1.0+` repos; covenant, brand, revocation, or Committee removal motions. | Forum RFC at [`https://0x00.community/forum/rfcs`](https://0x00.community/forum/rfcs) using [`RFC_TEMPLATE.md`](./RFC_TEMPLATE.md) | 7-day `FCP`, or `14` days for covenant, brand, revocation, or removal motions, and reasoned Committee vote under [`GOVERNANCE.md`](./GOVERNANCE.md) §2. Unapproved Class A PRs close as `needs-rfc`. |
| **Class B Incremental & Non-Breaking** | Bug and regression fixes; post-embargo security patches; backward-compatible enhancements within `CHARTER.md` or `0.x` iterations; benchmarked optimizations; tests, CI, and docs. | GitHub Issue and Pull Request on target repository | Track-aware `500 / 1,200`-line check, green CI, and §6 track-specific maintainer review. |

Source code, repository docs, `README.md`, `CHARTER.md`, `MAINTAINERS`, `TODO.md`, Git commit messages, and Class A RFCs entering `FCP` use English as their sole normative language. English is recommended in GitHub Issues and PR discussions, yet Chinese bug reports and technical comments carrying complete reproduction details are accepted and triaged normally. Maintainers write the resulting commit messages and repository docs in English. Automated scripts, MCP clients, and access tokens stay read-only on `/forum/rfcs`, and zero-value batch cosmetic noise diffs are closed.

## §2 Human DCO 1.1, Contributor Credit & Tag Signing

`0x00` requires zero Contributor License Agreements (`CLA`) and zero copyright assignments; contributors keep copyright in their original work. Every commit must carry a real natural-person sign-off under [Developer Certificate of Origin v1.1](https://developercertificate.org/) added via `git commit -s`:

```text
Signed-off-by: Real Name <human@example.com>
```

Disposable aliases, shared mailboxes such as `team@...` or `ops@...`, and `*[bot]` accounts must not sign DCO trailers. Bug and regression fixes also carry `Fixes: <12-char-sha> ("<subject>")` and `Closes: #<issue>`.

When an external contributor submits a sound design, root-cause diagnosis, or draft patch, maintainers guide it to merge or add a clear follow-up commit on top. Always keep the contributor's Git `Author` or human `Co-Authored-By:` / `Reported-by:` credit intact. Never close a valid external PR just to rewrite the same fix under your own name, and credit code, bug-report, and review contributors in release notes. Never add someone's `Reviewed-by:` or `Tested-by:` without their explicit consent. Maintainers enable GitHub `2FA`, register an SSH `ssh-ed25519` / `sk-ssh-ed25519@openssh.com` or OpenPGP `Ed25519` / `RSA-4096` public key, and cryptographically sign every official `v1.0.0+` and `-rc` release tag. See [`https://doc.0x00.community/maintainers/`](https://doc.0x00.community/maintainers/) §2.

## §3 AI Drafts, Clean-Room Provenance & Comprehension

You may draft code or explore fixes locally with AI tools, static analyzers, or editor plugins, while a real person remains accountable for every line. AI tools hold no legal personhood and are never credited as authors. Our `Co-Authored-By:` ban applies only to AI models, vendors, and bots while protecting human co-authors under §2. Never put `Co-Authored-By:` lines naming `Claude`, `Anthropic`, `Copilot`, `Cursor`, `Gemini`, `ChatGPT`, `GPT`, `OpenAI`, `Codex`, `Devin`, `Windsurf`, `Aider`, `Qwen`, `DeepSeek`, `Llama`, `Mistral`, or `*[bot]`, and never include machine emails or `"Generated with ..."` banners.

Never pass `GPL-3.0`, `AGPL-3.0`, `SSPL`, or closed-source code through an AI tool to rewrite it for DCO submission. Zero `GPL-3.0` or `AGPL-3.0` code or dependencies may enter base engines, runtimes, compilers, libraries, or SDKs, and non-OSI licenses (`SSPL`, `BSL`, `Elastic License`, `Commons Clause`) are banned organization-wide under [`https://doc.0x00.community/licensing/`](https://doc.0x00.community/licensing/). Write external integrations clean-room from public specifications. When an AST tool, FFI generator, or script produces mechanical edits, record the exact tool name, version, and command in the commit body for byte-for-byte reproduction.

Whoever submits code must understand every line, invariant, and error path in it. Reviewers may ask how any part of a submission works; if you cannot explain your own code clearly, the Maintainer closes the PR even when CI is green. Failing comprehension twice in a row pauses repository interaction on that account.

## §4 Track-Aware Patch Size & Bisectable History

Keep changes small enough for a reviewer to read in full. Versioned package lockfiles and `.gitattributes` `linguist-generated=true` snapshots are excluded from line counts. `0x00 PR Guard` measures **`<= 500` core production lines** and **`<= 1,200` total lines** including tests, benchmarks, and docs:

| Repository Stage | Detection in `0x00 PR Guard` | Behavior Above `500` Production / `1,200` Total Lines |
| --- | --- | --- |
| **`EXP` `0.x` Experimental** | No root `CHARTER.md` or `track: EXP` | Emits a CI `::warning::` notice without locking merge; human reviewers merge only if they can read every line in full, and send unreadable bulk dumps back to split. |
| **`REC` `1.0+` Contract** | Root `CHARTER.md` present or `track: REC` | Hard-blocks (`exit 1`); split into stacked PRs, or attach a Committee-granted `rfc-bulk-approved` label citing an approved `/forum/rfcs` URL for zero-behavior migrations, conformance syncs, or initial scaffolding. |

Split larger features into a linear stack of bisectable PRs: first data structures and schemas, second core algorithm, third call-site wiring, and fourth integration tests and docs. Keep file moves and formatting passes in separate commits from logic changes. Rebase onto the target branch with `git rebase`; merge commits, reverse `git merge main` commits, and force-pushes to `main` or `1.x` branches are forbidden. Every commit must build and pass tests on its own for `git bisect`. Format commit messages in English with a `<= 72`-char imperative subject (`subsystem: concise verb phrase`), a `~72`-column root-cause body, and trailers ending in `Signed-off-by:`.

## §5 Engineering, Comment, Protocol & Release Baselines

| Domain & Chapter | Required Baseline |
| --- | --- |
| **Code, Comments & Binary vs. Wire Rules** ([`/coding-standards/`](https://doc.0x00.community/coding-standards/)) | Flat control flow within `3` indent levels, explicit RAII or `defer` teardown, zero hidden mutable globals, zero unbounded hot-path allocations, and explicit error returns without aborting on bad inputs. Never write redundant comments that restate code; document `unsafe` preconditions, memory/thread proofs, and lock orders uniformly in either adjacent `SAFETY` comments or `docs/code/` per repository policy. Projects pick C, C++, Rust, Zig, TypeScript, or other domain-fit languages and enforce per-language safety. Raw binary C ABI structs, shared-memory rings, and hardware command blocks use fixed-width 8/16/32/64-bit integers with explicit `_pad`, static size assertions, and zeroed reserved bits (`EINVAL` if non-zero); textual or self-describing wire protocols such as JSON-RPC or HTTP use an explicit version field and strict runtime schema validation. Include `N >= 20` benchmarks on speed claims and audit new dependencies. |
| **Builds, Tests & Regressions** ([`/testing/`](https://doc.0x00.community/testing/), [`/documentation-guide/`](https://doc.0x00.community/documentation-guide/)) | Optional compile-time features stay strictly additive and build with zero warnings under warnings-as-errors flags. Never weaken upstream conformance suites, run `fail-nth` fault injection plus ASan, UBSan, TSan, leak checks, and fuzzing on risk paths, avoid unstructured stdout prints on hot paths, update reference docs in the same commit, and revert `1.0+` regressions within `48h` (P0) or `7d` (P1). |
| **Supply Chain & Releases** ([`/maintainers/`](https://doc.0x00.community/maintainers/)) | Never commit `.so`, `.dll`, `.dylib`, `.a`, `.lib`, `.o`, `.node`, `.exe`, `.bin` binaries, closed firmware, or `.tar.*`, `.gz`, `.xz`, `.zst`, `.zip` binary archives into Git. Official `1.0+` packages ship from team-owned accounts and build automatically from public CI on verified signed tags with a mandatory `SHA-256` checksum manifest; build provenance and SPDX `SBOM`s are recommended progressive hardening for high-security core repositories. |

## §6 Track-Specific Review & Pre-PR Local Check

Direct pushes to `main` are disabled across all repositories. External and non-maintainer PRs on both `0.x` and `1.0+` repositories always require line-by-line review and `Approved` sign-off from a human Maintainer of that repository before merge. On a **`0.x` `EXP` solo repository** with no second maintainer yet, the Project Lead still opens a PR for their own changes so `0x00 PR Guard` and CI run on the record. Once checks are green, the solo lead may merge. Graduating to **`1.0.0` (`REC`)** requires at least **2 independent active maintainers** in root `MAINTAINERS`. On `1.0+`, nobody including the founding author may self-approve or self-merge, and every PR requires at least 1 non-author human Maintainer's `Approved` review. If the sole co-maintainer declines to review after a 7-day route deadlock inside `CHARTER.md`, a domain-qualified Committee member may perform a pure code-quality and safety review under [`GOVERNANCE.md`](./GOVERNANCE.md) §5:

```sh
git log --merges --oneline origin/main..HEAD | grep . && { echo "FAIL: merge commits"; exit 1; } || true
git log --format='%H %s%n%b---' origin/main..HEAD \
  | awk -v RS='---\n' 'NF && !/Signed-off-by: [^<\n]+ <[^>\s]+@[^>\s]+>/{print "FAIL: missing DCO:\n" $0; bad=1} END{exit bad}'
! git log --format='%B' origin/main..HEAD \
  | grep -iE 'Co-Authored-By:.*(Claude|Anthropic|OpenAI|ChatGPT|GPT|Gemini|Copilot|Cursor|Codex|Devin|Windsurf|Aider|Qwen|DeepSeek|Llama|Mistral|\[bot\])|Generated (with|by) (Claude|Copilot|ChatGPT|Gemini|Cursor|Codex|AI)'
git diff --numstat origin/main...HEAD -- . ':!*lock*' ':!*.lock' \
  | awk '$1=="-"{next} {n=$1+$2; p=$3; t+=n; if(p~/(^|\/)(docs?|tests?|__tests__|benches|bench|benchmarks|examples|fixtures|testdata)\//||p~/\.(md|mdx|txt)$/||p~/(\.test\.|\.spec\.|_test\.|_bench\.)/||p~/(^|\/)(CITATION\.cff|MAINTAINERS|LICENSE.*)$/) a+=n; else c+=n} END{printf "Prod: %d/500 | Total: %d/1200\n",c,t; if(c>500||t>1200){print "NOTE: over 500/1200 (warn on 0.x EXP, blocked on 1.0+ REC)"; exit 1}}'
! git diff --name-only --diff-filter=AM origin/main...HEAD \
  | grep -iE '\.(so|dll|dylib|a|lib|o|node|pyc|class|jar|exe|bin|tar|gz|xz|zst|bz2|zip|7z)$'
```
