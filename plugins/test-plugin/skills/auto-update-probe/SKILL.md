---
name: auto-update-probe
description: Reports the bundled test plugin version and marker. Use this skill to verify whether a Claude Code marketplace plugin update reached the project installation.
---

# Auto-update probe

This skill is part of the Claude Code project-scope auto-update test plugin.

## Installed payload marker

**PLUGIN_PAYLOAD_VERSION: 1.0.0**

When asked for the plugin payload version, report exactly:

- Plugin: `test-plugin`
- Plugin manifest version: `1.0.0`
- Skill payload marker: `PLUGIN_PAYLOAD_VERSION: 1.0.0`

Do not infer that an update happened merely because the marketplace repository has a newer commit. Report only the marker in this installed skill file.
