---
name: mental-model-builder
description: >
  Build situational decision frameworks (mental models) from competing approaches within
  a MOC. Use when asked to create a mental model, build a decision framework, resolve
  competing approaches, find when to use which technique, create a situational guide,
  or produce actionable frameworks from vault knowledge. Invoke even if the user just says
  "mental model", "decision framework", "when should I use X vs Y", "which approach is
  best", "build a framework", or "resolve the tension between". Combines dialectical
  decomposition with external research to produce frameworks that prescribe which approach
  to deploy based on real-time situational diagnosis.
---

# Mental Model Builder Workflow

Turn competing approaches within a MOC into a situational decision framework that tells the user which approach to deploy based on real-time diagnosis of situational variables.

## Core Principle

Mental models sit above synthesis in the vault hierarchy. Where synthesis discovers that two ideas share a hidden mechanism, a mental model asks: "Given that multiple valid approaches exist for the same problem domain, which one should I use when, and why?" The intellectual method is dialectical: thesis (Approach A), antithesis (Approach B), synthesis (the situational conditions under which each is optimal). The output is not "both are right" — it is "A is right when X, B is right when Y, and here is how to detect X vs Y in real time."

## Vault Hierarchy

```
02-Sources     → raw knowledge from thinkers
03-Slipbox     → atomic ideas (1 idea, 1 context)
06-Synthesis   → emergent insights across thinkers (mechanism discovery)
07-Mental-Models → situational decision frameworks (when to use which)
04-MOCs        → navigation layer linking all of the above
```

Mental models are the most processed, most actionable layer. They are what the user consults when in a meeting and needs to decide how to respond right now.

## Academic Grounding

Three academic traditions inform this workflow:

1. **Contingency Theory** (Fiedler, Hersey-Blanchard) — no single approach is universally best; effectiveness depends on situational variables. The skill's core insight: identify the variables.
2. **Dialectical Method** (Hegel) — thesis/antithesis/synthesis. Competing views are resolved not by picking a winner but by finding the conditions under which each is true.
3. **Cynefin Framework** (Snowden) — different problem domains require fundamentally different response strategies. The first job is classifying the situation, not choosing the technique.

## When to Create a Mental Model

A mental model is warranted when ALL three conditions are met:

1. **Multiple valid approaches exist** — at least 2 (ideally 3+) thinkers prescribe different actions for the same problem domain.
2. **The approaches genuinely conflict** — not just different vocabulary for the same move, but structurally different prescriptions that would produce different outcomes if applied to the same situation.
3. **Situational variables determine which is optimal** — the approaches are not ranked (A > B always) but contingent (A > B when X; B > A when Y).

Do NOT create a mental model when:
- The approaches are complementary, not competing (that is a synthesis note)
- One approach strictly dominates the other in all situations (that is a slipbox note)
- The "tension" is merely terminological (different words, same mechanism)

## Phase 1 — Select MOC and Load All Content

### 1a. Choose the source MOC

The user will either specify a MOC or describe a problem domain. If they describe a domain, map it to the most relevant MOC in `04-MOCs/`.

### 1b. Read everything in one shot

Use `readMultipleFiles` with all paths in a single call:
- The source MOC
- ALL slipbox notes linked from the MOC
- ALL synthesis notes linked from the MOC
- Any other MOCs referenced in the footer (for cross-domain approaches)

Use `listDirectory` on `03-Slipbox/`, `06-Synthesis/`, and `07-Mental-Models/` to check for existing content and avoid collisions.

**Why batch:** `readMultipleFiles` reads all files in one round-trip. Sequential reads waste turns. You need the full picture before identifying tension clusters.

### 1c. Read source literature notes if needed

If slipbox notes reference source material that would clarify the thinker's full argument, read the relevant `02-Sources/` notes. This is especially important when the slipbox note is a compressed version that loses the nuance needed for dialectical decomposition.

## Phase 2 — Identify Tension Clusters

A tension cluster is a group of 2+ notes that address the **same core problem** but prescribe **different or contradictory actions**.

### How to find tension clusters

1. Group all slipbox notes by the problem they solve (not by thinker or topic)
2. Within each group, identify notes that prescribe different opening moves, sequences, or strategies
3. Verify the tension is real — not just different vocabulary for the same mechanism

