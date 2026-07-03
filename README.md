# Phara-claw

Dual-model LLM chat on a **free Google Colab T4 GPU**, with a three-tier model
cache so restarts are as fast as your setup allows.

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/aungnuepruemarma-ship-it/Phara-claw/blob/main/phara_claw_chat.ipynb)

## What's in the notebook

[`phara_claw_chat.ipynb`](phara_claw_chat.ipynb) loads two chat models side by side
on the T4's 16 GB of VRAM and lets you switch between them per message:

| Slot | Model | Quant | Download | Why |
|---|---|---|---|---|
| `fast` | [Qwen3.5-4B](https://hf.co/unsloth/Qwen3.5-4B-GGUF) | UD-Q4_K_XL | 2.9 GB | instant answers |
| `strong` | [Qwen3.5-9B](https://hf.co/unsloth/Qwen3.5-9B-GGUF) | UD-Q5_K_XL | 6.7 GB | best quality that fits next to the fast model |

Runtime is [Ollama](https://ollama.com) — it installs on Colab in under a minute
with prebuilt CUDA support (no compilation), pulls GGUFs directly from Hugging
Face, and serves an OpenAI-compatible API that the notebook's chat loop and
optional Gradio UI talk to.

## The three-tier model cache

Colab wipes local disk on every disconnect. The notebook resolves model files
through three tiers, first hit wins:

1. **Kaggle dataset** — fastest re-download (~150 MB/s). Opt-in.
2. **Google Drive** — no re-download at all, limited by Drive read speed. Opt-in.
3. **Hugging Face** — zero setup, always works. Default. `hf_transfer` is enabled
   for the fallback path.

Fresh-session cost with tier 3 only: **~3–4 minutes** (1 min install + 2–3 min
download for 9.7 GB). If you only start Colab a couple of times a week, that's
the recommended mode — skip the cache entirely.

If you restart several times a day, run the **Save cache** cell once after the
models download; it copies Ollama's model directory to Drive and/or uploads it
as a Kaggle dataset, and later sessions restore from there.

## Swapping models

Edit the `MODELS` dict in cell 1. Any GGUF repo on Hugging Face works:
`ollama_tag` is `hf.co/<user>/<repo>:<quant-suffix>`. Keep the combined quant
sizes under ~12 GB so both models plus KV cache fit in 16 GB of VRAM — or run a
single bigger model and delete the other entry.

## Notes

- Written for the free-tier T4; anything better (L4, A100) just runs faster.
- Qwen3.5 is a thinking model — reasoning may appear before the answer.
- If `ollama pull` can't fetch a model, the notebook falls back to a direct
  `huggingface_hub` download and imports the GGUF into Ollama locally.
