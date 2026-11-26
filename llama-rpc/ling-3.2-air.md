# Ling 3.2 Air IQ1_S

## llama.cpp RPC benchmark

| Phase | Tokens | Time (s) | Tokens/s |
| --- | ---: | ---: | ---: |
| Prompt processing | 16,186 | 32.33 | 500.7 |
| Generation | 2,730 | 93.20 | 29.3 |

- Time to first token: 32.63 s.
- Cache hits: 17.
- Draft tokens accepted: 1,733 of 2,988 (58%).

- Local device: M4 Max 32c, 36 GB VRAM.
- RPC device: NVIDIA GeForce RTX 2060 SUPER.
- Link between devices: 2.5 Gbps.
- Server settings: 64,000-token context, `--split-mode layer`, `--tensor-split 5,16`, and `--spec-type draft-mtp --spec-draft-n-max 3`.
