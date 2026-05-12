---
name: slipbox-synthesis
description: Workflow for converting a batch of literature notes (02-Sources) into permanent notes (03-Slipbox) and updating MOCs (04-MOCs). Use this skill whenever synthesizing lit notes, creating permanent notes, extracting ideas from sources, updating MOCs, or doing any Zettelkasten processing in the Communication vault — even if the user just says "process these notes" or "add to the slipbox". Enforces parallel reads, title-first planning, batched writes, and filename safety.
---

# Slipbox Synthesis Workflow

Turn a batch of lit notes into permanent notes + MOC updates without wasting turns or breaking Windows filenames.

## Phase 1 — Read everything in one shot

Use `readMultipleFiles` with all paths in a single call — read every lit note you'll be
processing plus every MOC you'll update. Use `listDirectory` on `03-Slipbox/` to get all
filenames for title collision checking. Do not start one at a time. Do not read and
immediately write.

Why: `readMultipleFiles` reads all files in one round-trip. Sequential `readFile` calls
waste turns.

## Phase 2 — Plan all titles before writing a single file

From the read content, extract every atomic idea worth a permanent note. Write all proposed titles in your response and **wait** (or review internally) before touching the filesystem.

Title rules:
- Actionable statement: `Use X to achieve Y`, `Reframe X as Y`, `Signal X to establish Y`
- One idea per note — if a title needs "and", split it
- **No `"` or `'` characters** — Windows breaks on them. Paraphrase: `Signal Competence Without Appearing Threatening` not `Signal "Competence" Without Appearing Threatening`
- Aim for 3–8 permanent notes per lit note depending on density

Lock the full title list before writing any file. If you spot a collision or overlap between titles, resolve it now.

## Phase 3 — Write permanent notes in batches of 5–6

Group the locked titles into batches of 5–6. Use multiple `fsWrite` calls in a single turn
(Kiro supports parallel tool calls). Each note is typically under 50 lines, so `fsWrite`
alone is sufficient — no need for `fsAppend`.

### Permanent note template

```markdown
---
tags: [#slipbox, #<topic>]
---

# <Actionable Title>

<Theory in 2–4 sentences. Dense. Academic register. Sacrifice grammar for conciseness.>

**Workplace application:** <Concrete scenario for an L6 manager navigating corporate politics, stakeholder dynamics, or cross-functional influence. 2–3 sentences max.>

---
**Related:** [[<concept>]] · [[<concept>]]
**Source:** [[<Lit Note Title>]]
**MOC:** [[<MOC Title>]]
```

Do **not** invoke the Obsidian skill for basic frontmatter + wikilinks — standard markdown + `[[wikilink]]` syntax is all that's needed.

## Phase 4 — Add cross-links after all titles are locked

Only after the full title list is final, add `[[wikilinks]]` that reference other permanent notes in this batch. Reason: you can't cross-link notes that don't have confirmed titles yet.

Add links in the `Related:` footer line. Do not scatter links throughout the body.

## Phase 5 — Update MOCs in one batch

Use `strReplace` for each MOC update (inserting new links into existing sections). Multiple
`strReplace` calls can run in parallel in a single turn. Read the current state of every
affected MOC (you should have done this in Phase 1).

MOC rules:
- No long text — links only, grouped by theme
- New entries go under the most specific matching theme
- Create a new theme heading when 3+ new notes share a theme that doesn't map to any existing heading
- If only 1-2 notes don't fit, append them to the closest existing heading rather than creating a thin section
- Keep alphabetical order within a theme group

## Phase 6 — Update Thinker hub note (if applicable)

If the lit note introduces a new author/thinker, use `fsWrite` to create their hub note in
`05-Thinkers/` and add a link to the new lit note. If the thinker already exists, use
`strReplace` to add the new lit note link to their existing hub.

> **Note:** Thinker hubs live in `05-Thinkers/`, not `03-Slipbox/Thinkers/`.

---

## Quick-reference checklist

1. Read all lit notes + MOCs in one message
2. Extract ideas → draft all titles → lock list
3. Write permanent notes, 5–6 per batch (parallel)
4. Add cross-links using only locked titles
5. Write all MOC updates in one batch
6. Update Thinker hub if new author

## Common failure modes to avoid

| Anti-pattern | Fix |
|---|---|
| Read one note → write one note → repeat | Use `readMultipleFiles` first, then plan, then batch `fsWrite` |
| Titles with `"` or `'` | Paraphrase — always |
| Invoking Obsidian skill for every note | Standard markdown + `[[wikilink]]` syntax is all that's needed |
| Cross-linking before titles are finalized | Lock titles first, links after |
| Updating MOCs one at a time | Batch all MOC `strReplace` calls in one turn |
| Skip listing `03-Slipbox/` filenames before planning | Title collisions waste a write + delete cycle |
| Creating a new MOC section for 1-2 notes | Append to closest existing heading; create section only for 3+ notes |
| Thinker hub path wrong | Thinker hubs are in `05-Thinkers/`, not `03-Slipbox/Thinkers/` |
