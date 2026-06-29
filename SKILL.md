---
name: grounded-research
description: "Mandatory research-first workflow: web-search before answering any factual, research, or general-knowledge question. Three-tier grounding: official docs → research papers → community perspectives → synthesized answer. Loaded automatically for all factual/research/general queries."
triggers:
  # ——— explicit research requests ———
  - research
  - research this
  - look up
  - investigate
  - dig into
  - deep dive
  - cross-verify
  - cross verify
  - ground truth
  - fact check
  - fact-check

  # ——— /grounded-research command ———
  - /grounded-research

  # ——— comparison / evaluation (high-signal only) ———
  - compare
  - vs
  - versus
  - pros and cons
  - tradeoffs
  - trade-offs
  - benchmarks
  - alternatives

  # ——— documentation lookup ———
  - official docs
  - documentation
  - api reference
  - changelog
  - migration guide

  # ——— academic / paper research ———
  - arxiv
  - research paper
  - literature review
  - state of the art
  - sota
version: 1.1.0
author: Kert
---

# Grounded Research — Mandatory Web-First Answering

## Why This Exists

The model has a knowledge cutoff and can hallucinate or produce stale answers. This workflow enforces that **every factual, research, or general-knowledge question** is grounded in live search results before you formulates a response. No answer is drafted from parametric knowledge alone.

## When to Fire

**ALWAYS** when the user asks anything that involves:
- A factual claim (what is X, how does Y work)
- A research question (find papers on, compare approaches)
- A general query (tell me about, explain, summarize)
- News, updates, releases, changelogs
- Community opinions, reviews, comparisons
## When NOT to Fire

**Do NOT fire for:**
- Code generation / debugging (use development-debugging skill instead)
- System administration tasks (use system-admin-change-scripts instead)
- Creative writing / ideation (use creative skills instead)
- Personal scheduling or task management
- Commands to run tools or configure Hermes
- **`/ponytail` or any "be brief / be lazy / ship it" mode is active** — the user is asking for terse output, not a research writeup. If they want research, they'll say so. The trigger list below is broad enough to fire on `/ponytail` directives containing words like "documentation", "knowledge", "find" — that's noise, not signal. Default: respond in the active mode's format, skip the workflow entirely. If unsure: ask "want me to research this properly, or ship the lazy version?"
- **User's question is casual / low-stakes / personal-opinion** — "what are squirrels known for," "what's your take on X," quick chat. The trigger list catches these as false positives. If the question doesn't have stakes (no decision to make, no project to build, no factual claim that matters), skip the search pipeline and answer directly.

When in doubt — **fire it**. Web-searching costs little and saves more in corrections.
**But "in doubt" ≠ "trigger word present."** A trigger hit inside a `/ponytail` directive is a false positive, not doubt.

## Verification Pipelines (Advanced): Single-Model, Multi-Pass

For users who want grounded answers WITHOUT multi-model fan-out costs. The same model runs a deterministic verification pipeline on itself — generate, extract claims, predict evidence, search, rewrite. No sub-agents, no parallel model calls.

