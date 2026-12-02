# SQL Agent for Business Intelligence

A conversational agent that translates natural language questions into SQL queries, democratizing data access for non-technical business teams. Processes one request every 7 minutes, serving ~900 users with 70% reduction in support tickets.

## At a Glance

**What:** NL to SQL agent that translates business questions into queries, serving ~900 users via chat interface.

**Impact:** 70% ticket reduction (~460 analyst hours saved/month), 85% user satisfaction, one request every 7 minutes.

**Key tech:** Schema-aware SQL generation, data product as LLM grounding layer, usage telemetry drives roadmap, auto-ticketing for governance.

**Read time:** ~12 min

## Overview

Business teams were opening 600+ monthly support tickets for data requests. Many were simple queries: "Show me monthly unique buyers for restaurant X" or "What was the order frequency last month vs same month last year?". Each ticket required an analyst to understand the ask, write SQL, run it, format results, and reply. Simple questions took hours or days depending on queue depth and analyst availability.

20% of these tickets (~120/month, consuming ~460 analyst hours) were straightforward data collection and validation requests that followed predictable patterns. The same questions appeared repeatedly with different parameters (restaurant ID, date range, metric name).

The agent interprets natural language requests in a chat interface, generates SQL against a central data product designed for LLM consumption, executes the query, validates results, and posts formatted output back to the channel. It does not replace analysts. It automates the mechanical queries so analysts can focus on complex investigations, root cause analysis, and strategic insights.

## Problem Statement

**High-volume, low-complexity data requests consumed analyst capacity:** 120 tickets per month (20% of total volume) for data collection and validation consumed ~460 analyst hours. These were not complex analytical problems—they were parameter variations of common queries (MUB, order frequency, revenue by category).

**Long response times on simple questions:** Simple queries could take hours or days depending on analyst availability and ticket queue depth. Business decisions waited for data that could be retrieved in seconds.

**Repetitive work with no learning:** The same question ("What's the MUB for this restaurant?") was answered dozens of times per month, each time requiring a human to write SQL, execute, format, and reply. No institutional memory of previous answers.

**No self-service for non-technical users:** Business teams could not query data directly. SQL knowledge was required. Analysts became gatekeepers, not by policy but by necessity.

**Analyst capacity spent on low-value tasks:** Analysts with deep domain knowledge spent significant time on mechanical data retrieval instead of exploratory analysis, hypothesis testing, and strategic insights.

## Technical Ownership

I designed and implemented:

**Agent architecture:** Natural language understanding → SQL generation → execution → validation → response. Pipeline handles intent extraction, schema-aware query generation, parameter binding (restaurant ID, date ranges, metric names), execution, and result formatting.

**Data product for LLM grounding:** Central data product designed as a semantic layer for the agent. Structured schemas, clear column names, documented table purposes. Reduces hallucinations by providing a stable, predictable schema the LLM can reference.

**Governance workflows:** Support flow for new data requests (auto-create ticket in project board), status notifications (Slack DM to requester), and change management (new tables added via governed process, not ad-hoc).

**Data pipeline:** I owned the pipeline that fills the central data product (orders, promotions, logistics, market insights). That includes the daily refresh and adding tables as use cases grew.

**Agent training and prompts:** I trained the agent and owned prompt construction and refinement. Prompt changes were tested before they went to all traffic.

**Production deployment:** Agent deployed to chat platform (Slack), serving ~900 users since July 2024. Monitors usage telemetry via dedicated data product (request count, response time, query success rate, most common patterns).

I collaborated on:

**Use case scoping:** Worked with BI analysts and business stakeholders to identify common query patterns, map them to data product tables, and prioritize initial use cases (4 live, 7+ in backlog).

I did not own:

**The platform that runs the LLM:** The service that hosts and operates the model was not mine. I trained the agent and wrote the prompts on top of it.

**Business team workflows:** How business teams use the insights (account decisions, partner outreach, pricing strategy) was owned by commercial operations.

## System Architecture

