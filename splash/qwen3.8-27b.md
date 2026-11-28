# Qwen3.8 27B

## Results

| Phase | Tokens | Time (s) | Tokens/s |
| --- | ---: | ---: | ---: |
| Prompt encoding (prefill) | 16,195 | 36.97 | 438.09 |
| Generation | 722 | — | 74.2 |

- First token in 37.0 s.
- 0 cache hits.
- 5.5 tokens per generation cycle.

## Setup

| Item | Value |
| --- | --- |
| Local device | M4 Max 32c, 36 GB VRAM |
| Model | `unsloth/Qwen3.8-27B-GGUF:Q4_K_M` |
| Software | Splash |
| Settings | 128K context, text only, thinking on |
