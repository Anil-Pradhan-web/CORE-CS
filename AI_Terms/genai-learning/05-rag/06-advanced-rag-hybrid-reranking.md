[← Previous: Failures, RAG vs Fine-Tuning & Cheat Sheet](./05-failures-finetuning-mental-model.md) | [Next: Why Tools & Function Calling →](../06-tool-calling/01-why-tools-and-function-calling.md)

# Advanced / Production RAG: Hybrid Search, Re-Ranking & Query Rewriting

## TL;DR

**Naive RAG** (`chunk → embed → top-k`) breaks on exact error codes, vague user queries, and noisy top-k lists. **Production RAG** fixes all three using **Query Rewriting**, **Hybrid Search** (BM25 keyword + dense vector merged via **RRF**), and **Cross-Encoder Re-ranking** (two-stage retrieval).

> **Analogy:** **Naive RAG** asks one intern to grab the top 5 folders by cover vibe. **Production RAG** first clarifies your messy question (**Query Rewriting**), sends two specialists — one matching exact keywords (**BM25**) and one matching meaning (**Vector**) — merges their 25 picks, and has a senior reviewer carefully re-score and keep only the best 5 (**Re-ranking**).

---

## Production RAG Architecture

```mermaid
flowchart LR
    Q["Messy User Query"] --> QR["1. Query Transform\n(Rewrite / Multi-Query)"]
    QR --> BM["2a. BM25 Keyword Search\n(Exact IDs, SKUs, Errors)"]
    QR --> VEC["2b. Dense Vector Search\n(Synonyms & Meaning)"]
    BM --> RRF["3. RRF Fusion\n(Merge Top ~25 Candidates)"]
    VEC --> RRF
    RRF --> RR["4. Cross-Encoder Re-ranker\n(Score query+chunk pairs together)"]
    RR -->|"Top 4-5 Precision Chunks"| LLM["5. Grounded LLM Answer"]
```

---

## 3 Core Techniques Explained

### 1. Hybrid Search + Reciprocal Rank Fusion (RRF)
Dense vectors nail synonyms (`"slow query"` → `"database latency"`), while **BM25** nails exact terms (`"ORA-12154"`, `"Section 80C"`, `"RTX-4090"`).
**RRF** merges two ranked lists cleanly without worrying about incompatible raw score scales (`BM25: 14.2` vs `Cosine: 0.81`):

$$\text{RRF}(d) = \sum_{r \in \text{rankers}} \frac{1}{k + \text{rank}_r(d)} \quad (k=60 \text{ typical})$$

```python
def reciprocal_rank_fusion(
    keyword_ids: list[str],
    vector_ids: list[str],
    k: int = 60,
) -> list[tuple[str, float]]:
    scores: dict[str, float] = {}
    for ranked_list in (keyword_ids, vector_ids):
        for rank, doc_id in enumerate(ranked_list, start=1):
            scores[doc_id] = scores.get(doc_id, 0.0) + 1.0 / (k + rank)
    return sorted(scores.items(), key=lambda item: item[1], reverse=True)

# "doc_B" appears high in both lists -> jumps to #1!
merged = reciprocal_rank_fusion(
    keyword_ids=["doc_A", "doc_B", "doc_C"],
    vector_ids=["doc_B", "doc_D", "doc_A"],
)
print(merged)
```

### 2. Two-Stage Retrieval with a Re-Ranker (Bi-Encoder vs Cross-Encoder)
- **Bi-Encoder (Vector Search):** Embeds query and document *separately*. Lightning fast across 10M docs, but loses fine-grained word-to-word interaction.
- **Cross-Encoder (Re-ranker, e.g., Cohere Rerank / `bge-reranker`):** Feeds `(query, chunk)` *together* through attention to score true relevance. Too slow for 1M docs, **perfect on the top 20–50 candidates** to filter down to the sharpest `4–5`!

### 3. Query Transformation (Fixing Bad User Questions)
Users type ambiguous follow-ups like `"What about pricing for that?"`
- **Contextual Query Rewrite:** Use conversation history + fast LLM to rewrite into `"What is the Enterprise tier pricing for Acme CRM?"` before searching!
- **Multi-Query / Decomposition:** Split `"Compare plan A vs plan B limits"` into two focused searches (`"plan A limits"` + `"plan B limits"`).
- **HyDE (Hypothetical Document Embeddings):** Generate a quick hypothetical answer paragraph and embed *that* so it looks closer in style to real documentation chunks (use carefully — adds latency and can hallucinate niche jargon).

---

## When to Use Which Upgrade

| Symptom | Upgrade to Add |
|---|---|
| Exact product names, acronyms, or error codes missed | **Hybrid Search (BM25 + Vector + RRF)** |
| Good chunk is retrieved at rank #12 but cut off at `top_k=5` | **Cross-Encoder Re-ranker** (retrieve 25 → rerank to 5) |
| Follow-up questions (`"How much does it cost?"`) fail retrieval | **Conversational Query Rewriting** |
| Chunks lose surrounding context | **Parent-Document (Small-to-Big) Chunking** |

---

## Hinglish Summary

Basic Naive RAG real projects mein 3 jagah atakta hai, aur unke 3 industry-standard upgrades hain: **1) Query Rewriting** (follow-up ya messy sawal ko search karne layak saaf query mein badalna), **2) Hybrid Search + RRF** (exact keywords/error codes ke liye BM25 + meaning ke liye Vector search ko **Reciprocal Rank Fusion** se merge karna), aur **3) Re-ranking** (pehle fast Bi-Encoder se top 20–30 chunks nikalo, phir Cross-Encoder re-ranker se unhe check karke sirf best 4–5 LLM ko bhejo). Ye interview mein **Naive RAG vs Production RAG** ka number-1 answer hai!

---

## Interview Corner

**Q1: Explain the difference between a Bi-Encoder and a Cross-Encoder in RAG.**
> A **Bi-Encoder** embeds query and document independently into vectors for millisecond ANN search across millions of docs. A **Cross-Encoder** evaluates `(query, document)` together with full cross-attention — much slower, so we run it only on the top 20–50 retrieved candidates to re-rank the final top 5 with high precision.

**Q2: Why use Reciprocal Rank Fusion (RRF) instead of simply adding BM25 and Cosine scores?**
> BM25 scores are unbounded positive numbers (e.g., `0` to `30+`) while cosine similarity lives in `[-1, 1]`. RRF relies only on **rank position** (`1 / (60 + rank)`), combining both systems cleanly without fragile score normalization.

---

[← Previous: Failures, RAG vs Fine-Tuning & Cheat Sheet](./05-failures-finetuning-mental-model.md) | [Next: Why Tools & Function Calling →](../06-tool-calling/01-why-tools-and-function-calling.md)
