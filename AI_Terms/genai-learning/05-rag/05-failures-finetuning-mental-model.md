[← Previous: Retrieval & Generation](./04-retrieval-injection-generation.md) | [Next: Advanced RAG: Hybrid Search & Reranking →](./06-advanced-rag-hybrid-reranking.md)

# RAG Failure Modes, RAG vs Fine-Tuning & Module 05 Cheat Sheet

## TL;DR

When RAG fails, **debug in pipeline order: Retrieval first, Context Injection second, Generation third.** Use **RAG** for changing facts and source citations, **Fine-Tuning** for fixed output style/domain behavior, and **both** when you need specialized tone grounded in live company knowledge.

---

## Diagnostic Pipeline: Where Did RAG Fail?

```mermaid
flowchart LR
    Q["User Query\nGives Bad Answer"] --> F1{"1. Did the right chunk\nexist & get chunked cleanly?"}
    F1 -- "No" --> FIX1["Fix Ingestion:\nPDF/table parsing, chunk size, overlap"]
    F1 -- "Yes" --> F2{"2. Was the right chunk\nin retrieved top-k?"}
    F2 -- "No" --> FIX2["Fix Retrieval:\nHybrid search, reranker, query rewrite"]
    F2 -- "Yes" --> F3{"3. Did LLM follow\nthe retrieved chunk?"}
    F3 -- "No" --> FIX3["Fix Generation:\nStronger grounding, escape hatch, better model"]
```

---

## Complete Failure Modes & Fixes Table

| Stage | Failure Mode | Symptom | Concrete Fix |
|---|---|---|---|
| **Ingestion** | Broken PDF/table parsing | Tables turn into scrambled numbers | Use layout-aware parser (Docling / PyMuPDF4LLM) |
| **Chunking** | Sentence/context cut mid-thought | Chunk lacks subject or condition | Add overlap, markdown headers, or **Parent-Document** chunking |
| **Indexing** | Embedding model mismatch | Completely irrelevant results | Re-index corpus with one consistent embedding model |
| **Retrieval** | **Keyword miss** (exact ID/error code) | Searching `"ERR_504"` fails semantically | Add **Hybrid Search** (BM25 + Dense Vector) |
| **Retrieval** | **Noise / Low Precision** | Good chunk ranked #14, cut off at `top_k=5` | Retrieve `top_20`, add **Cross-Encoder Re-ranker** -> keep top `5` |
| **Generation** | Ignored context / Hallucination | LLM answers from memory or extrapolates | `temperature=0`, explicit escape hatch, enforce citations |

---

## RAG vs Fine-Tuning Decision Table

| Requirement | Pick **RAG** | Pick **Fine-Tuning** | Pick **Both** |
|---|---|---|---|
| Data changes daily/weekly (docs, tickets, prices) | **Yes** | No | — |
| Need exact source links / citations | **Yes** | No | — |
| Enforce consistent medical/legal tone or custom JSON style | Weak | **Yes** | **Yes** |
| Company docs + strict domain jargon/style | — | — | **Yes** (Fine-tune style + RAG for facts) |

---

## Hinglish Summary

RAG debug karne ka golden rule: **hamesha Retrieval pehle check karo, LLM baad mein.** Agar sahi chunk fetch hi nahi hua (chunking toot gayi, exact keyword miss hua, ya top-k mein niche reh gaya), toh LLM bechara kya karega? **RAG vs Fine-Tuning** ka rule bhi simple hai: fresh/private **facts aur citations** chahiye toh **RAG**; fixed **style, format ya domain jargon** sikhana hai toh **Fine-Tuning**; aur enterprise systems mein aksar dono saath use hote hain.

---

## Mini Practice Challenge

Your RAG bot for an e-commerce store answers *"What is the warranty on SKU-8841?"* with *"I don't know"*, even though `catalog.pdf` has a row `"SKU-8841 | 2 Years"`. List the 3 diagnostic checks you run in exact order (parsing → retrieval rank → prompt) to find the broken link.

---

## Interview Corner

**Q1: Why can't fine-tuning replace RAG for company knowledge bases?**
> Fine-tuning encodes knowledge fuzzily into weights (it cannot guarantee verbatim facts or cite sources), goes stale the moment a document updates, and risks leaking data across user permissions — whereas RAG updates instantly and enforces per-user metadata filtering.

**Q2: What is the difference between a retrieval miss and a generation failure?**
> A **retrieval miss** means the needed ground-truth chunk was never returned in `top_k`. A **generation failure** means the right chunk *was* in the prompt, yet the LLM ignored it, misread it, or hallucinated beyond it.

---

[← Previous: Retrieval & Generation](./04-retrieval-injection-generation.md) | [Next: Advanced RAG: Hybrid Search & Reranking →](./06-advanced-rag-hybrid-reranking.md)
