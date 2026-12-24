# Seclus Data for Codex

[Seclus Data International Edition](https://seclus.blctek.com/en/) is local document redaction software from [Blctek](https://seclus.blctek.com/en/company) for Windows and macOS. This preview plugin explains how to prepare a contract for AI review and restore unchanged aliases in the reply. The desktop app performs the document processing on the original device.

## Try the plugin

In a Codex CLI with plugin support, register the catalog and install the plugin.

```sh
codex plugin marketplace add dantetest/seclus-data-codex
codex plugin add seclus-data@seclus-local
```

Start a new session. Try “Use `$seclus-contract-review` to show a fictional contract review without opening files.” These commands register the catalog in your local Codex configuration. Installation does not download the desktop app or configure an MCP server.

For a local installation, extract the [release ZIP](https://github.com/dantetest/seclus-data-codex/releases) and use `codex plugin marketplace add ./seclus-data-codex` in place of the first command. Use the actual extracted directory name and keep the hidden `.agents/plugins/marketplace.json` file.

## Reproduce a fictional contract review

In this [offline exercise](https://github.com/dantetest/seclus-data/tree/main/examples/contract-review), a design contract gives the client 30 days to pay. The reviewer needs to identify when those 30 days start. The reply is scripted so you can compare results without sending a file to any service.

| Where | Example |
| --- | --- |
| Desktop original | Mira Vale must pay the invoice within 30 days. |
| Reviewed alias copy | Alex Morgan must pay the invoice within 30 days. |
| Simulated reply | Does Alex Morgan pay within 30 days of invoice receipt or acceptance of the layouts? |
| After local restoration | Does Mira Vale pay within 30 days of invoice receipt or acceptance of the layouts? |

**Check the export before sharing it.** In the 3.1.5 source test, changing the field label from `Client` to `Customer`, `Buyer` or `Party A` left all three occurrences of the name visible. Check for missed names, identifying facts and hidden content even if verification passes. Keep the mapping and matching seal on the original device. Black-bar masking is permanent. If aliases change or the seal is missing, stop and verify locally.

## Optional MCP check

[Download Seclus Data](https://seclus.blctek.com/en/download). Review [the guide](https://seclus.blctek.com/en/mcp). Merge the single block in [codex-formats-only.toml](codex-formats-only.toml) into your user-level Codex configuration with the actual executable path. Update an existing seclus block in place if present. Start a new session. Ask “Call only Seclus Data v3_supported_formats and report the extensions.” Check the tool event. A prose answer alone cannot verify the connection.

The allowlist limits this server's tools. It leaves other client capabilities unchanged. Keep private files and their directories outside the agent's workspace. Detection can return original values. Perform replacement and restoration in the desktop app. The 3.1.5 stdio server has six tools. Its local HTTP bridge has five and cannot save mappings or restore replies. The public website has no MCP endpoint.

Document processing in the desktop release requires an active trial or paid licence. Installing this plugin does not grant a licence to the desktop product or its source code. See [pricing](https://seclus.blctek.com/en/pricing) and the [desktop software licence](https://seclus.blctek.com/en/eula).

[Lawyer workflow](https://seclus.blctek.com/en/for/lawyers) · [Restoration](https://seclus.blctek.com/en/restore) · [Test report](https://seclus.blctek.com/en/verification)

To remove the preview, use `codex plugin remove seclus-data@seclus-local` and `codex plugin marketplace remove seclus-local`. If you added an MCP block, remove only that block or revert to your prior settings.
