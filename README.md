# Seclus Data for Codex

Replace client names locally before AI contract review and restore names in the reply on the original device. [Seclus Data International Edition](https://seclus.blctek.com/en/) runs on Windows and macOS. This preview plugin teaches the workflow. The desktop app performs the document processing.

## Try the plugin

In a Codex CLI with plugin support, register the catalog and install the plugin.

```sh
codex plugin marketplace add dantetest/seclus-data-codex
codex plugin add seclus-data@seclus-local
```

Start a new session. Try “Use `$seclus-contract-review` to show a fictional contract review without opening files.” These commands register the catalog in your local Codex configuration. Installation does not download the desktop app or configure an MCP server.

For a local installation, extract the [release ZIP](https://github.com/dantetest/seclus-data-codex/releases) and use `codex plugin marketplace add ./seclus-data-codex` in place of the first command. Use the actual extracted directory name and keep the hidden `.agents/plugins/marketplace.json` file.

## Example with fictional data

| Where | Example |
| --- | --- |
| Desktop original | Mira Vale must pay within 30 days. |
| Reviewed alias copy | Party A must pay within 30 days. |
| AI response | When does the 30-day period for Party A start? |
| After local restoration | When does the 30-day period for Mira Vale start? |

The alias is illustrative. Review each exported copy for missed names, unique facts and hidden content. Keep the mapping and matching seal locally. An irreversible black-bar export cannot be restored. If aliases change or the seal is missing, stop and verify locally.

## Optional MCP check

[Download Seclus Data](https://seclus.blctek.com/en/download). Review [the guide](https://seclus.blctek.com/en/mcp). Merge the single block in [codex-formats-only.toml](codex-formats-only.toml) into your user-level Codex configuration with the actual executable path. Update an existing seclus block in place if present. Start a new session. Ask “Call only Seclus Data v3_supported_formats and report the extensions.” Check the tool event. A prose answer alone cannot verify the connection.

The allowlist limits this server's tools. It leaves other client capabilities unchanged. Keep private files and their directories outside the agent's workspace. Detection can return original values. Perform replacement and restoration in the desktop app. The 3.1.5 stdio server has six tools. Its local HTTP bridge has five and cannot save mappings or restore replies. The public website has no MCP endpoint.

Document processing in the desktop release requires an active trial or paid licence. Installing this plugin does not grant a licence to the desktop product or its source code. See [pricing](https://seclus.blctek.com/en/pricing) and the [desktop software licence](https://seclus.blctek.com/en/eula).

[Lawyer workflow](https://seclus.blctek.com/en/for/lawyers) · [Restoration](https://seclus.blctek.com/en/restore) · [Test report](https://seclus.blctek.com/en/verification)

To remove the preview, use `codex plugin remove seclus-data@seclus-local` and `codex plugin marketplace remove seclus-local`. If you added an MCP block, remove only that block or revert to your prior settings.
