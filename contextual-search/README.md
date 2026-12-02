# Contextual Search & AI Playground

Semantic candidate selection for a restaurant-discovery product, plus an internal playground for evaluating ranking quality with design and partner teams before reaching consumers.

Versão em português para edição: [README.pt-BR.md](README.pt-BR.md).

## At a Glance

**What:** Semantic search service that ranks restaurant candidates by intent ("romantic Japanese") plus an internal playground for evaluating results before production.

**Why it matters:** Democratizes semantic search for non-technical teams, enabling iteration without deployment and reducing validation cycles from weeks to hours.

**Impact:** Stopped empty results on intent queries, enabled design/product teams to evaluate ranking behavior without production deployment.

**Key tech:** Hybrid retrieval (exact name + semantic), LLM-generated profiles (batch), multilingual embeddings (768-d), optional LLM explainability in the playground.

**Read time:** ~12 min

## Overview

Users were searching with intent, not with restaurant names: "romantic Japanese", "cafe with wifi", "place for a birthday". The existing path was lexical. It worked when the query matched a stored name but returned nothing useful when the query described an occasion, a cuisine, or a constraint.

The retrieval service had a narrow job. Another system already decided which venues were eligible (location, status, active offers). This service received that candidate set plus the text query and had to answer two different questions at once:

- Did the person type a restaurant name, including typos and missing articles?
- If not, which candidates in this set actually match the intent?

A second surface, an internal playground, let non-engineers run the same ranker over the full catalog. For each merchant in the list, an optional LLM explanation says, in plain language, why that venue was selected for the query. The explanation is for the people reviewing search. It is not part of the ranking.

## Problem Statement

The restaurant discovery product faced several challenges:

**Empty results on intent-based queries:** Users searching for "Japanese near the park" or "quiet place for dinner" received no results because lexical matching required exact name or tag matches that rarely existed in the catalog.

**No semantic understanding:** The system could not connect user intent ("romantic atmosphere") with venue characteristics ("candlelit dining", "wine pairing menu") unless those exact phrases appeared in structured tags.

**Non-technical stakeholders blind to ranking behavior:** Design and partner teams could not evaluate how the ranker would behave on real queries without deploying to production or reading server logs.

**High cost of ranking mistakes:** Recommending venues based on incomplete semantic understanding could surface irrelevant results, degrading trust in the discovery experience.

## Technical Ownership

I owned the complete retrieval pipeline:

**Data pipeline:** Batch job that generates structured venue profiles using an LLM, encodes them with a multilingual model, and publishes versioned index artifacts to object storage.

**Retrieval service:** Python service that loads index artifacts into memory, performs exact name matching and semantic retrieval, and returns ranked results with coverage metadata.

**Internal playground:** Node.js BFF and web UI so design, product, and partner teams can query the full catalog and, per merchant, read an LLM explanation of why that venue was selected.

I did not own geo-filtering, offer eligibility, or the consumer ranking that sits after candidate selection. The contract was explicit: callers pass candidate ids; this service ranks inside that set and reports how much of the set the index actually covers.

## System Architecture

```mermaid
flowchart TB
  subgraph offline [Offline Pipeline - Batch]
    Raw[Venue catalog<br/>reviews, check-ins, signals]
    ProfileGen[LLM profile generation<br/>200-500 chars per venue]
    Encoder[Multilingual encoder<br/>768-d L2-normalized]
    Artifact[Versioned index<br/>vectors + metadata + version]

    Raw --> ProfileGen
    ProfileGen --> Encoder
    Encoder --> Artifact
  end

  subgraph online [Online Retrieval Service]
    Caller[Catalog API<br/>geo and eligibility applied]
    Search[Retrieval service<br/>Python, in-memory index]
    Exact[Exact name matching<br/>fuzzy, accent-insensitive]
    Semantic[Semantic retrieval<br/>cosine similarity]

    Artifact -->|load on boot| Search
    Caller -->|query + candidate ids| Search
    Search --> Exact
    Search --> Semantic
  end

  subgraph playground [Internal Playground]
    UI[Review UI<br/>query builder, result inspector]
    BFF[Node.js BFF<br/>proxy + orchestration]
    Judge[Optional LLM judge<br/>adherence explanation]

    UI --> BFF
    BFF -->|full catalog query| Search
    BFF -.->|explain results only| Judge
  end
```

**Offline pipeline:** A batch job runs bi-weekly. It fetches venue data (catalog spine, reviews, check-ins, operational signals), generates a 200-500 character structured profile per venue using an LLM (temperature set low for consistency), encodes the profile with a multilingual model (768-dimensional, L2-normalized), and publishes a versioned artifact to object storage. The artifact contains: venue ids, embeddings, display names, encoder version, embedding dimension, and profile version.