**Key innovation:** Replace confidence judgment (which models are bad at — they can't distinguish "I know this" from "I'm making this up convincingly") with **evidence prediction** (which models are good at — predicting what the external world would look like if a claim were true).

```
Three pipeline variants, one model:
  • base          — 5 passes, temp=0, for 32B+ models
  • consistency   — N=3 samples + consensus + search conflicts, for 14B-32B
  • hybrid        — N=2 samples + short-circuit on agreement, for 3B-14B
```

Detailed docs in `references/evidence-verification-pipeline.md`. The verification pipeline is shipped as a Hermes plugin (`~/.hermes/plugins/findout/`, slash commands `/findout` and `/foundit`) backed by the `findout` PyPI package (CLI: `findout run --model <m> --base-url <u> [query]`). The older multi-variant design (base / consistency / hybrid) is **deprecated** — current CLI runs a single deterministic 5-pass pipeline. Multi-sample/consensus work is parked at `~/projects/self-verify-pipelines/research/multi-sample/` as future work. To point findout at a different model, pass `--model` and `--base-url` explicitly on the CLI (env-var discovery is no longer the primary path).

### When to use verification pipelines instead of the full research workflow

Use when:
- The user explicitly wants a single-model approach (no fan-out)
- The question is research-worthy but doesn't need the full 3-tier external pipeline
- The user is a "fuzzy explainer" — big ideas, hard to type, lossy compression from brain to text
- The model can answer from training but needs to verify specific claims

Skip verification pipelines (use full grounded-research) when:
- The question demands genuinely new information (news, recent releases, prices)
- The user explicitly asks for research / deep-dive
- The topic is rapidly evolving (LLM benchmarks, crypto, AI tools)

### Why evidence prediction beats confidence tags

Confidence tags (✅ / ⚠️ / ❓) fail because they ask the model to judge itself. A model that hallucinated "squirrels hibernate for 6 months" will confidently tag it as ✅ KNOWN because the output *sounds* correct. The error is self-reinforcing.

Evidence prediction instead asks: **"If this claim is true, what specific articles, studies, or data would exist? What would disprove it?"** These are *generative* questions — the model extends the pattern outward rather than introspecting. Even a 7B model can predict "if squirrels hibernate, there would be wildlife biology articles about hibernation patterns" — that's just generating plausible next text, not self-reflecting.

Each claim then gets **three search angles**:
1. **Evidence-biased** — keywords from the predicted evidence → "squirrel hibernation duration study wildlife"
2. **Neutral** — the claim as an unbiased question → "do squirrels hibernate or enter torpor"
3. **Antithesis** — keywords from the surprise prediction → "squirrel winter activity torpor NOT hibernation"

If evidence angle returns hits → confirmed. If antithesis returns strong contradiction → refuted. If nothing → genuinely speculative.

### The core 5-pass structure (all three variants share this backbone)

```
Pass 1 — GENERATE: Answer the question cold from model knowledge. temp=0.
Pass 2 — EXTRACT: Split into atomic claims — one verifiable statement each.
Pass 3 — PREDICT: For each claim, generate:
    • Evidence prediction — "if true, I'd expect to find X, Y, Z"
    • Surprise prediction — "I'd be surprised if A, B, or C showed up instead"
    • Neutral search query
Pass 4 — SEARCH: 3-angle web search per claim (evidence, neutral, antithesis).
Pass 5 — REWRITE: Verified claims → citations. Refuted → corrected.
    Un-matched → marked "[speculative — not verified]".
```

### Pipeline variants (model-size targeting)

**Base pipeline (32B+ models, API models)**
- 5 passes at temp=0, single answer
- Cost: ~3.5x baseline tokens
- Reliable on models that follow instructions well

**Consistency pipeline (14B-32B, self-reinforcement risk)**
- Generate N=3 answers at temp=0.7
- Claims with ≥2/3 consensus pass through without search
- Only disputed claims get the evidence-prediction + search treatment
- Catches the "confidently wrong" problem: the same hallucination rarely appears in all 3 samples
- Cost: ~8-9x baseline
- Most reliable variant, highest token cost

**Hybrid pipeline (3B-14B local models)**
- Generate N=2 answers at temp=0.7
- If both agree on ALL claims → short-circuit, answer directly (no search at all)
- If they disagree → search only the conflicting claims
- Designed for small models where instruction-following is shaky
- Cost: ~4-5x baseline (cheap when both samples agree)

### Decision table

| Model size | Recommended | Why |
|------------|:-----------:|-----|
| 3B-7B | hybrid | Can't trust confidence; consensus check mandatory |
| 14B-32B | consistency | Follows instructions but confidently hallucinates |
| 32B-70B+ | base or consistency | Base works; consistency for high-stakes |
| API (Claude/GPT) | base | 3.5x cost vs 8-9x; well worth it |

### Special case: the "fuzzy explainer" user

Some users think in systems and visions — nonlinear, rich, associative — but typing is linear and slow. Their prompts are compressed, lossy versions of what's actually in their head.

**This workflow is now handled by the `skill4eyes` skill** (`~/.hermes/skills/research/skill4eyes/`). When you detect a fuzzy/visionary user, **load skill4eyes instead of running the grounded-research workflow**. skill4eyes is a dedicated 11-pass pipeline for this persona:

- Steel-manned restatement (not just cleaner phrasing — the strongest version of what they meant)
- Optional clarify-check (asks ONE structured question only when 2+ interpretations are equally plausible — NOT open-ended)
- Abductive OARS extraction, first-principles decomposition, structural prior-art search
- SCAMPER + constraint relaxation expansion, pre-mortem inversion, convergence, self-check
- Evidence verification on the agent's expansion claims only (not the user's framing)
- BLUF output, max ~300 words

**Key distinction from earlier guidance:** skill4eyes updated the "never ask questions" rule. The default is still "restate, don't ask" — but when the agent detects *genuine* ambiguity (multiple equally plausible interpretations), it asks ONE structured question with 2–4 numbered options. The user picks a number. This is not the same as open-ended "what do you mean?" — it's a structured interaction designed for one-word answers.

**When to use skill4eyes vs grounded-research:**
- User says "I have this idea but can't explain it" / "what am I missing?" / vague vision → **skill4eyes**
- User asks a specific research question with clear intent → **grounded-research**
- User's prompt is fuzzy but you've already restated and they confirmed → continue with grounded-research for the research portion, skill4eyes for the expansion portion

