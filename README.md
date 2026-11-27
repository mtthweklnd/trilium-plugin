# Trilium Curator (`trilium-curator`)

<p align="center">
  <img src="assets/logo.svg" alt="trilium-curator" width="150" />
</p>

An Antigravity plugin for vault-driven TriliumNext content management, note organization, and maintenance.

Instead of hardcoding folders or tags inside the plugin, **Trilium Curator** reads your vault's own `#agentPolicy` note for controlled `#labels`, `~relations`, managed branches, immutable roots, audit thresholds, and your append-only `#curationLog` note.

## What's Included

| Component | Path | Purpose |
| :--- | :--- | :--- |
| **Plugin Manifest** | `plugin.json` | Plugin metadata and starter prompts |
| **MCP Server** | `mcp_config.json` | Launches `triliumnext-mcp` via `npx` with Antigravity setup-form variables |
| **Guardrails** | `rules/AGENTS.md` | Always-on rules: `#agentPolicy` lookup, dry-run gates, additive-only metadata, `#immutable` respect, and ETAPI hygiene |
| **Policy Reference** | `references/policy-schema.md` | Shared schema, starter HTML `#agentPolicy` template, and `#curationLog` entry format |
| **Taxonomy Skill** | `skills/trilium-taxonomy/SKILL.md` | Bootstrap/update `#agentPolicy`, fill missing metadata, normalize drifted labels/relations |
| **Triage Skill** | `skills/trilium-triage/SKILL.md` | Scoped inbox/clippings/untitled triage with duplicate checks, dry-run table, move/tag, and log append |
| **Audit Skill** | `skills/trilium-audit/SKILL.md` | Strictly read-only health check for missing metadata, unlinked raw sources, orphans/dead-ends, untitled/empty/duplicate/stale notes |

## Configuration

No secrets are stored in `mcp_config.json`. After installing the plugin, open **Trilium Curator** in Antigravity's Plugins UI and fill in the three setup variables:

| Variable | Description | Example |
| :--- | :--- | :--- |
| `TRILIUM_API_URL` | Base URL of your TriliumNext ETAPI endpoint | `http://localhost:8080/etapi` |
| `TRILIUM_API_TOKEN` | ETAPI token from TriliumNext (**Options → ETAPI**) | `<your-token>` |
| `PERMISSIONS` | Allowed MCP operations | `READ;WRITE` (or `READ` for audit-only) |

> **Note on duplicate MCP servers**: If you already have `triliumnext` configured globally in `~/.gemini/config/mcp_config.json`, enabling this plugin will also register a namespaced `trilium-curator_triliumnext` server. Remove or disable the global entry if you want the plugin to own the MCP server lifecycle.

## Installation

Install or link this directory into Antigravity's plugin folder:

```bash
# Option A: Symlink for active development
ln -s "$(pwd)" ~/.gemini/config/plugins/trilium-curator

# Option B: Copy as a standalone plugin
cp -r . ~/.gemini/config/plugins/trilium-curator
```

Verify with `agy plugin list` or the Antigravity Plugins UI.

## Quickstart

1. **Bootstrap your policy and log notes**:
   > "Use `trilium-taxonomy` to bootstrap an `#agentPolicy` note and `#curationLog` note for my Trilium vault."
2. **Run a read-only baseline check**:
   > "Run `trilium-audit` on my vault to find untitled notes, missing metadata, and unlinked clippings."
3. **Triage your inbox**:
   > "Run `trilium-triage` on my Inbox and show me the dry-run plan before moving anything."