**Online retrieval:** The service loads the artifact into memory on boot. A request never scans the whole catalog. It subsets the matrix to the ids the caller sent, then runs:
1. **Exact matching:** Fuzzy name match (Levenshtein, accent-insensitive, article-tolerant)
2. **Semantic retrieval:** Encodes the query with `query:` prefix, computes cosine similarity against candidate embeddings, returns top-K

The response has three parts: exact name hits, semantic suggestions, and coverage (`requested` vs `found_in_index`). If coverage is low, the caller can ignore the semantic section and fall back to lexical search.

**Internal playground:** Calls a separate route that searches the full index (no candidate id restriction). An optional explainability step then asks an LLM, per merchant, why that venue was selected: which part of the query it satisfies and which it does not. The text is written for design, product, and partner teams who should not have to read a cosine score. The model explains the selection. It does not rerank, and it is not on the production path.

## Engineering Decisions

### The retrieval service does not own eligibility

Geo, status, and offers stay in the system of record. Semantic search on an unfiltered catalog would recommend venues the product is not allowed to show. Passing ids in also makes the ranker testable: the same query against two different candidate sets is a pure retrieval question.

**Alternative considered:** Retrieve from full catalog and filter afterward. Rejected because the retrieval layer would need to understand business rules (which geo zones are active, which offers are live), coupling it to product logic.

### Dense retrieval in process, not a vector database

The catalog is a few thousand venues, and each request scores a subset of that. L2-normalized embeddings turn cosine into one matrix-vector product. An ANN index or a hosted vector database would have added a failure domain and an operational contract for a recall problem we did not have at this size.

**Alternative considered:** FAISS or a managed vector database. Rejected because:
- Catalog size (thousands) fits in memory
- Requests subset the index (candidate id filter), so ANN does not apply
- Exact cosine on a subset is simpler and easier to debug than an ANN recall curve

The readiness check refuses to serve if the artifact's dimension or encoder version does not match the process. A silent mismatch is worse than a pod that stays unready.

### Two result sections, because name lookup and intent lookup are different tasks

"Casa da Coxinha" with a typo or a missing article should be an exact hit. "coxinha" as a single token inside a multi-word name should be a suggestion, not an exact match. A single cosine list cannot express that.

Name matching is local and deterministic: lowercase, strip accents and punctuation, tolerate small edits and missing articles. No extra model. Semantic results are ordered by cosine score.

**Alternative considered:** Merge exact and semantic into one ranked list. Rejected because it hides the distinction between "you typed a name" and "you described an intent", making it harder for the caller to decide whether to trust the semantic section.

### Asymmetric prefixes on a public multilingual encoder

Documents are encoded with a `passage:` prefix and queries with a `query:` prefix, which is how this encoder family was trained. Mixing them looks like a small bug and quietly wrecks ranking.

The artifact records the encoder version so a new model cannot be rolled out against old vectors. The readiness check validates this on boot.

### Compound queries use a product gate, not a weighted sum

"Cafe with wifi" is a category plus a constraint. The service encodes them separately:

```
score = category_score × (1 + λ × constraint_score)
```

The constraint can only amplify a venue that already matches the category. A burger place with a strong "wifi" cosine cannot outrank cafes.

The constraint is scored against an amenity-only embedding when that matrix exists, because amenity language is diluted inside a full profile vector. If the amenity matrix is missing, it falls back to the full profile.

Shell nouns ("restaurant", "place") are stripped first so they do not occupy the category slot. A curated brand alias rewrites the query only when the candidate set has no exact name hit, so a rewrite never hides the restaurant the person actually typed.

**Alternative considered:** Cross-encoder reranker. Rejected because:
- A second model on the request path adds latency and a new failure mode
- The product gate is one multiply and it is explainable
- Cross-encoders require all pairs (query, candidate), which is expensive on thousands of candidates

### Name-token overlap is turned off for compound queries

Tokens like "cafe" or "space" would otherwise boost every venue whose name contains them and drown the intent.

### The playground judges the full catalog, and the judge is not on the production path

Partner review needs the semantic behavior without geo hiding the misses. The conversational prototype used a workflow tool; the judge calls the model gateway directly from the BFF so an evaluation flag does not depend on that workflow being up.

**Decision:** The judge is behind a request flag. It is off by default. It is never called on the production retrieval path.

### CPU inference, pinned

Query volume did not justify a GPU. The image pins a CPU build of the tensor runtime so the container does not pull a multi-gigabyte CUDA wheel for a dot product.

### Batch profile generation with throttling

The LLM generates profiles at a controlled rate (120-second pause between requests) to stay within rate limits. Temperature is set to 0.2 for consistency across regenerations.

