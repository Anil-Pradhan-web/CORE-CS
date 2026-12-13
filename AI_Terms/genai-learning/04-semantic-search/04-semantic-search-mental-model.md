[← Previous: FAISS & Pipeline](./03-faiss-and-semantic-search-pipeline.md) | [Next: Why RAG & Architecture →](../05-rag/01-why-rag-and-architecture.md)

# Module 04 Cheat Sheet: Semantic Search

## TL;DR

**Semantic search** turns text into dense embedding vectors and retrieves the nearest `top_k` neighbors by direction (**Cosine Similarity**) using an index (**FAISS** or a **Vector DB**). It solves the synonym gap that breaks keyword search — and serves as the retrieval half of **RAG**.

---

## End-to-End Architecture

```mermaid
flowchart LR
    subgraph Index["Offline"]
        D["Docs"] --> E1["Embed"] --> DB["Vector Index + Metadata Store"]
    end
    subgraph Search["Online"]
        Q["Query"] --> E2["Same Embed Model"] --> DB
        DB -->|"Top-k Nearest"| R["Relevant Text Chunks"]
    end
```

---

## Key Tuning Knobs

| Knob | Typical Default | What Happens If Too Low | What Happens If Too High |
|---|---|---|---|
| **`top_k`** | `3`–`8` | Misses the needed answer (**low recall**) | Floods LLM prompt with noise (**distraction + cost**) |
| **`score_threshold`** | `0.65`–`0.75` (model-dependent) | Lets irrelevant garbage chunks through | Drops valid paraphrased matches |
| **Index type** | `Flat` (<50K), `HNSW` (prod) | `Flat` becomes slow at millions of rows | Aggressive ANN approximation loses recall |

---

## Quick Distinctions (Interview Traps)

- **Token vs Embedding:** Token = text chunk ID fed into LLM; Embedding = dense meaning vector used for search.
- **Keyword vs Semantic:** Keyword wins on exact IDs/error codes (`ERR_404`); Semantic wins on paraphrased intent (`"can't sign in"` → `"reset password"`).
- **Similarity vs Factuality:** High cosine score means *topically close*, NOT *factually true*.

---

## Hinglish Summary

Semantic search ka poora flow ek line mein: **Documents ko embed karke vector index mein daalo; query ko same embedding model se vector banao; Cosine similarity se nearest `top_k` IDs nikaalo aur original text return karo.** Yaad rakho: tokens LLM ke liye hain, embeddings search ke liye; aur FAISS sirf index engine hai, metadata filtering aur live updates ke liye Vector DB chahiye. Yahi retrieval engine agle module (**RAG**) ka aadha hissa hai.

---

## Mini Practice Challenge

Build a 20-line Python script with 5 FAQ sentences (about billing, password reset, shipping, refunds, and API keys), embed them (or create normalized vectors), index them with `faiss.IndexFlatIP`, and test:
1. A synonym query (`"money back timeline"`) — verify it matches the refund FAQ.
2. An unrelated query (`"recipe for biryani"`) — add a `min_score` check so it returns `"No relevant FAQ found"` instead of forcing a wrong match.

---

[← Previous: FAISS & Pipeline](./03-faiss-and-semantic-search-pipeline.md) | [Next: Why RAG & Architecture →](../05-rag/01-why-rag-and-architecture.md)
