---
name: trilium-triage
description: >-
  Triage and file TriliumNext inbox notes, clippings, or loose/untitled notes.
  Use when sorting an inbox or clippings folder, renaming Untitled notes,
  checking for duplicates before filing, moving notes to destination branches,
  and applying initial controlled #labels and ~relations.
---

# Trilium Triage

Process a scoped intake branch (Inbox, Clippings, or loose root notes) into clean titles, verified destinations, and controlled metadata—with a mandatory dry-run gate before any move or edit.

Consult [policy-schema.md](../../references/policy-schema.md) for `#agentPolicy` discovery and `#curationLog` append syntax.

## Steps

### 1. Load Policy and Resolve Intake Scope

- Locate and read `#agentPolicy` via `search_notes` + `get_note`.
  - If `#agentPolicy` does not exist, ask the user whether to bootstrap it first (via `trilium-taxonomy`) or proceed with user-specified destination branches and no controlled labels.
- Determine the intake branch: use the branch named by the user (`resolve_note_id`), or fall back to the Inbox / Triage Root declared in `#agentPolicy`.
- Respect immutable branches: if the user points triage at an immutable raw/clippings branch, plan **metadata/linking or summary creation** rather than moving or editing immutable originals unless the user explicitly overrides immutability.

**Done when**: Source branch ID, valid destination branches, controlled vocabulary, and Curation Log target are confirmed.

### 2. Inventory Candidates

- List direct children of the intake branch with `list_children_notes` (or search for `Untitled` titles / `#status=untriaged` via `search_notes` when triaging loose notes).
- For large backlogs (> 20 notes), propose triaging in batches of 10–15 notes so the review table stays scannable.
- For each note in the batch, call `get_note` (keep `includeBinaryContent: false` for files/images) and `read_attributes`.

**Done when**: Every note in the current batch has its title, type, content summary, `blobId`, and existing attributes loaded.

### 3. Deduplicate and Draft Triage Plan

For each candidate note:

1. **Duplicate check**: Run a targeted `search_notes` query on key title terms or core concepts. If a likely duplicate exists, mark action as `duplicate-review` and cite the existing `noteId` and title—never plan `delete_note`.
2. **Destination**: Choose an existing destination parent from the vault tree (`resolve_note_id` to verify exact `noteId`). Never guess a `noteId`.
3. **Title cleanup**: Propose a concise, descriptive title for `Untitled*` notes or noisy web-clipped titles; keep clean titles unchanged.
4. **Metadata**: Assign missing controlled `#labels` and `~relations` from `#agentPolicy`. Preserve existing attributes; mark uncertain items as `leave-in-inbox` or `unclassifiable`.
5. **Split check**: If a note mixes multiple unrelated topics or looks like a bloated scratchpad, mark it `split-candidate` instead of forcing it into one destination.

Present the complete dry-run table and wait for explicit approval:

| Note ID | Current Title | Action | Proposed Title | Destination (ID) | Proposed Labels / Relations | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |

Actions: `move`, `rename+move`, `tag-only`, `duplicate-review`, `split-candidate`, `leave-in-inbox`.

**Done when**: The user approves the batch (all rows, specific rows, or edits to the plan).

### 4. Execute Approved Actions

Process only approved items, in this order per note:

1. **Rename** (if approved): call `update_note` with `noteId`, `expectedHash` (`blobId` from step 2), and `title` only (omit `content`).
2. **Move** (if approved): call `move_note` with `noteId` and `newParentNoteId`. If Trilium returns multiple parent branches for a cloned note, pause and ask the user which `branchId` to move.
3. **Attributes** (if approved): call `manage_attributes` (`operation: "batch_create"` for multiple new attributes). Remove `#status=untriaged` only if the user approved replacing/clearing it.

### 5. Log and Summarize

- If `#agentPolicy` configures a Curation Log note, append a dated `triage` entry per [policy-schema.md](../../references/policy-schema.md).
- Report final results grouped into **Applied**, **Skipped**, and **Needs Decision** (duplicates, split candidates, unclassifiable notes).
