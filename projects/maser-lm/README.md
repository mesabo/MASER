# MASER-LM: exact language modeling in constant memory

[Back to all projects](../../README.md)

| | |
|---|---|
| Paper | coming soon |
| Weights | coming soon |
| Inference package | coming soon |
| Training code | not released |

## Summary

MASER is a hierarchical autoregressive language model. Its memory at generation time is a
fixed-size state: 8.5 MiB per sequence for the 412M model, whatever the length. Generation is exact.

## Results (trained from scratch, 2B tokens, 8K context, same data for every model)

Validation cross-entropy in nats, lower is better.

| Model | Params | Val CE | Cache per sequence at 8K (bf16) |
|---|---|---|---|
| Transformer, equal training compute | 355M | 3.415 | 768 MiB |
| PHOTON (hierarchical baseline, exact generation) | 372M | 3.741 | 56 MiB |
| **MASER** | 412M | **3.355** | **8.5 MiB** |

### Memory vs length

![Cache per sequence vs tokens held](memory_vs_length.png)

| Cache per sequence, bf16 | 2K tokens | 8K tokens | 32K tokens |
|---|---|---|---|
| Transformer (355M) | 192 MiB | 768 MiB | 3,072 MiB |
| PHOTON, exact generation (372M) | 14 MiB | 56 MiB | 224 MiB |
| **MASER (412M)** | **8.5 MiB** | **8.5 MiB** | **8.5 MiB** |

### Decoding speed (one GPU, bf16)

| Output length | 2K | 8K | 32K |
|---|---|---|---|
| MASER, batch 16 (tokens/s) | 2,096 | 2,051 | 2,108 |

The speed stays flat with length because the state does not grow.

## Scaling (in progress)

| Model | Params | Training tokens | Status |
|---|---|---|---|
| MASER | 412M | 2B | done |
| MASER | 627M | 4B | training |
| MASER | 1.5B | 8B | training |

## Citation

Coming soon.
