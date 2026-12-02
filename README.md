# AI Engineering Case Studies

Five production AI systems from a food-delivery and restaurant-discovery platform: semantic search, voice agents, content moderation, natural-language BI, and observability. Each case study covers the problem, the architecture, the engineering decisions and trade-offs behind it, how it was evaluated, and what it delivered.

> All case studies are anonymized. Company names, internal systems, and identifiers have been removed. Metrics reflect the outcomes reported in each case study.

## Case studies

| Case study | What it is | Impact | Read time |
|---|---|---|---|
| [Contextual Search & AI Playground](contextual-search/) | Hybrid retrieval (exact name + multilingual embeddings) that ranks restaurants by intent, e.g. "romantic Japanese", plus an internal playground to evaluate ranking before production | No more empty results on intent queries; validation cycles from weeks to hours | ~12 min |
| [Conversational & Realtime Voice AI](conversational-voice-ai/) | Reservation voice agent where the application, not the model, owns turn-taking, with tool calling and an interactive lab for non-technical stakeholders | 60% latency reduction (realtime vs cascaded); designers tune turn-taking without code | ~15 min |
| [Semantic Content Moderation](semantic-moderation/) | Hybrid pipeline (lexical + semantic + selective LLM escalation) that approves or rejects user reviews at scale | ~60% automated at a 3% error rate; 74% lower moderation cost | ~12 min |
| [SQL Agent for Business Intelligence](sql-agent-bi/) | Natural-language-to-SQL agent grounded on a central data product, serving business teams through chat | ~900 users, 70% fewer data tickets (~460 analyst hours/month), 85% satisfaction | ~12 min |
| [AI-Powered Observability](ai-observability/) | Rules engine with deploy/canary context, deduplication, and plain-language explanations for inference and search health | 40–60% alert dedup; search health readable by design and product | ~10 min |

## Recurring principles

The same ideas show up across all five systems:

- **Deterministic first, LLM where it earns its cost.** Heuristics, thresholds, and lexical matching handle the clear cases; models handle the ambiguous ones. This is what drives the cost and reliability numbers above.
- **The application owns control.** Turn-taking, eligibility, severity, and SQL guardrails live in code we can test and debug, not inside a model or a managed black box.
- **Non-technical people in the loop.** Playgrounds, labs, and plain-language outputs let design, product, and trust & safety teams evaluate and tune behavior without a deploy.
- **Evaluate before production.** Offline judges, dry-run modes, simulation listeners, and reprocessing tools keep iteration safe.

## How each case study is organized

Every write-up follows the same structure, so they can be read in any order or compared side by side:

1. At a Glance
2. Overview and Problem Statement
3. Technical Ownership
4. System Architecture
5. Engineering Decisions
6. Engineering Trade-offs
7. Evaluation & Observability
8. Outcomes
9. Lessons Learned
10. Technology Stack
11. Replicable Pattern: where the same approach applies outside this domain

## Technology overview

| Area | Technologies |
|---|---|
| Languages & services | Python 3.11, Node.js 20, FastAPI, Express, React, WebSocket |
| ML & retrieval | Sentence Transformers (multilingual E5, MiniLM), PyTorch, NumPy, ONNX Runtime (Silero VAD), Smart Turn v3 |
| LLMs & agents | GPT-class models, realtime speech models, Claude, LangChain, tool calling, LLM-as-judge |
| Data & orchestration | PySpark, Databricks, Delta Lake, Kafka, Airflow, SQLite |
| Infrastructure & observability | Kubernetes, structured JSON logs, health checks, OpenTelemetry (optional), Slack integrations |
