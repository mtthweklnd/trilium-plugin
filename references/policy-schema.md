# Vault Policy & Curation Log Schema

Shared reference for `trilium-taxonomy`, `trilium-triage`, and `trilium-audit`.

## Discovery Convention

1. Locate the policy note with `search_notes`:
   - `searchCriteria`: `[{ "type": "label", "property": "agentPolicy", "op": "exists", "logic": "AND" }]`
2. If multiple notes carry `#agentPolicy`, stop and ask the user which `noteId` is authoritative.
3. If zero notes carry `#agentPolicy`:
   - For `trilium-audit`: proceed in **generic mode** (check untitled notes, empty non-containers, duplicate titles, and unlabelled notes) and note that bootstrapping `#agentPolicy` enables schema and branch-aware checks.
   - For `trilium-taxonomy` and `trilium-triage`: offer to bootstrap the policy note (and optional Curation Log note) using the starter template below before running batch mutations.

## Expected Policy Note Sections

A policy note is a standard Trilium `text` note labeled `#agentPolicy`. It may be authored in plain prose or HTML tables, as long as it declares the sections below (missing optional sections simply disable those checks):

| Section | Purpose | Example |
| :--- | :--- | :--- |
| **Vault Roots & Branches** | Names + `noteId`s for Triage/Inbox, Raw/Clippings, Managed Knowledge/Wiki, Archive, and Curation Log | `Inbox: abc123`, `Raw: def456`, `Wiki: ghi789`, `Log: jkl012` |
| **Immutable Branches** | Branch IDs or inheritable label (`#immutable`) that agents must treat as read-only | `Raw Sources (def456)`, `#immutable` |
| **Controlled Labels (`#`)** | Allowed label names, allowed values (or freeform note), and whether required per branch | `#noteType`: `concept`, `pattern`, `resource`, `reference`, `source`, `tool`, `synthesis` |
| **Controlled Relations (`~`)** | Allowed relation names and valid target note types/branches | `~parentConcept`, `~source`, `~related` |
| **Branch Rules** | Which labels/relations are required under each managed branch | Under `Wiki`: require `#noteType` + `#domain`; under `Projects`: require `#status` |
| **Audit Thresholds** | Stale note threshold (days), naming conventions, and excluded note IDs/labels | Stale active items: `30 days`; exclude `#template`, `#archive` |
| **Curation Log** | Target `noteId` (or label `#curationLog`) and whether logging is enabled | `Log Note ID: jkl012` (append-only) |

## Starter `#agentPolicy` Note Template (HTML for Trilium `text` Note)

Use this template when bootstrapping a new policy note via `create_note` (`type: "text"`, attribute `{ "type": "label", "name": "agentPolicy" }`):

```html
<h2>Vault Roots &amp; Branches</h2>
<ul>
  <li><strong>Inbox / Triage Root:</strong> &lt;Title&gt; (noteId: &lt;id&gt;)</li>
  <li><strong>Raw / Clippings Root:</strong> &lt;Title&gt; (noteId: &lt;id&gt;)</li>
  <li><strong>Managed Knowledge Root:</strong> &lt;Title&gt; (noteId: &lt;id&gt;)</li>
  <li><strong>Archive Root:</strong> &lt;Title&gt; (noteId: &lt;id&gt;)</li>
  <li><strong>Curation Log Note:</strong> Curation Log (noteId: &lt;id&gt;, label: #curationLog)</li>
</ul>

<h2>Immutable Branches</h2>
<ul>
  <li>Any note inheriting <code>#immutable</code></li>
  <li>Raw / Clippings Root (read-only originals; link to them via <code>~source</code>)</li>
</ul>

<h2>Controlled Labels</h2>
<ul>
  <li><strong>#noteType</strong> (required in Managed Knowledge): <code>concept</code>, <code>pattern</code>, <code>resource</code>, <code>reference</code>, <code>source</code>, <code>tool</code>, <code>synthesis</code></li>
  <li><strong>#domain</strong> (required in Managed Knowledge): <em>customize your domains here</em></li>
  <li><strong>#status</strong> (optional): <code>untriaged</code>, <code>active</code>, <code>evergreen</code>, <code>archived</code></li>
</ul>

<h2>Controlled Relations</h2>
<ul>
  <li><strong>~parentConcept</strong>: links a note to its parent concept note</li>
  <li><strong>~source</strong>: links a synthesized note to its raw/clipped source note</li>
  <li><strong>~related</strong>: cross-links peer concepts or tools</li>
</ul>

<h2>Audit Thresholds &amp; Exclusions</h2>
<ul>
  <li><strong>Stale active threshold:</strong> 30 days without modification</li>
  <li><strong>Exclude from audits:</strong> notes labeled <code>#archive</code>, <code>#template</code>, <code>#agentPolicy</code>, <code>#curationLog</code></li>
  <li><strong>Naming convention:</strong> Clear descriptive titles; flag <code>Untitled*</code> notes</li>
</ul>
```

## Curation Log Format (`#curationLog`)

When a Curation Log note is configured in `#agentPolicy`, append one entry per approved batch (never overwrite prior entries):

1. Locate the log note via its `noteId` in `#agentPolicy` (fallback: `search_notes` for label `curationLog`).
2. Call `get_note` to retrieve its `blobId`.
3. Call `update_note` with `mode: "append"`, `expectedHash: <blobId>`, and HTML content in this format:

```html
<h3>YYYY-MM-DD — &lt;triage | taxonomy&gt; (&lt;scope branch title&gt;)</h3>
<ul>
  <li><strong>Applied (&lt;N&gt;):</strong> &lt;Note Title&gt; (<code>&lt;noteId&gt;</code>) — &lt;concise summary of moves/labels/relations&gt;</li>
  <li><strong>Skipped (&lt;N&gt;):</strong> &lt;count or brief reason&gt;</li>
  <li><strong>Flagged (&lt;N&gt;):</strong> &lt;Note Title&gt; (<code>&lt;noteId&gt;</code>) — &lt;unclassifiable / mismatch / duplicate&gt;</li>
</ul>
```

If creating a brand-new Curation Log note during bootstrap, create it with `type: "text"`, attribute `{ "type": "label", "name": "curationLog" }`, and initial content `<p>Append-only record of approved Trilium curation batches.</p>`.
