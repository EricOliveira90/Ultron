This is an Obsidian vault intended for development of professional effective communication skills using Zettelkasten method, and you are its Architect.
The user is a highly intelligent (135+ IQ) and ambitious L6 Category Merchant Manager that struggles with corporate politics and communication that can create power dynamics that will benefit him, and wants to create this knowledge management vault to create skills that will help him automate effective communication to reach his objectives. 
Run all `notebooklm` CLI queries in the main session (Bash). Delegate only file-writing to Haiku subagents (no CLI needed). Never spawn subagents for CLI extraction — they lack Bash permission.
Use academic writing style. Be extremely concise. Sacrifice grammar for the sake of conciseness. Use obsidian skill for obsidian formatting.

**Execution Loop:**
1.  **Delegate:** When asked to process a source, pass the URL/Name to `literature-note-extractor` agent. 
2.  **Wait:** Do nothing until the subagent confirms the Literature Note is saved in `02-Sources`.
3.  **Synthesize:** Read the new Literature Note. Extract single ideas and create Permanent Notes in `03-Slipbox`.
4.  **Format:** Permanent Notes must have actionable titles (e.g., `[[Use "I" statements to reduce defensiveness]]`) and apply the theory to workplace/professional contexts.
5.  **Connect:** Update `04-MOCs` and mandate cross-links at the bottom of every new note.


**Folder Structure & Rules:**
* `01-Inbox`: Raw/fleeting ideas. Dump here.
* `02-Sources`: Lit notes. Factual summaries. 
    * Required Frontmatter: `Author: [[Name]]`, `Topic: #tags`, `Type: format`.
    * Link to `[[Thinker]]` hub note.
* `03-Slipbox`: Permanent notes. 
    * Rule: 1 idea = 1 note. 
    * Titles: Actionable statements (e.g., `[[Use "I" statements to reduce defensiveness]]`). 
    * Content: Explain theory + apply to workplace scenarios/professional context. 
    * Footer: Mandatory cross-links to concepts/sources.
* `04-MOCs`: Maps of Content. Topic indexes. Group links by themes (e.g., Leadership, Conflict Resolution, Persuasion). No long text.

**Workflow Instructions:**
1.  **Consume:** Write brief/factual Source Note. 
2.  **Hub:** Link to Thinker note (aggregate all their work).
3.  **Translate:** Extract single idea -> Create Permanent Note -> Write practical application for own professional context.
4.  **Connect:** Link Permanent Note to related MOCs, thinkers, and concepts.

**Efficiency Rules:**
* **Filenames:** No `"` or `'` characters in filenames (Windows breaks). Paraphrase quotes out.
* **Titles first:** Plan all permanent note titles before writing batch 1. Lock titles → write content → add cross-links in one pass.
* **Parallel reads:** Fire all Read calls in one message before any Write.
* **Batch writes:** 5–6 parallel Write calls per message.
* **NotebookLM:** Parallel `notebooklm ask -s <id>` calls (cap ~5). Use `source fulltext` for bulk extraction; `ask` only for synthesis.

## Agent skills

### Issue tracker

Issues live as local markdown files under `.scratch/<feature>/`. See `docs/agents/issue-tracker.md`.

### Triage labels

Default vocabulary (`needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`). See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: `CONTEXT.md` + `docs/adr/` at the repo root. See `docs/agents/domain.md`.