# Claude Code Project-Scope Plugin Auto-Update Test

This repository is a minimal Claude Code marketplace used to test whether a plugin installed with **project scope** is refreshed automatically when the marketplace plugin changes.

## Test design

- Marketplace: `test-marketplace`
- Plugin: `test-plugin`
- Initial plugin version: `1.0.0`
- Update plugin version: `1.0.1`
- Consumer installation scope: `project`
- Marketplace auto-update: enabled in each consumer repository's `.claude/settings.json`

## Consumer repository setup

In a separate test repository, add this to `.claude/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "test-marketplace": {
      "source": {
        "source": "github",
        "repo": "bawoowow-hue/TestClaudePlugin"
      },
      "autoUpdate": true
    }
  }
}
```

Then, from that consumer repository, run once:

```bash
claude plugin install test-plugin@test-marketplace --scope project
```

This is a one-time project-scope installation. Do not use `--scope user`.

## Verify the initial version

Start a new Claude Code session in the consumer repository and ask:

`What version does the test-plugin auto-update probe skill report?`

Expected before the update: `1.0.0`.

## Verify the update

After the marketplace repository advances to plugin version `1.0.1`:

1. Keep the consumer repository's `autoUpdate: true` setting unchanged.
2. Do not run `claude plugin update` or another install command.
3. Start a new Claude Code session and allow the marketplace auto-update check to run.
4. Inspect the installed plugin version and ask the skill for its reported version.
5. Record whether the project-scope installation changed to `1.0.1` without a manual update command.

If the current session had already loaded the old skill, start a fresh session or reload plugins before checking the skill content. This distinguishes download/update behavior from session-level skill loading.

## Important

This repository supplies the marketplace and plugin payload. The actual auto-update behavior must be observed in a real Claude Code installation. A GitHub commit by itself cannot prove that a consumer client performed a background update.
