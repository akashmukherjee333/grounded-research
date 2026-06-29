# Evidence Prediction Verification Pipelines — Origin & Architecture

## Why the confidence-tag approach was wrong

The original design (June 2026) used confidence tags — ✅ KNOWN / ⚠️ UNCERTAIN / ❓ GUESS — as Pass 3 of the verification pipeline. The idea was to separate claims by confidence and only search the uncertain ones.

This was wrong for a fundamental reason: **models can't reliably meta-judge their own outputs.** A model that hallucinates "squirrels hibernate for 6 months" will confidently tag that as ✅ KNOWN because the output *sounds* coherent. The error is self-reinforcing — the model confirms its own hallucination and moves on.

The user correctly identified this flaw in session (June 27, 2026): "I didn't like the tag classification — it leaves a lot of room for hallucinations."

## The fix: evidence prediction

Replace evaluative judgment (am I sure?) with generative prediction (what would the world look like?).

Instead of asking the model to assess its own certainty, ask it to predict what external evidence would exist:

> **"If this claim is true, what specific articles, studies, documentation, or data sources would exist? What authors, organizations, or journals would publish them?"**

And:

> **"What would disprove this claim? What would be genuinely surprising if it turned out to be false?"**

These are *generative* questions — the model extends the prediction pattern outward. It doesn't need to introspect or judge itself. It just predicts plausible next content, which is what LMs are trained to do.

### Three search angles per claim

Each claim gets three search angles derived from the predictions:

| Angle | Query source | Purpose | 
|-------|-------------|---------|
| Evidence-biased | Key terms from the evidence prediction | Confirm the claim |
| Neutral | Unbiased question form of the claim | Let the web decide |
| Antithesis | Key terms from the surprise prediction | Catch contradictions |

If all three converge on support → **verified**. If neutral + antithesis contradict → **refuted**. If nothing returns → **genuinely speculative** (marked unverified).

### Why this works with smaller models too

A 7B model can't reliably say "I'm unsure about this claim." But it *can* predict "if what I just said about squirrel hibernation is true, there should be articles from wildlife biologists about hibernation patterns" — because that's just generating plausible next text, not self-reflecting.

## Three pipeline variants

The session converged on three variants with different cost/reliability trade-offs, targeted by model size:

| Variant | Mechanism | Cost | Best For |
|---------|-----------|------|----------|
| **base** | 5 passes, single answer, temp=0 | ~3.5x tokens | 32B+ models, API |
| **consistency** | N=3 samples, consensus threshold, search disputes | ~8-9x tokens | 14B-32B, self-reinforcement risk |
| **hybrid** | N=2 samples, short-circuit on full agreement | ~4-5x tokens | 3B-14B local models |

### Base pipeline (full 5 passes)

```
Pass 1 — GENERATE: Answer cold from model knowledge. temp=0.
Pass 2 — EXTRACT CLAIMS: Split answer into atomic claims. Max 12.
Pass 3 — PREDICT: For each claim:
    - Evidence prediction (if true, what exists?)
    - Surprise prediction (what would disprove it?)
    - Neutral search query
Pass 4 — SEARCH: 3-angle web search per claim (evidence, neutral, antithesis)
Pass 5 — REWRITE: Verified → citations. Refuted → corrected.
    No evidence → "[speculative — not verified]"
```

### Consistency pipeline (multi-sample consensus)

The key insight: a hallucination rarely appears identically in ALL N independent samples.

```
1. Generate N=3 answers at temp=0.7
2. Extract claims from all 3
3. Find consensus (≥2/3 agreement) and disputed claims
4. Consensus claims → pass through, no search needed
5. Disputed claims → run evidence-prediction + 3-angle search
6. Rewrite using the majority answer, with search corrections
```

**Why it fixes self-reinforcement:** In the base pipeline, Pass 3 (predict) runs on a single answer. If that answer was hallucinated, the predictions are predictions about a fictional world. With 3 samples, at least 2 will typically agree on reality-grounded claims, and the hallucinated one gets caught as a dispute.

