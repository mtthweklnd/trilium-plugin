---
name: trilium-taxonomy
description: >-
  Manage TriliumNext taxonomy and metadata governance. Use when bootstrapping or
  updating the vault's #agentPolicy note, classifying notes missing required
  #labels or ~relations in a branch, normalizing drifted or inconsistent tags,
  or updating an index/MOC note to reflect the schema.
---

# Trilium Taxonomy

Enforce controlled `#labels` and `~relations` across a scoped TriliumNext subtree using the vault's `#agentPolicy` note.

Consult [policy-schema.md](../../references/policy-schema.md) for `#agentPolicy` discovery, starter templates, and `#curationLog` append syntax.

## Steps

### 1. Load or Bootstrap `#agentPolicy`

- Search for `#agentPolicy` via `search_notes`.
- **If found**: call `get_note` and extract the controlled label names, allowed values, relation types, branch rules, immutable branches, and Curation Log note ID.
- **If missing** (or if the user asked to bootstrap/update the policy):
  1. Inspect top-level folders via `list_children_notes` on `root` so you can suggest real `noteId`s.
  2. Propose a tailored `#agentPolicy` draft (based on [policy-schema.md](../../references/policy-schema.md)) and ask whether to also create a `#curationLog` note.
  3. Create them only after explicit confirmation, then stop or continue to the user's requested scan.

**Done when**: You hold the active controlled vocabulary, immutable exclusions, and log target.

### 2. Scope and Scan

- Resolve the user's target branch with `resolve_note_id` (scope to a specific subtree rather than the entire vault unless explicitly requested).
- Exclude immutable branches and system/container notes (`book`, `search`, `relationMap`, `noteMap`, `render`, `webView`) unless the policy explicitly requires metadata on them.
- Choose the scan query based on the task:
  - **Gap fill**: query `search_notes` with `ancestors.noteId = <branchId>` AND `not_exists` on each required label.
  - **Drift normalization**: query `search_notes` for candidate legacy/typo labels or sample `read_attributes` across the branch to catalog all distinct `#labels` and `~relations` in use.

**Done when**: Every candidate note in scope has been identified and its current attributes (`read_attributes`) are known.

### 3. Build Dry-Run Plan

Inspect each candidate note (`get_note`) and determine changes strictly against `#agentPolicy`:

- **Gap fill**: Propose only missing `#labels` and `~relations`. Never overwrite existing values; record suspected misclassifications in a separate **Existing Mismatches** section. Mark notes that do not fit any defined value as `unclassifiable`.
- **Drift normalization**: Group legacy/inconsistent labels into canonical replacements (e.g., `#type` -> `#noteType`). Flag any attribute whose `isInheritable` flag must change, since `manage_attributes` requires `delete` + `create`.
- **Relation targets**: Verify every proposed `~relation` value resolves to an existing note (`resolve_note_id`) before putting it in the plan.

Present a single review table and stop for explicit confirmation:

| Note ID | Title | Current Attributes | Proposed Changes | Status |
| :--- | :--- | :--- | :--- | :--- |

Include separate subsections below the table for **Existing Mismatches** and **Unclassifiable Notes**.

**Done when**: The user has reviewed the table and explicitly approved all or a named subset of rows.

### 4. Apply Approved Changes and Log

- For each approved note:
  - Add new labels/relations with `manage_attributes` (`operation: "batch_create"` when adding multiple).
  - Update label values/positions with `operation: "update"`, or delete and recreate when changing names or `isInheritable`.
- If the user also requested an Index / MOC refresh, fetch the target index note (`get_note`) and update it with `patch_note`.
- If `#agentPolicy` defines a Curation Log note, append a dated `taxonomy` entry per [policy-schema.md](../../references/policy-schema.md).

### 5. Report Results

Summarize the run in three counts + lists:
- **Applied**: `title (noteId)` -> exact labels/relations added or normalized
- **Skipped**: already complete or excluded by user
- **Flagged**: unclassifiable notes and existing mismatches left untouched for human judgment
