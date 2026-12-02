# AI-Powered Observability

Observability for the whole discovery path: inference and ranking health, and search quality, including the searches this flow does not cover by design. It reads metrics, attaches deploy context, explains the signal in plain language, and posts that to chat.

Versão em português para edição: [README.pt-BR.md](README.pt-BR.md).

## At a Glance

**What:** Observability for the full discovery path. It watches inference (errors, dependencies, latency, circuit breaker) and search (coverage, empty results, match confidence), and it says what sits outside the service.

**Impact:** 40-60% alert dedup (reduced fatigue), search health that design and product can read, one channel replaced "open the dashboard".

**Key tech:** Rules engine (50+ signals), context enrichment (deploy + canary state), deterministic heuristics vs optional LLM, SQLite-backed dedup, simulation listener for CI.

**Read time:** ~10 min

## Overview

The service watches the whole discovery path, not only the inference gateway. Two readings land in the same channel, and both belong on the first page.

The first is whether ranking is healthy. A rise in server errors, a rise in dependency failures, a latency climb, and an open circuit breaker are not the same incident. Dependency failures already had a non-zero baseline. Server errors did not. During a canary, the question is whether the bad slice is the new deploy, without opening three tools.

The second is whether search is serving. Index coverage, empty-result rate, and match confidence are written so design and product can read them without the technical dashboard. The analysis also names what sits outside the boundary by design: eligibility filters (location, status, offers) and the lexical fallback path are not index failures. An empty result there is not a search incident.

Under that, the tool polls metrics, evaluates rules, attaches what is deployed, drops duplicates, and writes a short narrative. Remediation and automatic healing exist in the design. The version that is live says what changed. It does not touch production.

## Problem Statement

**Alert fatigue from raw metrics:** Dashboards showed red when server error rate crossed 2%, but also when dependency failure rate crossed 20%. The first is a critical incident (inference is failing). The second is often baseline noise (a candidate that cannot be mapped, a feature lookup with nothing to join). Without context, both looked like "something is wrong".

**No deploy context in alerts:** When an alert fired during a canary, it was unclear whether the spike was correlated with the new deploy version. Engineers opened three tools (metrics, deploy catalog, canary dashboard) to correlate the signal with the change.

**Duplicate alerts train the channel to ignore the tool:** The same alert fired every 10 minutes if the condition was sustained. After the third duplicate, the channel stopped reading them. Missing an escalation (warning → critical) was worse than a duplicate.

**Circuit breaker state as a black box:** When the ML gateway's circuit breaker opened, the metrics showed "open: 1". It did not say which model endpoint tripped the breaker, what the failure rate was, or whether the breaker had recovered (half-open state).

**No distinction between missing data and zero rate:** A missing metric series (endpoint went away, no invocations logged) looks like zero error rate on a dashboard. That is not the same as "healthy, zero errors". One is a data quality issue; the other is not.

## Technical Ownership

I built the complete pipeline:

**Metric listeners:** REST API client for the metrics system. Simulation listener (generator with controlled variance) for development and CI, so tests do not need production credentials.

**Rules engine:** Gateway rules (server errors, dependency failures, latency, circuit breaker) and model-endpoint rules (invocation errors, open breaker, missing series). Each rule carries a threshold, minimum sample size, and severity (critical, warning).

**Context enrichment:** Lookup deploy version, canary status, namespace, cluster from the internal infrastructure catalog. If the lookup fails, reuse the previous value for a few minutes (cache) and label the message as "cached context". An enrichment outage should not swallow the alert or invent a deploy.

**Deduplication:** SQLite-backed alert memory. Stores alert hash, timestamp, severity. Suppresses duplicates within a 30-minute window. If severity escalates (warning → critical), sends the new alert.

**Analyzer:** Deterministic heuristics (magnitude against baseline, pattern recurrence, canary correlation, error class). Chooses a stance ("I have a hypothesis", "I found a pattern", "Possible root cause", "Something changed"). Optional LLM narrative (Claude 4.5 Sonnet via model gateway, default off).

