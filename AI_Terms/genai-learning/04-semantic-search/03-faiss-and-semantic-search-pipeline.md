[← Previous: Similarity & Vector Search](./02-similarity-cosine-vector-search.md) | [Next: Module 04 Cheat Sheet →](./04-semantic-search-mental-model.md)

# FAISS & the Semantic Search Pipeline

## TL;DR

**FAISS** (Facebook AI Similarity Search) is a super-fast C++/Python **library** (not a full database) for indexing and searching dense vectors in memory. A semantic search pipeline runs in two phases: **Offline Indexing** (`docs → embed → store vector + text/metadata`) and **Online Querying** (`query → embed → FAISS top-k IDs → fetch original text`).

> **Analogy:** **FAISS** is an ultra-fast library card catalog that only tells you *shelf IDs #42 and #109* — **your app** must store the actual books (text + metadata) mapped to IDs 42 and 109!

---

## Two-Phase Pipeline

```mermaid
flowchart TD
    subgraph Offline["Phase 1: Offline Indexing"]
        D["Documents"] --> C["Split into Chunks"]
        C --> E["Embedding Model"]
        E --> F["FAISS Index\n(Stores Vectors -> Integer IDs)"]
        C --> M["Doc Store / SQLite / JSON\n(Maps ID -> Text + Metadata)"]
    end

    subgraph Online["Phase 2: Query Time"]
        Q["User Query"] --> QE["Same Embedding Model"]
        QE --> S["FAISS index.search(q, k=3)"]
        S --> IDS["Returns IDs + Scores"]
        IDS --> LOOK["Lookup Text + Metadata"]
        LOOK --> RES["Ranked Text Chunks"]
    end
```

---

## Real Python Example: FAISS Cosine Search + Doc Mapping

FAISS computes L2 or Inner Product (`IndexFlatIP`). To get **exact Cosine Similarity**, normalize vectors (`faiss.normalize_L2`) before adding and searching:

```python
import faiss
import numpy as np

# Suppose our embedding model returned 4-d vectors (real models use 384/1536-d)
docs = [
    {"id": 0, "text": "Reset password from Account > Security.", "source": "auth.md"},
    {"id": 1, "text": "Refunds process within 5-7 business days.", "source": "billing.md"},
    {"id": 2, "text": "Enable 2FA using an authenticator app.", "source": "auth.md"},
]

doc_vectors = np.array([
    [0.9, 0.1, 0.0, 0.2],
    [0.0, 0.2, 0.95, 0.1],
    [0.85, 0.15, 0.05, 0.3],
], dtype="float32")

faiss.normalize_L2(doc_vectors)  # L2-normalize so Inner Product == Cosine Similarity

index = faiss.IndexFlatIP(doc_vectors.shape[1])  # For >100K docs, use IndexHNSWFlat
index.add(doc_vectors)

# Query vector
query_vec = np.array([[0.88, 0.12, 0.02, 0.25]], dtype="float32")
faiss.normalize_L2(query_vec)

scores, indices = index.search(query_vec, k=2)

for rank, (idx, score) in enumerate(zip(indices[0], scores[0]), start=1):
    doc = docs[idx]
    print(f"#{rank} score={score:.3f} [{doc['source']}]: {doc['text']}")
```

---

## FAISS (Library) vs Vector Database (Service)

| Feature | FAISS | Vector DB (Qdrant, Chroma, Pinecone, pgvector) |
|---|---|---|
| **What is it?** | In-process library (in-memory index) | Full database engine / managed service |
| **Stores raw text & metadata?** | **No** — vectors + integer IDs only | **Yes** — vectors + text + rich metadata |
| **Metadata filtering** (`WHERE year >= 2025`) | Manual / painful | Native pre/post filtering |
| **CRUD updates, persistence, clustering** | Save/load index file manually | Live upserts, deletes, replicas, backups |
| **Best for** | Prototypes, local scripts, ML benchmarks | Production multi-user RAG apps |

---

## Common Pitfalls

- **Thinking FAISS stores your text:** FAISS throws away raw strings; you must maintain `vector_id -> chunk_text + metadata` separately (or use a Vector DB).
- **Forgetting L2 normalization with `IndexFlatIP`:** Without `faiss.normalize_L2`, Inner Product becomes Dot Product instead of Cosine Similarity, biasing longer/unnormalized vectors.
- **Deleting docs from a flat index:** Removing or updating single documents cleanly is awkward in raw FAISS compared to a vector database with document IDs.

---

## Hinglish Summary

**FAISS** ek high-speed vector search **library** hai, poora database nahi — ye sirf vectors aur unke integer IDs store karta hai, asli text aur metadata tumhe alag map mein rakhna padta hai. Cosine similarity paane ke liye `IndexFlatIP` par `normalize_L2` zaroor lagao. Local prototypes ke liye FAISS mast hai, par production mein jahan live updates, deletes, aur metadata filtering (`user_id == X`) chahiye, wahan **Qdrant, pgvector, Chroma, ya Pinecone** jaise Vector DB use karo.

---

## Interview Corner

**Q1: Why choose a Vector DB like Qdrant or pgvector over raw FAISS in production?**
> FAISS lacks native CRUD deletes/updates, rich metadata filtering (`tenant_id`, `date`), concurrent writes, persistence/replication, and multi-node scaling — all of which Vector DBs handle out of the box.

**Q2: How do you implement Cosine Similarity in FAISS?**
> L2-normalize all document and query vectors (`faiss.normalize_L2`) and store them in an Inner Product index (`IndexFlatIP` or `IndexHNSWFlat`), because dot product of unit vectors equals cosine similarity.

---

[← Previous: Similarity & Vector Search](./02-similarity-cosine-vector-search.md) | [Next: Module 04 Cheat Sheet →](./04-semantic-search-mental-model.md)
