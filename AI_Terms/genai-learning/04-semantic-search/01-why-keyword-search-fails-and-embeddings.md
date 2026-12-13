[← Previous: Provider Abstraction Cheat Sheet](../03-llm-integration/04-provider-abstraction-mental-model.md) | [Next: Similarity & Vector Search →](./02-similarity-cosine-vector-search.md)

# Why Keyword Search Fails & What Embeddings Are

## TL;DR

**Keyword search** matches exact spelling, so searching `"car repair"` misses a doc saying `"automobile maintenance"`. **Embeddings** solve this by mapping text into a fixed-length vector of floating-point numbers (e.g., `1536` dimensions) where **similar meaning = vectors pointing in the same direction**.

> **Analogy:** Keyword search checks if two books use the exact same spelling on the cover. Embeddings place every document on a giant meaning map — `"car repair"` and `"auto maintenance"` sit next door to each other, while `"carrot recipe"` sits miles away.

---

## Where Keyword Search Fails vs Where It Wins

Don't fall into the trap of thinking embeddings replace keyword search everywhere!

| Query Type | Keyword Search (BM25 / SQL) | Semantic Search (Embeddings) |
|---|---|---|
| **Synonyms / Paraphrase** (`"cancel plan"` vs `"terminate subscription"`) | Misses completely | **Excels** |
| **Intent-based questions** (`"laptop overheating on zoom"`) | Weak unless words overlap | **Excels** |
| **Exact IDs / Error Codes** (`"ERR_CONN_RESET_504"`, `"SKU-9921"`) | **Excels** (exact match) | Often fuzzy / noisy |
| **Proper Nouns / Rare Acronyms** | **Excels** | Can confuse similar-looking names |

*(Spoiler: Production RAG combines BOTH into **Hybrid Search** — covered in Module 05!)*

---

## How an Embedding Model Works

An embedding model (e.g., `text-embedding-3-small`, `BAAI/bge-m3`, `gemini-embedding-001`) is a Transformer encoder trained so texts used in similar contexts map to nearby coordinates:

```mermaid
flowchart LR
    T1["'How to reset password?'"] --> E1["Embedding Model"] --> V1["[0.18, -0.44, 0.72, ...]"]
    T2["'Forgot login credentials'"] --> E1 --> V2["[0.19, -0.41, 0.70, ...]\n(Very close!)"]
    T3["'Best pasta recipe'"] --> E1 --> V3["[-0.62, 0.33, -0.11, ...]\n(Far away!)"]
```

### Real Python Example: Generating Embeddings

```python
from openai import OpenAI

client = OpenAI()

resp = client.embeddings.create(
    model="text-embedding-3-small",
    input=[
        "How do I fix a flat tire?",
        "Automobile puncture repair guide",
    ],
)

vec_1 = resp.data[0].embedding  # list of 1536 floats
vec_2 = resp.data[1].embedding  # fixed length regardless of text length
print("Dimensions:", len(vec_1))
```

---

## Crucial Rule: Never Mix Embedding Models

If you index documents with `text-embedding-3-small` (`1536-d`) and embed user queries with `bge-small` (`384-d`) or even another `1536-d` model, their coordinate spaces are completely unrelated — search results will be garbage. **Always use the exact same embedding model (and version) for indexing and querying.**

---

## Hinglish Summary

**Keyword search** sirf exact spelling match karta hai — `"car repair"` search karne par `"automobile maintenance"` wala document miss ho jayega. **Embedding model** kisi bhi text ko fixed-size numbers ki list (**vector**, e.g. 1536 numbers) mein convert kar deta hai jahan **same meaning = paas wale coordinates**. Par dhyan rakho: exact error codes, order IDs, ya SKU numbers ke liye keyword search abhi bhi best hai — aur indexing + querying ke liye **hamesha same embedding model** use karna padta hai.

---

## Interview Corner

**Q1: If Document A is 10 words and Document B is 400 words, do their embeddings have different lengths?**
> No. The output dimension is fixed by the embedding model (e.g., `1536` floats for `text-embedding-3-small`), regardless of input text length (up to the model's max input token limit).

**Q2: What happens if you upgrade your embedding model only at query time without re-indexing old documents?**
> Retrieval completely breaks because two different models map the same sentence to completely different vector spaces. Upgrading an embedding model requires **re-embedding your entire corpus**.

---

[← Previous: Provider Abstraction Cheat Sheet](../03-llm-integration/04-provider-abstraction-mental-model.md) | [Next: Similarity & Vector Search →](./02-similarity-cosine-vector-search.md)