### Tension validation checklist

| Check | If No → |
|-------|---------|
| Do the approaches prescribe different observable behaviors? | Not a real tension — likely a synthesis candidate instead |
| Would applying Approach A in Approach B's ideal situation produce a worse outcome? | Not a real tension — they may be complementary |
| Can you articulate a specific situation where A beats B AND a specific situation where B beats A? | Not a real tension — one may strictly dominate |

### Minimum viable tension

A mental model requires at least **2 competing approaches from 2 different thinkers**. The strongest mental models have **3+ approaches from 3+ thinkers** — this produces a richer decision space with more discriminators.

### Output of this phase

A structured list:
```
Tension Cluster: [Problem Domain Name]
- Approach A: [Name] ([Thinker]) — [1-sentence prescription]
- Approach B: [Name] ([Thinker]) — [1-sentence prescription]
- Approach C: [Name] ([Thinker]) — [1-sentence prescription] (if applicable)
```

Present this to the user for confirmation before proceeding. The user may want to adjust the framing, add approaches, or redirect to a different tension cluster.

## Phase 3 — Dialectical Decomposition

For each pair of competing approaches, perform the thesis/antithesis/synthesis analysis:

### 3a. Thesis — Approach A's claim

- What does Approach A prescribe?
- What is the underlying mechanism (why does it work)?
- What implicit assumptions does it make about the situation?
- What evidence supports it?

### 3b. Antithesis — Approach B's claim

Same four questions for Approach B.

### 3c. Synthesis — The situational resolution

This is the critical intellectual step. Ask:
- **Under what conditions is A superior to B?** Be specific — not "when it's appropriate" but "when the counterpart's resistance is emotional rather than rational."
- **Under what conditions is B superior to A?** Same specificity.
- **What situational variable discriminates between these conditions?** This becomes a discriminator.
- **How would the actor detect this variable in real time?** This becomes the detection cue.

### 3d. Repeat for all pairs

With 3 approaches, you have 3 pairs (A-B, A-C, B-C). Each pair may surface the same discriminator from a different angle, or may surface a new one. Collect all unique discriminators.

### Discriminator quality criteria

A good discriminator is:
- **Observable in real time** — the actor can detect it during the interaction, not only in retrospect
- **Binary or categorical** — not a continuous spectrum (unless the spectrum has clear thresholds)
- **Causally linked to approach effectiveness** — not just correlated, but the reason one approach works better
- **Independent of the other discriminators** — each adds new information

Aim for 2-4 discriminators. Fewer than 2 means the model is too simple (probably one approach dominates). More than 4 means the model is too complex to use under pressure — consolidate or prioritize.

## Phase 4 — Research Gap Analysis

The vault may not contain enough information to determine the situational discriminators or to ground them in evidence. This phase fills the gaps.

### 4a. Identify what is missing

For each discriminator, ask:
- Is there empirical evidence that this variable determines approach effectiveness?
- Does the vault contain this evidence, or only the thinker's assertion?
- Are there known boundary conditions, exceptions, or moderating variables?

### 4b. Conduct external research

Use `remote_web_search` to find:
- Academic research on the underlying psychology/mechanism
- Empirical studies on when each approach works/fails
- Established frameworks that map to the same problem domain (e.g., Thomas-Kilmann, Cynefin, Hersey-Blanchard)
- Adjacent domain knowledge that illuminates boundary conditions

### 4c. Research query strategy

| What you need | Search pattern | Example |
|---------------|---------------|---------|
| When does Approach A fail? | "[approach] backfire OR fail OR limitation research" | "empathy backfire negotiation power asymmetry research" |
| Established frameworks for this domain | "[domain] situational model framework academic" | "conflict management situational model framework academic" |
| Empirical evidence for a discriminator | "[discriminator variable] effect on [outcome] study" | "power differential effect on negotiation style effectiveness" |
| Boundary conditions | "when does [approach] not work [domain]" | "when does assertiveness not work organizational politics" |

### 4d. Integrate research findings

Research findings serve three purposes:
1. **Validate discriminators** — confirm that the situational variable actually determines effectiveness
2. **Add nuance** — discover moderating variables (e.g., gender effects, cultural variation)
3. **Flag gaps** — identify what remains unknown (these go in the Research Gaps section)

