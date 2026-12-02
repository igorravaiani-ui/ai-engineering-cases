# Semantic Content Moderation

A hybrid moderation pipeline that combines lexical matching, semantic embeddings, and LLM escalation to automatically approve or reject user-generated content. Processes ~60% of submissions automatically with a 3% error rate, and cut the cost of the moderation operation as a whole by 74%.

Versão em português para edição: [README.pt-BR.md](README.pt-BR.md).

## At a Glance

**What:** Hybrid moderation pipeline (semantic + lexical + LLM escalation) that auto-approves/rejects user reviews at scale.

**Impact:** ~60% automated with a 3% error rate, 74% lower cost for the moderation operation as a whole, 4-hour processing latency (6x/day).

**Key tech:** Sentence embeddings (384-d), hybrid thresholds, business rule validation (logistics), Kafka streaming, Airflow orchestration, PySpark UDFs.

**Read time:** ~12 min

## Overview

A hybrid moderation pipeline that processes ~60% of reviews automatically (approve/reject without LLM), escalating only ambiguous cases to the model. This approach cut the operation's cost by 74% with just a 3% error rate.

A content moderation system for user reviews in a food delivery product had two problems. First, it escalated too often. Every ambiguous case (review mentions "cold" but is about ambiance, not food temperature) went to human review or an expensive LLM call. Second, it was slow. Manual review took hours. LLM review took seconds but cost added up at scale (thousands of reviews per day).

The system needed to:
- Approve clear cases automatically (review matches order items, no policy violations)
- Reject clear cases automatically (offensive language, unrelated content)
- Escalate only ambiguous cases to LLM (mentions delay but order was not delayed, mentions missing item but order was complete)

A hybrid pipeline was built: lexical matching (review text vs order item names), semantic similarity (embeddings, review vs item descriptions), business rule validation (logistics data: was order delayed? was item missing?), and LLM escalation only for ambiguous cases. The cost of the operation fell 74%. That figure is the whole moderation operation: most reviews never call the model, and a shorter prompt makes the ones that still escalate cheaper. It is not an effect of the prompt change alone.

## Problem Statement

**All-or-nothing moderation was expensive:** Early version escalated every review to LLM for classification. At thousands of reviews per day, LLM cost was unsustainable. Many reviews were clearly valid ("pizza was delicious") or clearly invalid ("offensive content") and did not need LLM judgment.

**Manual review was slow:** Human moderators took hours to process queue. Users waited for review approval. Restaurants waited for feedback. High-value reviews (detailed, constructive) were delayed along with low-value ones (generic, spam).

**Lexical-only filters were fragile:** Simple keyword matching ("cold") could not distinguish "cold ambiance" (valid) from "cold food" (quality issue). "Missing item" could mean an item was physically missing or the user just didn't see it in their order. Context mattered.

**Business rules were invisible to the model:** A review saying "delivery was late" is valid if the order was actually delayed (logistics data confirms delay). It should be rejected if the order was on time (user may be confused about another order). The moderation model had no access to order context.

## Technical Ownership

I designed and implemented:

**Hybrid decision pipeline:** Lexical matching (Levenshtein distance, review text vs item names), semantic matching (embeddings, cosine similarity, review vs item descriptions + complements), business rule validation (logistics: order delayed? item missing?), and final escalation decision (approve, reject, or escalate to LLM).

**Semantic layer:** Embeddings (sentence-transformers, 384-d, paraphrase-MiniLM-L6-v2) for review text and order context (item name + description + complements concatenated). Cosine similarity produces semantic_score (0-1). Thresholds calibrated empirically (>0.48 auto-approve, <0.36 auto-reject, middle range escalates).

**Prompt optimization for LLM escalation:** Rewrote the prompt for the LLM classifier (offensive, inappropriate, irrelevant, generic, feedback, logistics sub-classes). The new prompt kept accuracy and cut the token count of each escalation. The 74% cost drop is the moderation operation, not this prompt on its own.

**Production MLOps:** Databricks notebook orchestrated by Airflow (6x/day), Kafka ingestion (streaming topic → silver table), offset tracking (incremental, idempotent), PySpark UDFs (embeddings, lexical scoring, validation), gold table output, and Kafka response publishing.

