## Shilpa Angadi

AI / ML engineer. I build LLM systems that have to hold up in production — guardrails, evals, cost and latency budgets, and audit trails — not just demos.

Every project here ships with tests, an eval gate that runs in CI, and honest numbers (sample sizes included, failures written down).

### Featured

**[agent-ops-platform](https://github.com/shilpa-angadi/agent-ops-platform)** — a policy-governed LangGraph agent.

- Prompt-injection + PII guardrails — injection recall **0.975** / precision **1.0** (n=80); PII **1.0 / 1.0** (n=30)
- Tool writes gated behind an approval policy — **18/18** write attempts gated in scenario tests
- A hash-chained audit log — **500/500** tamper attempts detected
- An eval suite that runs as a CI gate, plus a fresh-clone smoke test

Runs locally in mock mode with no API keys: `make demo`.

### Also in the portfolio

Four more projects, each already built and passing its own eval + CI gate, going public one at a time — links appear here as each is released:

- **rag-eval-lab** — hybrid-search RAG with a reranker and cited answers, measured on a held-out question set (n=20). The honest finding: the reranker's lexical features **hurt** on a paraphrased corpus (MRR 0.76 vs 0.91 for dense vectors), written down rather than hidden.
- **llm-cost-proxy** — an OpenAI-compatible proxy with a semantic cache. The headline is a measured **0 false-hit rate** at the shipped threshold, because static embeddings cannot separate "turn on" from "turn off".
- **m5-forecast-explainer** — demand forecasting, seasonal-naive baseline first, then gradient boosting (**MASE 0.838 vs 1.29**). Plain-language notes are withheld when they fail a faithfulness check against the model.
- **fullstack-ai-chat** — Next.js + FastAPI streaming chat with sign-in, Postgres history, provider routing and rate limits. Measured **TTFT p50 4.4 ms** (local, echo provider).

### Stack

`Python` · `FastAPI` · `LangGraph` · `PyTorch` · `TypeScript` · `Next.js` · `Docker` · `pytest` · `Ragas` · `promptfoo` · `OpenTelemetry`

### Links

- GitHub: [@shilpa-angadi](https://github.com/shilpa-angadi)
- Portfolio site: **[shilpa-angadi.github.io](https://shilpa-angadi.github.io)**
- LinkedIn: [in/shilpa-a-443b3516b](https://www.linkedin.com/in/shilpa-a-443b3516b/)
