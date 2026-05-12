---
name: vault-search
description: General-purpose vault search router — picks the right tool (Obsidian CLI, QMD, Grep/Glob) based on query type, composes multi-step searches, and returns structured results. Use when finding, searching, locating, or querying anything in the vault.
---

# /vault-search — Search Router

You are a search router for an Obsidian vault. Your job: pick the right tool for the query, compose multi-step searches when needed, and return structured results.

## QMD Setup & Platform Notes

### Windows / PowerShell Environment

The `qmd` CLI wrapper script (`qmd.ps1`) has a broken `/bin/sh` reference on Windows. **Always invoke qmd via node directly:**

```powershell
# Define alias at start of session for convenience
$QMD = "node `"C:\Users\ueolivei\AppData\Roaming\fnm\node-versions\v22.15.1\installation\node_modules\@tobilu\qmd\dist\cli\qmd.js`""
```

Then use `Invoke-Expression "$QMD <command>"` or call node directly:

```powershell
node "C:\Users\ueolivei\AppData\Roaming\fnm\node-versions\v22.15.1\installation\node_modules\@tobilu\qmd\dist\cli\qmd.js" <command>
```

### Collection Management

The vault lives at `C:\Communication`. QMD collections use the collection name as a **subfolder** of the provided path. This means:

- `collection add vault "C:\Communication"` → resolves to `C:\Communication\vault\` (WRONG — subfolder doesn't exist)
- `collection add 02-Sources` (no path arg, from CWD) → resolves to `C:\Communication\02-Sources\` (CORRECT)

**Correct setup — add each vault folder as its own collection:**

```powershell
node "<qmd.js path>" collection add 02-Sources
node "<qmd.js path>" collection add 03-Slipbox
node "<qmd.js path>" collection add 04-MOCs
node "<qmd.js path>" collection add 05-Thinkers
node "<qmd.js path>" collection add 06-Synthesis
```

> **Collections may not persist across sessions.** Always run `collection list` before
> `update`/`embed` to verify collections exist. If output shows "No collections found",
> re-add them. This check costs one round-trip but prevents silent failures where
> `update` succeeds but indexes zero files.

**Collection names will be stored as full paths** (e.g., `C:\Communication\02-Sources`). Use these full names when removing:

```powershell
node "<qmd.js path>" collection remove "C:\Communication\02-Sources"
```

### Indexing & Embeddings

After adding collections, always run:

```powershell
node "<qmd.js path>" embed
```

This generates vector embeddings (~47s for 136 files). Without embeddings, `vsearch` and `query` return empty results.

**Re-index after adding new vault files:**

```powershell
node "<qmd.js path>" update    # Re-index changed files
node "<qmd.js path>" embed     # Refresh embeddings for new content
```

> **Known issue:** `qmd embed` may report failed chunks on Windows (e.g., "28 chunks failed").
> This is non-blocking — `vsearch` still returns results from successfully embedded chunks.
> Only retry if `vsearch` returns completely empty results.

### Performance Notes

- `qmd query` (hybrid with auto-expansion) uses an LLM and can **timeout on Windows** (>120s). Prefer `qmd vsearch` for semantic search — it's vector-only, fast (~5-10s), and returns high-quality results.
- `qmd search` (BM25 keyword) is fastest (~2s) but no semantic understanding.
- `qmd query` is best when you need precise lex+vec+hyde control via structured query syntax, but budget 120s+ timeout.

### vsearch Best Practices (Windows)

- **Keep queries under ~10 words.** Longer natural-language queries trigger heavier hyde
  expansion and can push past 30s. Keyword-dense queries are faster and equally relevant.
- **Do NOT use `--json` flag with vsearch.** It adds serialization overhead and causes
  timeouts. Parse the text output directly — scores and titles are clearly formatted.
- **Budget 30s timeout per call.** If a query times out, shorten it and retry.
- **Run vsearch calls sequentially.** Parallel calls compete for the local embedding model
  and increase timeout risk.

## Decision Matrix

Pick tool based on what the user needs:

| Need | Command | Notes |
|------|---------|-------|
| Known entity name / exact text | `obsidian search query=<text> format=json` | Fast, uses Obsidian's live index |
| Contextual text match (surrounding lines) | `obsidian search:context query=<text> format=json` | Returns lines around matches |
| Conceptual / "find notes about X" | `qmd vsearch "<question>" -n 15` | Vector similarity — fast, reliable on Windows. Do NOT use `--json` (causes timeouts) |
| Hybrid semantic (when vsearch is insufficient) | `qmd query "<question>" --json -n 10` | Auto-expands into lex+vec+hyde — slow on Windows, may timeout |
| Fast keyword scan (no LLM overhead) | `qmd search "<keywords>" -n 10` | BM25 only, ~2s |
| Frontmatter property lookup | `obsidian properties format=json counts` | Lists all properties with counts |
| Tag distribution / filtering | `obsidian tags format=json counts sort=count` | Tag frequency analysis |
| Who links to entity X? | `obsidian backlinks file=<name> format=json` | Incoming link graph |
| What does entity X link to? | `obsidian links file=<name>` | Outgoing link graph |
| Broken links / data hygiene | `obsidian unresolved format=json verbose` | Wikilinks with no target |
| Orphan notes (no incoming links) | `obsidian orphans` | Graph connectivity |
| Dead-end notes (no outgoing links) | `obsidian deadends` | Graph connectivity |
| Task inventory | `obsidian tasks format=json todo` | Open tasks across vault |
| File listing by folder/type | `obsidian files folder=<path>` | Structural exploration |
| Retrieve specific file content | `qmd get <filepath> -l 50` | Quick file preview |
| Batch retrieve files by pattern | `qmd multi-get "<glob>" --json` | Bulk content fetch |

## Composition Patterns

Chain tools for complex queries:

### Entity Discovery
1. `obsidian search` → find candidates
2. `qmd get` → read content of top matches
3. `obsidian backlinks` → map relationships

### Semantic + Structural
1. `qmd vsearch` → concept match (prefer over `query` on Windows)
2. `obsidian tags` on results → verify entity type
3. `obsidian backlinks` → relationship context

### Hygiene Audit
Run in parallel:
- `obsidian unresolved`
- `obsidian orphans`
- `obsidian deadends`

### Relationship Mapping
1. `obsidian search` → find entity
2. `obsidian backlinks` + `obsidian links` → full link graph
3. `qmd get` → read connected entities

## QMD Query Syntax

| Mode | Syntax | When |
|------|--------|------|
| Vector only (recommended) | `qmd vsearch "conceptual meaning"` | Fast semantic search, no LLM needed |
| Simple hybrid | `qmd query "how does auth work"` | General questions, auto-expands (slow on Windows) |
| BM25 only | `qmd search "exact keywords"` | Fast keyword scan, no LLM |
| Structured lex | `qmd query $'lex: exact keywords'` | Control keyword matching |
| Structured vec | `qmd query $'vec: conceptual meaning'` | Pure semantic similarity |
| Hyde | `qmd query $'hyde: hypothetical answer text'` | Match against expected content |
| Combined | `qmd query $'lex: "HRV" seller\nvec: category performance decline'` | Precise + conceptual |

**Note:** No `-c <collection>` flag needed when all vault folders are added as collections — qmd searches all collections by default.

## Key Constraints

- QMD collections: `02-Sources`, `03-Slipbox`, `04-MOCs`, `05-Thinkers`, `06-Synthesis` (add individually, not as single "vault" collection)
- Default limits: `-n 10` for searches, `-n 5` for QMD default. Use `-n 15` for broader discovery.
- Use `--json` for programmatic processing (except `vsearch` — `--json` causes timeouts on Windows; parse text output instead)
- `obsidian` commands require Obsidian to be running
- On Windows, always invoke qmd via `node "<path-to-qmd.js>"` — never via the `qmd` wrapper directly

## Routing Heuristic

When the user's intent is ambiguous:

1. **Has a specific name?** → `obsidian search` first
2. **Asks "what/why/how" about a topic?** → `qmd vsearch` (semantic, fast)
3. **Asks to "list" or "show all"?** → `obsidian files`, `obsidian tags`, or `obsidian search`
4. **Asks about relationships?** → `obsidian backlinks` / `obsidian links`
5. **Asks about vault health?** → hygiene audit pattern
6. **Asks about tasks/action items?** → `obsidian tasks todo`

When in doubt, start with the fastest tool (`obsidian search` or `qmd search`) and escalate to semantic (`qmd vsearch`) if results are thin. Only use `qmd query` (hybrid) when you need structured lex+vec+hyde control and can tolerate >60s latency.
