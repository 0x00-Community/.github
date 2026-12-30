# Contributing to 0x00 Community

> **Specification ID:** `0x00-SPEC-CONTRIB-1.0` · **Full Handbook:** [`https://doc.0x00.community/contributing/`](https://doc.0x00.community/contributing/)

This guide defines change routing, human DCO sign-off, commit signatures, zero AI co-authorship, `500 / 1,200`-line patch limits, technical baselines, and pre-PR checks across [`0x00-Community`](https://github.com/0x00-Community). Every pull request runs through `0x00 PR Guard` and non-author human cross-review. Public repositories use English as their sole normative working language.

## §1 Class A vs. Class B Change Routing

Check which track applies before writing code or opening a pull request:

| Class | Covered Changes | Entry Point | Required Gate |
| --- | --- | --- | --- |
| **Class A Architectural, Breaking & Governance** | New or transferred repository; `EXP -> REC` `1.0.0` graduation; breaking changes to `1.0.0+` `Stable` APIs, ABIs, wire protocols, CLI flags, or disk formats; new top-level syscalls or host capabilities; cross-repo contract changes; `rfc-bulk-approved` waivers; charter amendments. | Forum RFC at [`https://0x00.community/forum/rfcs`](https://0x00.community/forum/rfcs) using [`RFC_TEMPLATE.md`](./RFC_TEMPLATE.md) | 7-day `FCP` (14 days for charter amendments) and Technical Committee approval under [`GOVERNANCE.md`](./GOVERNANCE.md) §5. Unapproved Class A PRs close as `needs-rfc`. |
| **Class B Incremental & Non-Breaking** | Bug and regression fixes; post-embargo security patches; backward-compatible features within `CHARTER.md`; benchmarked optimizations; tests, CI, and English docs. | GitHub Issue and Pull Request on target repository | `<= 500` production lines, `<= 1,200` total lines, green CI, and non-author human Maintainer approval. |

Note that CLI scripts, MCP clients, and agent tokens have read-only access on `/forum/rfcs`; a GitHub-verified human must file, comment on, and vote on RFCs in a web browser.

## §2 Natural-Person DCO 1.1, Trailers & Cryptographic Signing

`0x00` requires zero Contributor License Agreements (`CLA`) and zero copyright assignments; contributors keep copyright in their original work. Every commit must carry a real natural-person sign-off under [Developer Certificate of Origin v1.1](https://developercertificate.org/) added with `git commit -s`:

```text
Signed-off-by: Real Name <human@example.com>
```

Disposable aliases, shared mailboxes (`team@...`, `ops@...`), and `*[bot]` accounts cannot sign DCO trailers. Bug and regression fixes also carry `Fixes: <12-char-sha> ("<original subject>")` and `Closes: #<issue>`. Never add another person's `Reviewed-by:`, `Acked-by:`, or `Tested-by:` trailer without their explicit consent on the review thread.

Every maintainer merge commit and every official `v1.0.0+` or `-rc` release tag must carry an SSH (`ssh-ed25519` or hardware `sk-ssh-ed25519@openssh.com`) or OpenPGP (`Ed25519` / `RSA-4096`) cryptographic signature backed by hardware tokens or full-disk-encrypted personal machines. Contributors are strongly encouraged to enable Git commit signing and GitHub Vigilant Mode as detailed in [`https://doc.0x00.community/git-and-signing/`](https://doc.0x00.community/git-and-signing/).

## §3 Zero AI Co-Authorship, Clean-Room Provenance & Comprehension

You may use local language models, static analyzers, or editor tools privately while drafting or debugging. Before committing, you must read, understand, and verify every line yourself and take full personal accountability for it. Software tools hold no legal personhood or copyright standing.

Never put `Co-Authored-By:` lines naming AI models, vendors, or coding agents in commits, PR descriptions, or source files. That ban covers `Claude`, `Anthropic`, `Copilot`, `Cursor`, `Gemini`, `ChatGPT`, `GPT`, `OpenAI`, `Codex`, `Devin`, `Windsurf`, `Aider`, `Qwen`, `DeepSeek`, `Llama`, `Mistral`, and `*[bot]`. Machine email domains and `"Generated with ..."` banners are banned as well. Never pass `GPL-3.0`, `AGPL-3.0`, `SSPL`, or closed-source code through an AI tool or transpiler to rewrite it for DCO submission. Build external integrations clean-room from public specifications.

When an AST refactoring tool, FFI binding generator, or batch script produces a mechanical diff, record the exact tool name, version, and command in the commit body so reviewers can reproduce the output byte for byte. Reviewers may ask you to explain any state transition, memory or lock invariant, or error path in your PR. If you cannot explain your own patch clearly and accurately, the Maintainer may close the PR even when CI is green.

## §4 Patch Size Limits, Stacked PRs & Bisectable Linear History

Versioned package lockfiles and files marked `linguist-generated=true` in `.gitattributes` are excluded from line caps. Every pull request must stay within two net changed-line limits (`additions + deletions`):

| Gate Tier | Counted Paths | Hard Net Limit |
| --- | --- | --- |
| **Core Production Code** | Source files, build scripts, wire schemas, and runtime configs outside test, benchmark, and doc paths | `<= 500` lines |
| **Total Pull Request Diff** | Core production code plus all tests, benchmarks, examples, and documentation files | `<= 1,200` lines |

Split larger features into a linear stack of bisectable PRs: (1) data structures and wire schemas, (2) core algorithm or state machine, (3) call-site wiring and dead-path removal, and (4) integration tests, benchmarks, and docs. Keep file moves, renames, and formatting passes in separate commits from behavior changes. Rebase onto the target branch with `git rebase`; merge commits, reverse `git merge main` commits, and force-pushes to public `main` or `1.x` branches are forbidden.

Every commit in a multi-commit PR must compile, typecheck, and pass tests on its own so `git bisect` never lands on a broken build. Only a Core Team member may attach `rfc-bulk-approved` paired with a canonical Forum RFC URL, and only for zero-behavior machine migrations, upstream conformance syncs, or approved initial repository scaffolding.

Format commit messages in three blocks separated by blank lines. Line 1 is a `<= 72`-character imperative subject (`subsystem: concise verb phrase`). The body wraps near 72 columns to explain the root cause, broken invariant, trade-offs, and required benchmark numbers. The final block holds trailers ending in `Signed-off-by:`.

## §5 Coding, Safety, Concurrency, Build & Testing Baselines

Patches across `0x00-Community` must clear six systems engineering bars detailed on `doc.0x00.community`:

| Domain & Specification | Required Engineering Baseline |
| --- | --- |
| **Coding Style & Benchmarks** ([`/coding-standards/`](https://doc.0x00.community/coding-standards/)) | Flat control flow (`<= 3` indent levels), explicit RAII or `defer` ownership, zero hidden mutable globals, zero unbounded hot-path heap allocations, explicit error status or typed error returns, `N >= 20` hardware benchmarks (`P50`, `P99`, throughput, RSS) on speed claims, and a five-point audit on new dependencies. |
| **Multi-Language Safety Rules** ([`/language-rules/`](https://doc.0x00.community/language-rules/)) | Projects choose C, C++, Rust, Zig, TypeScript, or other domain-fit languages and pin compiler floors. C/C++ bans unbounded string calls, `VLA`s, strict-aliasing casts, and unchecked signed overflow. Rust isolates `unsafe` with documented invariants and returns errors instead of panicking in libraries/daemons; Zig passes explicit allocators; TypeScript validates `unknown` external payloads at runtime. |
| **Concurrency & ABI Contracts** ([`/concurrency/`](https://doc.0x00.community/concurrency/), [`/abi-contracts/`](https://doc.0x00.community/abi-contracts/)) | Explicit `acquire`/`release` pairs, documented multi-lock `DAG` hierarchies, zero blocking mutexes held across async suspension points, and zero `volatile` thread sync. Cross-boundary binary structs use fixed-width 8/16/32/64-bit integers with explicit padding and static size/offset assertions, verify version and zeroed reserved bits at entry (`EINVAL` if non-zero), pass scoped handles instead of raw paths, and use `CLOCK_MONOTONIC` deadlines. |
| **Additive Zero-Warning Builds** ([`/build-and-toolchains/`](https://doc.0x00.community/build-and-toolchains/)) | Compile-time optional feature switches stay strictly additive. Minimal, default, and full-feature configurations all build with zero warnings under warnings-as-errors flags (such as C/C++ `-Wall -Wextra -Werror`, TypeScript strict checks, and Zig/Rust `-D warnings`). Public contract and internal invariant edits update reference docs and `docs/code/` in the same commit ([`/documentation-guide/`](https://doc.0x00.community/documentation-guide/)). |
| **Zero Opaque Binaries in Git** ([`/releases/`](https://doc.0x00.community/releases/)) | Never commit precompiled libraries or executables (`.so`, `.dll`, `.dylib`, `.a`, `.lib`, `.o`, `.node`, `.exe`, `.bin`), closed firmware blobs, or binary archive fixtures (`.tar.*`, `.gz`, `.xz`, `.zst`, `.zip`). Build malformed test inputs from plain-text hex or scripts; ship official packages across system archives, containers, `npm`, `crates.io`, or mirrors only from public OIDC CI on signed tags with `SHA-256`, provenance, and SPDX `SBOM`s. |
| **Testing & Revert-First SLAs** ([`/testing/`](https://doc.0x00.community/testing/), [`/regressions/`](https://doc.0x00.community/regressions/)) | Never weaken external conformance suites; run `fail-nth` fault injection plus ASan, UBSan, TSan, leak checks, and fuzzing corpora on risk code; avoid unstructured stdout debug prints on production hot paths. `1.0.0+` `Stable` regressions follow revert-first timers (`48h` P0 / `7d` P1). |

## §6 Human Cross-Review & Sixteen-Point Pre-PR Check

Every PR requires green CI plus at least 1 `Approved` review from a non-author human Maintainer (or a designated Core Team reviewer on single-maintainer repositories). Maintainers close PRs right away if they fail to build, omit benchmark evidence, swallow errors, add unaudited dependencies, check in binary blobs, pad diffs with trivial noise churn, or fail code comprehension checks.

Verify all sixteen checks locally before opening or updating a pull request:

1. Scope fits Class B or cites an `Accepted` Forum RFC URL, and respects active `-rc` freezes.
2. Branch is rebased onto `main` with zero merge commits and zero back-merges.
3. Every individual commit builds and passes tests on its own for `git bisect`.
4. File moves and renames sit in separate commits from logic changes; tool-generated diffs cite exact commands.
5. Commit message has a `<= 72`-char imperative subject, a root-cause body, and `Fixes:` on bug fixes.
6. Performance patches include hardware specs plus `P50`, `P99`, throughput, and memory numbers.
7. Every commit carries a real human DCO `Signed-off-by:` trailer (and cryptographic signature where configured).
8. Zero AI attribution appears anywhere, and all code has clean-room provenance.
9. Net diff stays `<= 500` production lines and `<= 1,200` total non-lockfile lines.
10. Control flow is flat, lifetimes are explicit, per-language memory safety invariants hold, library/daemon paths return explicit errors instead of aborting on bad input or allocation failure, and external buffer sizes check upper bounds first.
11. Lock and atomic memory orders are documented, zero blocking mutexes cross async suspension points, and zero `volatile` calls do thread sync.
12. Cross-boundary binary structs use fixed-width integers with explicit padding, check version and zeroed reserved bits at entry, pass scoped handles, and use `CLOCK_MONOTONIC` deadlines.
13. Minimal, default, and full optional feature configurations build with zero warnings under warnings-as-errors flags.
14. Public contract and internal invariant updates include same-commit reference docs and `docs/code/` notes.
15. New dependencies include the five-point audit, and zero opaque binaries or archive blobs are checked in.
16. Regression tests, `fail-nth` fault injection, and ASan, UBSan, TSan, leak, or fuzz checks pass, `git diff --stat` is clean, and the repository's CI formatter, linter, and test commands pass locally.

Run the language-neutral Git history checks below alongside your repository's CI formatter, static-check, and test commands:

```sh
git log --merges --oneline origin/main..HEAD | grep . && { echo "FAIL: merge commits"; exit 1; } || true
git log --format='%H %s%n%b---' origin/main..HEAD \
  | awk -v RS='---\n' 'NF && !/Signed-off-by: [^<\n]+ <[^>\s]+@[^>\s]+>/{print "FAIL: missing DCO:\n" $0; bad=1} END{exit bad}'
! git log --format='%B' origin/main..HEAD \
  | grep -iE 'Co-Authored-By:.*(Claude|Anthropic|OpenAI|ChatGPT|GPT|Gemini|Copilot|Cursor|Codex|Devin|Windsurf|Aider|Qwen|DeepSeek|Llama|Mistral|\[bot\])|Generated (with|by) (Claude|Copilot|ChatGPT|Gemini|Cursor|Codex|AI)'
git diff --numstat origin/main...HEAD -- . ':!*lock*' ':!*.lock' \
  | awk '$1=="-"{next} {n=$1+$2; p=$3; t+=n; if(p~/(^|\/)(docs?|tests?|__tests__|benches|bench|benchmarks|examples|fixtures|testdata)\//||p~/\.(md|mdx|txt)$/||p~/(\.test\.|\.spec\.|_test\.|_bench\.)/||p~/(^|\/)(CITATION\.cff|MAINTAINERS|LICENSE.*)$/) a+=n; else c+=n} END{printf "Prod: %d/500 | Total: %d/1200\n",c,t; if(c>500||t>1200){print "FAIL: exceeds 500/1200 limit"; exit 1}}'
! git diff --name-only --diff-filter=AM origin/main...HEAD \
  | grep -iE '\.(so|dll|dylib|a|lib|o|node|pyc|class|jar|exe|bin|tar|gz|xz|zst|bz2|zip|7z)$'
```
