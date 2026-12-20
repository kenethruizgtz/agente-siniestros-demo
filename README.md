# Insurance claims agent with evals, PII masking and human handoff

[![tests](https://github.com/kenethruizgtz/agente-siniestros-demo/actions/workflows/tests.yml/badge.svg)](https://github.com/kenethruizgtz/agente-siniestros-demo/actions/workflows/tests.yml)
![python](https://img.shields.io/badge/python-3.12-blue)
![license](https://img.shields.io/badge/license-MIT-green)

> [Versión en español](README.es.md)

A customer-service agent for a fictional Spanish insurer (Seguros Atlántico). It opens claims, reports claim status and answers policy questions, and it hands the customer to a human agent when it should.

The hard part is not the chat. It is making the agent **safe to put in front of customers**: business rules that cannot be talked around, personal data that never reaches the model, and a measured answer to "how often is it right?".

## Results

50 scripted conversations against `claude-opus-5-5` (effort `low`), 14 Dec 2026:

| Metric | Value |
|---|---|
| Expected outcome reached | **50 / 50** |
| Containment (resolved without a human, in scope) | 70 % — the ceiling: 12 of the 40 in-scope cases *must not* be resolved (no coverage, unpaid policy, ID mismatch) |
| Handoff rate | 16 % |
| PII leaks to the model | **0** |
| Tokens per conversation | ~4,300 (≈ $0.04) |
| Mean latency per conversation | 7.8 s |

**What changed between runs.** The first run scored 88 %. Five of the six failures had the same cause: the agent had all five fields needed to open a claim but kept asking for a longer description. The sixth was a badly written test case. One prompt change ("what the customer already said is enough description; open the claim in that turn") took it to 100 %.

## Architecture

```mermaid
flowchart LR
    U[Customer message] --> M[PII vault<br/>DNI, phone, IBAN, policy → placeholders]
    M --> R[Router<br/>structured output: intent + confidence]
    R --> P{Policy in code}
    P -->|low confidence twice,<br/>repeated request,<br/>asks for a person| H[Human handoff<br/>with summary]
    P -->|out of scope| G[Guardrail reply]
    P -->|claim intents| S1[Claims specialist]
    P -->|policy intents| S2[Policy specialist]
    S1 & S2 -->|tool calls with placeholders| T[Insurer API<br/>placeholders resolved locally]
    S1 & S2 -->|6 steps without closing,<br/>tool asks for review| H
```

## Design decisions

- **Handoff rules live in code, not in the prompt.** The agent hands off when the customer asks for a person, when the router is unsure twice in a row (confidence < 0.6), when the same request repeats unresolved, when a specialist does not finish in 6 steps, when the model refuses, or when a tool flags the case for review. Rules in code are auditable and testable; rules in a prompt are suggestions.
- **The model never sees personal data in clear text.** DNI/NIE, phone, email, IBAN and policy numbers are replaced with placeholders (`[DNI_1]`) before every LLM call. Tools resolve them locally. Every payload is audited and the dashboard counts leaks.
- **The backend does not leak existence.** With a DNI that does not match, it does not reveal whether a policy exists, so other people's policies cannot be enumerated.
- **Small effort, big model.** Customer chat, routing and summaries are short tasks, so `effort=low` keeps latency and cost down without losing accuracy on the eval set.

## Compliance notes (GDPR and EU AI Act)

- A customer-service chatbot is not "high risk" under Annex III of the AI Act (that annex covers risk assessment and pricing in life and health insurance, which this agent does not do). Article 50 transparency applies: the first message says the customer is talking to an AI.
- Data minimisation (GDPR art. 5.1.c): identifiers never reach the model; the placeholder vault lives in memory for the length of the conversation only.
- Human oversight: there is always a way to a human agent, with a summary so the customer does not repeat themselves.

## Run it

```bash
ant auth login                      # or export ANTHROPIC_API_KEY
uv run uvicorn app:app --port 8765  # chat UI + metrics dashboard
uv run pytest -q                    # 12 offline tests, model replaced by scripted responses
uv run python -m evals.ejecutar     # 50 live conversations → resultados/metricas.json
```

## Project layout

```
agente/nucleo.py   router, specialists, handoff policy
agente/pii.py      placeholder vault and leak detector
agente/datos.py    simulated insurer backend (policies, claims)
evals/             50 cases and the runner
tests/             offline tests
app.py             FastAPI app: /api/chat, /api/metricas
```

## Limitations and next steps

- The backend is simulated; a real integration needs idempotent claim creation and retries.
- The eval set is written by me. Next: sample real (anonymised) transcripts and add an LLM judge calibrated against human labels for tone and clarity.
- Tokens and latency are measured per conversation only. Next: OpenTelemetry traces so cost and latency show per step.
