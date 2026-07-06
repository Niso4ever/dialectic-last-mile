# Dialectic Last Mile — a fully traced agentic reasoner (Future AGI showcase)

A production-style **Hegelian dialectic engine**: Claude Opus answers complex,
contested questions by building a thesis, an antithesis, a confrontation matrix,
and a synthesis — grounded in live web evidence — while **every phase, tool call,
LLM call, and eval score is exported as an OpenTelemetry trace to
[Future AGI](https://github.com/future-agi/future-agi)**.

This repo is shared as a community contribution: a real, non-toy example of
instrumenting a multi-turn Anthropic tool-use agent (plus a cross-model GPT
judge) with `fi_instrumentation` / `traceAI`, including a traced offline eval
harness and the trace-driven findings that came out of it.

## Why this is interesting as a Future AGI example

Most tracing demos instrument one LLM call. This project traces a **real agent
topology**, end to end:

```
eval.run                        (CHAIN)      one eval batch
└── eval.case                   (EVALUATOR)  per frozen question, carries scores
    ├── dialectic.turn          (AGENT)      the live Opus tool-use loop
    │   ├── Messages            (LLM)        auto-instrumented Anthropic calls
    │   ├── tool.web_search     (TOOL)       each grounding search
    │   └── Messages            (LLM)        the final emit_dialectic call
    └── ChatCompletion          (LLM)        GPT-5.4 judge (auto-instrumented)
```

Ensemble mode adds `dialectic.ensemble → ensemble.candidate ×K → ensemble.judge`
under the same tree.

Everything lands in one trace per run with per-call tokens, cost, and latency —
which is how the findings below were made.

### Hard-won lesson: use the semantic conventions

Raw custom span attributes are **invisible** to Future AGI's search and span
views — the backend indexes its convention names only. `fi_tracing.py` shows the
working pattern:

- `gen_ai.span.kind` → `CHAIN` / `TOOL` / `LLM` / `AGENT` / `EVALUATOR` (otherwise every span shows type "unknown")
- `input.value` / `output.value` → what the span detail page renders
- `metadata` → a JSON string of your custom attributes (searchable)
- `gen_ai.evaluation.{name, score.value, score.label, explanation}` → eval scores on EVALUATOR spans

All names come from `fi_instrumentation.fi_types.SpanAttributes`. The whole
integration is one ~170-line file (`fi_tracing.py`), opt-in via `FI_TRACING=on`,
and degrades to a silent no-op when unconfigured — demo mode never touches the
network.

### What the traces found (real debugging + tuning results)

Instrumenting the eval harness immediately surfaced three latent live-path bugs
(a `NameError` that killed every live generation, a judge model-name typo, and
GPT-5 reasoning models rejecting `max_tokens`/`temperature` — the judge had been
silently falling back to the generator model, self-grading its own output).
Each was diagnosed from the trace, not from logs.

Then A/B experiments against a frozen eval set, all runs traced:

| Experiment | Result |
|---|---|
| `effort` high → medium | −20% cost, −14% latency, −0.2/20 score |
| Grounding lens in system prompt | **+0.4/20 (groundedness 4.4→4.8) for +2% cost** — promoted to the permanent prompt |
| Ensemble K=3 + judge vs single-shot | ~3.5× cost, zero score gain — kept off by default |
| Cost anatomy | the final `emit_dialectic` call is ~70–80% of every run's cost |

## Quickstart

**Zero-cost demo (no keys, no network):**

```bash
pip install -r requirements.txt
streamlit run dialectic_studio.py        # fully clickable, canned outputs
python -m pytest tests/ -q               # 7 demo-mode tests
```

**Live with tracing:**

```bash
cp .env.example .env                     # fill in ANTHROPIC / OPENAI / TAVILY keys
# set FI_TRACING=on + FI_API_KEY / FI_SECRET_KEY to export traces
streamlit run dialectic_studio.py        # untick "Demo mode" in the sidebar
```

Traces appear in your Future AGI project `dialectic-last-mile`
(cloud `app.futureagi.com` → Tracing, or your self-hosted UI).

**Traced eval harness:**

```bash
cp eval_set.sample.jsonl eval_set.jsonl  # or: python evaluate.py build
python evaluate.py run                   # demo run — zero API, still traced
python evaluate.py run --live            # real generation + GPT-5.4 judge
python evaluate.py run --live --baseline reports/eval/<prior>.json   # regression diff
python evaluate.py run --live --effort medium        # A/B: cheaper generation
python evaluate.py run --live --extra-system "..."   # A/B: prompt lens
python evaluate.py run --live --ensemble             # A/B: K candidates + judge
```

Each run writes a timestamped JSON + Markdown report under `reports/eval/` and
exports one `eval.run` trace tagged with pass rate, per-case scores, and the
judge's rationale.

## Architecture

- **`orchestrator.py`** — Pydantic v2 contracts (`DialecticResult`, confrontation
  matrix, screens), `StudioConfig`, strict tool schemas, demo stubs, public API.
- **`agent_loop.py`** — the Anthropic Messages tool-use loop (ReAct-style search
  interleaving, prompt caching with 4-breakpoint handling, forced-emit budget,
  adaptive thinking + effort), demo loop, ensemble runner.
- **`judge.py`** — cross-model judge: GPT-5.4 primary (less self-bias than the
  generator judging itself), Anthropic fallback, identical 4-dimension rubric
  (binding-constraint capture, verdict decisiveness, groundedness, coverage; 0–5 each).
- **`evaluate.py`** — replayable quality gate: frozen questions → fresh
  generation → production judge → aggregate report → baseline regression diff.
- **`fi_tracing.py`** — the entire Future AGI integration (worth reading first).
- **`dialectic_memory.py`** — file-based structural memory (one fact per file +
  index), injected per topic; `dialectic_studio.py` — Streamlit UI.

No agent framework — this is the raw Messages API loop, which is exactly what
makes it a useful instrumentation reference.

## License

MIT — see [LICENSE](LICENSE).