**Resilience and observability:** Reprocessing notebook (diagnoses missing records, batch size 20k), Slack alerts (failures at any stage), validation checks (uniqueness, nulls, schema), and checkpoint batching (pauses between batches to protect downstream systems).

I collaborated on:

**Business rules:** Worked with operations team to define logistics validation rules (if order delayed and review mentions delay → reject and escalate; if review mentions missing item and logistics confirms item was present → reject and escalate).

**LLM fine-tuning:** Worked with ML team to fine-tune LLM on company moderation policy (categories: offensive, inappropriate, irrelevant, generic, feedback, logistics sub-classes).

I did not own:

**Kafka infrastructure:** Streaming topics (ingest, response) owned by platform team.

**Logistics data pipeline:** `deliveries_core` table (delay flag, missing item flag) owned by logistics data team.

**Moderation policy:** Content policy (what is offensive, what is irrelevant) owned by trust & safety team.

## System Architecture

```mermaid
flowchart TB
  Kafka[Streaming topic<br/>review submissions]
  Kafka -->|ingest| Silver

  subgraph Ingestion [Incremental Ingestion]
    Silver[Silver table<br/>raw reviews]
    Offset[Offset tracker<br/>incremental, idempotent]
    Silver --> Offset
  end

  Offset --> Pipeline

  subgraph Pipeline [Hybrid Decision Pipeline]
    Preproc[Preprocessing<br/>normalize, tokenize, stopwords]
    Lex[Lexical matching<br/>Levenshtein distance]
    Sem[Semantic matching<br/>embeddings, cosine sim]
    Rules[Business rules<br/>logistics validation]
    Decision[Hybrid decision<br/>approve / reject / escalate]

    Preproc --> Lex
    Preproc --> Sem
    Sem --> Decision
    Lex --> Decision
    Rules --> Decision
  end

  Logistics[Logistics data<br/>order delayed? item missing?]
  Logistics --> Rules

  Decision -->|auto-approve| Gold
  Decision -->|auto-reject| Gold
  Decision -->|escalate| LLM

  subgraph LLM [LLM Escalation]
    Classify[LLM classifier<br/>fine-tuned, optimized prompt]
    Classify -->|offensive / inappropriate /<br/>irrelevant / generic /<br/>feedback / logistics| Gold
  end

  Gold[Gold table<br/>moderation decisions]
  Gold -->|publish| KafkaOut[Streaming topic<br/>moderation response]

  subgraph Observability [Observability & Resilience]
    Logs[Structured logs<br/>stage latency, errors]
    Alerts[Slack alerts<br/>failures, validation errors]
    Repro[Reprocessing notebook<br/>diagnoses gaps, batch 20k]
  end

  Pipeline --> Logs
  Pipeline --> Alerts
  Gold -.->|gap detected| Repro
```

**Kafka ingestion:** Reviews submitted by users arrive on streaming topic. Silver table ingests raw records. Offset tracker maintains `(last_processing_time, last_offset, last_review_id)` for incremental, idempotent processing.

**Preprocessing:** Text normalization (emojis, Unicode), tokenization (PySpark ML Tokenizer), stopword removal. Outputs clean text for lexical and semantic analysis.

**Lexical matching:** Levenshtein distance (`nltk.edit_distance`) between review text and order item names. Produces `lexical_score` (0-1). High score means review text closely matches item name (likely valid review about food quality).

**Semantic matching:** Embeddings generated for review text and `combined_info` (item name + description + complements). Model: `paraphrase-MiniLM-L6-v2` (sentence-transformers, 384-d). Cosine similarity produces `semantic_score` (0-1). High score means review content aligns with order items semantically (even if exact words differ).

**Hybrid decision thresholds (calibrated empirically):**
- `semantic_score > 0.48` → approve
- `0.36 ≤ semantic_score ≤ 0.48` AND `lexical_score ≥ 0.75` → approve
- `semantic_score < 0.36` → reject
- Otherwise → escalate to LLM

