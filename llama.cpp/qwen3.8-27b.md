# Qwen3.8 27B

## MTP + n-gram (llama-server)

### Results

| Phase | Tokens | Time (s) | Tokens/s |
| --- | ---: | ---: | ---: |
| Prompt encoding (prefill) | 16,153 | 95.80 | 168.60 |
| Generation | 562 | 21.42 | 26.18 |

- 21 cache hits.
- 382 of 653 draft tokens accepted (58.5%).

### Setup

| Item | Value |
| --- | --- |
| Local device | M4 Max 32c, 36 GB VRAM |
| Model | `unsloth/Qwen3.8-27B-GGUF:Q4_K_M` |
| Software | Unsloth llama.cpp build |
| Settings | 64,000-token context, `q4_0` KV cache, and MTP + n-gram speculative decoding (`--spec-type ngram-mod,draft-mtp --spec-draft-n-max 3`) |

## Without MTP (llama-bench)

### Results

| Phase | Tokens | Time (s) | Tokens/s (mean ± SD) |
| --- | ---: | ---: | ---: |
| Prompt encoding (prefill), `pp512` | 512 | — | 199.37 ± 0.04 |
| Generation, `tg128` | 128 | — | 19.48 ± 0.02 |

### Setup

| Item | Value |
| --- | --- |
| Local device | M4 Max 32c, 36 GB VRAM |
| Model | `unsloth/Qwen3.8-27B-GGUF:Q4_K_M` |
| Software | `llama-bench` build `fa9f928 (1)` |
| Settings | `-ngl 99 -p 512 -n 128 -r 3`, 10 threads, MTL/BLAS backends |