**Alternative considered:** Real-time profile generation on first query. Rejected because:
- Cold-start latency would be unacceptable (profile generation + encoding takes seconds)
- Rate limits would be exceeded during traffic spikes
- Batch allows quality review before the profile goes live

## Engineering Trade-offs

| Choice | What I gave up | Why it was acceptable |
|---|---|---|
| In-memory matrix instead of ANN or Elasticsearch | No approximate search, reload on each publish, memory grows with the catalog | N is a few thousand. Exact cosine on a subset is simpler and easier to debug than an ANN recall curve. |
| Dual name + semantic response | More contract surface for the caller | One ranked list was already mixing "you typed the name" with "you described a vibe". Separating them makes the distinction explicit. |
| Product gate instead of a cross-encoder reranker | λ is a heuristic; a reranker would catch harder cases | A second model on the request path adds latency and a new failure mode. The gate is one multiply and it is explainable. |
| Amenity-only vectors | A second embedding to generate and keep in version lockstep | Full-profile cosine was too weak on short constraints like wifi, kids, or terrace. |
| Playground on the full index | Results can disagree with production, which always intersects with geo and offers | That disagreement is the point of the tool, as long as the UI says which population it searched. |
| LLM-written profiles in batch | Profiles lag catalog edits; generation has a token cost | Hand-maintained tags do not cover occasion and amenity language. Batch is cheaper than encoding on the request. Temperature 0.2 keeps profiles deterministic. |
| Lexical search kept as fallback | Two systems can disagree when both are healthy | The semantic service is allowed to be down. The product should not be. Coverage field lets the caller decide whether to trust semantic results. |
| Bi-weekly batch cadence | Profiles can be up to two weeks stale | Venue characteristics (menu, ambiance) change slowly. Daily updates would not materially improve quality and would increase LLM cost. |

## Evaluation & Observability

Quality was reviewed on real empty-search queries, not on a synthetic set of "easy" cuisine words. The playground returned a short list plus an optional model explanation of adherence. People compared that explanation to the venue, which is a faster loop than reading cosine scores.

**Evaluation workflow:**
1. Design team runs query in playground (e.g., "romantic Italian near downtown")
2. Playground returns top-5 results from full catalog
3. Optional judge explains why each result matches or doesn't match
4. Team reviews explanations against actual venue profiles
5. Feedback informs profile generation prompts and ranking logic

**Service observability:**
- Encoder latency is separated from retrieval latency in metrics
- Coverage is a first-class response field (requested vs found_in_index)
- A bad deploy (index missing most of the candidate set) shows up as a ratio, not as a mysterious empty list
- Readiness fails closed on encoder or dimension drift
- Structured logs include query hash, surface (production vs playground), latency breakdown

**Testing:**
- Name matching, compound splitting, brand rewrite, and the amenity matrix have contract tests
- The judge is not in those tests: it is an explanation aid, and treating its opinion as a label would have baked a model's taste into the ranker
- Encoder compatibility is validated on boot (dimension, version, normalization)

### Optional Judge as Evaluation Aid

The playground includes **optional LLM explainability** (behind a request flag). After the ranker returns a merchant, the model writes why that merchant was selected for this search. The audience is non-technical: design, product, and partners reviewing a result list, not engineers reading scores. This is a design capability, not an afterthought, and it is not shown to end users.

**What the explanation answers:**

For each selected merchant, the model answers "why did this venue come back for this query?" in plain language: what matched (cuisine, occasion, amenity, place) and what did not. Adherence is the conclusion of that explanation, not a separate score the team has to interpret.

Example query: "romantic Italian near downtown"

Judge evaluation for each result:
```
Venue: "Trattoria Luna" (Italian, candlelit dining, downtown location)
Match: YES (high adherence)
Explanation: "This venue matches all query criteria: Italian cuisine (exact match),
romantic atmosphere (candlelit dining, intimate setting mentioned in profile),
downtown location (confirmed in address). Strong semantic alignment."

Venue: "Pizza Express" (Italian, fast-casual, suburban)
Match: PARTIAL (medium adherence)
Explanation: "This venue matches cuisine (Italian) but misses romantic atmosphere
(fast-casual setting, not intimate) and location (suburban, not downtown).
Semantic match on cuisine only."

Venue: "Steakhouse Prime" (American, upscale, downtown)
Match: NO (low adherence)
Explanation: "This venue matches location (downtown) and potentially romantic
atmosphere (upscale) but misses cuisine (American steakhouse, not Italian).
Primary intent not satisfied."
```

**Why this matters for non-technical teams:**

- **Design teams** do not need to interpret cosine scores (0.72 means what?). They need natural language explanations ("matches cuisine but not atmosphere").
- **Product teams** can validate ranking logic without SQL or understanding embeddings ("why did steakhouse appear for Italian query?").
- **Partner teams** can audit search quality ("are we showing the right restaurants for this query?").

