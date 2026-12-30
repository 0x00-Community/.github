# Security Vulnerability Policy

> **Specification ID:** `0x00-SPEC-SEC-1.0` · **Full Chapter:** [`https://doc.0x00.community/security/`](https://doc.0x00.community/security/)

Report unpatched bugs that cross a security boundary privately across [`0x00-Community`](https://github.com/0x00-Community) repositories and `0x00.community` sites so we can ship a fix before details go public. Good-faith security testing within §5 is protected under our safe harbor.

## §1 What Counts as a Security Flaw

Official repositories under `0x00-Community` fall under these rules across compilers, language runtimes, garbage collectors, drivers, core libraries, and developer toolchains. `0x00.community`, `doc.0x00.community`, and `@0x00-community/forum-cli` are covered as well.

Our low-level components treat four kinds of outside data as untrusted. These are loaded source code, bytecode, and shaders, along with serialized caches and saved data files. Network and cross-process wire packets are untrusted too, as are peripheral DMA rings and unprivileged guest instances. JIT loaders keep writable and executable pages separate (`W^X`), size math checks for integer overflow, and cross-boundary calls pass scoped directory descriptors or capability handles instead of raw paths.

| Category | Example | Where to Report |
| --- | --- | --- |
| **Privilege or Sandbox Escape** | Forged capability handles, VM or isolate breakouts, or unauthorized host syscalls or file access. | Private report under §2 |
| **Cross-Boundary Memory Bug** | Out-of-bounds write, use-after-free, type confusion, or JIT miscompilation reachable from untrusted input. | Private report under §2 |
| **Auth, Session or Supply-Chain Bug** | OAuth or session hijacking, CSRF/XSS on `0x00.community`, token privilege escalation, or release-signature bypass. | Private report under §2 |
| **Remote or Cross-Isolate DoS** | One packet or unprivileged guest crashing, deadlocking, or exhausting host memory across an isolation boundary. | Private report under §2 |
| **Ordinary Engineering Bug** | Offline CLI exits on malformed local dev files, callers breaking documented low-level preconditions, debug-only bypass flags, or `[Experimental]` `0.x` assertions with no isolation promise. | Public GitHub Issue per [`https://doc.0x00.community/testing/`](https://doc.0x00.community/testing/) §3 |

## §2 How to Report Privately

Do not post unpatched security bugs, exploit code, or reproduction steps in public GitHub Issues, Pull Requests, Forum threads, chat rooms, or social media before a fix ships.

For repository flaws, open the affected repo under [`0x00-Community`](https://github.com/0x00-Community) and select the **Security** tab. Click **Report a vulnerability** to open a private GitHub Security Advisory. Email `security@0x00.community` for cross-repo flaws, signed-out `0x00.community` web bugs, or routing questions. Signed-in members reporting `0x00.community` web or API flaws can also open a private ticket at [`https://0x00.community/forum/tickets/new`](https://0x00.community/forum/tickets/new) visible only to you and security admins.

## §3 What to Include & CVEs

Include five clear details so we can confirm the bug within 48 hours:

| Item | Detail Needed |
| --- | --- |
| **1. Affected Target & Commit** | Repository name or `0x00.community` endpoint, branch, signed tag, and 12+ character Git commit hash. |
| **2. Environment & Build Flags** | Host OS, kernel version, `x86_64` / `aarch64` / `riscv64` architecture, compiler version, and runtime flags. |
| **3. Crossed Boundary** | Which isolation boundary was crossed, initial caller permissions or inputs, and what access was gained. |
| **4. Minimal Reproduction** | Standalone script, hex sample, or HTTP trace paired with raw `ASan`, `UBSan`, or crash stack traces. |
| **5. Real-World Impact** | Practical reachability and any broken invariant you spotted. |

Automated scanner printouts with no working trigger path close without action. If someone skips §2 private coordination and requests an unverified or overstated CVE for a bug that crosses no trust boundary, we assess it independently. We post a public technical write-up and ask the numbering authority to mark the entry `Disputed` or `Rejected`.

## §4 Timelines & Disclosure

| Step | Target Time | What Happens |
| --- | --- | --- |
| **1. Acknowledge Receipt** | Within 48 hours | Confirm we got the report, assign a contact, and open a private thread. |
| **2. Reproduce & Schedule** | Within 7 calendar days | Run the reproduction, rate severity and affected `1.x` branches, and set a release date. |
| **3. Coordinated Embargo** | 14 to 90 calendar days | Web and CLI fixes aim for 14 days; multi-branch runtime or driver fixes stay within 90 days unless both sides agree to extend. |

Some flaws involve CPU speculative-execution side channels or GPU, accelerator, firmware, and DMA bugs coordinated across OS and chip vendors. For those cases, the Committee may align with an industry embargo date past 90 days. We write fixes in private advisory branches, verify them with the reporter, and ship signed public CI releases plus `1.x` stable branch picks under [`https://doc.0x00.community/maintainers/`](https://doc.0x00.community/maintainers/) §3–§4. We then publish a GitHub Security Advisory with a CVE ID and reporter credit unless you prefer to stay anonymous.

## §5 Safe Harbor for Testing

`0x00 Community` brings no legal claims and no account penalties against good-faith security research within four bounds. Test against your own accounts, tokens, and local builds whenever you can. Do not read, change, or copy another member's private data; if you hit any by accident, stop right away and report under §2. Do not run phishing, traffic floods, high-rate live scanners, or staff impersonation. Keep details private during the §4 embargo window until patched releases ship, and report flaws in upstream cloud hosts such as Cloudflare or GitHub directly to those providers.
