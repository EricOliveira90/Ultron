---
name: cross-domain-synthesis
description: >
  Generate novel insights by cross-referencing new vault content against existing notes.
  Use when asked to find connections, synthesize ideas, create cross-domain links, find
  emergent patterns, or produce new thinking from existing vault knowledge. Invoke even
  if the user just says "find connections", "what relates to this", "synthesize", or
  "cross-reference". Combines semantic search (qmd vsearch) with deep reading and
  structured relationship analysis to produce ranked synthesis notes.
---

# Cross-Domain Synthesis Workflow

Turn new vault content into novel insights by systematically cross-referencing it against the existing knowledge base. The goal is not summarization — it's producing ideas that don't exist in any single note but emerge from the intersection of two or more.

## Core Principle

Every note in the vault encodes a principle at a specific level of abstraction. Synthesis happens when you **abstract a principle from its original context** and discover it operates identically in a different domain. The technique is: strip the context, keep the mechanism, scan for the mechanism elsewhere.

## Output: 06-Synthesis Folder

Synthesis notes are a distinct note type. They live in `06-Synthesis/`, one insight per file. They are NOT slipbox notes (03-Slipbox) — slipbox notes capture ideas from a single source; synthesis notes capture ideas that emerge from the intersection of multiple sources.

### Importance Filter — What Qualifies for 06-Synthesis

A synthesis must pass ALL three criteria:

1. **Intrinsic value** — The insight changes how you would act in a real situation. If reading it doesn't make you do something differently, it's not worth filing.
2. **Multi-source connections** — The insight connects ideas from at least 2 different thinkers/sources. More sources = higher confidence the pattern is real, not coincidental.
3. **Multi-perspective value** — The same concept gains additional value when viewed from multiple angles. The strongest synthesis notes are those where the insight is richer because it was seen through different lenses (e.g., the same structural move viewed as both a power move AND a collaboration move).

Discard synthesis candidates that are:
- Merely topical ("both are about communication")
- Subsumed by a stronger synthesis that covers the same ground
- Too conceptual to produce a concrete behavioral change
- Obvious to anyone who read both source notes independently

## Relationship Types

Use these 13 relationship types to classify and discover connections. Each type has a different discovery strategy and produces a different kind of insight.

### Primary Types (most common, highest synthesis yield)

| Type | Definition | Discovery Question |
|------|-----------|-------------------|
| **Analogy** | A works like B in a surprising way | "What does this remind me of from a completely different context?" |
| **Tension** | A contradicts B — exploring why both can be true reveals something deeper | "What in the vault seems to say the opposite? Why might both be right?" |
| **Complement** | A solves a weakness in B, or vice versa — together they cover ground neither could alone | "What's missing from this idea? What other idea fills that gap?" |
| **Transfer** | A method from one field applied to a problem in another | "Could this technique work in a completely different domain?" |

### Mechanistic Types (explain WHY things work)

| Type | Definition | Discovery Question |
|------|-----------|-------------------|
| **Causation** | A causes or enables B — not correlation, but the mechanism | "What is the causal chain? Which lever actually produces the effect?" |
| **Abstraction / Instantiation** | A is a general principle; B is a specific case (or vice versa) | "Is this a specific case of something more general? Or a general case of something specific?" |
| **Constraint / Enablement** | A sets the boundaries within which B operates | "What makes this possible? What limits it? Where does the creative work happen?" |

### Structural Types (explain HOW things relate)

| Type | Definition | Discovery Question |
|------|-----------|-------------------|
| **Sequence / Dependency** | A must come before B — understanding prerequisites is its own insight | "What must be true first? What's the dependency graph?" |
| **Scale Relationship** | A behaves differently at B's scale — resistance to naive scaling | "Does this still work at 10x? At 0.1x? What breaks?" |
| **Feedback Loop** | A influences B, which influences A — reinforcing or balancing | "Does this create a virtuous cycle? A vicious one? What breaks the loop?" |

### Emergent Types (produce qualitatively new ideas)

| Type | Definition | Discovery Question |
|------|-----------|-------------------|
| **Emergence** | A and B together produce a property neither possesses — qualitatively new, not just additive | "What appears when these two ideas combine that neither contains alone?" |
| **Negation / Inversion** | A is what B is not — defining by opposite | "What is this the opposite of? What does the negative space reveal?" |
| **Metaphorical Mapping** | A provides an entire framework for thinking about B, not just one comparison | "Does this idea provide a whole lens for rethinking another domain?" |

