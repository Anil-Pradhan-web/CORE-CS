[← Previous: Keyword Failure & Embeddings](./01-why-keyword-search-fails-and-embeddings.md) | [Next: FAISS & Pipeline →](./03-faiss-and-semantic-search-pipeline.md)

# Vector Similarity, Cosine Similarity & ANN Search

## TL;DR

Once documents and queries are vectors, finding relevant documents becomes geometry: **Cosine Similarity** measures the angle between two vectors (`1.0` = same meaning direction, `0.0` = unrelated), ignoring vector magnitude. At millions of vectors, **ANN (Approximate Nearest Neighbor)** indexes like **HNSW** or **IVF** make lookup take milliseconds instead of scanning every vector.

> **Analogy:** Think of vectors as arrows from the origin. Even if one arrow is longer than the other, **Cosine Similarity** only asks: *"Do these two arrows point in the same direction?"*

---

## Similarity Metrics Compared

| Metric | Formula Intuition | Range | Best For |
|---|---|---|---|
| **Cosine Similarity** | Angle between vectors ($\frac{A \cdot B}{\|A\|\|B\|}$) | `-1` to `+1` | Text embeddings (default choice) |
| **Dot Product (Inner Product)** | Alignment $\times$ length ($A \cdot B$) | $-\infty$ to $+\infty$ | Normalized embeddings (**identical to Cosine** when length = 1, faster!) |
| **Euclidean ($L_2$) Distance** | Straight-line distance between tips | `0` to $+\infty$ | Smaller = closer; also equivalent to Cosine ordering on unit vectors |

---

## Real Python Example: Cosine Similarity with NumPy

```python
import numpy as np

def cosine_similarity(a: np.ndarray, b: np.ndarray) -> float:
    return float(np.dot(a, b) / (np.linalg.norm(a) * np.linalg.norm(b)))

q = np.array([0.8, 0.6, 0.0])         # "fix flat tire"
d1 = np.array([0.78, 0.62, 0.05])     # "automobile puncture guide"
d2 = np.array([-0.5, 0.1, 0.86])      # "chocolate cake recipe"

print("q vs d1:", round(cosine_similarity(q, d1), 3))  # ~0.998 (very similar)
print("q vs d2:", round(cosine_similarity(q, d2), 3))  # ~-0.340 (unrelated)
```

---

## Exact Scan vs Approximate Nearest Neighbor (ANN)

Comparing 1 query against `1,000` vectors takes microseconds (**Exact / Flat search**). Comparing against `10,000,000` vectors sequentially takes seconds and melts CPUs.

**ANN algorithms** trade ~1–2% recall for **100x–1,000x faster search**:

```mermaid
flowchart LR
    Q["Query Vector"] --> I{"Index Type?"}
    I -- "Small (<50K vectors)" --> F["Flat (Brute Force)\n100% Exact, Slower at Scale"]
    I -- "Large (100K–100M+)" --> A["ANN Index\n(HNSW Graph or IVF Clusters)\n~98-99% Recall in <10ms"]
```

- **IVF (Inverted File):** Clusters vectors into buckets via k-means; at query time only searches the nearest `nprobe` buckets.
- **HNSW (Hierarchical Navigable Small World):** Builds a multi-layer proximity graph (highways on top, local streets at bottom) — the **industry default** in Qdrant, pgvector, Weaviate, and Pinecone.

---

## Common Pitfalls

- **Assuming high cosine score = factually right answer:** A `0.86` score only says *"these topics overlap strongly"*. A query `"Does plan X cover dental?"` matches `"Plan X does NOT cover dental"` with huge similarity!
- **Forgetting a similarity threshold:** Asking for `top_k=5` on a totally off-topic query (`"Who won the 1998 World Cup?"`) inside a company HR database still returns 5 HR chunks! Always inspect scores or filter weak matches.

---

## Hinglish Summary

Text jab vector ban gaya, toh search ek geometry problem ban jati hai: **Cosine Similarity** do vectors ke beech ka angle check karta hai (`1` = exact same direction/meaning, `0` = alag topic). Agar vectors normalized hon, toh **Dot Product** aur Cosine same result dete hain aur faster chalte hain. Chhote dataset mein exact scan chalta hai, par millions of vectors par **ANN (Approximate Nearest Neighbor)** jaise **HNSW** (graph) ya **IVF** (clusters) use hote hain taaki milliseconds mein result aaye.

---

## Interview Corner

**Q1: Why is Cosine Similarity preferred over Euclidean distance for text embeddings?**
> Cosine measures direction (angle) rather than vector magnitude, so text length differences don't distort similarity. (When embeddings are L2-normalized to length 1, Cosine, Dot Product, and Euclidean distance produce the exact same ranking.)

**Q2: What does `top_k=5` return if NO document in the vector store is relevant to the user's question?**
> Vector search still returns the 5 *least-distant* chunks unless you enforce a minimum **similarity score threshold** or use a **re-ranker** to reject irrelevant results.

---

[← Previous: Keyword Failure & Embeddings](./01-why-keyword-search-fails-and-embeddings.md) | [Next: FAISS & Pipeline →](./03-faiss-and-semantic-search-pipeline.md)
