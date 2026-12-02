# LLM options report (draft, 2026-11-22)

Status of claims: **[V]** verified in a source this session, **[K]** from model knowledge / not re-checked, **[E]** my estimate, not measured.

## 1. What we promised the professor (NLP_Project_Proposal.pdf)
- Task: free-text meal -> carbs (also protein/fat/energy) in grams with per-item trace, abstain when unsure.
- Eval data: NutriBench. Knowledge base: USDA FNDDS 2021-2023 (foods table + portions table, BM25 + dense indexes).
- Pipeline: LLM **parser** (Qwen2.5-7B-Instruct, pinned revision) -> JSON items -> hybrid retrieval (BM25 + bge-small-en-v1.5, RRF, bge-reranker-base)
  -> portion conversion -> deterministic sum -> abstention.
- LLM is used only for parsing (and for baselines B0/B1). **No LLM fine-tuning**; the reranker may optionally be fine-tuned on dev matches.
- Compute promised: one GPU >= 16 GB (e.g. Colab) for a quantised 7B; fallback: 3B model, fewer ablation runs.
- Baselines B0 (LLM alone) and B1 (whole-meal RAG) use the same LLM. Metrics: carb MAE + 95% bootstrap CI, within-tolerance share, answer rate; 3 runs for LLM parts.
- Proposal did NOT discuss alternatives to Qwen, laptop use, or Kaggle. This report fills that gap.

## 2. What NutriBench authors used [V, abstract/project page; exact numbers NOT verified]
- 12 LLMs incl. GPT-4o, Llama 3.1, Qwen2, Gemma2, OpenBioLLM; strategies: base prompt, Chain-of-Thought, RAG, RAG+CoT.
- Best: GPT-4o with CoT. Open models are behind; a fine-tuned Gemma2-27B improved but stayed below GPT-4o+CoT.
- Metrics: Acc@7.5g, MAE, answer rate. Search snippets disagreed on exact numbers: read the v2 PDF table before quoting any figure.
- Paper reports RAG and CoT help, yet the LLM still does the arithmetic. Our contribution = removing that step (deterministic computation).
- Possibly related newer work (found by search, unread): "Open-KNEAD" arXiv 2607.12911. Read before writing related work; do not cite unread.

## 3. Candidate open LLMs (parser role = short structured extraction, does not need a huge model)
| Model | Size | Licence [K] | Fits | Notes |
|---|---|---|---|---|
| Qwen2.5-7B-Instruct (**in proposal**) | 7B | Apache-2.0 | Kaggle T4 4-bit (~5 GB), 8-bit/fp16 on P100/2xT4 | Safe choice: matches proposal, no re-approval |
| Qwen3-8B / Qwen3-4B-Instruct-2507 | 8B / 4B | Apache-2.0 | 4B runs on laptop 6-8 GB GPU or CPU (GGUF) | Search sources rate Qwen3-4B strong at JSON extraction [V, but source methodology unverified] |
| Gemma 3 4B-it | 4B | Gemma terms | laptop/Kaggle | Good alternative; JSON failures reported for small models [V] |
| Llama 3.1 8B Instruct | 8B | Llama community licence, gated | Kaggle 4-bit | Used in NutriBench paper, so a fair comparison point |
| Phi-4-mini | 3.8B | MIT [K] | laptop | Optional |
| Qwen2.5-3B-Instruct | 3B | Qwen licence [K] | laptop | Fallback named in proposal |

**Recommendation:** primary = Qwen2.5-7B-Instruct (as promised). Laptop dev model = Qwen3-4B-Instruct-2507 or Qwen2.5-3B (GGUF via Ollama/llama.cpp). Optional ablation: swap in Llama 3.1 8B or Gemma 3 4B to show the parser model matters little. Pin the exact HF revision and record the date.

## 4. Where to run
- **Kaggle (free):** ~2x T4 16 GB or 1x P100 16 GB, weekly GPU quota (~30 h), 12 h session limit [K, verify current limits]. Best place for 7B 4-bit. Internet must be enabled in the notebook to download weights.
- **Laptop:** unknown specs (**please tell me GPU/VRAM/RAM**). Without a >=6 GB GPU use 3-4B GGUF Q4 on CPU: works for development and the demo, slow for the full test set.
- **Throughput risk [E]:** test is ~12.5k meals x 3 runs. Sequential HF-transformers 4-bit generation (~10-20 tok/s) would take many hours per run. Use batched inference (vLLM, or HF batching) and JSON-constrained decoding (outlines / lm-format-enforcer / llama.cpp grammars). If still too slow: run LLM parts on a fixed stratified test subset (e.g. all non-US + a sampled USA slice), state it in the report. Measure speed on 100 meals first.
- Prompted JSON on small models fails ~3-8% [V, one source]; keep the rule-based fallback and count failures as an error category.

## 5. Fine-tuning: needed? logical?
Our main design needs **no LLM fine-tuning**, and the spec (§9) says a pretrained model alone is not enough contribution: ours is the pipeline, KB, evaluation and analysis, not the model.

| Option | What | Needs | Verdict |
|---|---|---|---|
| A. Prompting only (few-shot + JSON schema) | Parser prompt with examples | nothing | **Do this.** Cheapest, matches proposal |
| B. LoRA/QLoRA of the parser (PEFT + TRL, 4-bit NF4, r=8-16) | Teach exact JSON format | gold parses (item name/amount/unit) for training. We have none; would need to generate with a strong model/rules and verify | Probably not worth it; only if prompted JSON failure rate is high |
| C. QLoRA for direct carb estimation (NutriBench paper's fine-tune) | LLM predicts carbs directly | a labelled **training split** | Interesting extra baseline "B2", but breaks our 20/80 split (no train data). Needs re-split, e.g. 60 train/10 dev/30 test. Decide before locking the split |
| D. Fine-tune embedding/reranker (sentence-transformers, contrastive) on item->food_code pairs | Better linking | gold links; only ~100 hand-labelled items (dev) | Optional (proposal says so), small gains likely; only if linking is the main error source |
| E. Full fine-tune | - | >40 GB VRAM | No |

LoRA = small low-rank adapters on frozen weights. QLoRA = LoRA on a 4-bit quantised base, fits 7B on a 16 GB T4 (slow: hours). PEFT is the Hugging Face library that implements LoRA, not a separate method. All of these are logical for an NLP project, but A is enough for a strong grade; B-D add risk and need data we have not produced.

## 6. Decisions needed from you / team
1. Laptop specs (GPU, VRAM, RAM).
2. Keep Qwen2.5-7B as the main parser LLM? (recommended yes)
3. Do we want a fine-tuned baseline (option C)? If yes the split must change now.
4. Confirm NutriBench version with the professor (your file has 15,617 meals = v2; proposal says v1, 11,857).