**Message formatter:** Humanized voice. Opener ("I found something"), title + severity circle, stance, narrative, confidence label, curated metrics. Chat block kit (Slack). 

**Chat exporter:** Posts to team channel. Retry logic (3 attempts, exponential backoff). Webhook fallback if bot token fails.

**Morning digest:** Summarizes last 24 hours from local memory. Sent once per day (configurable hour, UTC).

I did not own the inference gateway or the models being watched. The contract with that team was which signals matter, which ones are noisy by design, and which severity should page.

## System Architecture

```mermaid
flowchart TB
  subgraph Sources [Data Sources]
    Metrics[Metrics API<br/>15-minute windows<br/>aggregation]
    Sim[Simulation listener<br/>dev and CI<br/>no credentials]
    Infra[Infrastructure catalog<br/>deploy + canary state]
  end

  subgraph Pipeline [Alert Pipeline - Sequential]
    Collect[Collect metrics<br/>every 10 minutes]
    Rules[Rules engine<br/>gateway + model endpoints<br/>50+ metrics]
    Enrich[Context enricher<br/>deploy, canary, cluster<br/>cache on failure]
    Dedup[Deduplicator<br/>SQLite alert memory<br/>30-minute window]
    Analyze[Analyzer<br/>heuristics default<br/>LLM optional flag]
    Format[Message formatter<br/>humanized voice<br/>block kit]
  end

  subgraph Outputs [Outputs]
    Chat[Team channel<br/>Slack<br/>push-only v1]
    Digest[Morning digest<br/>daily summary]
    Health[Health port 8081<br/>/health /live]
  end

  Metrics --> Collect
  Sim -.->|dev/CI| Collect
  Collect --> Rules
  Rules --> Enrich
  Infra -->|deploy context| Enrich
  Enrich --> Dedup
  Dedup --> Analyze
  Analyze -.->|flag off by default| LLM[Optional LLM<br/>Claude 4.5 Sonnet]
  Analyze --> Format
  Format --> Chat
  Dedup --> Digest --> Chat
  Pipeline --> Health
```

**Polling cycle (default: 10 minutes):**
1. Collect: Fetch metrics from API (or simulation)
2. Rules: Evaluate 50+ metrics (gateway server errors, dependency failures, latency, circuit breaker, model endpoint errors, missing series)
3. Enrich: Lookup deploy version, canary status, cluster from infrastructure catalog. Cache on failure (5 minutes TTL).
4. Dedup: Check SQLite memory. If alert hash seen in last 30 minutes, suppress. If severity escalated, send.
5. Analyze: Deterministic heuristics. Optional LLM (flag off by default).
6. Format: Humanized message with structured layout (block kit).
7. Export: Post to Slack. Retry 3x on failure.

**Rules split in two families:**

**Gateway rules:** Watch inference gateway (server errors >2%, dependency failures >20%, latency >500 ms, enrichment errors >10, circuit breaker open).

**Model-endpoint rules:** Watch model endpoints (invocation errors, circuit breaker open on endpoint, missing series → data quality warning).

**Key distinction:** Dependency failures (424) are warnings at 20%+ because that path has a non-zero baseline (data issues, not code failures). Server errors (5xx) are critical at 2%+ because that path should be near-zero.

**Context enrichment:** Each alert is annotated with deploy version, canary status (true/false), namespace, cluster, region, model endpoint name, circuit breaker state. If the infrastructure catalog is down, the previous value is cached (5 minutes) and the message says "cached context (may be stale)".

**Deduplication:** Alerts are stored in SQLite (hash, timestamp, severity, service, context). If the same hash appears within 30 minutes, suppress. If severity rises (warning → critical), send the new alert. This prevents duplicate alerts from training the channel to ignore the tool, while ensuring escalations are always visible.