**Design decisions:**

**Judge is optional (behind flag), not default:**
- Latency: Judge adds 2-5 seconds per result (5 results = 10-25s total)
- Cost: LLM tokens per explanation (5 results × 100 tokens = 500 tokens/query)
- Usage pattern: Used during design review, not every playground query

**Judge explains, does not rerank:**
- Judge's opinion is not treated as ground truth (would bake LLM's taste into ranker)
- Explanations inform human judgment, not algorithmic decisions
- Keeps judge as evaluation aid, not production dependency

**Judge calls model gateway directly (not dependent on workflow platform):**
- Original prototype used internal workflow tool for LLM calls
- Judge was refactored to call model gateway directly
- Reason: Playground evaluation should not depend on workflow platform uptime
- Result: Playground can be used even when workflow platform is down

**Capability demonstrated (even if usage is limited by latency):**

The judge demonstrates:
- **LLM integration for explainability** (not just embeddings for retrieval)
- **Non-technical user enablement** (natural language explanations, not metrics)
- **Evaluation tooling** (judge aids human judgment, not replaces it)
- **Architectural independence** (judge does not depend on production path or workflow platform)
- **Cost-aware design** (behind flag, not default, due to latency and token cost)

This is **internal AI tooling**—a capability built into the system for teams evaluating search quality, not for end users.

## Outcomes

What I can share is about the system, not the business:

**Search stopped being "full text, or nothing":** Name intent and descriptive intent return in different sections. The caller can see when the index does not cover the candidates it sent (coverage field) and decide whether to trust semantic results or fall back to lexical.

**Design and partner teams could evaluate ranking before production:** The playground let non-engineers query the full catalog, review results, and understand why the ranker made specific choices (via optional judge). This enabled faster iteration on profile generation and ranking logic without waiting for A/B test results.

**Empty results became diagnosable:** Some empty results were due to eligibility filters (geo, status, offers). Others were retrieval failures (no semantic match). The playground and coverage field made the split visible, enabling targeted fixes.

**LLM-generated profiles enabled intent matching:** Hand-maintained tags did not cover occasion language ("birthday", "date night") or nuanced amenities ("quiet patio", "natural light"). Batch LLM generation with low temperature produced consistent, intent-rich profiles at acceptable cost.

I am not publishing conversion, query volume, or revenue impact.

## Lessons Learned

**Embeddings do not replace name match:** The first failure mode of a semantic-only ranker, on this product, was a person typing a restaurant name and getting a "similar vibe" instead. Exact name matching stays deterministic and local.

**The candidate-set boundary was the decision that aged best:** It kept business rules out of the model path and made coverage a measurable property. The retrieval service is testable in isolation because it does not need to know what "eligible" means.

**A playground that searches a different population than production will teach the wrong lesson unless that difference is on the screen:** Full catalog is right for judging semantics. It is the wrong screenshot to use in a launch review. The UI explicitly labels which population was searched.

**Low temperature on profile generation matters:** Early profiles were generated with temperature 0.7 and varied across regenerations. Temperature 0.2 produces consistent output, which is essential when the profile feeds downstream ranking and you want reproducible behavior.

**The next step I would take:** A learned or at least logged reranker on the semantic section only, after name matches are removed. The product gate would stay as a recall filter. I would not put a cross-encoder on the exact-name path—name matching should stay deterministic.

## Technology Stack

**Data pipeline:**
- Python 3.11+
- Batch orchestration platform
- LLM API (gpt-class model, temperature 0.2)
- Sentence Transformers, multilingual E5 encoder (768-d, L2-normalized)
- Object storage for versioned index artifacts

**Retrieval service:**
- Python 3.11+
- FastAPI, Pydantic (request/response validation)
- NumPy for in-process cosine scoring
- CPU PyTorch in the service image (no CUDA)
- Kubernetes deployment with readiness/liveness checks

**Internal playground:**
- Node.js 20 LTS
- Express (BFF)
- Small web UI (HTML/CSS/JS, no framework)
- Optional LLM judge (behind request flag)

**Observability:**
- Structured logs (JSON)
- Request metrics with encoder time split from scoring time
- Kubernetes health checks (readiness validates encoder compatibility)
- Distributed tracing (optional)

## Replicable Pattern

This pattern (hybrid retrieval with evaluation playground) applies to any domain where:

- Lexical search is insufficient for capturing user intent
- Non-technical stakeholders need to evaluate ranking quality
- A structured catalog with rich descriptions exists
- Business decisions depend on semantic relevance

Application examples: real estate search ("pet-friendly apartment with balcony"), job search ("remote, flexible, AI-focused"), product search ("gift for beginner runner").