## Phase 1 — Load the Seed Content

Read the new/target content thoroughly. Extract 3-5 **core mechanisms** — not topics, not summaries, but the underlying causal logic. For each mechanism, write a one-sentence abstraction.

Example:
- Topic: "Prepare for nonlinear conversations"
- Mechanism: "Hierarchical knowledge structures survive random-access queries; sequential structures don't"
- Abstraction: "Organize knowledge by structural relationships, not by sequence of discovery"

The abstraction is what you search for — it's domain-agnostic and will match across contexts.

## Phase 2 — Semantic Search Campaign

Run 4-6 `qmd vsearch` queries per seed mechanism, varying the angle. **Always use `vsearch` on Windows** — it's vector-only, completes in 5-10s, and returns high-quality results. Use `-n 15` for broad discovery.

### vsearch Practical Guidance (Windows)

- **Keep queries under ~10 words.** Longer natural-language queries trigger heavier hyde
  expansion and can push past 30s. Keyword-dense queries complete faster and return
  equally relevant results.
- **Do NOT use `--json` flag with vsearch.** It adds serialization overhead and can cause
  timeouts. Parse the text output directly — scores and titles are clearly formatted.
- **Budget 30s timeout per call.** If a query times out, shorten it and retry with a
  more keyword-dense version rather than switching to `query`.
- **Run vsearch calls sequentially, not in parallel.** Parallel calls compete for the
  same local embedding model and increase timeout risk. Sequential is more reliable.

### Query Design Strategy

For each mechanism, construct queries that probe different relationship types:

| Relationship Type | Query Pattern | Example |
|---|---|---|
| Analogy | "same mechanism, different domain" | `vsearch "reframing confrontation into collaborative problem solving"` |
| Tension | "what contradicts this?" | `vsearch "when defending your position is the right move"` |
| Complement | "what's the missing half?" | `vsearch "preparation frameworks that create flexibility under uncertainty"` |
| Transfer | "method applied elsewhere" | `vsearch "cognitive load limits working memory capacity under pressure"` |
| Causation | "what causes this to work?" | `vsearch "why does practice under pressure improve real-time performance"` |
| Emergence | "what new thing appears when combined?" | `vsearch "physiology hacks that free mental bandwidth"` |
| Negation | "what is this the opposite of?" | `vsearch "when linear sequential preparation is the right approach"` |
| Scale | "does this break at different scales?" | `vsearch "organizational power dynamics in group settings versus one on one"` |

**Run searches sequentially** — parallel vsearch calls compete for the local embedding model
on Windows and increase timeout risk. Sequential is more reliable.

### Search Sufficiency

