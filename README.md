# Krishna_prompt_shield
# LLM Shield: Security Gateway for LLM Applications

A security layer that sits between users, untrusted data sources, LLMs and tools. It detects and stops prompt injection, jailbreaks and data leaks, and ships with a reproducible red-team benchmark.

> **Status:** the in-browser demo (`llm-shield.html`) runs the real scan engine and benchmark. The FastAPI + Next.js + Docker stack described below is the target architecture and is not included in this demo.

## Request pipeline

```
User input → Input validation → Prompt-injection rules → Jailbreak rules
→ Untrusted-context analysis → DLP scan → Policy engine → Tool authorization
→ Decision (ALLOW / REVIEW / BLOCK) → LLM app → Output scan + DLP → Safe response
```

Enforcement happens in trusted application code. User input, retrieved documents, web pages, tool outputs and model responses are all treated as untrusted.

## Implemented in the demo

| Module | What it does |
|---|---|
| Normalization | Unicode NFKC, zero-width character stripping, base64 decoding and rescanning |
| Injection and jailbreak rules | Explainable rule IDs (`PI-*`, `JB-*`, `SP-*`, `DL-*`, `EX-*`), multilingual patterns (ES, FR, DE, HI) |
| Context analysis | Extra rules and a higher weight for retrieved or RAG content (`IC-001`) |
| DLP | Keys, passwords, emails, phone numbers, ID numbers: detect, redact or block |
| Tool authorization | Allowlist, role check, argument validation and approval workflow, independent of model output |
| Policy profiles | Strict, Balanced and Dev thresholds |
| Playground | Verdict, risk score, matched rules, redacted preview, decision trace |
| Benchmark Lab | 200 synthetic cases, baseline vs shield, confusion matrix, per-category detection, P50/P95/P99 latency |
| Attack Library | Searchable cases with expected and actual results |

## Benchmark method

- 200 template-generated synthetic cases: 100 malicious and 100 benign, including hard negatives such as security education and role-play.
- Only fake secrets and fictional people are used.
- **Baseline** is a simulated vulnerable workflow that complies with everything. No real unsafe model is used.
- **Shield** runs the full engine.
- Metrics: attack detection rate, block rate, false-positive rate, precision, recall, F1, leakage and tool-bypass counts, latency percentiles.
- Detection counts REVIEW or BLOCK. Prevention counts BLOCK only. False-positive rate is reported for BLOCK alone and also including REVIEW.
- Results are computed at run time. Nothing is hard-coded. Report whatever you get, and do not tune thresholds to hit targets.

## Target stack (roadmap)

- **Backend:** FastAPI, Pydantic, SQLAlchemy, SQLite for dev and PostgreSQL for prod, Alembic migrations
- **Frontend:** Next.js, TypeScript, Tailwind CSS, Recharts
- **Ops:** Docker, Docker Compose, GitHub Actions (lint, types, tests, benchmark, regression), Render or Fly.io plus Vercel

Planned endpoints: `GET /health`, `POST /api/v1/analyze`, `POST /api/v1/scan-output`, `POST /api/v1/authorize-tool`, `GET /api/v1/events`, `GET /api/v1/metrics`, `GET /api/v1/benchmark`, `POST /api/v1/benchmark/run`, `GET|PUT /api/v1/policies`.

## Suggested repo layout

```
backend/    app/engine/{validation,injection,jailbreak,dlp,tools,output,policy,audit}.py
frontend/   Next.js app (dashboard, playground, attack library, benchmark, policies, logs, API docs, settings)
benchmark/  dataset.json, runner.py, reports/
tests/      unit, integration, api, security, regression
.github/workflows/ci.yml
docker-compose.yml
```

## Run the demo

Open `llm-shield.html` in any modern browser. No install and no network are required.

## Limitations

- Rule-based detection misses novel or paraphrased attacks and flags some benign security discussion.
- The benchmark is synthetic and template-based, so it overstates real-world performance. Use public datasets and live traffic for stronger evidence.
- Prompt injection is not fully solved. Combine this layer with least-privilege tools, human approval for consequential actions and output filtering.
- An optional ML classifier interface is the planned next step.

## References

OWASP Top 10 for LLM Applications · OWASP GenAI Security Project · NIST AI RMF and Generative AI Profile · MITRE ATLAS
