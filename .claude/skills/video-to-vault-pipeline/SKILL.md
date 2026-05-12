---
name: video-to-vault-pipeline
description: >
  End-to-end pipeline: takes a YouTube video (or batch of videos), extracts content via NotebookLM,
  creates literature notes, generates slipbox permanent notes, updates MOCs and thinker hubs, then
  runs cross-domain synthesis against the entire vault. Use when asked to "process this video",
  "add this video to the vault", "full pipeline on this URL", "video to vault", or any request
  that implies ingesting a video and integrating it into the knowledge base. This skill orchestrates
  notebooklm-bulk-extraction, slipbox-synthesis, vault-search, and cross-domain-synthesis into a
  single automated workflow.
---

# Video-to-Vault Pipeline

One command, five phases: **Extract → Source → Slipbox → Connect → Synthesize**.

Takes one or more YouTube URLs and produces fully integrated vault knowledge — literature notes,
permanent notes, MOC updates, thinker hub updates, and cross-domain synthesis notes — without
manual intervention between stages.

---

## Environment

This vault runs on **Windows 11 with PowerShell**. All CLI commands use PowerShell syntax:
- Environment variables: `$env:PYTHONIOENCODING="utf-8";` (NOT `PYTHONIOENCODING=utf-8`)
- All `notebooklm` commands that produce formatted output need the encoding prefix
- All `qmd` commands are invoked via `node "<qmd.js path>"` (the `qmd` wrapper is broken on Windows)

### Kiro Tool Mapping

| Action | Kiro Tool | Notes |
|--------|-----------|-------|
| Read one file | `readFile` or `readCode` | `readCode` preferred for code; either works for markdown |
| Read multiple files | `readMultipleFiles` | Use for batch reads (Phase 0, Phase 2a) — one call, all files |
| List directory | `listDirectory` | Use for `03-Slipbox/` title dedup, `06-Synthesis/` listing |
| Write new file | `fsWrite` + `fsAppend` | `fsWrite` for first ~50 lines, `fsAppend` for the rest |
| Edit existing file | `strReplace` | Use for MOC updates, synthesis upgrades |
| Delete file | `deleteFile` | Use for temp fulltext cleanup |
| Run shell command | `executePwsh` | All notebooklm/qmd CLI calls. Set `timeout` explicitly. |
| Search file content | `grepSearch` | Fallback when Obsidian CLI is unavailable |
| Find files by name | `fileSearch` | Fallback for file discovery |

**There are no subagents for extraction.** All extraction, lit note writing, and synthesis
happens inline in the main session. Skip any instructions about dispatching to
`literature-note-extractor` agents.

---

## Input

The user provides one or more YouTube URLs (or web source URLs). Optionally:
- A topic label for the NotebookLM notebook (default: inferred from video title)
- Whether to skip synthesis (default: run full pipeline)

---

## Phase 0 — Pre-Read (before any writing)

Before starting any phase that writes files, load the full vault context in one batch:

Use `readMultipleFiles` for all MOCs and thinker hubs in a single call:
- All MOCs in `04-MOCs/`
- All thinker hubs in `05-Thinkers/`

Use `listDirectory` for:
- `03-Slipbox/` (filenames only, for title dedup)
- `06-Synthesis/` (filenames for listing)

Then use `readMultipleFiles` again for all synthesis note contents (for dedup in Phase 5).

This is the single highest-leverage step in the pipeline. It prevents title collisions,
missed dedup, and backtracking. Do it once, hold the results for all subsequent phases.

---

## Phase 1 — Extract via NotebookLM

**Skill used:** `notebooklm-bulk-extraction`

> **Single-source fast path:** If processing only 1 URL, skip cross-source triage (1c) and
> do extraction + lit note writing inline — no subagent dispatch needed. Go straight from
> 1a → 1b → 1d → 1e.

### 1a. Create notebook, set context, and add sources

Use `executePwsh` with `timeout: 30000` for each command:

```powershell
# Create notebook — save the ID from output
$env:PYTHONIOENCODING="utf-8"; notebooklm notebook create --title "<Topic> Sources"

# IMMEDIATELY set context to avoid errors on subsequent commands
$env:PYTHONIOENCODING="utf-8"; notebooklm use <notebook_id>

# Add sources — URL is a positional arg, notebook via -n flag
$env:PYTHONIOENCODING="utf-8"; notebooklm source add "<url>" -n <notebook_id>
```