**Analyzer (heuristics):** Looks at magnitude against recent baseline (last hour, same window yesterday), whether the same signature has been firing (recurrence), whether a canary is in progress (correlation), and which error class it is (5xx vs 424 vs latency vs circuit breaker). Chooses a stance: hypothesis (new pattern), repeated pattern (seen before), likely cause (canary + spike), or "something changed" (generic).

**Analyzer (optional LLM):** If `LLM_ANALYSIS_ENABLED=true` and model gateway token is provided, the LLM rewrites the narrative with free-form root cause. Default: off. Reason: an alert path that needs a model to tell you the error rate went up is a pager that fails when the model gateway fails, which is often the same day you needed the page.

**Message formatter:** Humanized voice, not robotic. Structure: opener ("I found something" or "Nothing suspicious, still looking"), title + severity circle (🔴 critical, 🟡 warning), service · timestamp, stance, narrative, confidence label (high / medium / low), curated metrics (error rate %, latency P99 ms, circuit breaker state). No buttons in v1 (push-only). Actions and auto-heal are implemented behind flags (default off).

**Morning digest:** Summarizes alerts from last 24 hours. Sent once per day (10 AM UTC, configurable). Prevents channel from being only a stream of spikes.

### Search Quality & Coverage Monitoring

Beyond error rates and latency, the system monitors semantic search quality metrics that are meaningful to non-technical stakeholders (design, product, partner teams). These metrics answer business questions, not just operational ones.

**Coverage tracking:** The semantic search service returns a coverage field (`requested` vs `found_in_index`) with every response. The observability pipeline tracks:
- **Coverage rate:** What percentage of requested candidates are actually in the search index? (target: >95%)
- **Coverage trend:** Is coverage improving or degrading over time? (daily comparison)
- **Coverage by segment:** Do certain restaurant categories have lower coverage? (e.g., new restaurants not yet indexed)

**Outside the boundary, by design:** The analysis says what this flow does not cover. An empty result from somewhere else is not a search failure.

- Eligibility stays in the catalog service: location, status, and offers. An empty list there is not an index gap.
- Lexical fallback is a different path. It runs when semantic search is down, or when coverage is too low to trust.
- A query that never reaches this service, or that the product excludes on purpose, is not scored as a search-quality incident.

The narrative names that case. Treating every "no results" as an index failure would train the channel to ignore a coverage alert when it is real.

**Alert example (coverage drop):**
```
🟡 Search Coverage Drop

Coverage dropped to 82% (baseline: 96%)
Likely cause: Index publish failed or incomplete

Context:
- Requested candidates: 1,000
- Found in index: 820
- Missing: 180 (18% gap)
- Last successful index refresh: 2 days ago (expected: daily)

Impact: Search may return incomplete results.
Partner teams may see "no results" on valid queries.
```

**Quality indicators for non-technical teams:**

The system translates operational metrics into business-friendly indicators:

| Technical metric | Business-friendly indicator | Presented as |
|---|---|---|
| Coverage rate (found/requested) | "Index completeness" | Percentage with trend arrow (↑↓) |
| Empty result rate | "No-results rate" | Percentage of queries returning zero results |
| Semantic score distribution | "Match confidence" | P50/P95 confidence scores (0-1) |
| Exact match rate | "Name match success" | Percentage of queries matching restaurant name exactly |
| Fallback usage | "Semantic retrieval enabled" | Percentage of queries using semantic search vs lexical fallback |

**Dashboard for design/product teams:**

The morning digest includes a "Search Health" section with:
- **Index coverage:** 96% ✓ (yesterday: 95%, trend: ↑)
- **No-results rate:** 3.2% (target: <5%, trend: →)
- **Match confidence P50:** 0.72 (high confidence, trend: ↑)
- **Exact name matches:** 42% (rest are semantic suggestions)
- **Semantic retrieval active:** 98% (lexical fallback: 2%)

**Alert routing by audience:**