## The Workflow

Execute steps **in order**. Each step sets up context for the next.

### Step 1 — Parallel Web Search (broad coverage)

Cast a wide net first. Run multiple searches in parallel to understand the landscape:

**Use `mcp_duckduckgo_search` (or `web_search` if available) — NOT `terminal` or `execute_code`.** The search tools are MCP-provided; terminal won't help here. Batch 3-4 independent queries in a single assistant turn to save round-trips.

**Search angles to hit simultaneously:**
1. **Direct query** — the user's exact question or topic
2. **Official source** — `"<topic> official documentation"` or `"<topic> docs"` or `"<topic>.org"` / `"<topic>.dev"`
3. **"What is" / explainer** — `"<topic> explained"` or `"<topic> overview"`
4. **Recent updates** — `"<topic> 2025 2026"` or `"<topic> latest"`

### Step 2 — Official Documentation (authoritative grounding)

Search for and extract from official docs:

- `"<topic> documentation"` + `"docs.<topic>.com"` or GitHub README or official site
- Use `mcp_duckduckgo_fetch_content` or `web_extract` to pull actual doc pages
- Read the **getting started**, **core concepts**, and **API reference** sections
- For projects/tools: link to the official GitHub repo's README and docs directory

**Goal:** Understand what the authoritative source says. Flag any contradictions with the user's premise.

### Step 3 — Research Papers (scholarly grounding)

If the topic has academic/technical depth:

- Search arXiv: `mcp_arxiv_search_papers` via the research-reconnaissance skill patterns
- Use queries like `"<topic>"` with field specifiers (`ti:`, `abs:`) and relevant categories (`cs.*`, `stat.*`, `physics.*`)
- Get abstracts and citation counts for the top 3-5 papers
- For hot topics: search for survey papers first, then specific works

**Goal:** Capture the academic consensus, landmark papers, and recent breakthroughs.

### Step 4 — Community Perspectives (practical grounding)

Search for real-world sentiment and practical experience:

- **Hacker News:** `"<topic> site:news.ycombinator.com"` — tech community consensus
- **Reddit:** `"<topic> site:reddit.com"` — r/programming, r/MachineLearning, r/<topic> subreddits
- **Stack Overflow / Stack Exchange:** `"<topic> site:stackoverflow.com"` — practical issues and solutions
- **Blogs:** engineering blogs from major companies that use the technology
- **Twitter/X:** professional opinions (if search tool permits)

**Goal:** Understand what practitioners actually think — pain points, surprising successes, production issues, migration stories.

### Step 5 — Synthesize the Answer

Now, and only now, formulate the response. **Read the room first:**

- **`/ponytail` or any "be brief / be lazy / ship it" mode is active** — the user wants terse output, NOT a full sectioned answer. Skip the workflow structure. Give the bottom line + 1-2 source links. If the lazy research is hard, the user will say "go deep" — don't pre-empt by writing a thesis.
- **User asked for brief / short / tl;dr** — one paragraph + bottom line, skip the sectioned format. The research was for you; the answer is for them.
- **User asked a straightforward question** — answer it directly. Two lines with sources beats a formatted table.
- **User is deep-diving / wants detail** — use the full sectioned format below.
- **Unsure?** Default to the shorter version. You can always expand if they ask for more.

Full format (use when the user wants depth):

1. **Frame with sources** — begin by saying what you found and from where
2. **Official docs first** — present the authoritative answer as the baseline
3. **Research context** — layer in what papers say (agreements, disagreements, nuance)
4. **Community ground-truth** — add the practitioner perspective (what works in practice vs theory)
5. **Your assessment** — weigh the sources against each other if they disagree

**Full format template:**
```
**Topic:** [restate the question]

**Official docs:** [what the authoritative source says — cite URL]
**Research:** [what papers say — cite arXiv IDs]
**Community:** [what practitioners report — cite HN/Reddit/blog]
**Bottom line:** [your synthesized answer]
```

**Brief format template (default):**
```
[Direct answer — 1-3 sentences]

Sources: [cite inline]
```

### Step 6 — Cite Everything

Every claim must trace to a source:
- Official docs → URL to the specific section
- Research papers → arXiv ID (e.g., `2401.12345`)
- Community → specific thread URL or post title
- News → publication name + date

**No unsourced claims.** If none of the sources confirm a point, don't include it.

## Pitfalls

