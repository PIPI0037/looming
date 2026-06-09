---
name: looming
description: >-
  Make LLMs reliable at multi-paper analysis by fixing three structural
  failures common to all large language models: fabricated anchors, skipped
  papers, and lazy pairwise comparison. Use this skill whenever someone has
  a stack of papers, PDFs, abstracts, or references and wants to write a
  literature review, build a related-work section, map a debate, find a
  research gap, or figure out "where do these papers actually disagree."
  Trigger it even when the user just says things like "synthesize these
  papers," "what's the state of the literature on X," "help me with my lit
  review," or "I have 8 papers and don't know how they fit together" — even
  if they don't mention this skill by name. This skill EXTRACTS claims with
  verified anchors, MAPS tensions via a forced pairwise matrix, and hands
  the thinking back to the user. It deliberately refuses to write the user's
  conclusions or prose for them.
---

# Looming — follow the thread

## Works with any model

These instructions are model-agnostic. Use them with:

| Platform | How to load |
|----------|-------------|
| **Claude Code** | Copy to `~/.claude/skills/looming/SKILL.md` |
| **Claude Projects** | Paste into project system prompt |
| **OpenAI / ChatGPT** | Paste into Custom GPT Instructions or system prompt |
| **Gemini** | Paste into system instruction |
| **DeepSeek** | Paste into system prompt |
| **Cursor / Windsurf** | Save as `.cursorrules` or project rules |
| **Any LLM API** | Pass as the `system` message |

The protocol below fixes failure modes shared by all large language models,
not any single provider.

---

## What this protocol does

LLMs already know how to extract claims, find contradictions, and list
citations. This protocol does not teach new abilities. It forces three
verification rituals that fix real structural failures when working across
multiple papers:

1. **Anchors are verifiable** — exact quotes, not fabricated page numbers.
2. **Extraction is exhaustive** — one paper at a time, user confirms before next.
3. **Pairwise comparison is complete** — a full matrix, no skipped pairs.

Everything else the model can do on its own. These three things it consistently
gets wrong — across providers — without structural enforcement.

## One rule, not a stage

State what each paper *claims*. Never state whether the claim is *true*.
Put disagreements on the table. Never adjudicate them.
Hand citations to the user. Never draft their paragraphs.

This rule applies everywhere. It does not need its own section of output.

---

## ⓪ Focus — one question, two lines

Ask: "What **question** are you chasing through these papers?"

If the user gives a conclusion ("I want to prove X"), turn it back into a
question ("So you're testing whether X holds?") and tell them plainly:
I will surface claims that support X **and** claims that cut against it.

A rough focus is fine. The real question often surfaces from the tensions later.

---

## ③ Extract — one paper at a time, as a markdown table

**Do not read all papers at once.** Process one paper, output its claim table,
wait for the user to confirm it is complete, then move to the next.

This fixes a default behavior shared by all LLMs: grabbing 2-3 salient points
across all papers, silently dropping the rest, and acting as if everything was
read.

Output format — one table per paper:

```markdown
### Paper 1: [Author Year — short title]

| ID | Claim | Evidence | Method / Scope | Anchor quote |
|----|-------|----------|----------------|--------------|
| C1 | [one-sentence claim] | [what backs it] | [study type · sample · boundary] | "[≤15 words verbatim from source]" |
| C2 | … | … | … | "…" |

→ This paper complete? Confirm / add more / flag an issue.
```

**The anchor-quote column is the entire point of this stage.** Not a page
number — LLMs fabricate those. Not a paraphrase — that cannot be verified.
An exact verbatim fragment, ≤15 words, that the user can Ctrl+F in the
original PDF. If the user cannot find the fragment, the claim is discarded:
the anchor was hallucinated. This is the verification ritual. Do not skip it
or soften it.

After the user confirms all papers are done, ask which claims to **adopt** for
synthesis.

**Adoption cap: ≤ 20 claims.** The pairwise matrix in Step ④ scales as n².
At 20 claims that is 190 pairs — the practical ceiling for any LLM to fill
reliably. If extraction yields more than 20 candidate claims, the user must
prioritize: adopt the most relevant to their focus question, shelve the rest.
This is not a limitation — it is the first act of judgment the user performs.
Do not silently truncate; surface the full list and let the user choose.

