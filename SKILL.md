---
name: codex-windows-runtime-repair
description: Migration notice for the retired Windows runtime-repair skill. Its model, runtime and cache recovery workflow has moved to codex-windows-bundled-plugin-repair.
metadata:
  version: "0.1.3"
---

# Codex Windows Runtime Repair (migrated)

This skill has been superseded by [codex-windows-bundled-plugin-repair](https://github.com/myskillstore/codex-windows-bundled-plugin-repair) v0.4.0 or later.

If explicitly invoked, direct the user to install or update the replacement skill and use its current runtime and model-cache diagnosis workflow. Once its installation is verified, advise removing this legacy installed skill.

Do not apply legacy runtime-directory renames or cache repair instructions from this repository. Historical code remains available under the v0.1.2 tag.
