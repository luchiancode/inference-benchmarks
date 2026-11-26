# Ling 3.2 Air IQ1_S

## Results

| Phase | Tokens | Time (s) | Tokens/s |
| --- | ---: | ---: | ---: |
| Prompt encoding (prefill) | 16,186 | 32.33 | 500.7 |
| Generation | 2,730 | 93.20 | 29.3 |

- First token in 32.63 s.
- 17 cache hits.
- 1,733 of 2,988 draft tokens accepted (58%).

## Setup

| Item | Value |
| --- | --- |
| Local device | M4 Max 32c, 36 GB VRAM |
| Software | Unsloth Desktop with a llama.cpp RPC build |
| Settings | 64,000-token context, `--split-mode layer`, `--tensor-split 5,16`, and `--spec-type draft-mtp --spec-draft-n-max 3` |
| RPC device | NVIDIA GeForce RTX 2060 SUPER |
| Link between devices | 2.5 Gbps |