**Business rule validation (logistics):** After semantic decision, validate against logistics data (last 5 days):
- If `order_delayed = 1` and review approved → override to reject, escalate to LLM (review may blame restaurant for delay, but delay was logistics)
- If review mentions "missing item" (regex) and logistics confirms item present → override to reject, escalate to LLM (user error or confusion)

**LLM escalation:** Ambiguous cases go to a fine-tuned LLM classifier. Categories: offensive, inappropriate, irrelevant, generic, feedback, logistics sub-classes (delay, delivery, behavior, missing_item). The prompt was shortened so each escalation spends fewer tokens, at the same accuracy. The 74% measures the cost of the whole operation.

**Gold output:** Moderation decisions written to gold table. Kafka response published only after gold write succeeds (write-before-send consistency).

**Offset update:** Offset tracker updated after batch completes. Ensures idempotent reprocessing (no duplicates).

## Engineering Decisions

### Hybrid thresholds, not single-model decision

Decision combines `semantic_score` (embeddings, cosine similarity) and `lexical_score` (Levenshtein distance). Three decision zones: auto-approve (high semantic), auto-reject (low semantic), escalate (middle zone or high semantic but low lexical).

**Alternative considered:** Semantic-only decision (use embeddings alone). Rejected because:
- High semantic score can still be wrong (review text matches item semantically but is off-topic)
- Lexical match adds confidence (exact name match is strong signal)
- Single threshold is a tradeoff (high threshold: too many escalations; low threshold: too many false approvals)

**Result:** Hybrid thresholds capture more true positives (auto-approve) and true negatives (auto-reject) while escalating only ambiguous middle zone.

### Incremental offset tracking with idempotency

Offset tracker maintains `(last_processing_time, last_offset, last_review_id)`. Each batch processes records > last_offset. Offset updated only after batch succeeds (gold write + Kafka publish).

**Alternative considered:** Process all records from topic start every run. Rejected because:
- Reprocesses duplicates (wastes compute)
- Cannot handle growing dataset (topic never purges old records)
- No checkpoint recovery (if batch fails, start over from beginning)

**Result:** Incremental processing. No duplicates. Checkpoint recovery (resume from last successful offset).

### Write-before-send consistency (gold → Kafka)

Gold table write happens first. Kafka publish happens second. If Kafka publish fails, gold record exists (can be republished). If gold write fails, Kafka is not notified (no inconsistency).

**Alternative considered:** Kafka publish first, gold write second. Rejected because:
- If gold write fails after Kafka publish, downstream system sees moderation decision but data warehouse has no record (audit gap)
- Cannot republish (Kafka message already sent, lost if downstream consumer missed it)

**Result:** Audit trail always complete (gold table is source of truth). Kafka publish can retry without data loss.

### Logistics validation as override, not filter

Semantic/lexical decision happens first. Logistics validation checks after decision. If conflict (review approved but logistics says order delayed), logistics overrides semantic decision (reject + escalate).

**Alternative considered:** Logistics validation first (filter out logistics issues before semantic analysis). Rejected because:
- Semantic analysis provides value even if logistics overrides (tracks what reviews mention logistics issues)
- Escalation gets both semantic context and logistics context (LLM sees full picture)

**Result:** Semantic model learns patterns (reviews about delays have specific language). Logistics override catches edge cases (user mentions delay, but order was not delayed).

### Prompt optimization: token count reduction with accuracy preservation

Rewrote the LLM escalation prompt. Reduced token count (shorter instructions, fewer examples, clearer structure) while keeping category accuracy. Fewer tokens per escalation, on the same volume of cases that still reach the model.

**Alternative considered:** Keep the original prompt (longer, more examples). Rejected because:
- Cost was unsustainable at scale (thousands of reviews/day)
- Many examples were redundant (LLM already fine-tuned on company policy)
- Token budget is better spent on review text (context) than on instructions

**Result:** Same accuracy on escalations, with fewer tokens per call. The 74% reduction is still the whole operation (clear cases that never call the model, plus this prompt on what remains). Freed token budget can go to longer review text.

### Batch size with pause between batches

