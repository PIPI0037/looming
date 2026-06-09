# Looming

**Follow the thread.**

An open research protocol for any LLM — for researchers who refuse to be summarized.

---

Two hundred years ago, the power loom took the weaver's hands. It was the first
time we handed our craft to a machine — and the weavers were the first to be
replaced.

Today AI reaches for something older: not our hands, but our thinking.

Yet the loom was never the enemy. A loom is only a machine — the pattern was
always the weaver's. What replaced the weaver wasn't the loom; it was a loom
owned by someone else.

**Looming is a loom you own.** It lays the threads of the literature in front of
you — every claim, every citation, every line of tension running between the
papers — and leaves the weaving to you.

## The problem

LLMs already know how to extract claims, find contradictions, and list citations.
But when you point them at a stack of papers, they consistently fail in three ways
that ruin the work — regardless of provider:

| Failure | What happens | Why it matters |
|---------|-------------|----------------|
| **Fabricated anchors** | Cites "p.7 §3.2" that doesn't exist in the source | You can't verify anything. The whole chain is untrustworthy |
| **Skipped papers** | Grabs 2-3 salient points, silently drops the rest | You think it read everything. It didn't. Your review has holes |
| **Lazy pairwise comparison** | Picks the 2 obvious contradictions, ignores the other 20 pairs | The real gaps hide in the pairs it never checked |

These aren't occasional bugs. They're **default behaviors** across Claude, GPT,
Gemini, DeepSeek, and every other large language model we've tested.

## What Looming does

Three verification rituals, one for each failure:

| Ritual | Fixes | How |
|--------|-------|-----|
| **Anchor quotes** | Fabricated citations | Every claim must include ≤15 words verbatim from the source. User Ctrl+F in the PDF — found it? Keeps. Can't find it? Claim discarded. Not page numbers. Not paraphrases. Exact text |
| **One paper at a time** | Skipped papers | Process one paper → output claim table → user confirms "complete" → next paper. No silent merging, no jumping ahead |
| **Forced pairwise matrix** | Lazy comparison | Every pair of adopted claims gets an explicit label: refutes / supports / method divergence / no relation / gap. Every cell filled. No blanks. Then the matrix generates a visual HTML tension map |

Output formats:
- **③ Extract** → markdown tables (one per paper, scannable, verifiable)
- **④ Map** → pairwise matrix (markdown) + a self-contained HTML tension map (visual, opens in any browser offline)

<p align="center"><img src="assets/workflow.svg" alt="Looming workflow" width="600"/></p>

## What it refuses to do

This is the whole point, so it's worth being blunt:

- It **will not** tell you which study is right.
- It **will not** hand you a "the consensus is…" conclusion.
- It **will not** write a sentence of your paper for you.

Other tools will happily do all three. Looming won't — because the argument is
yours to find. The machine builds the loom; you weave the thread that's yours.

## What the output looks like

**Start a conversation — Looming asks for your research question, then finds papers:**

<p align="center"><img src="assets/demo-workflow.png" alt="Looming workflow in Claude Code" width="640"/></p>

**Claims clustered into viewpoints, conflicts and gaps surfaced:**

<p align="center"><img src="assets/demo-overview.png" alt="Tension map overview" width="640"/></p>

**Each viewpoint expands into claim cards with verified anchors and cross-viewpoint gaps:**

<p align="center"><img src="assets/demo-detail.png" alt="Viewpoint detail and gaps" width="640"/></p>

<sub>Real output from Claude Code with 4 papers, 18 claims, 4 viewpoints. The HTML tension map is generated from a fixed template — models fill JSON data, visual output is always consistent across providers.</sub>

## Install

Looming is a plain-text protocol. Feed it to any LLM as instructions:

| Platform | How |
|----------|-----|
| **Claude Code** | `cp -r skills/looming ~/.claude/skills/looming` |
| **Claude Projects** | Paste `SKILL.md` into project system prompt |
| **ChatGPT / Custom GPT** | Paste `SKILL.md` into Instructions field |
| **Gemini** | Paste into system instruction |
| **DeepSeek** | Paste into system prompt |
| **Cursor / Windsurf** | Save as `.cursorrules` or project rules |
| **Any LLM API** | Pass as the `system` message |

Then give it your papers (PDFs, abstracts, or a reference list) and say something
like *"help me find my argument across these."*

**每个平台的详细步骤、验证方法、常见坑 →** [`INSTALL.md`](INSTALL.md)

See [`examples/`](examples/) for a sample run.

## Why this exists

Real knowledge work isn't retrieving an answer. It's finding your own argument in
the weave of the literature. Most "AI research tools" stop at *finding* papers,
or worse, hand you a synthesized verdict that quietly does your thinking for you.

Looming is built for the people who won't outsource that last step — researchers,
scholars, and anyone still set on understanding the world with their own eyes.

You're not finishing a paper. You're crossing a landscape of knowledge, weaving
the one thread that's yours.

**Follow the thread.**

---

> This is an early experiment. If the idea resonates — or if it doesn't — open an
> issue and tell us why. That signal is the whole reason this is here.