### 1b. Wait for processing and get source IDs

Use `executePwsh` with `timeout: 120000` for wait commands (sources can take 30-120s):

```powershell
# wait takes a SOURCE ID, not a notebook ID
# First get the source IDs:
$env:PYTHONIOENCODING="utf-8"; notebooklm source list --json

# Then wait for each source:
$env:PYTHONIOENCODING="utf-8"; notebooklm source wait <source_id>
```

### 1c. Cross-source triage (batches of 3+, skip for single source)

For 3+ sources, run a single orientation query:

```powershell
$env:PYTHONIOENCODING="utf-8"; notebooklm ask `
  "For each source in this notebook, list its title and 2-3 key ideas."
```

### 1d. Extract content per source

For each source, extract fulltext to a file (default output truncates):

```powershell
# IMPORTANT: Use -o flag to save full content — default stdout truncates at ~2000 chars
$env:PYTHONIOENCODING="utf-8"; notebooklm source fulltext <source_id> -o fulltext_<source_id>.txt
```

Then use `readFile` with `skipPruning: true` to read the saved file (the full transcript is
needed, not a pruned summary). If fulltext is empty/insufficient, fall back to ask:

```powershell
$env:PYTHONIOENCODING="utf-8"; notebooklm ask `
  "Summarize the core argument, key concepts, evidence, and conclusions of this source." `
  -s <source_id>
```

**Cleanup:** Use `deleteFile` to remove temporary fulltext files after reading.

### 1e. Identify the author/thinker

NotebookLM often returns only the video title with no author metadata. To identify the author:
1. Check if the video title or content matches an existing thinker in `05-Thinkers/`
2. If unknown, ask NotebookLM: `$env:PYTHONIOENCODING="utf-8"; notebooklm ask "Who is the speaker in this video? What is their full name?" -s <source_id>`
3. If still ambiguous, check the YouTube channel name from the URL

This is a cheap metadata lookup that prevents misattribution in the literature note.

### 1f. Create literature notes in `02-Sources/`

For each source, write a structured literature note using `fsWrite`. **Match the existing vault
style** — use `readFile` on 1-2 existing notes in `02-Sources/` first if unsure about formatting
conventions.

The actual vault convention (not a generic template):

```markdown
---
Author: "[[Thinker Name]]"
Topic: #tag1 #tag2 #tag3
Type: Video
Source: https://www.youtube.com/watch?v=<id>
---

# <Video Title>

By <Thinker Name>. <1-2 sentence context: who this is for, what angle it takes, what it's NOT about.>

## Key Concepts

- **<Concept Name>:** <Dense explanation. Can be multi-sentence but stays in one bullet.>
- **<Concept Name>:** <Same format. Bold the concept, explain inline.>

## Synthesis

<1 paragraph connecting the concepts into a system. How do they relate? What's the throughline?>

---
**Thinker:** [[<Thinker Name>]]
```

**Key differences from generic templates:**
- Author is quoted and wikilinked: `"[[Vicky Zhao]]"` not `[[Vicky Zhao]]`
- `Source:` URL in frontmatter — this is the only link back to the original video
- Single `## Key Concepts` section with bold inline terms, not separate Core Argument / Evidence / Conclusions sections
- `## Synthesis` paragraph at the end connecting the concepts
- Footer uses `**Thinker:**` not `**Source:**`

**Filename rules:** `<Thinker> - <Paraphrased Title>.md`. No `"`, `'`, `:`, `?`, `*` characters.

**Quality checks:**
- Frontmatter complete (Author wikilinked+quoted, Topic tags, Type, Source URL)
- Strictly factual — no subjective language
- Each bullet ≤ one paragraph

---

## Phase 2 — Generate Slipbox Permanent Notes

**Skill used:** `slipbox-synthesis`

### 2a. Read all new source notes + all existing MOCs in one shot

Use `readMultipleFiles` with all paths in a single call. Include:
- Every new literature note from Phase 1
- Every MOC in `04-MOCs/`
- Every thinker hub in `05-Thinkers/` that may be affected

Use `listDirectory` on `03-Slipbox/` to get all filenames for title collision checking.

