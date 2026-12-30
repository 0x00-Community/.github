# Security Vulnerability Policy

> **Specification ID:** `0x00-SPEC-SEC-1.0` · **Full Chapter:** [`https://doc.0x00.community/security/`](https://doc.0x00.community/security/)

This policy defines security trust boundaries, private reporting channels, response timers, coordinated embargoes, and safe-harbor rules across [`0x00-Community`](https://github.com/0x00-Community) repositories and `0x00.community` sites.

## §1 Scope, Hostile Boundaries & Non-Vulnerabilities

This policy covers every official repository under `0x00-Community`: compilers, language runtimes, garbage collectors, drivers, core libraries, and developer toolchains. It also covers `0x00.community`, `doc.0x00.community`, and `@0x00-community/forum-cli`.

Our systems treat four external input sources as hostile. Those sources are loaded source code, bytecode, and shaders, serialized caches and data files, network and cross-process wire packets, and peripheral or driver interface inputs. JIT loaders enforce strict `W^X` page permissions, boundary lengths use overflow-checked arithmetic, and cross-isolate calls pass scoped directory descriptors or capability handles instead of raw paths.

| Finding Class | Concrete Example | Routing Channel |
| --- | --- | --- |
| **Privilege or Sandbox Escape** | Capability handle forgery, VM or isolate breakout, or unauthorized host syscall or file access. | Private report under §2 |
| **Cross-Boundary Memory Corruption** | Out-of-bounds write, use-after-free, type confusion, or JIT miscompilation reachable from untrusted input. | Private report under §2 |
| **Auth, Session or Supply-Chain Flaw** | OAuth or session takeover, CSRF/XSS on `0x00.community`, token escalation, or release-signature bypass. | Private report under §2 |
| **Remote or Cross-Isolate DoS** | Single-packet or unprivileged-guest daemon crash, deadlock, or unbounded host OOM across an isolation boundary. | Private report under §2 |
| **Non-Vulnerability Engineering Bug** | Offline CLI exits on malformed local dev files, caller violations of documented low-level API preconditions, debug-only bypass flags, or `[Experimental]` `0.x` assertions with zero isolation claim. | Public GitHub Issue per [`https://doc.0x00.community/testing/`](https://doc.0x00.community/testing/) §3 |

## §2 Private Reporting Channels

Never disclose unpatched security vulnerabilities, exploit payloads, or reproduction steps in public GitHub Issues, public Pull Requests, Forum posts, chat channels, or social media before the coordinated patch ships.

Use GitHub Private Vulnerability Reporting first for code repositories. Open the affected repository under [`0x00-Community`](https://github.com/0x00-Community), select the **Security** tab, and click **Report a vulnerability** to start an isolated private advisory workspace. Email `security@0x00.community` for cross-repository bugs, signed-out `0x00.community` web bugs, or routing questions. Signed-in members reporting `0x00.community` web or API flaws may also open a private ticket at [`https://0x00.community/forum/tickets/new`](https://0x00.community/forum/tickets/new) visible only to the reporter and security administrators.

## §3 Five-Item Report & Invalid CVE Rebuttal

Include five concrete items so our security team can triage within 48 hours:

| Report Item | Required Engineering Detail |
| --- | --- |
| **1. Affected Target & Revision** | Repository name or `0x00.community` endpoint, branch, signed tag, and 12+ character Git commit hash. |
| **2. Environment & Build Flags** | Host OS, kernel version, target architecture `x86_64` / `aarch64` / `riscv64`, compiler version, and runtime flags. |
| **3. Crossed Trust Boundary** | Exact isolation boundary breached, initial attacker permissions or input control, and resulting capability gained. |
| **4. Minimal Runnable PoC** | Self-contained reproduction script, hex input, or HTTP trace paired with raw `ASan`, `UBSan`, or crash backtraces. |
| **5. Impact Assessment** | Estimated blast radius and any broken invariant already identified. |

Raw automated scanner dumps without a runnable exploit path close without action. If a third party skips §2 coordination and files an unverified or inflated CVE for a non-boundary defect, we classify the issue independently. We publish a technical rebuttal and request `Disputed` or `Rejected` status from the numbering authority.

## §4 Response Timers, 90-Day Embargoes & Advisories

| Stage | Target Window | Security Team & Maintainer Action |
| --- | --- | --- |
| **1. Receipt Acknowledgment** | Within 48 hours | Confirm receipt, assign a security coordinator, and open a private advisory thread. |
| **2. Reproduction & Triage** | Within 7 calendar days | Reproduce the PoC, assess severity and affected `1.x` branches, and set a release date. |
| **3. Coordinated Embargo** | 14 to 90 calendar days | Web and CLI fixes target 14 days; multi-branch runtime or driver fixes stay within 90 days unless extended by mutual agreement. |

Some flaws involve CPU speculative-execution side channels or GPU, accelerator, firmware, and DMA bugs across OS and silicon vendors. For those cases, the Committee may match an industry multi-party embargo date beyond 90 days. Fixes are built in private GitHub Security Advisory forks, verified with the reporter, and shipped via signed public CI releases and `1.x` backports under [`https://doc.0x00.community/maintainers/`](https://doc.0x00.community/maintainers/) §3–§4. We then publish a GitHub Security Advisory with a CVE ID and reporter credit unless anonymity is requested.

## §5 Good-Faith Research Safe Harbor

`0x00 Community` brings zero legal claims and zero account penalties against good-faith security research within four bounds. Test against your own accounts, tokens, and local builds whenever possible. Never read, alter, or export another member's private data; stop at once and report under §2 if encountered by mistake. Never run volumetric denial-of-service attacks or high-rate live scanners, and never attempt credential fraud or staff impersonation. Honor the §4 embargo window until patched releases publish, and report flaws in upstream cloud hosts such as Cloudflare or GitHub directly to those vendors.
