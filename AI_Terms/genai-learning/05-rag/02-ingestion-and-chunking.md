[← Previous: Why RAG & Architecture](./01-why-rag-and-architecture.md) | [Next: Embeddings & Vector DBs →](./03-embeddings-and-vector-database.md)

# Document Ingestion & Chunking Strategies

## TL;DR

You cannot embed a 100-page PDF into one vector — its meaning gets blurred and it wastes prompt space. **Ingestion** cleans raw files (PDF, Markdown, HTML), splits them into coherent **chunks** (`200–800` tokens with `10–20%` overlap), attaches **metadata** (`source`, `page`, `tenant_id`), and indexes them.

> **Analogy:** Chunking is cutting a thick textbook into self-contained index cards. Cut too small and sentences lose meaning; cut too large and each card mixes 5 unrelated topics.

---

## The 6-Step Ingestion Pipeline

```mermaid
flowchart LR
    L["1. Load\n(PDF, DOCX, HTML, MD)"] --> C["2. Clean\n(Strip headers, navbars, OCR junk)"]
    C --> CH["3. Chunk\n(Split + 10-20% Overlap)"]
    CH --> M["4. Metadata\n(source, page, heading, tenant_id)"]
    M --> E["5. Embed\n(Batch API calls)"]
    E --> S["6. Upsert\n(Vector DB with doc hash)"]
```

### Why Overlap Matters

Without overlap, a critical sentence split across a hard boundary (`...valid for 30` | `days after purchase...`) loses half its context in both chunks. Repeating `10–20%` of boundary tokens keeps sentences intact across neighbors.

---

## Chunking Strategies Compared

| Strategy | How It Splits | Pros | Best Used For |
|---|---|---|---|
| **Fixed-Size** | Every `N` characters/tokens | Simple, predictable sizes | Quick prototypes |
| **Recursive Character / Token** | Tries `\n\n` → `\n` → `. ` → ` ` | Preserves paragraphs & sentences (**default baseline**) | General prose, articles, support docs |
| **Structure / Markdown-Aware** | Splits on `# Headings`, code blocks, tables | Keeps sections & tables intact | Technical docs, API guides, codebases |
| **Semantic Chunking** | Embeds sentences; splits where similarity drops | Topic-coherent chunks | Long messy transcripts without headings |
| **Parent-Document (Small-to-Big)** | Indexes small chunks (`~200` tokens) for precision, returns parent section (`~1000` tokens) to LLM | Best of both worlds: sharp retrieval + rich LLM context! | Production policy/legal/technical RAG |

---

## Real Python Example: Recursive Token-Aware Chunker

```python
import tiktoken

def chunk_text(
    text: str,
    chunk_tokens: int = 400,
    overlap_tokens: int = 60,
    encoding_name: str = "cl100k_base",
) -> list[str]:
    enc = tiktoken.get_encoding(encoding_name)
    tokens = enc.encode(text)
    chunks: list[str] = []

    step = max(1, chunk_tokens - overlap_tokens)
    for start in range(0, len(tokens), step):
        window = tokens[start : start + chunk_tokens]
        chunks.append(enc.decode(window))
        if start + chunk_tokens >= len(tokens):
            break
    return chunks

# For Markdown/PDFs in real apps, prefer paragraph/heading-aware splitters
# (e.g., MarkdownHeaderTextSplitter + RecursiveCharacterTextSplitter)
```

---

## Handling Tricky Real-World Docs (PDFs & Tables)

Most RAG systems fail not on clean Markdown, but on **multi-column PDFs, scanned images, and Markdown/HTML tables**:
- Naive `pypdf` extraction scrambles 2-column layouts and flattens tables into unreadable gibberish.
- **Production fixes:** Use layout-aware parsers (**Docling**, **PyMuPDF4LLM**, **Unstructured**, or Vision-LLM PDF parsing) that convert tables into clean Markdown/HTML, and **never split a table mid-row**!
- **Contextual Retrieval trick:** Prepend document title + section heading to every chunk before embedding (`"[Doc: Leave Policy | Section: Parental Leave] ...chunk text..."`) so pronouns like *"it"* or *"this benefit"* aren't orphaned.

---

## Common Pitfalls

- **Deleting/re-indexing duplicates on updates:** Store a content hash (`sha256`) and `doc_id` in metadata so re-ingesting updated docs replaces old chunks cleanly instead of duplicating stale answers.
- **Forgetting multi-tenant metadata:** In SaaS apps, always attach `tenant_id` / `user_role` to every chunk so retrieval filters out unauthorized docs *before* the LLM ever sees them.

---

## Hinglish Summary

**Ingestion** offline pipeline hai jo raw documents (PDF, HTML, Markdown) ko clean karke searchable **chunks** mein todta hai. Agar chunk bahut bada hoga toh vector blur ho jayega; bahut chhota hoga toh adha context gayab hoga — isliye usually **300–600 tokens + 10–20% overlap** default rakhte hain. Real projects mein plain `pypdf` tables aur 2-column PDFs kharab kar deta hai, isliye layout-aware parsers use karo, har chunk mein heading context + metadata (`source`, `page`, `tenant_id`) jodo, aur **Parent-Document chunking** (search chhote chunk par, LLM ko bada parent section do) use karke precision + context dono paao.

---

## Interview Corner

**Q1: How do you choose `chunk_size`? What happens if it is too small vs too large?**
> Too small (`50` tokens): sharp vector match, but retrieved snippets lack surrounding context so the LLM can't answer. Too large (`2,000` tokens): one vector averages multiple unrelated topics, hurting retrieval accuracy and bloating prompt cost. Start around `300–500` tokens with `10–15%` overlap (or use **small-to-big / parent-document** chunking).

**Q2: How do you handle document updates or deletions in a RAG pipeline?**
> Assign deterministic chunk IDs tied to `doc_id` and track a `content_hash`. When a document updates, delete all existing vectors matching `metadata.doc_id` and upsert the newly chunked vectors.

---

[← Previous: Why RAG & Architecture](./01-why-rag-and-architecture.md) | [Next: Embeddings & Vector DBs →](./03-embeddings-and-vector-database.md)
