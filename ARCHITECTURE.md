# Architecture / 架构

This project orchestrates mature Apple tools. It does not replace Apple's signature verifier, LaunchServices or the operating system permission system.

    project identity manifest + explicit reviewed registration
        -> native builder / existing project builder / prebuilt candidate
        -> metadata + codesign --verify --deep --strict
        -> pin + designated requirement in both directions
        -> version/build + tree hash + evidence receipt
        -> refreshed install preflight
        -> scoped transaction handoff
        -> isolated adapter lock / journal / atomic swap
        -> fresh actual startup health evidence -> commit or rollback

## Scope and module contract

| Module | Responsibility | Explicit limit |
|---|---|---|
| bin/mac-upgrade, upgrade_cli.py | Registry, candidate build/check, evidence-bound handoff | Registration and approval references are operator records, not a cryptographic authorization service. Existing project builder executes trusted commands, not in an OS sandbox. |
| candidate-preflight | Read-only identification and Apple signature checks, NSWorkspace lookup, strict version/content comparison | No TCC access, no permission requests, no app launch. Unknown evidence blocks. Same-ID duplicate paths and running apps block ordinary installation. |
| candidate-journal | Hash-chained intent/done/failure journal, cross-process lock, recovery decisions | Detects incomplete/corrupted evidence, not adversarial rewriting by a privileged actor. |
| fixture-adapter | Real same-volume fixture swap, actual LaunchServices health, sealed previous payload and rollback | Intentionally rejects non-fixture paths/IDs; cannot install a production app. Health protocol reads only synthesized fixture data. |
| native/native_builder.py | Apple Xcode or Swiftc invocation; simple App bundle and native signing | Complex signed nested code/entitlements are handled by the reviewed native project build. Full Xcode branch requires full Xcode; current CLT-only configuration cannot validate full Xcode builds. |

Tree hashing covers content, layout, modes, xattrs and in-bundle link targets; excludes inode/mtime, ACL and ownership. It is not a substitute for code signing or independent data compatibility evidence. A valid signature is not proof of Gatekeeper acceptance, notarization, live app health or privacy permission continuity.

The executable fixture adapter is deliberately restricted to its own local generated fixture-runs directory, an explicit fixture marker, a fresh synthetic bundle identifier prefix and exact registered paths. Approval of that synthetic test does not permit applying it to real apps. A rollback is not equivalent to arbitrary downgrade authorization. No code requests accessibility/screen capture privileges, reads TCC or attempts to repair system permissions.

### Native interfaces

- Apple's [Code signing requirements (TN3127)](https://developer.apple.com/documentation/technotes/tn3127-inside-code-signing-requirements/) guides the bidirectional checks.
- Apple's [Command Line Tools](https://developer.apple.com/documentation/xcode/installing-the-command-line-tools/) and [Xcode CLI reference](https://developer.apple.com/documentation/xcode/xcode-command-line-tool-reference) distinguish available tooling.
- [Distribution-signed code](https://developer.apple.com/documentation/xcode/creating-distribution-signed-code-for-the-mac/) explains Apple signing for complex code bundles; this project never claims local fixed signing is distribution/notarization.

The repository intentionally contains no existing application, registered identity, certificate, private key, package build output, user data, fixture result log or developer-specific path. Opt-in local signed fixtures generate those local results separately.