> **Kiro note:** `readMultipleFiles` is the key tool here — it reads all files in one
> round-trip. Do NOT use sequential `readFile` calls.

### 2b. Plan all permanent note titles before writing

Extract every atomic idea worth a permanent note. Rules:
- Actionable statement titles: `Use X to achieve Y`, `Reframe X as Y`
- One idea per note — if title needs "and", split it
- No `"` or `'` in filenames
- Aim for 3-8 permanent notes per literature note depending on density
- Check against existing `03-Slipbox/` titles to avoid duplicates

**Lock the full title list before writing any file.**

### 2c. Write permanent notes in batches of 5-6

Use multiple `fsWrite` calls in a single turn (Kiro supports parallel tool calls).
Each note is typically under 50 lines, so `fsWrite` alone is sufficient — no need for `fsAppend`.

```markdown
---
tags: [#slipbox, #<topic>]
---

# <Actionable Title>

<Theory in 2-4 sentences. Dense. Academic register.>

**Workplace application:** <Concrete scenario for an L6 manager navigating corporate
politics, stakeholder dynamics, or cross-functional influence. 2-3 sentences max.>

---
**Related:** [[<concept>]] · [[<concept>]]
**Source:** [[<Lit Note Title>]]
**MOC:** [[<MOC Title>]]
```

### 2d. Add cross-links after all titles are locked

Only after the full title list is final, add `[[wikilinks]]` referencing other permanent
notes in this batch in the `Related:` footer.

---

## Phase 3 — Update MOCs and Thinker Hubs

**Skill used:** `slipbox-synthesis` (Phase 5-6)

### 3a. Update MOCs

Use `strReplace` for each MOC update (inserting new links into existing sections).
Multiple `strReplace` calls can run in parallel in a single turn.
- Add new permanent note links under the correct theme heading
- Create a new theme heading when 3+ new notes share a theme that doesn't map to any existing heading
- If only 1-2 notes don't fit, append them to the closest existing heading rather than creating a thin section
- Keep alphabetical order within theme groups
- Write all MOC updates as a single parallel batch

### 3b. Update or create Thinker hub notes

If the video introduces a new author/thinker:
- Create hub note in `05-Thinkers/<Thinker Name>.md`
- Link to the new literature note

If thinker already exists:
- Add link to the new literature note

---

## Phase 4 — Re-index Vault for Semantic Search

**Skill used:** `vault-search`

After new files are written, refresh the QMD index so synthesis search finds them.

### 4a. Check if collections exist

```powershell
node "C:\Users\ueolivei\AppData\Roaming\fnm\node-versions\v22.15.1\installation\node_modules\@tobilu\qmd\dist\cli\qmd.js" collection list
```

If output shows "No collections found", add each vault folder (run from workspace root):

```powershell
node "<qmd.js path>" collection add 02-Sources
node "<qmd.js path>" collection add 03-Slipbox
node "<qmd.js path>" collection add 04-MOCs
node "<qmd.js path>" collection add 05-Thinkers
node "<qmd.js path>" collection add 06-Synthesis
```

### 4b. Update index and embeddings

Use `executePwsh` with `timeout: 60000` for update and `timeout: 120000` for embed:

```powershell
node "C:\Users\ueolivei\AppData\Roaming\fnm\node-versions\v22.15.1\installation\node_modules\@tobilu\qmd\dist\cli\qmd.js" update
node "C:\Users\ueolivei\AppData\Roaming\fnm\node-versions\v22.15.1\installation\node_modules\@tobilu\qmd\dist\cli\qmd.js" embed
```

> **Known issue:** `qmd embed` may report failed chunks on Windows (e.g., "28 chunks failed").
> This is non-blocking — `vsearch` still returns results from successfully embedded chunks.
> Only retry if `vsearch` returns completely empty results.

This ensures the new slipbox notes and source notes are discoverable by vector search.

---

## Phase 5 — Cross-Domain Synthesis

**Skill used:** `cross-domain-synthesis`

### 5a. Extract core mechanisms from new content

From the new permanent notes, extract 3-5 core mechanisms per source — not topics,
but underlying causal logic. Write a one-sentence abstraction for each.

### 5b. Semantic search campaign

