---
name: notebooklm-bulk-extraction
description: >
  Bulk extraction workflow: process a batch of YouTube/web sources into Obsidian literature notes
  via NotebookLM. Use this skill whenever the user asks to process multiple sources, extract from
  NotebookLM, create lit notes from YouTube videos, or bulk-import sources into the vault.
  Invoke even if the user just says "process these sources" or "add these to NotebookLM" — the
  full workflow below should always run to avoid token waste and agent failures.
---

# NotebookLM Bulk Extraction Workflow

## Why this workflow exists

NotebookLM provides high-quality transcription and content extraction from YouTube videos and
web sources. This workflow orchestrates the CLI to add sources, wait for processing, extract
content, and write structured literature notes.

All extraction and lit note writing happens inline in the main session. There are no subagents
for this workflow in Kiro.

> **Single-source fast path:** For 1 source, skip cross-source triage (1d) entirely.
> Extract fulltext inline and write the lit note directly.

Two phases: **Setup** → **Extract & Write**.

---

## Environment

This workflow runs on **Windows 11 with PowerShell**. All CLI commands use PowerShell syntax:
- Environment variables: `$env:PYTHONIOENCODING="utf-8";` (NOT `PYTHONIOENCODING=utf-8`)
- All `notebooklm` commands that produce formatted output need the encoding prefix

### Kiro Tool Mapping

| Action | Kiro Tool | Notes |
|--------|-----------|-------|
| Run CLI commands | `executePwsh` | Set `timeout` explicitly: 30000 for most, 120000 for wait |
| Read extracted text | `readFile` with `skipPruning: true` | Full transcript needed, not pruned |
| Write lit note | `fsWrite` | Notes are under 50 lines, single call sufficient |
| Delete temp files | `deleteFile` | Clean up fulltext extraction files |
| Read existing notes | `readMultipleFiles` | Batch read for style matching |

---

## NotebookLM CLI Reference (Correct Syntax)

These are the verified correct invocations. The CLI has positional args — do NOT use `--url` or
pass notebook IDs as positional args to `source` commands.

```powershell
# Create notebook — returns notebook ID in output
$env:PYTHONIOENCODING="utf-8"; notebooklm notebook create --title "<Topic> Sources"

# IMMEDIATELY set context after creating (required for subsequent commands)
$env:PYTHONIOENCODING="utf-8"; notebooklm use <notebook_id>

# Add source — URL is POSITIONAL, notebook via -n flag
$env:PYTHONIOENCODING="utf-8"; notebooklm source add "<url>" -n <notebook_id>

# List sources (uses current notebook context)
$env:PYTHONIOENCODING="utf-8"; notebooklm source list --json

# Wait for a source — takes SOURCE ID, NOT notebook ID
$env:PYTHONIOENCODING="utf-8"; notebooklm source wait <source_id>

# Extract fulltext — use -o to save to file (stdout truncates at ~2000 chars)
$env:PYTHONIOENCODING="utf-8"; notebooklm source fulltext <source_id> -o <output_file.txt>

# Ask a question scoped to a source
$env:PYTHONIOENCODING="utf-8"; notebooklm ask "<question>" -s <source_id>

# Ask a question across all sources in notebook
$env:PYTHONIOENCODING="utf-8"; notebooklm ask "<question>"
```

---

## Phase 1: Setup (main session)

### 1a. Create notebook, set context, and add sources

```powershell
# Create notebook
$env:PYTHONIOENCODING="utf-8"; notebooklm notebook create --title "<Topic> Sources"

# Set context immediately — avoids "No notebook specified" errors
$env:PYTHONIOENCODING="utf-8"; notebooklm use <notebook_id>

# Add sources — URL is positional, notebook via -n flag
$env:PYTHONIOENCODING="utf-8"; notebooklm source add "<url1>" -n <notebook_id>
$env:PYTHONIOENCODING="utf-8"; notebooklm source add "<url2>" -n <notebook_id>
```

Save the notebook ID.

### 1b. Wait for processing

```powershell
# First get source IDs
$env:PYTHONIOENCODING="utf-8"; notebooklm source list --json

# Then wait for EACH SOURCE by its source ID (not notebook ID)
$env:PYTHONIOENCODING="utf-8"; notebooklm source wait <source_id_1>
$env:PYTHONIOENCODING="utf-8"; notebooklm source wait <source_id_2>
```

### 1c. Get source IDs

```powershell
$env:PYTHONIOENCODING="utf-8"; notebooklm source list --json
```

Save the list of `{ source_id, title }` pairs. This is the only content the main session needs.

### 1d. Optional: cross-source triage query

For large batches (3+ sources), a single cross-notebook query gives orientation before dispatching:

```powershell
$env:PYTHONIOENCODING="utf-8"; notebooklm ask `
  "For each source in this notebook, list its title and 2-3 key ideas."
```

Use output to flag which sources need targeted `ask` vs. `fulltext` only. Main session reads
this one summary — not per-source content.

> **Skip for single source.** Triage adds a round-trip with no value when there's only one source.

---

## Phase 2: Extract and Write

For each source, extract fulltext and write the literature note inline:

1. Extract fulltext: `$env:PYTHONIOENCODING="utf-8"; notebooklm source fulltext <source_id> -o fulltext_<source_id>.txt`
2. Read the file with `readFile` (use `skipPruning: true` — full transcript needed)
3. If fulltext is empty/insufficient, fall back to `notebooklm ask` scoped to the source
4. Write the literature note with `fsWrite` to `02-Sources/`
5. Clean up temp file with `deleteFile`

For multiple sources, process sequentially (each source needs its fulltext read before writing).

---

## Summary checklist

- [ ] Notebook created, context set with `notebooklm use <id>`
- [ ] Sources added (URL as positional arg, notebook via `-n`)
- [ ] `source wait <source_id>` confirmed for each source before extraction
- [ ] Fulltext extracted via `-o <file>` flag (not stdout, which truncates)
- [ ] Fulltext read with `readFile` using `skipPruning: true`
- [ ] Lit note written with `fsWrite` to `02-Sources/`
- [ ] Temp fulltext files cleaned up with `deleteFile`
- [ ] Filenames contain no quote characters
