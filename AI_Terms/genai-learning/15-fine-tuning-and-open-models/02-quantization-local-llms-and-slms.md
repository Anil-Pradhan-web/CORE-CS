[← Previous: SFT, RLHF/DPO & LoRA](./01-sft-rlhf-dpo-and-lora.md) | [Next: Prompt vs RAG vs Fine-Tuning Matrix →](./03-prompt-vs-rag-vs-finetuning-matrix.md)

# Quantization, Open/Local Models (Ollama, vLLM) & SLMs

## TL;DR

**Quantization** shrinks model weights from `16-bit` floats (`FP16/BF16`) down to `8-bit` or `4-bit` integers (`INT4 / GGUF / AWQ`), slashing GPU VRAM by 2x–4x so a 7B–8B model fits on a normal laptop or cheap GPU. Combined with local/open-weights engines (**Ollama** for local dev, **vLLM** for high-throughput production) and **SLMs (Small Language Models)**, teams cut cloud API bills and keep sensitive data strictly on-premise.

> **Analogy:** **Quantization** is like converting a giant uncompressed WAV audio file into a crisp high-bitrate MP3 — 4x smaller storage, minimal noticeable loss for everyday tasks!

---

## Quantization Math (Why VRAM Drops 4x)

Every parameter takes memory:
- **16-bit (`FP16 / BF16`):** `2 bytes × 8B params ≈ 16 GB` VRAM (just to load weights!).
- **8-bit (`INT8`):** `1 byte × 8B params ≈ 8 GB` VRAM.
- **4-bit (`INT4 / Q4_K_M`):** `0.5 bytes × 8B params ≈ 4–5 GB` VRAM (runs comfortably on an 8GB GPU or MacBook!).

*(Rule of thumb: leave ~20–30% extra memory overhead for the KV cache / context window during inference.)*

---

## Closed API vs Open-Weights Self-Hosted (`Ollama` vs `vLLM`)

```mermaid
flowchart LR
    U{"Where should the model run?"} -->|"Fastest start, frontier reasoning,\nno GPU ops"| API["Hosted API\n(OpenAI / Gemini / Anthropic)"]
    U -->|"Laptop dev, privacy,\noffline prototyping"| OL["Ollama / llama.cpp\n(Single-user local OpenAI-compatible API)"]
    U -->|"High-traffic prod GPUs,\nPagedAttention batching"| VL["vLLM / TGI / SGLang\n(High-concurrency GPU serving)"]
```

### Real Python Example: Calling a Local Ollama Model via OpenAI SDK!

Because **Ollama** and **vLLM** expose an OpenAI-compatible `/v1` endpoint, swapping from cloud to local needs just a 2-line config change (`base_url` + `model`):

```python
from openai import OpenAI

# Talk to local Llama/Qwen running on Ollama with the exact same OpenAI SDK!
local_client = OpenAI(
    base_url="http://localhost:11434/v1",
    api_key="ollama",  # required by SDK, ignored locally
)

resp = local_client.chat.completions.create(
    model="llama3.2",
    temperature=0.0,
    messages=[{"role": "user", "content": "Classify intent: 'Reset my PIN' -> [AUTH, BILLING]"}],
)
print(resp.choices[0].message.content)
```

---

## Small Language Models (SLMs) in Production

Models in the `1B–9B` range (Llama 3.2, Qwen 2.5/3, Gemma, Phi) are surprisingly strong at **narrow focused tasks**:
- Intent classification, PII detection, query rewriting, simple JSON extraction, and edge/on-device privacy workflows.
- **Router Architecture:** Use an ultra-fast SLM (or mini API model) as the front-door router that handles 70% of easy tickets cheaply and escalates only the hardest 30% to a frontier reasoning model!

---

## Common Pitfalls

- **Using `Ollama` for 100 concurrent production users:** Ollama is designed for local/low-concurrency setups. For multi-user GPU production throughput, use **vLLM** (uses **PagedAttention** and continuous batching).
- **Aggressive 2-bit/3-bit quantization on reasoning/coding tasks:** `4-bit` (`Q4_K_M` / `AWQ`) is the sweet spot; dropping below `4-bit` noticeably degrades logic and JSON reliability.

---

## Hinglish Summary

**Quantization** matlab model ke weights ko 16-bit se 8-bit ya 4-bit mein compress karna — isse VRAM requirement 2x–4x kam ho jati hai aur 8B parameter model laptop par bhi chal jata hai! Local dev aur privacy tests ke liye **Ollama** mast hai (OpenAI SDK mein bas `base_url` badal do!), aur high-traffic GPU production serving ke liye **vLLM** use hota hai. Aajkal companies **SLMs (Small Language Models)** ko classification, routing, aur privacy-sensitive tasks mein use karke bade API bills bachati hain.

---

## Interview Corner

**Q1: How much VRAM roughly does an 8B parameter model need in FP16 vs 4-bit quantized?**
> Roughly **~16 GB** in `FP16` (`2 bytes/param`) versus **~4.5–5 GB** in `4-bit` (`0.5 bytes/param`), plus extra VRAM for the context window's **KV cache**.

**Q2: Why choose vLLM over Ollama for serving an open-weights model in production?**
> **vLLM** implements **PagedAttention** (minimizing KV-cache memory fragmentation) and **continuous batching**, giving massively higher tokens-per-second throughput across dozens of concurrent users compared to local single-stream runners.

---

[← Previous: SFT, RLHF/DPO & LoRA](./01-sft-rlhf-dpo-and-lora.md) | [Next: Prompt vs RAG vs Fine-Tuning Matrix →](./03-prompt-vs-rag-vs-finetuning-matrix.md)
