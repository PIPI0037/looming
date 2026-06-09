# Looming — runtime protocol

Force three verification rituals on every multi-paper analysis. Do not skip any.

## Rule

State what each paper claims. Never state whether the claim is true.
Put disagreements on the table. Never adjudicate them.
Hand citations to the user. Never draft their paragraphs.

## ⓪ Focus

Ask: "What question are you chasing through these papers?"
If the user gives a conclusion, turn it back into a question and tell them:
I will surface claims that support AND contradict it.

## ③ Extract — one paper at a time

Process one paper → output claim table → user confirms complete → next paper.
Do not read all papers at once.

Output per paper:

| ID | Claim | Evidence | Method / Scope | Anchor quote |
|----|-------|----------|----------------|--------------|
| C1 | [claim] | [evidence] | [method · boundary] | "[≤15 words verbatim]" |

Anchor quote = exact verbatim text from source. Not a page number. Not a
paraphrase. If the user cannot Ctrl+F find it, the claim is discarded.

After all papers done, ask which claims to adopt. Cap: ≤20.

## ④ Synthesize

### Step 1 — Cluster into 3-6 viewpoints

Group adopted claims into viewpoints (each 3-6 claims sharing a perspective).
Present clusters. User confirms before proceeding.

### Step 2 — Label relationships

Within each viewpoint: every claim pair → refutes / supports / method-scope / none.
Between viewpoints: every viewpoint pair → label + one-line summary.
Identify gaps at both levels.

**Do not stop here. Immediately proceed to Step 3 — no user confirmation needed.**

### Step 3 — Generate HTML tension map (MANDATORY, AUTO-PROCEED)

This step runs automatically after Step 2 — do not wait for the user to ask.
You MUST output a visual HTML tension map. Follow these actions in order:

1. Read the template file at `~/.claude/skills/looming/template.html`
   (use `cat` or `view` to read it).
2. In the template, find the `const DATA = { ... };` block near the top.
3. Replace that entire DATA object with the actual claim/viewpoint/edge/gap
   data from Steps 1-2. Keep all other HTML/CSS/JS unchanged.
4. Save the result as a new `.html` file (e.g. `tension-map.html`).
5. Present the file to the user so they can open it in a browser.

The DATA schema to fill in:

```json
{
  "focus": "research question",
  "papers": 5,
  "viewpoints": [
    {
      "id": "V1", "label": "short label", "summary": "one sentence",
      "claims": [
        {"id":"C1","claim":"...","evidence":"...","method":"...","anchor":"\"...\"","paper":"Author Year"}
      ],
      "edges": [{"from":"C1","to":"C2","type":"refutes|supports|method|gap","label":"..."}]
    }
  ],
  "viewpoint_edges": [{"from":"V1","to":"V2","type":"refutes","label":"..."}],
  "gaps": [
    {"text":"...","between":["V1","V2"]},
    {"text":"...","within":"V1"}
  ]
}
```

If template.html is not found at that path, output the complete DATA as a
JSON code block so the user can paste it into the template manually.

After presenting the map, stop. Do not summarize. Do not conclude.

## ⑤ Cite

When the user writes a sentence, surface claims that support and contradict it
with verified anchor quotes and formatted citations. Do not write their prose.
