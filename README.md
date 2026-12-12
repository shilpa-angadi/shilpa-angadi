## Shilpa Angadi

AI / ML engineer. I build LLM systems that have to hold up in production — guardrails, evals, cost and latency budgets, and audit trails — not just demos.

Every project here ships with tests, an eval gate that runs in CI, and honest numbers (sample sizes included, failures written down).

**[→ Explore my interactive portfolio](https://shilpa-angadi.github.io)** — the projects, a live eval gate, and ML demos you can run in the browser.

### Featured

**[agent-ops-platform](https://github.com/shilpa-angadi/agent-ops-platform)** — a policy-governed LangGraph agent.

- Prompt-injection + PII guardrails — injection recall **0.975** / precision **1.0** (n=80); PII **1.0 / 1.0** (n=30)
- Tool writes gated behind an approval policy — **18/18** write attempts gated in scenario tests
- A hash-chained audit log — **500/500** tamper attempts detected
- An eval suite that runs as a CI gate, plus a fresh-clone smoke test

Runs locally in mock mode with no API keys: `make demo`.

### Building next

A RAG evaluation lab, an LLM cost/latency proxy, a forecasting explainer, and a full-stack AI chat app. Each one is released here as it passes its own eval and CI gates — linked from this page as it ships.

### Stack

`Python` · `FastAPI` · `LangGraph` · `PyTorch` · `TypeScript` · `Next.js` · `Docker` · `pytest` · `Ragas` · `promptfoo` · `OpenTelemetry`

### Links

- GitHub: [@shilpa-angadi](https://github.com/shilpa-angadi)
- Portfolio site: **[shilpa-angadi.github.io](https://shilpa-angadi.github.io)**
