# Codex Windows Runtime Repair

本项目原用于安全诊断 Windows Codex Desktop 的运行时、CLI 与模型缓存问题。
This project originally provided safe diagnostics for Windows Codex Desktop runtime, CLI and model-cache issues.

[English](README.en.md)

> **项目已迁移（v0.1.3）**。所有后续功能维护和修复均在 [codex-windows-bundled-plugin-repair](https://github.com/myskillstore/codex-windows-bundled-plugin-repair) 进行，从其 v0.4.0 起正式整合本项目的功能。请勿再将本仓库作为日常修复 Skill 安装。

## 迁移后的功能

- 比较 AppX、独立 CLI、PATH 和桌面运行时覆盖配置。
- 检查六个运行时文件的 SHA-256，并按需同步已配置的外置运行时。
- 检查规范化 CODEX_HOME 下的模型缓存，支持单文件备份、刷新、回滚。
- 继续支持 Browser、Chrome、Computer Use 等内置插件故障排查。

## 如何迁移

1. 安装 [新版 Skill](https://github.com/myskillstore/codex-windows-bundled-plugin-repair/tree/v0.4.0) 到 Codex 的 Skills 目录，已有安装则升级至 v0.4.0 或更高。
2. 验证新版只读诊断可用后，从已安装的 Skills 中移除旧 `codex-desktop-runtime-repair`（原 Skill 名称为 `codex-windows-runtime-repair`）。
3. 重新打开 Codex，使用 `$codex-windows-bundled-plugin-repair` 进行排查。

[新版模型与运行时恢复流程](https://github.com/myskillstore/codex-windows-bundled-plugin-repair/blob/main/references/runtime-and-model-recovery.md)

本仓库和历史标签继续保留，旧版 [v0.1.2](https://github.com/myskillstore/codex-desktop-runtime-repair/tree/v0.1.2) 可供参考。其原始修复步骤已不再维护。

[MIT License](LICENSE)