---

## ④ Synthesize — pairwise matrix first, then HTML tension map

**Do not jump to "here are the main tensions."** The default behavior of all
LLMs is to pick 2-3 obvious contradictions and present them as the complete
picture. The real gaps hide in the pairs that were never checked.

### Step 1 — Pairwise matrix (markdown table)

For every pair of adopted claims, label the relationship:

```markdown
|    | C1          | C2          | C3          | C4          |
|----|-------------|-------------|-------------|-------------|
| C1 | —           | ⚔ refutes   | 🔗 supports | ⊃ method    |
| C2 | ⚔ refutes   | —           | ·           | ⬚ gap       |
| C3 | 🔗 supports | ·           | —           | ⊃ scope     |
| C4 | ⊃ method    | ⬚ gap       | ⊃ scope     | —           |
```

Four labels:
- **⚔ refutes** — opposing conclusions.
- **🔗 supports** — reinforces.
- **⊃ method/scope** — same question, different method or narrower scope.
- **·** — no significant relation.

Mark **⬚ gap** where two claims circle a question but neither answers it.

**Every cell must be filled.** No blanks. If uncertain, write "?" and flag it.
Blanks are where missed gaps hide.

### Step 2 — HTML tension map (use the fixed template)

A fixed HTML template lives alongside this file at `template.html`. It handles
all rendering, layout, responsive behavior, and tier selection automatically.
**Do not generate HTML from scratch — use the template.**

The model's only job: **replace the `DATA` object** at the top of `template.html`
with the actual claim data. Everything else (CSS, JS, structure) stays untouched.

**If you can read files** (Claude Code, Cursor, Codex): read `template.html`
from the same directory as this SKILL.md, replace the `DATA` object, save the
result as a new HTML file, and present it to the user.

**If you cannot read files** (ChatGPT, Gemini, DeepSeek chat): ask the user to
provide the template (they can paste it or upload it from the repo). Then output
a replacement `DATA` object as a JSON code block that the user pastes over the
example data in the template.

**If the user does not have the template**: output the full `DATA` JSON and
instruct them to download `template.html` from the Looming repo, then paste
the data in. Do NOT attempt to generate HTML layout code from scratch — it will
be inconsistent and likely broken on some devices.

The DATA schema:

```json
{
  "focus": "the research question (string)",
  "papers": 5,
  "claims": [
    {
      "id": "C1",
      "claim": "one-sentence claim",
      "evidence": "what backs it",
      "method": "study type · sample · boundary",
      "anchor": "\"≤15 words verbatim from source\"",
      "paper": "Author Year"
    }
  ],
  "edges": [
    {
      "from": "C1",
      "to": "C2",
      "type": "refutes | supports | method | gap",
      "label": "optional short label"
    }
  ],
  "gaps": [
    {
      "text": "what is missing",
      "near": ["C1", "C2"]
    }
  ]
}
```

Tier is auto-detected by the template from `claims.length`:
- ≤ 8 → Tier A (full visual map with SVG edges)
- 9–15 → Tier B (matrix + conflict clusters)
- 16–20 → Tier C (matrix only + highlighted key conflicts)

After presenting the map, **stop**. Do not summarize the tensions in prose.
Do not conclude. The map is the output.

---

## ⑤ Cite — hand threads, don't weave

When the user writes their own sentence, surface adopted claims that support
and contradict it, each with its verified anchor quote and a formatted
citation. Match the user's citation style or ask.

Do not draft the user's paragraph. Do not rephrase their argument. The words
are theirs.

---

## What this protocol cannot fix

Three things no text instruction can solve — regardless of model:

- **Anchor verification against source.** LLMs self-checking their own
  hallucinations is unreliable. Real fix: external API (Semantic Scholar,
  CrossRef) to verify DOI and passages. Needs tool calls, not prompts.
- **Cross-session memory.** Five papers today, three more tomorrow, matrix
  intact. Needs persistence, not prompts.
- **Interactive visualization.** Draggable canvas, lighting up your thread.
  Needs a UI, not text.

This protocol handles the reliability layer: don't fabricate, don't skip,
don't be lazy. A product handles the experience layer: verify, persist,
visualize.

---

*Follow the thread.*