For each mechanism, run 4-6 `qmd vsearch` queries varying the angle. Use `-n 15` for
broad discovery. **Always use `vsearch` on Windows** (fast, 5-10s).

Use `executePwsh` with `timeout: 30000` for each vsearch call.

### vsearch Practical Guidance (Windows)

- **Keep queries under ~10 words.** Longer natural-language queries trigger heavier hyde
  expansion and can push past 30s. Keyword-dense queries complete faster.
- **Do NOT use `--json` flag with vsearch.** It adds overhead and can cause timeouts.
  Parse the text output directly — scores and titles are clearly formatted.
- **Budget 30s timeout per call.** If a query times out, shorten it and retry.
- **Run vsearch calls sequentially, not in parallel.** Parallel calls compete for the
  same local embedding model and increase timeout risk. Sequential is more reliable.

**Minimum coverage:** At least 2 queries per mechanism. Vary the relationship type probed
(don't run 4 analogy queries — spread across analogy, tension, complement, transfer).

**Stopping rule:** Stop searching a mechanism when the top 5 results are all from the same
source as the seed, or all score below 0.55. At that point, the vault doesn't have enough
distant-domain content to produce synthesis for that mechanism.

Query design — probe different relationship types:

| Relationship | Query Pattern |
|---|---|
| Analogy | "same mechanism, different domain" |
| Tension | "what contradicts this?" |
| Complement | "what's the missing half?" |
| Transfer | "method applied elsewhere" |
| Causation | "what causes this to work?" |
| Emergence | "what new thing appears when combined?" |

**Search breadth rule:** Don't search only within the obvious domain. The best synthesis
comes from the most distant domains sharing a mechanism.

### 5c. Deep read top candidates

Select 10-15 highest-scoring notes (score > 0.60) NOT from the same source. Read in full
via parallel batch reads.

### 5d. Connection analysis

Test each candidate against all 13 relationship types (Analogy, Tension, Complement,
Transfer, Causation, Abstraction/Instantiation, Constraint/Enablement, Sequence/Dependency,
Scale, Feedback Loop, Emergence, Negation/Inversion, Metaphorical Mapping).

Discard connections that are merely topical.

### 5e. Deduplication — check existing synthesis

Read all files in `06-Synthesis/`. For each candidate:

| Question | Action |
|---|---|
| Existing note captures same mechanism? | **Discard** |
| Existing note captures related mechanism, candidate adds new perspective? | **Upgrade** existing note |
| Candidate mechanism is genuinely distinct? | **Create** new note |

**Default to upgrade when in doubt.** Fewer, deeper notes > many shallow ones.

### 5f. Write synthesis notes

Only candidates passing all three importance filters:
1. Changes behavior (intrinsic value)
2. Connects 2+ thinkers (multi-source)
3. Gains value from multiple views (multi-perspective)

```markdown
---
tags:
  - synthesis
  - <relationship-type>
  - <domain-1>
  - <domain-2>
---

# <Descriptive title capturing the insight>

**Relationship type:** <Type> — <one-line why>
**Sources:** [[Source A]] × [[Source B]]
**Thinkers:** [[Thinker A]] · [[Thinker B]]

---

<Paragraph 1: What each source says independently>
<Paragraph 2: What emerges when combined — the novel insight>
<Paragraph 3: Why this matters / concrete application>

---
**Connected notes:** [[Note A]] · [[Note B]]
**MOC:** [[relevant MOCs]]
```

### 5g. Update MOCs with synthesis links

Add new synthesis notes under `### Cross-Domain Synthesis` section in each relevant MOC.

### Synthesis Yield Expectations

| Input | Expected creates + upgrades |
|---|---|
| 1 video, existing thinker | 1–3 total (creates + upgrades combined) |
| 1 video, new thinker | 2–3 total (new thinker = more novel connections) |
| 3+ videos, mixed thinkers | 3–5 total |

If you're producing 0, you may be filtering too aggressively or searching too narrowly.
If you're producing 5+ from a single video, you're likely creating shallow notes that
should be upgrades to existing synthesis or discarded entirely.

---

## Execution Summary Checklist

- [ ] **Phase 0:** All MOCs, thinker hubs, slipbox filenames, and synthesis notes read in one batch.
- [ ] **Phase 1:** NotebookLM notebook created, sources added, waited, extracted, lit notes written to `02-Sources/`
- [ ] **Phase 2:** All new lit notes + MOCs read in one shot. Titles planned and locked. Permanent notes written to `03-Slipbox/` in batches.
- [ ] **Phase 3:** MOCs updated with new permanent notes. Thinker hubs updated/created in `05-Thinkers/`.
- [ ] **Phase 4:** QMD index refreshed (`update` + `embed`).
- [ ] **Phase 5:** Mechanisms extracted, vsearch campaign run (sequentially, <10 word queries, no --json), candidates read, connections analyzed, deduplication done, synthesis notes written to `06-Synthesis/`, MOCs updated with synthesis links.

---

## Efficiency Rules

| Rule | Why |
|---|---|
| Use `readMultipleFiles` for batch reads | One call reads all files; sequential `readFile` wastes round-trips |
| Use `listDirectory` for filename checks | Cheaper than reading file contents when you only need titles |
| Lock all titles before writing any file | Can't cross-link notes with unconfirmed titles |
| Batch `fsWrite` calls 5-6 per turn | Kiro executes parallel tool calls in one turn |
| Use `strReplace` for MOC/synthesis edits | Surgical edits to existing files, not full rewrites |
| Use `vsearch` not `query` on Windows | `query` uses LLM expansion and times out (>120s) |
| Run vsearch sequentially, not in parallel | Parallel calls compete for embedding model and timeout |
| Keep vsearch queries under ~10 words | Longer queries trigger heavier hyde expansion, risk 30s+ |
| Do not use `--json` with vsearch | Adds overhead, causes timeouts; parse text output instead |
| Set explicit `timeout` on `executePwsh` | notebooklm wait: 120000, vsearch: 30000, embed: 120000 |
| No `"` or `'` in filenames | Windows breaks on them |
| Upgrade existing synthesis before creating new | Depth compounds; breadth fragments |
| Compare mechanisms not topics during dedup | Same mechanism can hide behind different titles |

---

## Failure Modes to Avoid

| Anti-pattern | Fix |
|---|---|
| Read one note → write one note → repeat | Read everything first, plan, then batch write |
| Skip QMD re-index before synthesis | New notes invisible to vsearch without `update` + `embed` |
| Search only within the video's domain | Best synthesis comes from most distant domains sharing a mechanism |
| Create synthesis for every connection found | Apply importance filter ruthlessly — behavior change + multi-source + multi-perspective |
| Skip dedup against existing `06-Synthesis/` | Always read existing synthesis first; upgrade > create |
| Run `qmd query` instead of `qmd vsearch` | `query` times out on Windows; `vsearch` is fast and sufficient |
| Use `--json` flag with vsearch | Adds overhead, causes timeouts; parse text output instead |
| Run vsearch calls in parallel | Parallel calls compete for local embedding model; run sequentially |
| Use long natural-language vsearch queries | Keep under ~10 words; keyword-dense queries are faster and more reliable |
| Forget to update MOCs after synthesis | Synthesis notes must appear in MOC cross-domain sections |
| Process sources sequentially | Parallel extraction (cap 5) saves significant time |
| Use `--url` flag with `source add` | URL is a positional arg; use `notebooklm source add "<url>" -n <id>` |
| Forget `notebooklm use <id>` after create | Context-dependent commands fail without it |
| Read fulltext from stdout | Default truncates at ~2000 chars; always use `-o <file>` flag |
| Assume QMD collections persist across sessions | Always check `collection list` before `update`/`embed` |
| Use `source wait <notebook_id>` | `wait` takes a source ID, not notebook ID |
| Use batch dispatch for single source | Single-source fast path: extract + write inline, skip subagent overhead |
| Assume author is obvious from video title | NotebookLM strips author metadata; check existing thinkers, ask NotebookLM, or check YouTube channel |
| Skip listing `03-Slipbox/` before planning titles | Title collisions waste a write + delete cycle; list filenames in Phase 2a |
| Create new MOC section for 1-2 notes | Append to closest existing heading; create section only for 3+ notes sharing a theme |
| Omit Source URL from lit note frontmatter | The URL is the only link back to the original video; always include it |
| Produce 5+ synthesis notes from one video | Likely too shallow; target 1-3 creates+upgrades per single video |