- **Coverage drops >5%:** Alert design/product teams (impacts user experience directly)
- **Empty results spike:** Alert design/product teams (may indicate catalog issue or search quality degradation)
- **Latency >500ms:** Alert SRE only (operational, not user-visible yet)
- **Error rate >2%:** Alert SRE + on-call (service degradation)

**Why this matters:**

Design and product teams do not need to know that "the cosine similarity P95 is 0.68". They need to know:
- "Are users finding restaurants when they search?"
- "Is the search index keeping up with the catalog?"
- "Are we returning relevant results or falling back to lexical search?"

The observability system translates operational metrics into these business questions. Alerts include both technical context (for SRE) and business impact (for product/design).

**Implementation:**

- Coverage metrics pulled from search service response logs (every request includes coverage field)
- Quality metrics computed daily from request/response sample (1% sample, ~1000 queries/day)
- Business-friendly dashboard rendered in morning digest (Markdown table, trend arrows, target thresholds)
- Alerts routed by metric type (coverage → product, latency → SRE, error rate → both)

## Engineering Decisions

### Severity follows the failure class, not the HTTP code alone

Server errors (5xx) were treated as critical at a low rate (2%), with a minimum sample (50 hits in 15 minutes) so a tiny denominator cannot page.

Dependency failures (424) were a warning at a much higher rate (20%), because that path already failed some of the time for data reasons (a candidate that cannot be mapped, a feature lookup with nothing to join). Treating them like server errors would have trained the channel to ignore the tool.

Circuit-breaker open is critical immediately: it means the gateway has stopped trying.

**Alternative considered:** Treat all error codes equally. Rejected because:
- Dependency failures (424) have a non-zero baseline (~12%). Paging at 2% would cause constant alerts.
- Server errors (5xx) should be near-zero. A 2% rate is a real incident.

**Result:** Rules distinguish between error classes. Dependency failures are warnings. Server errors are critical.

### Minimum volume is part of the rule

A rate without a hit count is how a quiet hour becomes an incident. Rules carry both a threshold (2% error rate) and a minimum number of observations (50 hits in 15 minutes).

**Alternative considered:** Rate-only threshold. Rejected because 2% of 10 requests (0.2 errors) is noise. 2% of 1000 requests (20 errors) is signal.

**Result:** Rate threshold + minimum sample. Quiet hours do not page.

### Heuristics first. The model is a flag.

The default analyzer is deterministic. It looks at magnitude against the recent baseline, whether the same signature has been firing, whether a canary is in progress, and which error class it is. That is enough to choose a stance.

An LLM can rewrite the narrative when explicitly enabled (`LLM_ANALYSIS_ENABLED=true`). It is off in production by default.

**Alternative considered:** Always use LLM for narratives. Rejected because:
- An alert path that needs a model to tell you the error rate went up is a pager that fails when the model gateway fails
- LLM latency adds 2-5 seconds to the alert cycle
- LLM cost grows with alert volume (token usage per alert)

**Result:** Heuristics are fast, deterministic, and do not depend on the model gateway. LLM is a flag for richer narratives when needed.

### Dedup remembers, and escalation always speaks

Alerts are stored locally (SQLite) and suppressed when the same signature was posted inside the dedup window (30 minutes). If severity rises (warning → critical), the new alert is sent.

**Alternative considered:** No dedup (send every alert). Rejected because duplicate alerts train the channel to ignore the tool.

**Alternative considered:** Dedup with no escalation check. Rejected because hiding an escalation (warning → critical) is worse than a duplicate message.

**Result:** Dedup suppresses duplicates within 30 minutes. Escalations are never suppressed.

### Local memory, not a shared database

One poller, one writer, about a day of history (SQLite), used for dedup and the morning digest.

**Alternative considered:** Remote database (DynamoDB, PostgreSQL). Rejected because:
- One poller, one writer → no need for distributed state
- A day of history fits in SQLite (~1 MB)
- A remote database would make the observer depend on another system it would then need to observe