### Hybrid pipeline (short-circuit for small models)

For 3B-14B models where instruction-following is unreliable and every token is precious:

```
1. Generate N=2 answers at temp=0.7
2. Extract claims from both
3. If ALL claims have consensus (both samples agree):
   → short-circuit, return the more detailed answer, NO search
4. If any claim is disputed:
   → run evidence-prediction + 3-angle search only on disputed claims
5. Rewrite
```

The assumption: for a weak model, agreement between 2 runs is stronger evidence than any single run's confidence. And when both agree, you save the entire search cost.

## The gate classifier (casual vs visionary)

A cheap (~50 token) preliminary step that decides whether to even run the pipeline:

```python
Rules:
- "casual": factual recall, simple questions, common knowledge, chat.
  Model can answer from training data with high confidence. Answer directly.
- "visionary": abstract systems, "what if" scenarios, novel combinations,
  multi-claim proposals, incomplete ideas the user is still forming.
  Run the verification pipeline.
```

Triggers for visionary: abstract nouns ("system", "platform", "architecture"), "what if" / "imagine" / "could we", multiple vague claims in one sentence, no concrete entities.

The gate is intentionally biased toward "visionary" — false positives cost tokens, false negatives cost correctness.

## Fuzzy explainer protocol

This user class is the reason the pipeline exists. They have 3D ideas expressed as lossy 1D text. Key rules:

- **Do NOT ask clarifying questions** — more typing is the bottleneck
- **Do NOT fan out to multiple models** — they want single-model deterministic
- **DO generate a restatement for recognition** — "here's what I think you described" as a one-liner
- **DO run the pipeline on your interpretation** — speculate, then verify. User corrects with one word ("yeah" / "nah"), not a paragraph
- **Accept one-word corrections** — the user's "yes" or "no" is sufficient feedback

## Companion implementation

A complete Python implementation lives at:
`/home/agent1/projects/self-verify-pipelines/`

Structured as a pip-installable package (`pyproject.toml`, MIT license, tests, examples). Three pipeline variants implemented as separate modules:

- `src/findout/pipeline.py` — orchestrator + base pipeline
- `src/findout/consistency.py` — multi-sample consensus pipeline  
- `src/findout/hybrid.py` — short-circuit hybrid pipeline
- `src/findout/gate.py` — casual vs visionary classifier
- `src/findout/stages/` — 5 stages (generate, extract, predict, search, rewrite)

The pipeline is a single-session, single-model design. No Hermes sub-agents, no cron, no delegate_task. The only external cost is 2-12 DuckDuckGo searches per query.

## Related research found during development

Grounded-research workflow applied to the idea itself (June 2026). Key findings:

| Work | What it does | Gap vs this approach |
|------|-------------|---------------------|
| **Self-RAG** (Asai et al., 2023, arXiv:2310.11511) | Single LM trains reflection tokens for adaptive retrieval | Requires fine-tuning — not a prompt-level pipeline |
| **VeriFact-CoT** (2025, arXiv:2509.05741) | Multi-stage fact-verification-reflection-citation for reasoning chains | Focused on step-by-step reasoning (math/code), not open-ended fact answers |
| **VeriFY** (2026, arXiv:2602.02018) | Model → probing query → consistency check → abstain/answer | Training-time framework, not zero-shot prompt pipeline |
| **Self-Verified Distillation** (2026, arXiv:2605.26132) | 3-stage cascade for filtering self-training data | For data curation, not inline inference verification |
| **Puneet Singh** (Apr 2025) | Practical guide on temperature/seed for deterministic decoding | Covers output-level determinism, not content-level verification |

What's novel here: combining all 5 stages as a **zero-shot prompt-level pipeline** with evidence prediction instead of confidence tags, using one model with no training.

## Session source

Conceived and iterated on 2026-06-27. Model: big-pickle via opencode.
Trigger: user asked about "prompt reverse engineering skill," then iteratively refined the real problem through 3 course corrections.
