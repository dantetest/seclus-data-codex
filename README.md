# Seclus Contract Review for Codex

[中文指南](README.zh-CN.md) · [Download 0.2.0 for Codex](https://github.com/dantetest/seclus-data-codex/releases/download/v0.2.0/seclus-data-codex-0.2.0.zip) · [Release files](https://github.com/dantetest/seclus-data-codex/releases/tag/v0.2.0) · [Read the skill](plugins/seclus-data/skills/seclus-contract-review/SKILL.md)

**Review a pseudonymized contract before restoring client names.** This Codex skill compares obligations, checks exact party aliases and helps you decide when to pause. Try it with fictional text. No desktop installation, licence or MCP connection is needed for the text checks.

> **Original**　Linden A must pay Cove B EUR 4,800 within 20 days.
>
> **Reply**　Cove B must pay Linden A EUR 4,800 within 20 business days after acceptance.

Both aliases match exactly. The payer and payee switched places, acceptance became the start event and days became business days. The amount is unchanged. Clarify these changes before restoring the reply.

## Try the plugin

In a plugin-capable Codex CLI, run the following commands to add this publisher's marketplace and install the plugin.

```sh
codex plugin marketplace add dantetest/seclus-data-codex
codex plugin add seclus-data@seclus-local
```

Start a new session and paste this prompt.

```text
$seclus-data:seclus-contract-review Compare the built-in fictional clauses, check the aliases and explain the next step before restoration.
```

To try automatic selection, start another session and ask “How do I prepare a contract for private AI review using reversible aliases, then check the reply before restoring the names?” Codex decides whether to load a skill. For a specific review use the full name above or choose it from `/skills`. Check `codex plugin list --marketplace seclus-local --json` for version `0.2.0`, installed and enabled.

### Other ways to install

Choose one method. Installing twice can create duplicate skill entries.

- **Downloaded marketplace.** Extract the [Codex ZIP](https://github.com/dantetest/seclus-data-codex/releases/download/v0.2.0/seclus-data-codex-0.2.0.zip). Keep the hidden `.agents` directory. From the folder containing `seclus-data-codex`, run `codex plugin marketplace add ./seclus-data-codex` in place of the first command, then run the second.
- **Skill alone.** Paste the request below into Codex. In the next turn or a new session, use `$seclus-contract-review`. For a manual project install, extract [the skill ZIP](https://github.com/dantetest/seclus-data-codex/releases/download/v0.2.0/seclus-contract-review-0.2.0.zip) into `.agents/skills/` so the file is `.agents/skills/seclus-contract-review/SKILL.md`.

```text
$skill-installer Install https://github.com/dantetest/seclus-data-codex/tree/v0.2.0/plugins/seclus-data/skills/seclus-contract-review
```

## What it checks

| Task | What to provide | What you get |
| --- | --- | --- |
| Prepare for private AI review | A description of your workflow | A local checklist for missed identifiers, hidden content and re-identifying context |
| Compare clauses | Two cleared passages with aliases | Changes in parties, obligations, amounts, currency, deadlines, triggers and exceptions |
| Check alias integrity | Cleared baseline and reply | Missing, unexpected or ambiguous aliases, including confusing characters such as `Bay-1` and `Bay-l` |
| Check before restoration | Cleared text and a local status only | A reason to stop, review locally or proceed to a local check. No seal validation or automatic restoration |

A missing alias in a short reply can be intentional. Never guess a replacement. Keep your original, identity mapping, export seal, private folders and restored reply on the original device outside the agent workspace. Verify the task and matching export locally. Black-bar masking is irreversible.

**Check the export before sharing.** The model receives the text you submit. Only paste the minimum excerpt you have manually checked and are authorized to share. A “verified” export may still contain names. A [3.1.5 source exercise](https://github.com/dantetest/seclus-data/tree/main/examples/contract-review) found missed names under Customer, Buyer and Party A. Check every occurrence, comments, metadata, signatures, attachments and scanned text. Review output yourself before acting.

## Optional MCP check

[Seclus Data International Edition](https://seclus.blctek.com/en/) by [Blctek](https://seclus.blctek.com/en/company) is separate Windows and macOS document redaction software. The desktop app handles file processing, local alias mapping and [restoration](https://seclus.blctek.com/en/restore). It requires an active trial or licence for document processing. This plugin includes no executable, connector or licence.

For a live check only, see the [local MCP guide](https://seclus.blctek.com/en/mcp) and merge [this formats-only example](codex-formats-only.toml) with the actual installed executable path. In a new session ask the skill to check supported input formats. Confirm a successful `v3_supported_formats` event. Its output cannot establish which replies can be restored. Detection can return original values. The allowlist does not restrict other client tools. The public website has no MCP endpoint.

## Update or remove

For an existing GitHub marketplace install, run `codex plugin marketplace upgrade seclus-local`, then `codex plugin add seclus-data@seclus-local` and verify the version in a fresh session. For a local ZIP, replace the extracted directory with the new copy at the same location and reinstall. For a standalone skill, keep a backup of any edits outside the skill folder before replacing it. Desktop releases are independent.

Remove the plugin with `codex plugin remove seclus-data@seclus-local`. If unused, remove the marketplace with `codex plugin marketplace remove seclus-local`. Undo any optional MCP settings separately.

[Reproducible checks](CHECKS.md) · [Desktop downloads](https://seclus.blctek.com/en/download) · [Software licence](https://seclus.blctek.com/en/eula)
[![M8ven Score](https://m8ven.ai/badge/mcp/dantetest-seclus-data-codex-vpuy3t?v=6c249d8b5dfc7ce526474b25138f5872)](https://m8ven.ai/mcp/dantetest-seclus-data-codex-vpuy3t?s=readme)
