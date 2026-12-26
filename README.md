# Mac Native Upgrade

## Source snapshot / 源码包

[Download the complete reviewed source ZIP](mac-native-upgrade-public-candidate.zip) · [Architecture](ARCHITECTURE.md)

The current public repository distributes the complete 25-file source tree as a reproducible archive. Extract it before running the commands below. SHA-256: `4d292de1e949520d4838b6956f1830e843a8e3154230df1be750323784729985`. Individual files inside the ZIP maintain the original project structure. The archive does not include a private signing identity or executable.

当前以完整源码压缩包发布，解压后即可按以下说明复现；暂不提供生产应用自动安装功能。


A small orchestration layer for building and safely updating self-developed macOS apps. It uses Apple's existing build, signing and launch tools instead of implementing a new code-signing system.

**Not a production auto-updater.** The registration/build gates are implemented; the executable transaction adapter is restricted to explicitly opt-in synthetic fixtures. Production data migration, app-specific health checks, real user approval and runtime permission continuity require separate integration.

## What it does

- Bind a self-developed project to a reviewed bundle ID, canonical install path, executable, existing certificate fingerprint and designated requirement.
- Build an isolated candidate with a reviewed project builder, or inspect an existing candidate. The native adapter supports simple Swift app bundles and supplies an Xcode project/workspace command adapter.
- Call Apple's codesign to verify code integrity, the pinned identity and both directions of designated-requirement compatibility. Require nondecreasing version/build; equal version and equal content is no-op.
- Generate evidence-bound install plans, independently recheck the installation state, and fail closed on uncertainty, stale evidence or ambiguous registered paths.
- Exercise journaled same-volume replacement, real LaunchServices startup and rollback through an isolated synthetic-app adapter.

## Quick start

Requires macOS, Python 3.9+ and Apple Command Line Tools. Check the local toolchain:

    python3 native/native_builder.py probe
    bin/mac-upgrade version

Copy templates/upgrade-manifest.example.json to your **own reviewed project**. Fill the identity and current trusted formal path; never commit a personal project's filled manifest or private key to this repository. Registration is explicit, not inferred from project claims.

    bin/mac-upgrade register --manifest /path/to/upgrade-manifest.json --confirm-self-developed --approval-ref REVIEW_REFERENCE
    bin/mac-upgrade build --manifest /path/to/upgrade-manifest.json --candidate .upgrade-staging/unique-build/Product.app --version 1.1 --build 2

Use check instead of build for a candidate built by an existing native toolchain. A verified candidate does not authorize installation. A no_op result means no replacement is needed. The local registry defaults to Application Support/MacNativeUpgrade/state; use a separate --state path for isolated experiments. Use hidden, unique staging directories to avoid incidental duplicate LaunchServices registrations; the installation gate checks the actual system registry regardless.

Full Xcode provides xcodebuild and xctrace; the Command Line Tools package does not. The simple native builder requires an explicitly compatible SDK and uses Apple's existing codesign identity. For complex nested code/entitlements, use the project's reviewed Xcode signing/export flow rather than recursively re-signing. See templates/ for examples and docs/ARCHITECTURE.md for interface boundaries.

## Reproducible tests

No signing credentials needed for the logic tests or real ad-hoc rejection tests:

    PYTHONDONTWRITEBYTECODE=1 python3 tests/test_preflight.py
    PYTHONDONTWRITEBYTECODE=1 python3 tests/test_build_gate.py
    PYTHONDONTWRITEBYTECODE=1 python3 tests/test_transaction.py
    PYTHONDONTWRITEBYTECODE=1 python3 tests/test_unsigned_cli.py

Optional real signed fixture transaction: explicitly opt in, use a **disposable checkout**, choose a compatible SDK and provide your own already-authorized certificate fingerprint as the environment variable MAC_NATIVE_UPGRADE_TEST_CERT_SHA1. The harness builds two synthetic apps, verifies and launches the old fixture, then passes through the center and transaction adapter. It cannot update existing production apps.

    python3 fixture-adapter/run_fixture.py --sdk /path/to/compatible/MacOSX.sdk --confirm-isolated-test

Use --fail-new-health in a separate disposable checkout to exercise real rollback. Generated apps, test data, state, signing receipts and traces are local-only and ignored; do not publish them. No certificates, signing identities, precompiled executables or private logs are included.

## 中文说明

这是一个面向自研 macOS 应用的原生构建与安全升级编排层，不是自行实现签名系统。它将 Xcode / Swiftc / codesign 等 Apple 原生工具与统一的身份登记、版本门禁、候选构建、事务日志、健康检查和回滚流程连接起来。

- 每个项目使用一份固定 identity manifest。签名、Bundle ID、正式路径及权限策略需要独立确认。
- 构建只生成隔离候选，已有工程可保留原有打包脚本，用 check 检查候选；普通自研应用不需要重复造一套更新器。
- 同版同内容不覆盖；降级、临时签名、身份漂移、路径/运行状态不确定均阻止。首次临时签名迁移另行确认。
- 实际系统事务适配器仅执行明确授权的合成 app 实验。真实生产应用的授权、复杂数据迁移及权限继承不能由合成测试代替。

当前源码仅使用 Python 标准库及系统自带 Apple 工具，不包含个人证书、真实应用、用户数据或现有私人项目配置。许可选择尚待项目所有者确认，请参阅 LICENSE_PENDING.md。