**Minimum coverage:** At least 2 queries per mechanism. Vary the relationship type probed
across queries (don't run 4 analogy queries — spread across analogy, tension, complement, transfer).

**Stopping rule:** Stop searching a mechanism when the top 5 results are all from the same
source as the seed, or all score below 0.55. At that point, the vault doesn't have enough
distant-domain content to produce synthesis for that mechanism.

### Search Breadth Rule

Don't search only within the obvious domain. The best synthesis comes from the **most distant** domains that share a mechanism. If the seed is about communication, also search negotiation, power dynamics, career strategy, cognitive science.

## Phase 3 — Deep Read the Top Candidates

From search results, select the 10-15 highest-scoring notes that are NOT from the same source as the seed content. Use `readMultipleFiles` with all candidate paths in a single call.

**Selection criteria:**
- Score > 0.60 in vsearch results
- From a different thinker/source than the seed
- Contains a mechanism, not just a topic overlap

## Phase 4 — Connection Analysis

For each candidate note, test against ALL 13 relationship types using the discovery questions. Most notes will match 0-2 types. The rare note that matches 3+ types is almost always worth a synthesis note.

**Discard connections that are merely topical** — "both are about communication" is not a synthesis. The connection must produce a new idea that doesn't exist in either note alone.

## Phase 5 — Deduplication: Check Existing Synthesis Before Creating

**This phase is mandatory.** Before writing any new synthesis note, compare every candidate against what already exists in `06-Synthesis/`. The vault should accumulate fewer, stronger synthesis notes over time — not a growing pile of overlapping ones.

### 5a. Read all existing synthesis notes

Use `listDirectory` on `06-Synthesis/` to get filenames, then `readMultipleFiles` to read all
contents in one call. This is a one-time cost per session — do it once, hold the results for
all candidates.

### 5b. For each candidate, run the Overlap Test

Compare the candidate's **core mechanism** (not its topic or title) against each existing synthesis note. Ask three questions:

| Question | If Yes → |
|----------|----------|
| Does an existing note already capture this exact mechanism? | **Discard** — the candidate is redundant. |
| Does an existing note capture a *related* mechanism, and the candidate adds a new source, a new relationship type, or a new perspective that makes the existing note stronger? | **Upgrade** — improve the existing note instead of creating a new one. |
| Is the candidate's mechanism genuinely distinct from everything in `06-Synthesis/`? | **Create** — write a new synthesis note. |

### 5c. How to Upgrade an Existing Synthesis Note

When upgrading, the existing note gets richer — never weaker. Follow these rules:

1. **Add the new source/thinker** to the `Sources:` and `Thinkers:` lines in the frontmatter area.
2. **Add the new relationship type** to the `tags:` if it introduces one not already present.
3. **Weave the new perspective into the body.** Don't append a disconnected paragraph — integrate it so the note reads as a unified insight that was always this rich. The new perspective should deepen or reframe the existing argument, not sit alongside it. Use `strReplace` for surgical edits.
4. **Add new connected notes** to the `Connected notes:` footer.
5. **Update MOCs** if the upgraded note now belongs in a MOC it wasn't previously linked to.
6. **Do NOT change the filename** unless the original title is now misleading. Renaming breaks existing wikilinks across the vault. If you must rename, update all backlinks.

### 5d. Decision Examples

| Candidate | Existing Note | Verdict | Reasoning |
|-----------|--------------|---------|-----------|
| "Labeling in exec meetings works like calibrated questions in negotiation" | "Assumption surfacing is the executive meeting version of calibrated questions" | **Upgrade** — labeling is a new technique (from Voss) that strengthens the same analogy with a different mechanism | Add labeling as a second transfer pathway in the existing note |
| "GPS framework helps you navigate nonlinear conversations" | "BLUF plus GPS forms the complete executive communication stack" | **Discard** — GPS alone is already covered as half of the existing complement | The existing note already captures GPS's role; a standalone GPS note is weaker |
| "Pfeffer's resource control creates the same information asymmetry Voss exploits in negotiation" | (nothing in 06-Synthesis about resource control + information asymmetry) | **Create** — genuinely new mechanism connecting power dynamics to negotiation information theory | New note warranted |
| "Working memory limits explain why scripted openings work" | "Cognitive load is the hidden mechanism behind both muscle memory and executive presence" | **Upgrade** — scripted openings are a new instantiation of the same causal mechanism | Add scripted openings as another example in the existing note's causal chain |

### 5e. When in Doubt: Upgrade

If you're unsure whether a candidate is distinct enough for a new note, default to upgrading the closest existing note. The bar for creating a new synthesis note should be high. A vault with 7 deep, multi-perspective synthesis notes is more valuable than one with 20 shallow ones.

The test: **would a reader benefit from seeing these as two separate notes, or would they benefit more from seeing them as one note with richer evidence?** If the latter, upgrade.

## Phase 6 — Synthesis Generation & Importance Evaluation

For each candidate that passed Phase 5 as **Create**, evaluate against the importance filter:

1. **Does it change behavior?** (intrinsic value)
2. **Does it connect 2+ thinkers?** (multi-source)
3. **Does the same concept gain value from multiple views?** (multi-perspective)

Only connections passing all three become synthesis notes.

### Synthesis Note Template

File location: `06-Synthesis/<descriptive-title>.md`

**Filename rules:** No `"`, `'`, `:`, `?`, `*` characters. Use descriptive titles that capture the insight, not the relationship type.

```markdown
---
tags:
  - synthesis
  - <relationship-type>
  - <domain-1>
  - <domain-2>
  - <additional-topic-tags>
---

# <Descriptive title capturing the insight>

**Relationship type:** <Type> — <one-line description of why this type>
**Sources:** [[Source A]] × [[Source B]] × [[Source C]]
**Thinkers:** [[Thinker A]] · [[Thinker B]]

---

<3-4 paragraphs:>
<Paragraph 1: What each source says independently>
<Paragraph 2: What emerges when you combine them — the novel insight>
<Paragraph 3: Why this matters / concrete application>

---
**Connected notes:** [[Note A]] · [[Note B]] · [[Note C]]
**MOC:** [[relevant MOCs]]
```

## Phase 7 — Update MOCs

Add a `### Cross-Domain Synthesis` section to each relevant MOC. List only the synthesis notes that connect to that MOC's domain. Add the section before the footer (Related MOCs / Thinkers).

## Synthesis Yield Expectations

| Input | Expected creates + upgrades |
|---|---|
| 1 source, existing thinker | 1–3 total (creates + upgrades combined) |
| 1 source, new thinker | 2–3 total (new thinker = more novel connections) |
| 3+ sources, mixed thinkers | 3–5 total |

If you're producing 0, you may be filtering too aggressively or searching too narrowly
(check: are you only searching within the seed's domain?). If you're producing 5+ from a
single source, you're likely creating shallow notes that should be upgrades to existing
synthesis or discarded entirely. The importance filter exists to prevent note inflation.

## Lessons Learned (Operational)

1. **Abstract the mechanism before searching.** Searching for "nonlinear conversations" finds only communication notes. Searching for "hierarchical structures that survive random access" finds negotiation prep, decision-making, and cognitive science.

2. **vsearch > query on Windows.** The `qmd query` hybrid mode uses LLM expansion and routinely times out (>120s). `qmd vsearch` is vector-only, completes in 5-10s, and returns equally useful results.

3. **Read candidates in full, not just snippets.** Search result snippets are often from the wrong section. The synthesis-worthy content is frequently in the "Workplace application" paragraph or the "Related" links.

4. **The best connections are between the most distant domains.** Voss (hostage negotiation) + Zhao (exec communication) + Pfeffer (organizational power) produced richer synthesis than any two communication sources combined.

5. **Tension connections are underrated.** When two notes seem to contradict each other, the resolution is often the most valuable insight.

6. **Emergence is distinct from complement.** Complement = they cover each other's weaknesses. Emergence = something qualitatively new appears that neither contains. The latter is rarer and more valuable.

7. **Check for existing slipbox coverage before creating synthesis.** Read the full `03-Slipbox/` listing first. Many "novel" connections already exist as permanent notes.

8. **Batch your reads.** Use `readMultipleFiles` for all independent reads in one call. For vsearch, run sequentially (parallel competes for the embedding model).

9. **One insight per file.** Never put multiple synthesis ideas in a single note. Each synthesis note should be independently linkable, taggable, and discoverable.

10. **Discard ruthlessly.** Not every connection is worth filing. If a synthesis is subsumed by a stronger one, or too conceptual to change behavior, drop it. Quality over quantity.

11. **Upgrade before you create.** The default instinct is to create a new note for every new connection. Resist it. Read `06-Synthesis/` first and ask: "Does this make an existing note stronger?" A synthesis note that connects 4 thinkers across 3 relationship types is dramatically more valuable than two notes with 2 thinkers each. Depth compounds; breadth fragments.

12. **Compare mechanisms, not topics.** Two synthesis notes can have completely different titles and topics but encode the same underlying mechanism. "Physiology offloads cognitive load" and "Scripted openings offload cognitive load" are the same mechanism (automation frees working memory) — they belong in one note, not two.

13. **MOC section creation has a threshold.** Don't create a new MOC section for 1-2 notes — append to the closest existing heading. Create a new section only when 3+ notes share a theme that doesn't map to any existing heading. Thin sections fragment the MOC without adding navigational value.

14. **vsearch queries should be short and keyword-dense.** Long natural-language queries trigger heavier hyde expansion and timeout on Windows. "reciprocity give first networking relationships" works better than "give value first before asking for anything to trigger reciprocity and build genuine relationships." Under 10 words is the sweet spot.

15. **Never use `--json` with vsearch.** It adds serialization overhead that causes timeouts. Parse the text output directly — scores and titles are clearly formatted in the default output.

16. **Run vsearch sequentially, not in parallel.** Parallel calls compete for the local embedding model and increase timeout risk. Sequential calls are more reliable and still fast enough (5-10s each).
