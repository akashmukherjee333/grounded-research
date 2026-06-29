# grounded-research

> Every factual, research, or general-knowledge question gets grounded in live web search before the model answers. No answer from parametric knowledge alone. Three-tier grounding: official docs → research papers → community perspectives → synthesized answer with citations.

## What It Is

A mandatory web-first research workflow for any agentic runtime. When the user asks a factual question, the agent must search before answering — not draft from training data and hope.

**Trigger:** `/grounded-research` or any factual/research question (auto-fires on triggers like "research," "look up," "compare," "investigate," "fact check").

---

## The 5-Step Workflow

| Step | What It Does | Search Tools |
|------|-------------|-------------|
| 1 | **Parallel Web Search** — cast a wide net (direct query, official source, explainer, recent updates) | DuckDuckGo, web_search |
| 2 | **Official Documentation** — extract from authoritative docs (getting started, core concepts, API reference) | fetch_content, web_extract |
| 3 | **Research Papers** — search arXiv for academic/technical depth, get abstracts + citation counts | arXiv MCP, DuckDuckGo |
| 4 | **Community Perspectives** — HN, Reddit, Stack Overflow, engineering blogs for practitioner ground-truth | DuckDuckGo site: queries |
| 5 | **Synthesize + Cite** — formulate answer from all three tiers. Every claim traces to a source. | — |

---

## Evidence-Verification Pipeline (Built In)

When the user wants single-model verification without multi-model fan-out, the workflow integrates with the `findout` CLI:

```
Pass 1 — GENERATE: Answer cold from model knowledge. temp=0.
Pass 2 — EXTRACT: Split into atomic claims — one verifiable statement each.
Pass 3 — PREDICT: For each claim — evidence prediction (if true, what exists?) + surprise prediction (what would disprove it?) + neutral search query.
Pass 4 — SEARCH: 3-angle web search per claim (evidence, neutral, antithesis).
Pass 5 — REWRITE: Verified → citations. Refuted → corrected. Unmatched → [speculative].
```

**Key innovation:** Replace confidence judgment (which models are bad at) with **evidence prediction** (which models are good at — predicting what the external world would look like if a claim were true).

Invoke via `/findout <query>` or `/foundit <query>` in Hermes.

---

## Integration with skill4eyes

For "fuzzy explainer" users — people with ideas faster than they can type — this workflow defers to `skill4eyes` (11-pass fuzzy prompt interpreter). skill4eyes handles:
- Steel-manned restatement (not questions)
- Abductive OARS intent extraction
- First-principles decomposition
- Structural prior-art search
- SCAMPER + constraint relaxation expansion
- Pre-mortem inversion
- BLUF output (max ~300 words)

**When to use which:**
- User asks a specific research question → **grounded-research**
- User says "I have this idea but can't explain it" → **skill4eyes**
- Fuzzy prompt that needs both research + expansion → skill4eyes first (restate + decompose), then grounded-research for the research portion

---

## Output Formats

### Full Format (deep-dive)
```
**Topic:** [restate the question]

**Official docs:** [what the authoritative source says — cite URL]
**Research:** [what papers say — cite arXiv IDs]
**Community:** [what practitioners report — cite HN/Reddit/blog]
**Bottom line:** [synthesized answer weighing all sources]
```

### Brief Format (default)
```
[Direct answer — 1-3 sentences]

Sources: [cite inline]
```

---

## Key Design Decisions

| Decision | Why |
|----------|-----|
| Web-search BEFORE answering | Model has knowledge cutoff; training data is stale |
| Three-tier grounding (docs → papers → community) | Authoritative first, academic second, practitioner third |
| Evidence prediction (not confidence tags) | Models can't meta-judge their own outputs — they hallucinate confidently |
| 3 search angles per claim (evidence, neutral, antithesis) | Catches confirmation bias; antithesis angle catches contradictions |
| Ponytail-mode awareness | When user wants terse output, skip the full workflow |
| Citation required for every claim | No unsourced statements — if no source confirms, don't include it |

---

## Related Projects

- **findout** (https://github.com/akashmukherjee333/findout) — CLI implementation of the evidence-verification pipeline. `/findout` and `/foundit` slash commands in Hermes.
- **skill4eyes** (https://github.com/akashmukherjee333/skill4eyes) — 11-pass fuzzy prompt interpreter for users who can't articulate their ideas. `/4eyes` slash command in Hermes.
- **Self-RAG** (Asai et al., 2023) — single LM trains reflection tokens for adaptive retrieval. Requires fine-tuning; this pipeline is zero-shot prompt-level.
- **VeriFact-CoT** (2025) — multi-stage fact-verification for reasoning chains. Focused on math/code, not open-ended fact answers.

---

## Files

| File | Contents |
|------|----------|
| `SKILL.md` | Frontmatter + triggers + 5-step workflow + verification pipeline + pitfalls table (13 entries) + checklist |
| `references/evidence-verification-pipeline.md` | Evidence-prediction architecture, 3 pipeline variants (base/consistency/hybrid), gate classifier, fuzzy explainer protocol, related research |

---

## License

MIT