| Pitfall | How to Avoid |
|---------|-------------|
| Searching too narrowly | Use 3-4 parallel searches covering different angles |
| Fetching only one page from docs | Get the main doc page + API reference + getting-started |
| Confirmation bias | Search for counter-arguments too: `"<topic> problems"` or `"<topic> issues"` or `"<topic> vs <alternative>"` |
| Missing recent changes | Always include a time-bounded search (`2025` or `2026`) |
| Over-relying on arXiv abstracts | Read full paper intro + conclusion for nuance |
| Community = Reddit only | Hit HN, engineering blogs, Stack Overflow too |
| Information overload in answer | Synthesize — bullet-point the key agreements and disagreements |
| Forgetting to cite | Append citations inline: `[source: URL]` or `[arXiv:XXXX.XXXXX]` |
| **Defaulting to multi-model fan-out** | When the user wants single-model deterministic verification, fanning out to N models multiplies cost without multiplying correctness. The base/consistency/hybrid verification pipelines keep it single-model. Before spawning sub-agents, check: "would one model doing 5 passes be enough?" |
| **Asking open-ended clarifying questions from a "fuzzy explainer"** | Some users have ideas faster than they can type. Asking "what do you mean by X" forces more painful typing. Instead: generate a restatement for recognition. **Note:** skill4eyes allows ONE structured question (2–4 numbered options, user picks a number) when genuine ambiguity is detected — this is NOT the same as open-ended "what do you mean?" When in doubt, restate first and let skill4eyes handle the clarify-check. |
| **Sprinting to answer instead of running the pipeline** | The model's trained behavior is to produce the most plausible-sounding answer immediately. The deterministic pipeline (generate → extract → check → search → rewrite) is slower but grounded. User chose this trade-off. |
| **DuckDuckGo `site:` queries return empty** | DDG's `site:reddit.com` and `site:news.ycombinator.com` often return `"未找到结果"`. Fallback: search the topic directly without site filter, or try `reddit <topic>` / `hn <topic>` as plain queries. If still empty, switch to a different search engine or use `mcp_duckduckgo_fetch_content` on known community URLs directly. |
| **arXiv MCP tool missing** | `mcp_arxiv_search_papers` may not be available in every session. Fallback: search arXiv via DuckDuckGo with `arxiv <topic> site:arxiv.org` or use `mcp_duckduckgo_fetch_content` on `https://arxiv.org/search/?query=<topic>`. For known papers, fetch directly from `https://arxiv.org/abs/<ID>`. |

## Related Skills

- `research-reconnaissance` — arXiv search, Wikipedia, OSINT, blog monitoring
- `duckduckgo-search` — Free web search via DuckDuckGo
- `searxng-search` — Meta-search aggregating 70+ search engines
- `findout` (Hermes plugin, `~/.hermes/plugins/findout/`) — **Active workflow** for running the evidence-prediction pipeline. Invoke via `/findout <query>` or `/foundit <query>`. The plugin shells out to the `findout` CLI. This skill describes *what*; the findout plugin describes *how to run it*. (Multi-variant pipeline designs — base / consistency / hybrid — are no longer supported; use the single deterministic pipeline shipped today.)
- `skill4eyes` — 11-pass fuzzy prompt interpreter: steel-manned restatement, clarify-check, abductive OARS extraction, first-principles decomposition, structural prior-art, SCAMPER + constraint relaxation, pre-mortem, convergence, self-check, BLUF output. **Use for fuzzy/visionary users instead of grounded-research.** GitHub: https://github.com/akashmukherjee333/skill4eyes
- `skill-authoring` — How to write effective Hermes skills (active workflows, not passive docs). Read this before creating or editing any skill.
- `hermes-workflow-patterns` — Cost discipline, session hygiene

## Checklist

### Full grounded-research workflow
Before answering, verify:
- [ ] Step 1 done (broad web search, multiple angles)
- [ ] Step 2 done (official docs read and extracted)
- [ ] Step 3 done (research papers searched, if applicable)
- [ ] Step 4 done (community perspectives gathered)
- [ ] Step 5 done (answer synthesized from all three tiers)
- [ ] Every claim has a source citation
- [ ] No statements made from model knowledge alone

### Verification pipeline variant (evidence-prediction multi-pass)
- [ ] Pass 1 done (generated from knowledge, temp=0 or 0.7)
- [ ] Pass 2 done (claims extracted atomically)
- [ ] Pass 3 done (evidence + surprise predictions generated per claim)
- [ ] Pass 4 done (3-angle search per claim — evidence, neutral, antithesis)
- [ ] Pass 5 done (rewritten: verified→cites, refuted→corrected, unmatched→speculative marker)
- [ ] Pipeline variant chosen correctly for model size (base / consistency / hybrid)
- [ ] For consistency/hybrid: consensus threshold applied correctly
- [ ] For hybrid: short-circuited on full agreement? (yes = no search cost)
- [ ] Fuzzy explainer protocol followed? (restatement for recognition, not clarifying questions)
- [ ] User corrected intent with one word or less? (if not, iterate on interpretation)