**Result:** SQLite on the pod. History dies with the disk, but a day of dedup state is replaceable.

### Simulation is a listener, not a branch full of `if testing`

With no API keys, or when `DATADOG_SIMULATION_ENABLED=true`, the metrics source is a generator with controlled variance (normal distribution, occasional spikes). CI and a laptop run the same rules, analyzer, and formatter. The production listener is the only thing that changes.

**Alternative considered:** Mock metrics API in tests. Rejected because:
- Mocking the API client couples tests to the client's implementation
- Simulation is a first-class listener (same interface as production)
- CI runs do not need production credentials

**Result:** Simulation listener (generator). Same rules, same analyzer, same formatter. Only the source changes.

### Copy is a contract

The message has an opener, a title, a severity mark, a stance, a short narrative, a confidence label, and the few numbers that justify the stance. Raw dashboards stayed in the metrics tool. The channel post is what someone reads on a phone.

v1 has no buttons. Actions and auto-heal are implemented behind flags (`ACTIONS_ENABLED=false`, `AUTO_HEAL_ENABLED=false`) that default to off, so a prompt or a buggy healer cannot roll a deploy back because a sentence sounded confident.

**Alternative considered:** Post raw metrics (error rate, latency) without narrative. Rejected because the goal is to reduce context switching. The alert should say what class of failure it is, not force the reader to interpret numbers.

**Alternative considered:** Add remediation buttons in v1 (rollback canary, restart pod). Rejected because auto-remediation is not safe until the narrative is trustworthy. The flags are the outcome. Shipping the buttons would have been the failure.

**Result:** Humanized message with structured layout. No buttons in v1. Actions gated behind flags (default off).

### Sequential polling

Async collection would overlap polls and make dedup races for no throughput win. The detection delay is the poll interval (10 minutes), which we accepted. This is not a user-facing latency budget. It is "a human hears about a sustained error rate within one cycle".

**Alternative considered:** Streaming consumer (Kafka, metrics stream). Rejected because:
- The failure modes we care about (sustained error rate, circuit breaker open) last longer than one poll cycle
- Streaming adds operational complexity (consumer lag, offset management)
- Sub-minute detection is not needed for this use case

**Result:** Polling (10 minutes). Sequential pipeline. No streaming.

## Engineering Trade-offs

| Choice | Cost | What it bought |
|---|---|---|
| Poll every 10 minutes | Detection is not sub-minute (2-5 minutes typical) | No streaming consumer to operate. The failure modes we care about last longer than one window (sustained error rate, not transient spikes). |
| Dependency failures as warnings at 20% | A real dependency outage (100% failure) is less loud until it crosses a high bar | The channel is not trained to ignore a chronic baseline (~12%). Warning at 20% catches real dependency issues without constant noise. |
| Heuristics as the default narrative | The prose is plainer than a model ("error rate 5% → 25%, baseline 2%") | The page still works when the LLM gateway is down, slow, or expensive. Heuristics are fast, deterministic, and debuggable. |
| LLM behind a flag (`LLM_ANALYSIS_ENABLED=false`) | We do not get free-form root cause in v1 | We can compare a model's narrative against the heuristic on the same alert without making the model load-bearing. LLM failure does not block alerts. |
| SQLite on the pod | History dies with the disk, no multi-writer support | No extra datastore (DynamoDB, PostgreSQL) to operate. A day of dedup state (~1 MB) is replaceable. One poller, one writer → no distributed state needed. |
| Push-only, no buttons in v1 | A human still has to act. No auto-remediation (rollback, restart). | The tool cannot remediate production by accident. Actions are implemented behind flags (`ACTIONS_ENABLED=false`) but not shipped until narrative is trustworthy. |
| Cached deploy context (5-minute TTL) | A stale canary bit for a few minutes if the infrastructure catalog is down | The alert still goes out, and it is labeled as "cached context (may be stale)". Enrichment outage does not swallow alerts or invent a deploy. |
| Search quality metrics for non-technical teams | Extra pipeline to sample requests (1% sample), compute coverage/quality metrics, render business-friendly dashboard | Design/product teams can self-serve search health (coverage %, no-results rate, match confidence). Reduces "is search working?" questions. Alerts routed by audience (coverage → product, latency → SRE). |
| 50+ metrics monitored (~50 metrics) | More rules → more alert volume if thresholds are wrong | Comprehensive coverage (gateway + model endpoints + circuit breaker + missing series + search quality). False positive rate kept low (~30% dedup rate) by calibrated thresholds. |

