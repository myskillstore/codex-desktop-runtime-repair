# Codex Windows Runtime Repair

本项目原用于安全诊断 Windows Codex Desktop 的运行时、CLI 与模型缓存问题。
This project originally provided safe diagnostics for Windows Codex Desktop runtime, CLI and model-cache issues.

[中文](README.md)

> **Project migrated (v0.1.3).** Future maintenance and fixes are in [codex-windows-bundled-plugin-repair](https://github.com/myskillstore/codex-windows-bundled-plugin-repair), which incorporates this project's features starting with v0.4.0. Use the replacement skill for new repairs.

## Migrated capabilities

- Compare AppX, standalone CLI, PATH and desktop runtime overrides.
- Check SHA-256 hashes for six runtime files and synchronize configured relocated runtimes when needed.
- Inspect the model cache under canonical CODEX_HOME and support single-file backup, refresh and rollback.
- Continue diagnosing bundled Browser, Chrome and Computer Use failures.

## How to migrate

1. Install the [replacement skill](https://github.com/myskillstore/codex-windows-bundled-plugin-repair/tree/v0.4.0) in your Codex Skills directory, or upgrade an existing installation to v0.4.0 or later.
2. After verifying its read-only diagnostics, remove the old installed `codex-desktop-runtime-repair` directory (the old skill name is `codex-windows-runtime-repair`).
3. Reopen Codex and invoke `$codex-windows-bundled-plugin-repair`.

[Current runtime and model-cache recovery workflow](https://github.com/myskillstore/codex-windows-bundled-plugin-repair/blob/main/references/runtime-and-model-recovery.md)

This repository and its historical tags remain available. See [v0.1.2](https://github.com/myskillstore/codex-desktop-runtime-repair/tree/v0.1.2) for the last pre-migration release. Its original repair steps are no longer maintained.

[MIT License](LICENSE)