Use `webFetch` for deeper reading when search snippets are insufficient. Cite sources in the final note.

## Phase 5 — Build the Decision Framework

### 5a. Choose the framework format

The format depends on the number and type of discriminators:

| Discriminators | Format | When to use |
|---------------|--------|-------------|
| 1 categorical variable | **Spectrum** | Single variable with 2-3 categories, each mapping to an approach |
| 2 categorical variables | **Matrix (2×2 or 2×3)** | Two independent variables that interact to determine the approach |
| 2-3 variables with dependencies | **Decision tree** | Variables must be evaluated in sequence (one depends on another) |
| 1 variable with fuzzy boundaries | **Domain map** (Cynefin-style) | Situations are hard to categorize cleanly; the map helps with boundary cases |

The proof-of-concept used a 3×3 matrix (resistance type × power differential) with a modifier (relationship continuity). This is the most common format for 3-approach models.

### 5b. Populate the framework

For each cell/branch/region:
- Which approach does it prescribe?
- Why? (1 sentence linking the discriminator values to the approach's mechanism)
- What is the risk of misapplying a different approach here?

### 5c. Add transition patterns (Hybrid Sequences)

Real interactions shift between situations. The framework must account for:
- **Common transition patterns** — e.g., emotional resistance → rational resistance after empathy clears the emotion
- **Bridge tools** — techniques that work at the boundary between two approaches (e.g., "How am I supposed to do that?" bridges empathy and power)
- **Diagnostic cues for transitions** — how to detect that the situation has shifted and a different approach is now needed

This section is critical. Static frameworks miss the dynamic nature of real interactions. The proof-of-concept's "Hybrid Sequences" section was one of its most valuable parts.

### 5d. Add modifiers

Modifiers are variables that shift the framework's recommendations without changing its structure:
- **Relationship continuity** — biases toward empathy in high-continuity, toward power in one-shot
- **Cultural context** — may change how specific techniques are received
- **Gender dynamics** — may change the risk profile of assertive approaches
- **Organizational culture** — flat vs. hierarchical organizations weight power differently

Modifiers go after the main framework as adjustment rules, not as additional matrix dimensions (which would make the framework too complex to use under pressure).

## Phase 6 — Validate with Workplace Scenarios

### 6a. Generate 3-5 concrete scenarios

Each scenario should:
- Be realistic for the user's L6 context (merchant manager, corporate politics, stakeholder dynamics)
- Cover different cells/branches of the framework
- Include at least one scenario that tests a transition pattern

### 6b. Walk through each scenario

For each scenario:
1. State the discriminator values
2. Show what the framework prescribes
3. Write a 2-3 sentence execution description (what the user actually says/does)
4. Verify the prescription feels correct — if it doesn't, the discriminators need refinement

### 6c. Stress-test edge cases

Look for scenarios where:
- Two discriminators point to different approaches (conflict in the framework)
- The situation is ambiguous (hard to classify)
- The framework prescribes something that feels wrong (indicates a missing discriminator or modifier)

If edge cases break the framework, iterate on Phase 3-5 before writing the note.

## Phase 7 — Deduplication Check

### 7a. Read existing mental models

Use `listDirectory` on `07-Mental-Models/` and `readMultipleFiles` on all existing notes.

### 7b. Compare against existing models

| Question | If Yes → |
|----------|----------|
| Does an existing model cover the same problem domain with the same discriminators? | **Discard** — redundant |
| Does an existing model cover a related domain, and the new model adds discriminators or approaches that strengthen it? | **Upgrade** — expand the existing model |
| Is the new model's problem domain genuinely distinct? | **Create** — write a new mental model |

### 7c. How to upgrade an existing mental model

1. Add new approaches to the "Approaches in Detail" section
2. Add new discriminators to the "Situational Discriminators" section
3. Expand the framework (matrix/tree) to incorporate new dimensions
4. Add new scenarios that test the expanded framework
5. Update contributing notes and MOC links
6. Do NOT change the filename unless the title is now misleading

## Phase 8 — Write the Mental Model Note

### File location and naming

`07-Mental-Models/Mental Model - <Problem Domain as Action-Oriented Title>.md`

**Filename rules:** No `"`, `'`, `:`, `?`, `*` characters. Prefix with "Mental Model - " for consistent vault navigation.

### Mental Model Template

```markdown
---
tags:
  - mental-model
  - <domain-1>
  - <domain-2>
  - <framework-type: decision-tree | matrix | spectrum | domain-map>
---

# Mental Model — <Core Problem Domain as Action-Oriented Title>

**Problem domain:** <1-2 sentences defining the recurring situation where multiple valid approaches exist>
**Source MOC:** [[MOC - X]] · [[MOC - Y]]
**Competing approaches:** <count> approaches from <count> thinkers (<names>)

---

## The Tension

<2-4 paragraphs. For each approach:>
<- What does this thinker prescribe?>
<- What is the underlying mechanism?>
<- Why does it seem to contradict the other approaches?>
<Final paragraph: why all are empirically supported, and why the question is not which is right but which is right NOW.>

## Situational Discriminators

<Brief intro: how many variables, diagnose all before choosing.>

### Discriminator 1: <Variable Name> (e.g., Power Differential)
- **Detection cue:** <How to identify this in real time — observable behavior, not retrospective analysis>
- **Range:** <Categories with brief descriptions>

**Effect:** <2-3 sentences explaining how this variable shifts the optimal approach. Cite evidence where available.>

### Discriminator 2: <Variable Name>
<Same structure>

### Discriminator N: <Variable Name>
<Same structure. Aim for 2-4 discriminators.>

## The Framework

<Brief instruction: how to read the framework.>

<Matrix table, decision tree, or domain map — whichever format fits the discriminators.>

**Modifiers:** <Adjustment rules for variables that shift recommendations without changing structure.>

## Approaches in Detail

### Approach A: <Name> (<Thinker>)
**Use when:** <discriminator conditions>
**Mechanism:** <why it works in those conditions — causal, not correlational>
**Execution sequence:** <numbered steps — what the actor actually does>
**Risk if misapplied:** <what goes wrong in the wrong situation — specific, not vague>
**Source notes:** [[note]] · [[note]]

### Approach B: <Name> (<Thinker>)
<Same structure>

### Approach C: <Name> (<Thinker>)
<Same structure, if applicable>

## Hybrid Sequences — When Situations Shift Mid-Interaction

<For each common transition pattern:>
**<Pattern name> — <From> → <To>:** <Description of how the situation shifts, what cue signals the transition, and how to switch approaches without losing ground.>

**Bridge tools:** <Techniques that operate at the intersection of two approaches. These are the most versatile tools because they work during transitions.>

## Workplace Application Scenarios

### Scenario 1: <Concrete situation title>
**Discriminators present:** <Variable> = <value>, <Variable> = <value>
**Framework prescribes:** Approach <X>
**Execution:** <2-3 sentences of what the user actually says/does>

### Scenario 2-5: <Same structure>
<Cover different cells of the framework. Include at least one transition scenario.>

## Research Gaps and Open Questions

<Numbered list of what the vault does not yet contain that would strengthen the discriminators. Each gap should be specific enough to guide future source processing.>

---
**Contributing notes:** [[note]] · [[note]] · ...
**Contributing synthesis:** [[synthesis]] · [[synthesis]] · ...
**MOC:** [[MOC - X]] · [[MOC - Y]]
**Academic grounding:** <Frameworks and research cited — with links where available>
```

## Phase 9 — Update MOCs

Add a `### Mental Models` section to each relevant MOC. Place it **before** the `### Cross-Domain Synthesis` section (mental models are higher-order than synthesis). If the section already exists, append the new link.

**MOC section creation threshold:** Same rule as other note types — don't create a new section for 1 note if it can go under an existing heading. But mental models are rare enough that a dedicated section is warranted even for 1 note, since they represent a qualitatively different type of knowledge.

Use `strReplace` for all MOC updates in a single batch.

---

## Quick-Reference Checklist

1. Select MOC → read all linked slipbox + synthesis + source notes in one batch
2. Identify tension clusters → present to user for confirmation
3. Dialectical decomposition → thesis/antithesis/synthesis for each pair
4. Research gaps → external search for evidence, frameworks, boundary conditions
5. Build framework → choose format, populate, add transitions and modifiers
6. Validate → 3-5 workplace scenarios, stress-test edge cases
7. Deduplication check → read existing `07-Mental-Models/`
8. Write the note → use template, one model per file
9. Update MOCs → add `### Mental Models` section

## Yield Expectations

| Input | Expected output |
|-------|----------------|
| 1 MOC, 2 competing approaches | 1 mental model (spectrum or simple matrix) |
| 1 MOC, 3+ competing approaches | 1 mental model (matrix or decision tree) |
| 2+ MOCs, cross-domain tension | 1 mental model (complex matrix or domain map) |

Mental models are rare by design. A vault with 3-5 deep, well-validated mental models is more valuable than one with 15 shallow ones. Each model should be rich enough to consult in real time during a high-stakes interaction.

## Common Failure Modes

| Anti-pattern | Fix |
|---|---|
| Creating a mental model for complementary approaches | That is a synthesis note (06-Synthesis), not a mental model. Test: would applying A in B's ideal situation produce a worse outcome? If no, they are complementary. |
| Discriminators that are not observable in real time | Useless under pressure. Replace with detection cues the actor can perceive during the interaction. |
| Framework too complex (5+ discriminators, 4+ approaches) | Consolidate discriminators. Working memory holds ~4 items. The framework must be usable without consulting the note. |
| Skipping the research phase | Discriminators grounded only in thinker assertions are fragile. External evidence validates or refines them. |
| No hybrid sequences section | Real interactions shift between situations. Static frameworks miss this. Always include transition patterns. |
| No workplace scenarios | Unvalidated frameworks look good on paper but fail in practice. Scenarios are the empirical test. |
| Writing the note before presenting tension clusters to user | The user may reframe the problem domain or add approaches. Get confirmation first. |
| Discriminators that overlap | Each discriminator should add independent information. If two discriminators always co-vary, merge them. |
| Missing the "Risk if misapplied" for each approach | This is what makes the model actionable — knowing what goes wrong prevents the most common mistake (defaulting to your comfort zone regardless of situation). |
| Modifiers embedded in the main framework | Modifiers (gender, culture, org type) adjust the framework but should not add matrix dimensions. Keep the core framework simple; add modifiers as adjustment rules. |

## Lessons Learned (from Proof-of-Concept)

1. **The dialectical decomposition phase is where the real value lives.** The thesis/antithesis/synthesis for each pair of approaches forces out the situational discriminators. They do not come from any single source — they emerge from asking "why are both right?"

2. **Research is necessary, not optional.** The vault alone rarely contains enough on when an approach fails or backfires. Harvard PON research, Thomas-Kilmann, and similar academic frameworks provide the evidence base for discriminators.

3. **Hybrid sequences matter more than pure approaches.** Real interactions shift between resistance types. The "bridge tool" concept (techniques that work at the intersection of two approaches) emerged only from thinking about transitions.

4. **The Research Gaps section is genuinely useful.** It flags what the vault does not yet know — gender effects, cultural variation, threshold detection — which becomes a roadmap for future source processing.

5. **3 approaches × 3 discriminator values is the sweet spot.** The proof-of-concept used a 3×3 matrix with a modifier. This is complex enough to be useful but simple enough to internalize.

6. **Present tension clusters before building.** The user's framing of the problem domain matters. What looks like a tension from the outside may be a complement from the user's perspective, or the user may see a tension the agent missed.

7. **Detection cues must be behavioral, not psychological.** "The counterpart is emotionally activated" is not observable. "Voice tone shifts, body language closes, language becomes personal" is observable. Always translate internal states into external signals.

8. **The "Risk if misapplied" section prevents the most common error.** People default to their comfort zone (empathy-first if they are naturally empathetic, power-first if they are naturally assertive). The risk section makes the cost of defaulting explicit.

9. **Modifiers keep the core framework simple.** Relationship continuity, gender dynamics, and cultural context all matter — but embedding them as additional matrix dimensions makes the framework unusable under pressure. Keep them as post-hoc adjustment rules.

10. **One mental model per file.** Never combine multiple problem domains into a single note. Each model should be independently consultable, linkable, and refinable.
