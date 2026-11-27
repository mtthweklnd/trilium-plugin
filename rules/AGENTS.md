# Trilium Curator Guardrails

These rules apply whenever you read, organize, edit, or audit notes through the TriliumNext MCP tools.

## Vault Policy First

- Before classifying, triaging, or auditing notes, locate the vault's policy note via `search_notes` (`type: "label"`, `property: "agentPolicy"`, `op: "exists"`).
- Follow the controlled vocabularies, branch mappings, immutability rules, and curation log target defined in that policy note.
- Treat any note inheriting `#immutable` (or located under an immutable branch declared in the policy note) as strictly read-only. Report issues there without modifying the notes.

## Non-Destructive Mutation Discipline

- **Dry-run before batch writes**: Before executing multiple attribute edits, note moves, renames, or content updates, present a review table (`noteId`, title, current state, proposed change) and wait for explicit user approval.
- **Additive metadata by default**: Fill missing `#labels` and `~relations`. Preserve existing classifications even when they look questionable; flag suspected mismatches in your report instead of silently overwriting them.
- **Controlled vocabulary only**: Assign only label names, values, and relation types defined in the policy note. Flag notes that do not cleanly fit as `unclassifiable` rather than inventing categories or forcing a weak fit.
- **Explicit deletion only**: Call `delete_note` only when the user explicitly names the note(s) to delete. Flag suspected duplicates or stubs for human decision instead.
- **Curation log**: When `#agentPolicy` specifies a Curation Log note, append a dated summary entry after every approved triage or taxonomy batch.

## TriliumNext ETAPI Hygiene

- **Resolve names before mutating**: Call `resolve_note_id` whenever the user provides a note title instead of a `noteId`.
- **Match content format to note type**:
  - `text` notes take HTML (e.g., `<p>...</p>`, `<h3>...</h3>`, `<ul><li>...</li></ul>`).
  - `code` and `mermaid` notes take plain text only (no HTML tags).
  - Keep container and system notes empty: `book`, `search`, `relationMap`, `noteMap`, `render`, `webView`, and template containers (`Board`, `Calendar`, `Grid View`, `List View`, `Table`, `Geo Map`). Put content in child notes.
- **Prefer targeted edits**: Call `get_note` first to obtain `blobId` (`expectedHash`). Prefer `patch_note` for surgical edits and `update_note` with `mode: "append"` for appending (such as log entries) rather than `mode: "overwrite"`. Use title-only `update_note` (omitting `content`) for renames.
- **Use `searchCriteria` for structured queries**: Reserve `search_notes`'s `text` parameter for single terms or exact phrases. Use `searchCriteria` for boolean `OR`, attribute existence (`exists` / `not_exists`), hierarchy scoping (`parents.noteId`, `children.noteId`, `ancestors.noteId`), note/MIME types, and ISO date ranges (`YYYY-MM-DDTHH:mm:ss.sssZ`).
- **Handle attribute and tree quirks accurately**:
  - `manage_attributes` `update` modifies only label value/position and relation position. To change `isInheritable`, delete and recreate the attribute.
  - Relations require a value pointing to an existing note (ID or title).
  - If `move_note` reports multiple parent branches for a cloned note, confirm the exact `branchId` before retrying.