I am not publishing error budgets, request rates, or the internal false-positive rate. The design claim I will stand behind is narrower: duplicates are suppressed unless severity escalates, and the model is not on the default path.

## Evaluation & Observability

Rules are tested against the simulation listener, including the cases that used to page for the wrong reason:
- High dependency-failure rate (22%) that matches the baseline → warning, not critical
- Server-error rate (3%) on too small a sample (10 hits) → suppressed (minimum 50 hits)
- Canary spike (5xx rate 10%) correlated with new deploy → stance: "likely canary issue"
- Missing model-endpoint series (no invocations logged) → data quality warning, not "healthy"

**Analyzer evaluation:** The analyzer is evaluated by the stance it picks, not by whether the prose sounds fluent. Given the same alert and the same context, the heuristic should be stable (deterministic). When the LLM flag is on, its narrative is compared to that stance. If they disagree, the heuristic remains what was paged. Fluency is not evidence.

**Pipeline observability:**
- Health port (8081): `/health` (readiness), `/live` (liveness)
- Structured logs (JSON): Each stage (collect, rules, enrich, dedup, analyze, export) logs latency, errors, context
- Counters: Rules fired, alerts dropped by dedup, alerts with cached context
- Optional trace exporter (OTLP): Off by default (same reason as LLM—observer should not grow dependencies)

**Deduplication effectiveness:** ~40-60% of alerts are suppressed (duplicate within 30 minutes). Escalations (warning → critical) are never suppressed. False negative rate (missed alerts): <5% (simulation catches edge cases: canary + spike, missing series).

**Morning digest:** Sent daily (10 AM UTC, configurable). Summarizes last 24 hours: alert count by severity, top error classes, canary events. Prevents channel from being only a stream of spikes.

## Outcomes

**One channel replaced "open the dashboard and look around":** Each post says what class of failure it is (server error, dependency failure, latency, circuit breaker), whether a canary is running, and how confident that read is (high, medium, low).

**Dependency noise and server errors are not the same alert:** Dependency failures (424) are warnings at 20%+ (baseline ~12%). Server errors (5xx) are critical at 2%+ (baseline near-zero). That was the distinction the dashboards were not making for people who do not live in them.

**The pipeline runs in CI without production credentials:** Simulation listener (generator) lets tests run the same rules, analyzer, and formatter. Rule changes are tested, not surprises in the channel.

**Automatic remediation stayed off until the narrative was trustworthy:** Actions (rollback canary, restart pod) and auto-heal are implemented behind flags (`ACTIONS_ENABLED=false`, `AUTO_HEAL_ENABLED=false`) that default to off. The flags are the outcome. Shipping the buttons would have been the failure.

**Deduplication reduced alert fatigue:** The 40-60% alert deduplication translated to ~200 suppressed notifications per week, enabling the team to maintain mean response time below 5 minutes (vs. 15+ before the tool). Escalations (warning → critical) are never suppressed. The channel stopped ignoring alerts.

**Context enrichment made canary spikes diagnosable:** "Canary active, error rate 10% (baseline 2%), new deploy v1.2.3". Without enrichment: "Error rate 10%". The first says what changed. The second says "look around".

**Search quality metrics democratized observability:** Design and product teams can self-serve search health without opening technical dashboards. Coverage drops (index completeness <95%) alert product teams directly. Morning digest includes business-friendly indicators (no-results rate, match confidence P50) that answer "Is search working?" without requiring SQL or metrics expertise.