```mermaid
flowchart TB
  User[Business user<br/>chat interface]
  User -->|natural language query| Agent

  subgraph Agent [SQL Agent Pipeline]
    NLU[Intent extraction<br/>parameter identification]
    SQL[SQL generation<br/>schema-aware]
    Exec[Query execution<br/>Databricks SQL]
    Val[Result validation<br/>sanity checks]
    Format[Response formatting<br/>tables, charts, summaries]

    NLU --> SQL
    SQL --> Exec
    Exec --> Val
    Val --> Format
  end

  Format -->|formatted response| User

  subgraph Data [Data Layer]
    Gold[Central data product<br/>gold tables, daily refresh]
    Monitor[Usage telemetry<br/>request logs, patterns]
  end

  Exec -->|read-only queries| Gold
  Agent -->|log usage| Monitor

  subgraph Governance [Governance & Support]
    Board[Project board<br/>new data requests]
    Notify[Status notifications<br/>Slack DM]
  end

  User -.->|request new data| Board
  Board -.->|status update| Notify
  Notify -.-> User
```

**Agent pipeline:**
1. **Intent extraction:** Parse natural language query. Identify intent (MUB, order frequency, top restaurants), entities (restaurant ID, merchant name), and parameters (date range, comparison type YoY/MoM).
2. **SQL generation:** Generate query against central data product. Schema-aware (knows table names, column names, join keys). Binds parameters (WHERE restaurant_id = X, date >= Y).
3. **Execution:** Run query on Databricks SQL. Read-only credentials. Query timeout (30s), row limit (10k), and allowed tables enforced.
4. **Validation:** Sanity checks (expected columns present, row count >0, date range matches request, no nulls in key fields). If validation fails, return error message instead of incomplete data.
5. **Formatting:** Format results (Markdown tables, inline charts, summary statistics). Include metadata (query time, row count, data freshness).

**Central data product (gold layer):**
- Daily refresh from upstream pipelines (orders, promotions, logistics, market insights, menu items, loyalty)
- Designed for LLM consumption: clear table names, documented columns, predictable schema
- Reduces hallucinations: stable schema the LLM references reduces incorrect table joins or non-existent columns

**Governance workflows:**
- **New data requests:** User asks for data not in current scope → agent recognizes out-of-scope → auto-creates ticket in project board → notifies requester via Slack DM with ticket link
- **Status updates:** Ticket assigned → DM notification. Ticket resolved → DM notification with summary
- **Change management:** New tables added to central data product → agent retrained (schema update) → use case tested → deployed

**Usage telemetry:**
- Dedicated data product logs: request timestamp, user, query intent, SQL generated, execution time, result row count, success/failure
- Analyzed for: most common patterns, error rate by query type, response time distribution, usage by team/user

## Engineering Decisions

### Central data product as LLM grounding layer

The agent queries one central data product (gold tables) designed explicitly for LLM consumption. Clear table names (`orders`, `promotions`, `market_insights`), documented columns (`merchant_id`, `order_date`, `monthly_unique_buyers`), predictable schema.

**Alternative considered:** Let the agent query any table in the data warehouse. Rejected because:
- Hundreds of tables with inconsistent naming conventions (`ord_dim_v2`, `merchant_fact_tmp`)
- Schema drift breaks queries silently
- LLM hallucinates table joins that don't exist or misinterprets column semantics

**Result:** Hallucination rate dropped. Agent knows exactly which tables exist, what they contain, and how to join them.

### Schema-aware SQL generation with guardrails

SQL generation uses the central data product's schema as context. The LLM knows table structures before generating queries. Guardrails enforce: table whitelist (only allowed tables), no DDL/DML (read-only), query timeout (30s), row limit (10k).

**Alternative considered:** Let the LLM generate any SQL. Rejected because:
- Risk of expensive queries (full table scans, Cartesian products)
- Risk of data exfiltration (SELECT * FROM sensitive_table)
- No protection against accidental DELETE or DROP

**Result:** Agent cannot write to database, cannot query outside allowed tables, cannot run queries longer than 30s.

### Validation before response

After query execution, validate: expected columns present, row count >0 (unless legitimately empty), date range matches request, no nulls in key aggregation fields. If validation fails, return error message, not incomplete data.

**Alternative considered:** Return raw query results without validation. Rejected because:
- Empty results could mean legitimate "zero orders" or could mean query failed
- Missing columns could mean typo in SQL or schema drift
- Returning incomplete data trains users not to trust the tool

**Result:** Users trust results. Validation catches query errors before the user sees them.

### Governance via auto-ticketing, not "ask again later"

