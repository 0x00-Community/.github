# Contributing to 0x00 Community

> **Specification ID:** `0x00-SPEC-CONTRIB-1.0` · **Full Chapter:** [`https://doc.0x00.community/contributing/`](https://doc.0x00.community/contributing/)

Build cleanly and run tests locally before opening a pull request across [`0x00-Community`](https://github.com/0x00-Community). A real person signs DCO on every commit, stands behind every line, and keeps diffs small enough for a reviewer to read from top to bottom.

## §1 When to File an RFC & Working Languages

| Class | What Falls Here | Where to Start | Required Before Merge |
| --- | --- | --- | --- |
| **Class A Architecture, Breaking & Governance** | Admitting a top-level project, extracted module, or `[App]` repository; admitting or removing an outside developer sub-community; confirming an incubation grant; `EXP -> REC` `1.0.0` graduation; breaking a `1.0.0+` `Stable` interface; cross-repo protocol changes; `rfc-bulk-approved` large-PR waivers on `1.0+` repos; covenant, brand, revocation, or Committee removal motions. | Forum RFC at [`https://0x00.community/forum/rfcs`](https://0x00.community/forum/rfcs) using [`RFC_TEMPLATE.md`](./RFC_TEMPLATE.md) | 7-day `FCP`, or `14` days for covenant, brand, revocation, sub-community removal, or member removal motions, plus a reasoned Committee vote under [`GOVERNANCE.md`](./GOVERNANCE.md) §2. Unapproved Class A PRs close as `needs-rfc`. |
| **Class B Compatible & Incremental** | Bug and regression fixes; post-embargo security patches; compatible additions inside `CHARTER.md` or `0.x` iteration; benchmarked speedups; tests, CI, and docs. | GitHub Issue and Pull Request on target repository | Stage-aware `500 / 1,200`-line check, green CI, and §6 maintainer review. |

Source code, repo docs, `README.md`, `CHARTER.md`, `MAINTAINERS`, `TODO.md`, Git commit messages, and Class A RFCs entering `FCP` are written in English. English is preferred in GitHub Issues and PR reviews. Chinese bug reports and technical comments with full reproduction details are accepted and handled normally, and maintainers write final commit messages and repo docs in English. CLI scripts, MCP clients, and access tokens stay read-only on `/forum/rfcs`, and wide cosmetic noise PRs are closed.

## §2 DCO Sign-Off, Keeping Credit & Signed Tags

`0x00` uses no Contributor License Agreement (`CLA`) and asks for no copyright assignment; contributors keep copyright in their own code. Every commit carries a real person's sign-off under [Developer Certificate of Origin v1.1](https://developercertificate.org/) via `git commit -s`:

```text
Signed-off-by: Real Name <human@example.com>
```

Throwaway aliases, shared mailboxes such as `team@...` or `ops@...`, and `*[bot]` accounts cannot sign DCO trailers. Bug and regression fixes also carry `Fixes: <12-char-sha> ("<subject>")` and `Closes: #<issue>`.

When an outside contributor sends a sound design, root-cause diagnosis, or draft patch, maintainers help polish it to merge or add a small follow-up commit on top. Keep the contributor's Git `Author` or human `Co-Authored-By:` and `Reported-by:` lines intact. Do not close a valid external PR just to rewrite the same fix under your own name, and thank code, bug-report, and review contributors in release notes. Do not add someone's `Reviewed-by:` or `Tested-by:` without their permission. Maintainers turn on GitHub `2FA`, register an SSH `ssh-ed25519` / `sk-ssh-ed25519@openssh.com` or OpenPGP `Ed25519` / `RSA-4096` public key, and sign every official `v1.0.0+` and `-rc` release tag. See [`https://doc.0x00.community/maintainers/`](https://doc.0x00.community/maintainers/) §2.

## §3 Using AI for Drafts & Understanding Your Code

Local AI tools, static analyzers, and editor plugins are fine for drafting code or hunting down bugs, while a real person takes responsibility for every line. AI has no legal standing and is not listed as an author. Our `Co-Authored-By:` ban applies only to AI models, vendors, and bots while keeping human co-author credit intact under §2. Do not add `Co-Authored-By:` lines for `Claude`, `Anthropic`, `Copilot`, `Cursor`, `Gemini`, `ChatGPT`, `GPT`, `OpenAI`, `Codex`, `Devin`, `Windsurf`, `Aider`, `Qwen`, `DeepSeek`, `Llama`, `Mistral`, or `*[bot]`. Leave out machine emails and `"Generated with ..."` footers too.

Do not pass `GPL-3.0`, `AGPL-3.0`, `SSPL`, or proprietary code through an AI tool to reword it for DCO submission. Base engines, runtimes, compilers, libraries, and SDKs take in no `GPL-3.0` or `AGPL-3.0` code or dependencies, and non-OSI licenses (`SSPL`, `BSL`, `Elastic License`, `Commons Clause`) are excluded across the organization under [`https://doc.0x00.community/licensing/`](https://doc.0x00.community/licensing/). Write external integrations independently from public specs. When an AST tool, FFI generator, or script makes bulk edits, note the tool name, version, and command in the commit message so reviewers can rerun it.

Understand every line, invariant, and error path in code you submit. If a reviewer asks how your patch works and you cannot explain it, the Maintainer closes the PR even when CI passes. Sending uncomprehended code twice in a row pauses your account on that repository.

## §4 Keeping Patches Small & Linear History

Keep diffs small enough for a reviewer to read in one sitting. Tracked lockfiles and `.gitattributes` `linguist-generated=true` files do not count toward review size. `0x00 PR Guard` checks **`<= 500` core production lines** and **`<= 1,200` total lines** across code, tests, benchmarks, and docs:

| Repo Stage | How `0x00 PR Guard` Tells | Above `500` Production / `1,200` Total Lines |
| --- | --- | --- |
| **`EXP` `0.x` Experimental** | No root `CHARTER.md`, or `track: EXP` | Prints a CI `::warning::` notice without blocking merge; human reviewers merge only diffs they can read in full and ask to split oversized drops. |
| **`REC` `1.0+` Contract** | Root `CHARTER.md` present, or `track: REC` | Fails the check (`exit 1`); split into stacked PRs, or attach a Committee `rfc-bulk-approved` label with a `/forum/rfcs` link for mechanical migrations, test syncs, or initial scaffolding. |

Break larger features into four small stacked PRs: data types and formats first, core logic second, call-site wiring third, and integration tests and docs fourth. Separate file moves and formatting passes from logic changes. Put your branch cleanly on top of the target branch with `git rebase`. Merge commits, reverse `git merge main` commits, and force-pushes to `main` or `1.x` branches are not accepted. Each commit should build and pass tests on its own for `git bisect`. Format commit messages in English with a `<= 72`-char imperative subject (`subsystem: concise verb phrase`), a `~72`-column body, and trailers ending in `Signed-off-by:`.

## §5 Code, Testing & Release Rules

| Area & Chapter | Core Expectations |
| --- | --- |
| **Code, Comments & Binary vs. Wire Rules** ([`/coding-standards/`](https://doc.0x00.community/coding-standards/)) | Flat control flow within `3` indent levels, deterministic RAII or `defer` cleanup, no hidden mutable globals, no unbounded hot-path allocations, and explicit error returns instead of crashing on bad inputs. Skip filler comments that restate code; record `unsafe` preconditions, memory/thread reasoning, and lock orders consistently in either inline `SAFETY` comments or `docs/code/` per repo choice. Projects choose C, C++, Rust, Zig, TypeScript, or another suitable language and hold their language safety line. Raw binary C ABI structs, shared-memory rings, and hardware command blocks use fixed-width 8/16/32/64-bit integers with explicit `_pad`, static size checks, and zeroed reserved bits (`EINVAL` if non-zero); text or self-describing wire protocols such as JSON-RPC or HTTP use an explicit version field and runtime schema checks. Include `N >= 20` benchmarks on speed claims and check new dependencies. |
| **Builds, Tests & Regressions** ([`/testing/`](https://doc.0x00.community/testing/), [`/documentation-guide/`](https://doc.0x00.community/documentation-guide/)) | Optional compile-time feature flags only add capabilities and build cleanly with warnings treated as errors. Keep upstream conformance assertions intact, run `fail-nth` fault injection plus ASan, UBSan, TSan, leak checks, and fuzzing on tricky paths, keep ad-hoc stdout prints out of hot paths, update reference docs in the same commit, and revert `1.0+` regressions within `48h` (P0) or `7d` (P1). |
| **Supply Chain & Releases** ([`/maintainers/`](https://doc.0x00.community/maintainers/)) | Do not check `.so`, `.dll`, `.dylib`, `.a`, `.lib`, `.o`, `.node`, `.exe`, or `.bin` binaries, closed firmware, or `.tar.*`, `.gz`, `.xz`, `.zst`, or `.zip` binary test archives into Git. Official `1.0+` packages ship from shared team accounts and build automatically on public CI from verified signed tags with a `SHA-256` checksum list; build provenance and SPDX `SBOM` files are recommended extras for core repos. |

## §6 Who Reviews Code & Local Pre-PR Check

Direct pushes to `main` are turned off across all repositories. Outside and non-maintainer PRs on both `0.x` and `1.0+` repos get line-by-line review and `Approved` sign-off from a human Maintainer before merge. On a **`0.x` `EXP` solo repo** without a second maintainer yet, the Project Lead still opens a PR so `0x00 PR Guard` and CI run on the record, and may merge once checks pass. Moving up to **`1.0.0` (`REC`)** requires at least **2 independent active maintainers** in root `MAINTAINERS`. On `1.0+`, nobody including the founding author approves or merges their own PR; every PR takes at least 1 non-author human Maintainer's `Approved` review. If a sole co-maintainer declines to review after a 7-day technical disagreement inside `CHARTER.md`, a domain-qualified Committee member may complete a code-quality and safety check under [`GOVERNANCE.md`](./GOVERNANCE.md) §5:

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
