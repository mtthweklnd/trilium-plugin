---
name: trilium-audit
description: >-
  Run a strictly read-only health and integrity audit on TriliumNext notes.
  Use when checking for missing metadata, untriaged or unlinked raw/clipped
  sources, orphan or dead-end notes, Untitled or empty stub notes, duplicate
  titles, stale active notes, or wiki structure and contradiction linting.
---

# Trilium Audit

Inspect a scoped TriliumNext subtree (or managed branches from `#agentPolicy`) and produce a prioritized, actionable health report.

**Hard constraint — strictly read-only**: Never call `create_note`, `update_note`, `patch_note`, `move_note`, `delete_note`, or `manage_attributes` during an audit. Remediation happens only if the user later invokes `trilium-taxonomy` or `trilium-triage`.

Consult [policy-schema.md](../../references/policy-schema.md) for `#agentPolicy` discovery and schema fields.

## Steps

### 1. Load Policy and Confirm Scope

- Search for `#agentPolicy` via `search_notes` + `get_note`.
  - Extract managed branches, required labels/relations per branch, raw/clippings roots, stale threshold (default: 30 days), and excluded labels/branches (`#archive`, `#template`, `#agentPolicy`, `#curationLog`).
  - If no `#agentPolicy` exists, run in generic hygiene mode (checks 4 and basic check 1) and recommend bootstrapping `#agentPolicy` in the report footer.
- Resolve any user-specified branch via `resolve_note_id`. Keep queries scoped to the target or managed branches so large vaults stay fast and bounded.

**Done when**: Target branch IDs, required schema rules, exclusions, and stale cutoff ISO date are established.

### 2. Run Diagnostic Checks

Execute only the checks relevant to the scope (or all checks for a full audit), using `search_notes` with `searchCriteria`, `list_children_notes`, and `read_attributes`:

1. **Missing & Invalid Metadata** *(requires `#agentPolicy`)*
   - Query notes in each managed branch where required `#labels` have `op: "not_exists"`.
   - Spot-check or inspect attributes (`read_attributes`) for values outside the controlled vocabulary or casing/spelling drift.
2. **Unprocessed / Unlinked Raw Sources** *(when a Raw/Clippings branch exists)*
   - List children of the Raw/Clippings root (`list_children_notes`) and query synthesized/summary notes carrying `~source` relations or matching titles.
   - Distinguish **Truly Unprocessed** sources (no summary/synthesized note exists) from **Ingested but Unlinked** sources (a summary exists, but the `~source` relation or link is missing).
3. **Graph Connectivity (Orphans & Dead-Ends)** *(for wiki/knowledge branches)*
   - Inspect notes in knowledge branches for missing `~relations` (`~parentConcept`, `~source`, `~related`) and missing internal links in `get_note` content.
   - Flag **Orphans** (no inbound relations/references from index or peers) and **Dead-Ends** (no outbound relations or internal links).
4. **Vault Hygiene Smells**
   - **Untitled notes**: `noteProperty` `title` `starts_with` `"Untitled"`.
   - **Empty stubs**: `text` notes with empty or trivial content. Exclude valid empty containers and system types: `book`, `search`, `relationMap`, `noteMap`, `render`, `webView`, and template notes (`Board`, `Calendar`, `Grid View`, `List View`, `Table`, `Geo Map`).
   - **Title collisions / duplicates**: Identical or near-identical titles (including trailing-whitespace collisions like `"Lyrics"` vs `"Lyrics "`).
   - **Stale active items**: Active notes (e.g., `#status=active` / `#todo` / `#untriaged`, or notes in Inbox) with `dateModified <= <staleCutoffISO>`.
5. **Structure & Contradiction Lint** *(run when auditing a wiki branch or when explicitly asked to lint)*
   - Read notes in the target topic branch (`get_note`) and check for missing expected sections, missing source attributions, outdated claims, or contradictions between peer notes.

**Done when**: Every active check has concrete findings backed by `noteId` and title, or an explicit clean pass (`0 findings`).

### 3. Deliver Prioritized Audit Report

Output a structured Markdown report:

1. **Audit Summary**: Scope scanned, policy status (`#agentPolicy` found or generic mode), and counts per category.
2. **Findings by Priority** (numbered list for easy reference):
   - **High** — Broken/missing links to raw sources, contradictions, duplicate title collisions, immutable branch violations.
   - **Medium** — Missing required `#labels` / `~relations`, invalid/drifted label values, untitled notes, stale inbox items.
   - **Low** — Orphan/dead-end suggestions, empty stubs, oldest unmodified notes.
   - Every item must include `Title` (`noteId`), exact issue, and a concrete suggested fix.
3. **Recommended Next Steps**: Offer to hand off metadata/drift fixes to `trilium-taxonomy` or inbox/untitled/filing fixes to `trilium-triage` on the user's go-ahead.
