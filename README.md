# Claude Code Project-Scope Plugin Auto-Update Test

This repository is a minimal Claude Code marketplace used to test whether a plugin installed with **project scope** is refreshed automatically when the marketplace changes.

## Test fixture

- Marketplace: `test-marketplace`
- Plugin: `test-plugin`
- Initial version: `1.0.0`
- Updated version: `1.0.1`
- Consumer install scope: `project`
- Auto-update: enabled
- Test branch: `auto-update-test`

The `auto-update-test` branch currently points to the complete **1.0.0** fixture. The default `main` branch contains **1.0.1**. For a controlled test, first install from the test branch, then move that branch to the 1.0.1 commit after the consumer confirms installation.

## 1. Configure a separate consumer repository

In a different Git repository (not this marketplace repository), create `.claude/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "test-marketplace": {
      "source": {
        "source": "github",
        "repo": "bawoowow-hue/TestClaudePlugin",
        "ref": "auto-update-test"
      },
      "autoUpdate": true
    }
  }
}
```

Accept the workspace trust prompt when Claude Code opens this consumer repository.

## 2. Install once at project scope

From the consumer repository directory, run:

```bash
claude plugin install test-plugin@test-marketplace --scope project
```

Do not use `--scope user`. This is the only manual installation command required for the test.

Start a new Claude Code session and invoke the `auto-update-probe` skill. Expected result:

- Plugin manifest version: `1.0.0`
- Skill marker: `PLUGIN_PAYLOAD_VERSION: 1.0.0`

## 3. Advance the test branch

After the 1.0.0 installation is confirmed, the maintainer moves `auto-update-test` to the 1.0.1 commit (the same 1.0.1 payload currently on `main`).

Do not run `claude plugin update` or another install command in the consumer repository.

## 4. Observe automatic update

Start a fresh Claude Code session in the consumer repository and allow the automatic marketplace update check to run. Then invoke `auto-update-probe` again.

Expected if automatic update works:

- Plugin manifest version: `1.0.1`
- Skill marker: `PLUGIN_PAYLOAD_VERSION: 1.0.1`

Also inspect the local installed plugin metadata and cache. Record whether the project-scope installed version changed without a manual update command.

If the current session loaded the old skill, use a fresh session or `/reload-plugins` before checking. A fresh session distinguishes plugin payload refresh from already-loaded skill content.

## Important

GitHub commits alone cannot prove that Claude Code performed a background update. The result must be observed in a real Claude Code client. If the payload remains at 1.0.0 after the documented auto-update window, record the installed metadata and Claude Code version; do not manually update before collecting evidence.