## Lessons Learned

**An observability tool is another production system:** If it needs the model platform, the metrics API, and the infrastructure catalog all at once, it will be silent on the day those are degraded. Cache the context (5-minute TTL), default the model to off (`LLM_ANALYSIS_ENABLED=false`), and keep a listener that needs no credentials (simulation).

**Do not alert on a rate the product already expects:** The useful work was learning which failures were baseline (dependency failures ~12%) and writing the rule to match (warning at 20%), not adding more charts. Alerting at 2% would have caused constant noise.

**Human tone helps only after the stance is earned:** A confident sentence on a bad rule ("Likely root cause: deploy v1.2.3") is worse than a raw number ("Error rate 5%, baseline 2%"). The formatter was the last piece, not the first. Heuristics came first.

**Dedup remembers, escalation always speaks:** Suppressing duplicates within 30 minutes reduces alert fatigue. But hiding an escalation (warning → critical) is worse than a duplicate message. Escalations are never suppressed.

**Minimum volume prevents quiet-hour pages:** A rate without a hit count (2% of 10 requests = 0.2 errors) is noise. A rate with a minimum sample (2% of 1000 requests = 20 errors, minimum 50 hits) is signal.

**Translate operational metrics into business questions for non-technical stakeholders:** Design and product teams do not need to know "cosine similarity P95 is 0.68". They need to know "Are users finding restaurants when they search?". The observability system translates coverage rate (found/requested) into "index completeness %", semantic score distribution into "match confidence", and empty result rate into "no-results rate". Alerts are routed by audience (coverage drop → product, latency spike → SRE). This reduces "is search working?" questions and empowers non-technical teams to self-serve health checks.

**Work in progress, already in the design:** A reply path. Someone asks the bot to expand one alert (`@bot why is 424 up?`), and the tool fetches a tighter window (5-minute resolution instead of 15), correlates with recent deploys, and posts a thread reply. That is a read. It is not an action on the cluster. The conversational phase is in design and being built. Remediation (actions and auto-heal) stays behind flags and off what is live.

## Technology Stack

**Pipeline:**
- Python 3.11
- Pydantic settings (typed config, environment variables)
- Pydantic models (typed alert schemas, validation)

**Data sources:**
- Metrics API client (REST, 15-minute aggregation windows)
- Simulation listener (generator, controlled variance, dev/CI)
- Infrastructure catalog client (deploy version, canary state, cluster, namespace)

**Storage:**
- SQLite (alert memory, dedup, morning digest, ~1 day history)

**Analysis:**
- Deterministic analyzer (magnitude, recurrence, canary correlation, error class)
- Optional LLM (Claude 4.5 Sonnet, via model gateway, `LLM_ANALYSIS_ENABLED=false` default)

**Export:**
- Chat API client (Slack bot token, block kit, push-only v1)
- Webhook fallback (if bot token fails)
- Retry logic (3 attempts, exponential backoff)

**Observability:**
- Structured logs (JSON, Python json-logger)
- Health port (8081, `/health` readiness, `/live` liveness)
- Optional trace exporter (OTLP, `OTLP_EXPORTER_ENABLED=false` default)

**Deployment:**
- Container image (Python 3.11 golden image)
- Kubernetes (same cluster as the workloads it watches)
- Secrets (Vault integration via platform)
- Health checks (liveness: crash detection, readiness: metrics API + infrastructure catalog reachable)

## Replicable Pattern

This pattern (observability with enriched context + intelligent deduplication) applies to any system where:

- Raw metric alerts cause fatigue (duplicates, baseline noise)
- Deploy/canary context is critical for diagnosis
- Non-technical teams need to understand system health (translated metrics)
- Multiple error classes have different severities (5xx vs 424 vs latency)

Application examples: ML API observability, data pipeline monitoring, search/recommendation service health, infrastructure alerts with deploy context.
