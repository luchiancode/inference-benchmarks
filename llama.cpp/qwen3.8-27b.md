# Qwen3.8 27B UD-Q4_K_M

## Results

| Phase | Tokens | Time (s) | Tokens/s |
| --- | ---: | ---: | ---: |
| Prompt encoding (prefill) | 16,153 | 95.80 | 168.60 |
| Generation | 562 | 21.42 | 26.18 |

- 21 cache hits.
- 382 of 653 draft tokens accepted (58.5%).

## Setup

| Item | Value |
| --- | --- |
| Local device | M4 Max 32c, 36 GB VRAM |
| Software | Unsloth llama.cpp build |
| Settings | 64,000-token context, `q4_0` KV cache, and MTP + n-gram speculative decoding (`--spec-type ngram-mod,draft-mtp --spec-draft-n-max 3`) |