Reprocessing notebook processes 20k reviews per batch. Pauses between batches (configurable, default 30s). Protects downstream systems (LLM API, Kafka brokers) from spike load.

**Alternative considered:** Process all records in one batch (no pause). Rejected because:
- Large batches can overwhelm LLM API (rate limits, timeout)
- Kafka publish spike can saturate brokers (downstream consumers lag)
- No opportunity to monitor progress (batch runs for hours, no intermediate feedback)

**Result:** Controlled load on downstream systems. Progress visibility (batch N of M). Interruptible (pause processing if needed).

### Reprocessing notebook with gap diagnosis

Reprocessing notebook compares silver (ingested) vs gold (processed). Identifies missing records (in silver, not in gold). Processes only missing records (not full reprocess). Logs gap reason (processing error, validation failure, offset skip).

**Alternative considered:** Manual reprocessing (analyst identifies gaps, writes ad-hoc query). Rejected because:
- Error-prone (manual gap identification)
- Not reproducible (ad-hoc query depends on analyst's SQL skill)
- No audit trail (why was this record reprocessed?)

**Result:** Automated gap diagnosis. Reproducible. Audit trail (gap reason logged).

## Engineering Trade-offs

| Choice | Cost | What it bought |
|---|---|---|
| Hybrid thresholds (semantic + lexical) | More complexity (two scores, three decision zones). Thresholds require empirical calibration (A/B testing, offline eval). | Higher auto-approval rate (~60%) with low error rate (3%). Reduces LLM escalations (cost savings). Lexical match adds confidence to semantic decision. |
| Incremental offset tracking | Offset tracker table to maintain. Checkpoint logic adds complexity. | No duplicates. Incremental processing (handle growing dataset). Checkpoint recovery (resume from last successful offset). |
| Write-before-send (gold → Kafka) | Kafka publish can fail after gold write (requires retry logic). | Audit trail always complete (gold is source of truth). No data loss (can republish from gold). No inconsistency (downstream never sees phantom record). |
| Logistics validation as override | Two-pass decision (semantic first, logistics override second). Some valid reviews rejected (user mentions delay, logistics says no delay, review rejected—user may be confused). | Protects policy (don't publish reviews blaming restaurant for logistics issues). Semantic model still learns (tracks language patterns of logistics mentions). |
| Prompt optimization | Less verbose instructions (may reduce nuance in edge cases). Requires careful testing (ensure accuracy preservation). | Fewer tokens on each escalation. The 74% lower cost is the whole operation, not this rewrite alone. |
| Batch size with pause | Reprocessing is slower (pauses add latency). Not suitable for realtime (batch every 4 hours, not every minute). | Controlled load on downstream systems (LLM API, Kafka). Progress visibility (batch N of M). Interruptible. |
| Reprocessing notebook with gap diagnosis | Extra notebook to maintain. Gap diagnosis logic adds complexity. | Automated gap recovery. Reproducible. Audit trail (gap reason logged). No manual SQL queries. |

## Evaluation & Observability

**Auto-approval rate:** ~60% of reviews processed automatically (approved or rejected without LLM). Tracked per batch. Decline in rate triggers investigation (semantic model degradation? schema drift?).

**Error rate:** 3% (false positives + false negatives). False positive: auto-approved but should have been rejected. False negative: auto-rejected but should have been approved. Tracked via manual spot-checks (sample 100 reviews/week, compare auto-decision vs human judgment).

**Cost tracking:** Tokens per escalation, cost per model call, and the cost of the moderation operation. The validated 74% drop is the whole operation, not the prompt diff on its own.

**Processing latency:** Time from Kafka ingest to gold write. P50, P95, P99 tracked. Latency spike indicates bottleneck (embedding inference? Kafka lag? logistics table join?).

**Validation failures:** Uniqueness violations, null checks, schema mismatches logged. Validation failure rate tracked (should be near-zero in steady state). Spike indicates data quality issue upstream.

**Gap rate:** Records in silver but not in gold. Tracked by reprocessing notebook. Gap rate >1% triggers investigation (processing error? offset skip? validation rejection?).

**Slack alerts:** Failures at any stage (Kafka read, preprocessing, embedding inference, gold write, Kafka publish) trigger Slack alert with batch context (batch ID, error message, affected records).

**A/B testing (threshold calibration):** Semantic threshold changes tested offline (hold-out set) before production. Metrics: auto-approval rate, false positive rate, false negative rate. Threshold updated if improvement confirmed.

### Quality Metrics for Trust & Safety Teams

The moderation system tracks **business-friendly quality indicators** that answer policy questions, not just engineering metrics.

**Dashboard for trust & safety teams (daily):**

| Metric | Business question | Presented as |
|---|---|---|
| Auto-approval rate | "How much is automated?" | 60% (target: >50%, trend: ↑) |
| False positive rate | "Are we rejecting valid reviews?" | 1.5% (target: <2%, sampled) |
| False negative rate | "Are we approving invalid reviews?" | 1.5% (target: <2%, sampled) |
| LLM escalation rate | "How many need manual review?" | 40% (60% automated) |
| Category distribution | "What types of reviews are escalated?" | Offensive: 5%, Logistics: 30%, Generic: 10%, ... |
| Processing latency P95 | "How fast are reviews published?" | 3.2 hours (target: <4 hours) |

**Alert routing by audience:**

- **False positive rate >2%:** Alert trust & safety (users complaining about rejected reviews)
- **False negative rate >2%:** Alert trust & safety (inappropriate reviews published)
- **Auto-approval rate drop >10%:** Alert ML team (model degradation, threshold drift)
- **Processing latency P95 >4 hours:** Alert SRE (batch scheduling issue, Kafka lag)
- **LLM cost spike >50%:** Alert ML team (prompt inefficiency, escalation rate increase)

**Sampling strategy for error rate:**

- Weekly sample: 100 reviews (50 auto-approved, 50 auto-rejected)
- Human moderators review: should this decision have been different?
- False positive: auto-approved, should reject
- False negative: auto-rejected, should approve
- Error rate = (false positives + false negatives) / 100
- Target: <3% (currently: 3%, at target threshold)

**Category breakdown for escalated reviews:**

Trust & safety teams need to know **why reviews are escalated** to prioritize policy updates:

```
LLM escalations (40% of total volume):
- Logistics issues: 30% (delay, delivery, behavior, missing item)
- Generic/low-quality: 25% ("good", "bad", no detail)
- Offensive language: 15%
- Inappropriate content: 10%
- Off-topic/irrelevant: 10%
- Edge cases: 10%
```

**This informs policy decisions:**
- High logistics escalation → need better logistics validation rules
- High generic escalation → need quality score threshold (auto-reject if too generic)
- High offensive escalation → need better lexical filters (catch before LLM)

**Why this matters:**

Trust & safety teams are not ML engineers. They need to know:
- "Are we automating enough?" (auto-approval rate)
- "Are we making mistakes?" (false positive/negative rates)
- "What types of content are hard to moderate?" (category distribution)
- "Is the system keeping up with volume?" (processing latency)

The dashboard translates **ML metrics** (semantic score, threshold calibration, A/B test results) into **policy questions** (automation rate, error rate, category distribution).

**Cross-functional collaboration enabled:**

- **Trust & safety:** Reviews error rate, adjusts policy (what should be rejected/approved)
- **ML team:** Monitors auto-approval rate, optimizes thresholds, A/B tests changes
- **Operations:** Validates logistics rules, ensures delay flags are accurate
- **Product:** Tracks user complaints about moderation (informs error sampling)

**Capability demonstrated (designed into the system):**

The moderation pipeline has **quality monitoring built in from day one**, not bolted on later. This demonstrates:
- Sampling strategy for error rate (manual spot-checks, not just metrics)
- Business-friendly dashboards (auto-approval rate, not just cosine scores)
- Alert routing by audience (trust & safety vs ML team vs SRE)
- Category breakdown for escalations (informs policy, not just debugging)
- A/B testing infrastructure (offline eval before production)

This is **internal AI tooling** that makes trust & safety teams more effective.

## Outcomes

**~60% of reviews processed automatically:** Auto-approval or auto-rejection without human review or LLM escalation. Frees human moderators for complex cases (gray area content, policy edge cases).

**3% error rate:** Low false positive and false negative rate. Users trust moderation decisions. Restaurants see valid reviews quickly (not delayed by manual review queue).

**74% lower cost for the operation:** Moderation as a whole cost 74% less. Automating the clear cases took most of the volume off the model. The shorter prompt made what still escalates cheaper. Both sit inside the number. Neither one, alone, is the number.

**4-hour processing latency:** Reviews processed 6x/day (Airflow schedule). Latency acceptable for use case (reviews are retrospective, not realtime).

**Resilient reprocessing:** Gaps diagnosed automatically. Missing records reprocessed in batches (20k). No manual SQL queries. Audit trail complete.

## Lessons Learned

**Hybrid thresholds capture more ground truth than single-model decision:** Semantic-only or lexical-only misses nuances. Combining both (high semantic + high lexical → auto-approve; low semantic → auto-reject; middle zone → escalate) captures more true positives and true negatives.

**Write-before-send is the right consistency model for audit-critical systems:** Kafka is fast but not durable (messages can be lost if consumer misses them). Gold table is durable. Write gold first, publish Kafka second. Republish from gold if Kafka fails.

**Prompt optimization is engineering work, not just "try a shorter prompt":** Shortening the instructions and keeping category accuracy took systematic testing (offline A/B evaluation, accuracy checks, edge-case review). A shorter prompt loses accuracy if it is not designed carefully. That work cuts tokens per escalation. The 74% drop in cost is the whole operation.

**Offset tracking with idempotency is non-negotiable for streaming ingestion:** Without offset tracking, reprocessing duplicates. Without idempotency, checkpoint recovery is impossible (batch fails → start over from beginning → wasted compute).

**Logistics validation as override (not filter) preserves semantic model's learning:** If logistics filters out reviews before semantic analysis, semantic model never sees language patterns of logistics mentions ("delivery was late", "item missing"). Override (semantic first, logistics checks second) lets semantic model learn while still enforcing policy.

**Batch size with pause protects downstream systems:** No pause → LLM API rate limit hit, Kafka brokers saturated, downstream consumers lag. Pause between batches (30s) gives downstream systems time to catch up. Slower reprocessing is acceptable (not realtime use case).

**What I would add next:** Confidence score (how confident is auto-approval?). Multi-language support (reviews in Portuguese, Spanish, English). Explainability (why was this review rejected? show user which policy rule was violated). Active learning (sample low-confidence auto-decisions for human review, retrain semantic model on corrected labels).

## Technology Stack

**ML models:**
- Sentence-transformers (`paraphrase-MiniLM-L6-v2`, 384-d embeddings)
- PyTorch (deep learning runtime, v2.1.2)
- Fine-tuned LLM (classification: offensive, inappropriate, irrelevant, generic, feedback, logistics sub-classes)

**NLP:**
- NLTK (Levenshtein distance, stopwords)
- PySpark ML Tokenizer
- Regex (text normalization, logistics mention detection)
- Emoji library (emoji handling)

**Data pipeline:**
- PySpark (distributed processing, UDFs for embeddings and scoring)
- Databricks (notebook runtime, clusters, Delta tables)
- Kafka (streaming ingest, response publishing)
- Airflow (orchestration, 6x/day schedule)

**Observability:**
- Structured logs (JSON, stage latency and errors)
- Slack alerts (failures, validation errors)
- Validation checks (uniqueness, nulls, schema)
- Reprocessing notebook (gap diagnosis, batch 20k)

**Data layers:**
- Silver (ingestion: raw reviews, offset tracker)
- Gold (result: moderation decisions with scores, categories, timestamps)
- Logistics data (order delay flag, missing item flag, last 5 days)

## Replicable Pattern

This pattern (hybrid moderation: semantic + lexical + selective escalation) applies to any domain where:

- User-generated content needs moderation at scale
- Clear cases (approve/reject) are the majority (~60%)
- Full human/LLM review is expensive or slow
- Business rules enrich the decision (logistics data, order context)

Application examples: e-commerce comment moderation, app store reviews, forum posts, service reviews, product feedback.