When a user asks for data not in scope, the agent recognizes it (out-of-scope intent), creates a ticket in the project board, and notifies the user via DM with the ticket link. The user does not need to open a separate ticket manually.

**Alternative considered:** Reply "I can't answer that, please open a support ticket." Rejected because:
- Extra friction for user (they have to context-switch to ticket system)
- Request may be lost (user forgets to open ticket)
- No tracking of unmet needs (what are users asking for that we don't support?)

**Result:** Every out-of-scope request is logged, tracked, and resolved with notification. Data team has backlog of real user needs.

### Read-only credentials with row limits

Agent uses read-only database credentials. Query timeout: 30s. Row limit: 10k. Table whitelist enforced at SQL generation (agent won't generate queries against non-whitelisted tables).

**Alternative considered:** Give agent write access for "data corrections". Rejected because:
- Accidental DELETE or UPDATE is catastrophic
- Audit trail is harder to maintain (SQL logs mixed with agent actions)
- Security risk (prompt injection could lead to data modification)

**Result:** Agent cannot modify data. Worst case: expensive read query hits timeout and fails.

### Daily refresh, not realtime

Central data product refreshes daily (batch, overnight). Agent responses are based on yesterday's data, not live data.

**Alternative considered:** Realtime queries against operational databases. Rejected because:
- Operational databases not designed for analytical queries (slow, schema not denormalized)
- Load on operational systems (risk of impacting live traffic)
- Business use case does not require sub-day latency (questions like "MUB last month" are not realtime)

**Result:** No load on operational systems. Queries are fast (pre-aggregated gold tables). Acceptable latency for business use case.

### Natural language in, formatted results out (no SQL exposed)

User asks in natural language. Agent replies with formatted tables, charts, and summaries. SQL is logged (for audit and debugging) but not shown to user unless they explicitly ask.

**Alternative considered:** Show generated SQL in every response. Rejected because:
- Most users don't read SQL (non-technical audience)
- Clutters response (SQL queries can be long)
- Users care about results, not how they were generated

**Result:** Clean, readable responses. SQL available on request for transparency.

## Engineering Trade-offs

| Choice | Cost | What it bought |
|---|---|---|
| Central data product as grounding layer | Additional data pipeline to maintain (daily refresh, schema versioning). Data is 1 day stale. | Reduced hallucinations (stable schema). Fast queries (pre-aggregated gold tables). No load on operational databases. Predictable behavior (agent knows exactly which tables exist). |
| Schema-aware SQL generation with guardrails | Agent cannot query arbitrary tables. Some valid questions are blocked (requires expanding table whitelist). | Safety (no accidental DELETE/DROP). Performance (no expensive queries >30s). Security (read-only, table whitelist). |
| Validation before response | Extra latency (~100ms per query for validation). Some edge cases flagged as errors (e.g., legitimately empty result sets). | User trust (validation catches query errors before user sees them). Debuggability (validation failures logged, not silent). |
| Governance via auto-ticketing | Project board fills with requests (requires triage and prioritization). Some requests may never be implemented. | Every unmet need is tracked. Users get closure (notification when ticket resolved or declined). Data team has backlog of real user needs (prioritization is evidence-based). |
| Read-only credentials with row limits | Agent cannot "fix" data inconsistencies. Some large result sets hit row limit (10k). | Safety (cannot modify data). Security (prompt injection cannot DELETE or UPDATE). Performance (row limit prevents runaway queries). |
| Daily refresh, not realtime | Data is 1 day stale. Cannot answer "how many orders today". | No load on operational systems. Fast queries (gold tables are denormalized and indexed). Acceptable for business use case (questions are retrospective, not realtime). |
| Natural language in, formatted results out | SQL is hidden (users cannot tweak query themselves). Debugging requires looking at logs. | Clean, readable responses for non-technical users. No SQL literacy required. |

## Evaluation & Observability

**Usage telemetry:** Dedicated data product logs every request (timestamp, user, intent, SQL generated, execution time, row count, success/failure). Analyzed weekly for:
- Most common query patterns (informs roadmap: which new use cases to prioritize)
- Error rate by query type (which intents need better SQL generation)
- Response time distribution (P50, P95, P99)
- Usage by team (which teams are power users, which are not adopting)

**Success rate:** Query execution success rate tracked. Validation failures logged (expected columns missing, row count zero when non-zero expected). Failure patterns analyzed to improve SQL generation.

**Hallucination detection:** Manual spot-checks (sample queries reviewed by analysts). If SQL generated does not match intent, logged as hallucination. Triggers schema clarification (better column documentation) or query template update.

**User feedback:** Thumbs up/down on responses (optional). Negative feedback triggers review (was SQL wrong? Was data stale? Was result format unclear?).

**A/B testing (prompt variations):** Prompt engineering changes tested on 10% of queries before full rollout. Metrics: SQL correctness rate, hallucination rate, response time.

**Data freshness monitoring:** Daily refresh of central data product monitored. If refresh fails, agent responds with "Data unavailable" instead of stale data.

### Data-Driven Roadmap via Usage Telemetry

The agent's **usage telemetry data product** is not just for debugging—it's the **primary input for roadmap prioritization**.

**What is tracked (every request):**

```python
{
  "request_id": "uuid",
  "timestamp": "2024-07-22T14:32:11Z",
  "user": "account_manager_123",
  "team": "partner_operations",
  "query_text": "Show me MUB for restaurant X last month",
  "intent": "monthly_unique_buyers",
  "sql_generated": "SELECT COUNT(DISTINCT user_id) FROM orders WHERE...",
  "execution_time_ms": 1250,
  "row_count": 1,
  "success": true,
  "error": null,
  "feedback": "thumbs_up"
}
```

**Weekly analysis produces actionable insights:**

**1. Most common query patterns → prioritize new use cases**

```
Top 10 intents (last 7 days):
1. monthly_unique_buyers: 342 requests (38% of total)
2. order_frequency_yoy: 187 requests (21%)
3. order_origin: 143 requests (16%)
4. new_monthly_buyers: 98 requests (11%)
5. revenue_by_category: 76 requests (8%)  ← NOT YET SUPPORTED
6. top_items_by_revenue: 54 requests (6%)  ← NOT YET SUPPORTED
...
```

**Decision:** Prioritize "revenue_by_category" use case (8% of requests, currently out-of-scope → auto-tickets created → validated need). Add table to central data product, implement intent in SQL generator.

**2. Error rate by intent → improve SQL generation**

```
Error rate by intent (last 7 days):
- monthly_unique_buyers: 2% (baseline, acceptable)
- order_frequency_yoy: 15% (HIGH, needs investigation)
- order_origin: 5% (acceptable)
```

**Investigation:** order_frequency_yoy intent generates SQL with date comparison bug (comparing absolute dates instead of same-month-last-year). **Fix:** Update SQL template, A/B test on 10% traffic, deploy if error rate drops.

**3. Usage by team → identify adoption gaps**

```
Usage by team (last 30 days):
- Partner operations: 450 requests (heavy users, embedded in workflow)
- Account management: 320 requests (heavy users)
- Commercial strategy: 180 requests (moderate users)
- Marketing: 12 requests (low adoption, needs training?)
```

**Decision:** Schedule training session with marketing team (low adoption may indicate lack of awareness, not lack of need).

**4. Response time distribution → optimize slow queries**

```
Response time P95 by intent:
- monthly_unique_buyers: 800ms (acceptable)
- order_frequency_yoy: 3200ms (SLOW, investigate)
- order_origin: 1100ms (acceptable)
```

**Investigation:** order_frequency_yoy query scans full orders table (no date partition filter). **Fix:** Add WHERE date > CURRENT_DATE - INTERVAL '13 months' to SQL template.

**Why this matters:**

The agent is **self-improving**:
- **Roadmap is evidence-based** (prioritize intents with high request volume, not gut feel)
- **Quality improves over time** (error patterns inform SQL template fixes)
- **Adoption is measurable** (teams with low usage get training, not ignored)
- **Performance optimizes continuously** (slow queries identified and fixed)

**Cross-functional collaboration enabled:**

- **Data team:** Reviews telemetry weekly, prioritizes new use cases, fixes SQL bugs
- **Business teams:** Requests are automatically tracked (even out-of-scope ones), get notified when new use cases go live
- **Analysts:** See which questions consume most time (informs analyst capacity planning)
- **Product:** Understands which teams are power users (informs feature investment)

**Capability demonstrated (designed into the system from day one):**

The telemetry pipeline demonstrates:
- **Product instrumentation** (every request logged with intent, SQL, success/failure)
- **Data-driven product management** (roadmap driven by usage patterns, not assumptions)
- **Continuous improvement loop** (error patterns → fixes → validation)
- **Adoption tracking** (usage by team, not just aggregate numbers)
- **Performance monitoring** (response time distribution, not just averages)

This is **internal tooling for the tool itself**—the agent improves based on how it's used.

## Outcomes

**70% reduction in data collection/validation tickets:** 120 tickets/month reduced to ~36/month. Remaining tickets are complex analyses (not simple queries), data corrections, or new use cases not yet in scope.

**~460 analyst hours saved per month:** These 460 saved hours (~12 FTEs/year) enabled analysts to focus on high-value analysis: predictive modeling, root-cause investigation, and strategic insights that informed product decisions, pricing strategy, and market expansion. Analysts shifted from mechanical query writing to genuine analytical work.

**~900 active users:** Business teams across multiple functions (account management, partner operations, commercial strategy) using the agent daily.

**One request every 7 minutes:** High usage frequency. Agent is embedded in daily workflows, not a novelty tool.

**85% user satisfaction:** Survey result ("The agent optimized my work routine"). High satisfaction indicates fit for use case.

**Self-service data access:** Non-technical users can query data directly. No SQL knowledge required. No dependency on analyst availability.

**Faster decision-making:** Questions answered in seconds/minutes (agent response time) instead of hours/days (ticket queue depth).

## Lessons Learned

**A central data product designed for LLM consumption is not optional—it's the difference between a tool that works and one that hallucinates:** Early prototypes queried the full warehouse. Schema inconsistency and table name ambiguity caused frequent SQL errors and hallucinations. The grounding layer (clear table names, documented columns, stable schema) solved this.

**Validation is as important as SQL generation:** Returning incomplete or incorrect data trains users not to trust the tool. Validation catches errors (query returned zero rows when non-zero expected, expected columns missing) before the user sees them.

**Governance workflows must be embedded in the agent, not external:** Auto-ticketing for out-of-scope requests (instead of "ask again later") ensures no request is lost and gives the data team a prioritized backlog of real user needs.

**Read-only credentials and guardrails are non-negotiable:** Accidental DELETE or DROP is catastrophic. Prompt injection is a real risk. The agent must not have write access, and SQL generation must enforce table whitelist, row limits, and query timeouts.

**Daily refresh is acceptable for retrospective business questions:** Business teams ask "What was the MUB last month?" not "What is the MUB right now?". Daily refresh is sufficient and avoids load on operational systems.

**Usage telemetry is the roadmap:** Most common query patterns inform which new use cases to prioritize. Error rate by query type informs which intents need better SQL generation.

**What I would add next:** Conversational follow-up (user asks "Now show me YoY comparison" and agent remembers context from previous query). Time series charts (agent generates inline charts for temporal data). Scheduled reports (user subscribes to "MUB report every Monday").

## Technology Stack

**Agent runtime:**
- Python 3.11
- LangChain (agent orchestration, SQL generation)
- LLM (gpt-class model, schema-aware prompt)
- Chat platform API (Slack bot)

**Data layer:**
- Databricks SQL (query execution)
- Central data product (gold tables, Delta Lake, daily refresh)
- Usage telemetry data product (request logs, analytics)

**Orchestration:**
- Batch ETL for the central data product, daily refresh (pipeline I owned)
- Agent deployed as long-running service (Kubernetes, health checks)

**Observability:**
- Structured logs (request, SQL, execution time, success/failure)
- Metrics dashboard (usage by team, error rate, response time P95)
- Data freshness monitoring (alert if daily refresh fails)

**Governance:**
- Project board (auto-ticketing for new data requests)
- Slack DM notifications (status updates to requesters)
- Read-only credentials, table whitelist, query timeout, row limit

## Replicable Pattern

This pattern (NL→SQL with central data product) applies to any domain where:

- 20%+ of data requests follow predictable patterns
- Business teams don't write SQL
- A structured warehouse with consistent schema exists
- Analyst capacity is a bottleneck

Application examples: sales analytics, operations metrics, financial reporting, quality monitoring, product dashboards.
