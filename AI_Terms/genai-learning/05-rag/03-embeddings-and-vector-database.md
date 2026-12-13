[← Previous: Ingestion & Chunking](./02-ingestion-and-chunking.md) | [Next: Retrieval & Generation →](./04-retrieval-injection-generation.md)

# Embeddings in RAG & Vector Databases

## TL;DR

A **Vector Database** (Qdrant, pgvector, Pinecone, Weaviate, Chroma) is the production storage layer for RAG: it stores **embedding vectors + raw chunk text + structured metadata** together, supporting live upserts, deletes, hybrid search, and **pre-filtered ANN lookup** (e.g., `"search only HR docs from 2025"`).

> **Analogy:** FAISS is a high-speed race engine sitting on a workbench; a **Vector Database** is the complete car with persistence, security locks (metadata filters), dashboard, and live updates.

---

## Pre-Filtering vs Post-Filtering (Crucial Production Concept)

Suppose a user asks *"What is our 2026 travel policy?"* in a multi-tenant database (`tenant_id="acme"`, `year=2026`):

```mermaid
flowchart LR
    Q["Query Vector\n+ filter(tenant='acme')"] --> PRE["Pre-Filter\n(Filter metadata FIRST,\nthen ANN search inside matches)"]
    Q --> POST["Post-Filter\n(ANN top_k=10 globally,\nthen drop other tenants)"]
    PRE --> GOOD["Guaranteed k relevant\nallowed chunks"]
    POST --> BAD["Risk: 9/10 top matches were\nother tenants -> left with 1 result!"]
```

Always check that your Vector DB supports **filtered HNSW / pre-filtering** (e.g., Qdrant, pgvector with iterative scan, Pinecone metadata indexes).

---

## Real Python Example: Qdrant Ingest + Filtered Search

```python
from qdrant_client import QdrantClient
from qdrant_client.models import Distance, FieldCondition, Filter, MatchValue, PointStruct, VectorParams

client = QdrantClient(":memory:")  # swap with URL for persistent Qdrant server

client.create_collection(
    collection_name="company_docs",
    vectors_config=VectorParams(size=4, distance=Distance.COSINE),
)

# 1. Upsert vector + text + metadata together
client.upsert(
    collection_name="company_docs",
    points=[
        PointStruct(
            id=1,
            vector=[0.9, 0.1, 0.0, 0.1],
            payload={"text": "Max hotel allowance is $200/night.", "tenant": "acme", "dept": "finance"},
        ),
        PointStruct(
            id=2,
            vector=[0.88, 0.12, 0.05, 0.1],
            payload={"text": "Secret beta policy.", "tenant": "globex", "dept": "finance"},
        ),
    ],
)

# 2. Query with strict tenant metadata filter (never leaks another company's doc!)
hits = client.query_points(
    collection_name="company_docs",
    query=[0.89, 0.11, 0.02, 0.1],
    query_filter=Filter(
        must=[FieldCondition(key="tenant", match=MatchValue(value="acme"))]
    ),
    limit=3,
).points

for hit in hits:
    print(hit.score, hit.payload["text"])
```

---

## Choosing a Vector Store (Fresher Decision Guide)

| Tool | Type | Best For |
|---|---|---|
| **pgvector (PostgreSQL)** | SQL + Vector extension | Already using Postgres! ACID joins + vector search in one DB |
| **Qdrant** | Dedicated Open-Source Vector DB | Fast Rust engine, rich filtered HNSW, built-in hybrid/sparse vectors |
| **Chroma** | Lightweight Python-first DB | Local dev, hackathons, small prototypes |
| **Pinecone / Weaviate** | Managed / Cloud-native DBs | Serverless managed scaling without managing infra |

---

## Common Pitfalls

- **Embedding model mismatch:** Indexing with Model A and querying with Model B silently returns random garbage. Store `embedding_model` in collection metadata!
- **Post-filtering authorization leaks or empty results:** Never enforce tenant permissions only in the prompt — enforce `tenant_id` in the Vector DB query filter.
- **Spinning up a separate Vector DB when Postgres already works:** For `< 1M` chunks, **pgvector** avoids syncing two separate databases!

---

## Hinglish Summary

Production RAG mein raw FAISS ki jagah **Vector Database** (Qdrant, pgvector, Pinecone, Chroma) use hota hai kyunki ye **vectors + original text + metadata** ek saath store karta hai aur live CRUD updates, backups, aur **metadata filtering** deta hai. Sabse zaroori rule: multi-tenant apps mein **`tenant_id` filter search ke waqt hi lagao (pre-filtering)** taaki ek user ko doosri company ka doc galti se bhi retrieve na ho. Aur agar app pehle se PostgreSQL par hai, toh `<1M` chunks ke liye **pgvector** sabse simple choice hai!

---

## Interview Corner

**Q1: What is the difference between pre-filtering and post-filtering in a vector DB?**
> **Post-filtering** fetches global `top_k` nearest vectors first and discards non-matching metadata afterward — often leaving fewer than `k` (or zero) results when filters are selective. **Pre-filtering** (or filtered HNSW) restricts search candidates to records matching the metadata filter first, guaranteeing valid `top_k` results and strict tenant isolation.

**Q2: When would you pick `pgvector` over Pinecone or Qdrant?**
> When your application already runs on PostgreSQL, needs relational SQL joins alongside vector search, has small-to-medium scale (tens of thousands to ~1M chunks), and you want simpler ops without syncing two databases.

---

[← Previous: Ingestion & Chunking](./02-ingestion-and-chunking.md) | [Next: Retrieval & Generation →](./04-retrieval-injection-generation.md)
