# RP-RAG



## Getting started

To make it easy for you to get started with GitLab, here's a list of recommended next steps.

Already a pro? Just edit this README.md and make it your own. Want to make it easy? [Use the template at the bottom](#editing-this-readme)!

#### Reciprocal Rank Fusion (RRF) — Detailed Explanation

### What is it?

RRF solves a specific problem: **you have multiple retrieval systems returning ranked results, and you need to combine them into one list.**

In Hybrid RAG, you run two searches in parallel:
- **Vector search** (semantic) — ranks by embedding cosine similarity
- **BM25 search** (keyword) — ranks by term frequency

Each returns its own ranked list with **incompatible scores** (cosine similarity is 0–1, BM25 scores can be any positive number). You can't just average them. RRF sidesteps this by **ignoring the scores entirely** and using only the **rank positions**.

### How the formula works

$$\text{RRF}(d) = \sum_{r \in \text{retrievers}} \frac{1}{\text{rank}_r(d) + k}$$

Where $k = 60$ is a smoothing constant that prevents top-ranked documents from dominating too heavily.

**Concrete example** — query: "RCLQ algorithm tampering detection"

| Document | Vector Rank | BM25 Rank | RRF Score |
|----------|------------|-----------|-----------|
| Doc A | 1 | 5 | $\frac{1}{61} + \frac{1}{65} = 0.0318$ |
| Doc B | 3 | 1 | $\frac{1}{63} + \frac{1}{61} = 0.0323$ ← **wins** |
| Doc C | 2 | 8 | $\frac{1}{62} + \frac{1}{68} = 0.0308$ |
| Doc D | 7 | 2 | $\frac{1}{67} + \frac{1}{62} = 0.0311$ |

Doc B wins because it ranked well in **both** systems. Doc A ranked #1 in vector but poorly in BM25, so it loses to Doc B which was strong in both.

### Why use it?

- **Score-agnostic** — works across any retrieval system without normalizing scores
- **Simple** — no training, no parameters to tune (just $k$)
- **Robust** — consistently outperforms individual retrievers in benchmarks
- **Catches what vector search misses** — exact terms like "RCLQ", "RP50", ticket IDs, error codes are often missed by semantic search but found by BM25

---

## Re-Ranking — Detailed Explanation

### What is it?

Re-ranking is a **two-stage retrieval** strategy:

| Stage | Model Type | Speed | Accuracy | Purpose |
|-------|-----------|-------|----------|---------|
| **Stage 1: Retrieval** | Bi-encoder (independent embeddings) | Fast (milliseconds over millions) | Approximate | Cast a wide net (top-20) |
| **Stage 2: Re-ranking** | Cross-encoder (query+doc jointly) | Slow (per-pair scoring) | Precise | Narrow to the best (top-5) |

**Why the two stages?** A cross-encoder scores query and document **together** in a single forward pass — it sees the interaction between every query token and every document token. This is far more accurate than bi-encoder similarity, but it's $O(n)$ per candidate, so you can't run it over millions of documents. You use cheap retrieval first, then expensive re-ranking on the shortlist.

```
"What algorithms detect tampering?"
        │
        ▼ Stage 1: Bi-encoder retrieval (fast, top-20 from millions)
   [20 candidate chunks — some relevant, some noise]
        │
        ▼ Stage 2: Cross-encoder re-ranking (slow, but only 20 pairs)
   [Top 5 re-ordered by true relevance]
        │
        ▼ LLM
   Grounded answer from the 5 best chunks
```

---

## RRF vs Re-Ranker — Can you use one instead of the other?

**They solve different problems and are complementary, not interchangeable:**

| Aspect | RRF | Re-Ranker |
|--------|-----|-----------|
| **Purpose** | Merge multiple ranked lists into one | Re-score a single list for precision |
| **Input** | Multiple retriever outputs | One retriever's output |
| **Uses a model?** | No (pure math) | Yes (cross-encoder neural model) |
| **Compute cost** | Near zero | Moderate (one inference per candidate) |
| **What it improves** | Recall (finds more relevant docs) | Precision (promotes the best docs) |

**Best practice in production** — use **both** together:

```
Query
  ├──► Vector Search ──► ranked list A ─┐
  │                                     ├──► RRF merge ──► top-20 ──► Re-Ranker ──► top-5 ──► LLM
  └──► BM25 Search ───► ranked list B ─┘
```

RRF combines breadth from multiple retrievers; the re-ranker then sharpens precision.

---

## Alternatives

| Alternative | How it works | When to use |
|-------------|-------------|-------------|
| **Re-ranker instead of RRF** | Use only one retriever + cross-encoder re-ranking | When you have a single retrieval source (no need to merge lists) |
| **Learned score fusion** | Train a model to weight and combine retriever scores | When you have labeled relevance data and want optimal fusion |
| **LLM-as-judge re-ranking** | Ask the LLM itself to rank candidates by relevance | When you lack a dedicated re-ranker model but have LLM budget |
| **ColBERT (late interaction)** | Token-level similarity with precomputed doc embeddings — faster than cross-encoder, more precise than bi-encoder | High-throughput production systems needing a speed/accuracy balance |
| **Cohere Rerank / Jina Rerank** | Managed cross-encoder API — drop-in re-ranker | Fastest path to production re-ranking without hosting a model |
| **FlashRank** | Lightweight local re-ranker (~4MB model) | Offline/air-gapped environments, low-latency needs |
| **BGE-Reranker-v2** | Open-source cross-encoder from BAAI | Self-hosted, no API dependency, strong multilingual support |

### For your RP chatbot specifically

Your current implementation uses **Naive Vector RAG** (single retriever, no RRF, no re-ranking). The natural upgrade path would be:

1. **Add BM25** (e.g., via `rank_bm25` or Elasticsearch) + **RRF** to catch exact RP terms like algorithm names, error codes, ticket IDs that vector search may miss
2. **Add a re-ranker** (FlashRank for local, Cohere for managed) to sharpen the top-5 before sending to the LLM
3. Both together give the biggest quality jump


## urls 
https://code.siemens.io/ai/models/
https://my.siemens.com/#/landing
https://code.siemens.io/ai/