# MASER

**Exact generation in constant memory.** MASER is a hierarchical autoregressive architecture whose
memory at generation time does not grow with the length of the text, conversation or signal. A
412M-parameter MASER language model holds **8.5 MiB per sequence** at 2K, 8K or 32K tokens, and
its output is exact (no approximation at decoding time). The same design works for text, bytes,
images, video, audio and time series.

> **Status (December 2026).** This repository collects the MASER projects: results, figures, papers
> and releases. The MASER-LM paper will appear on arXiv soon. Weights and an inference package are
> **coming soon**. Training code is not released.

## Projects

| Project | What it is | Paper | Weights | Status |
|---|---|---|---|---|
| [**MASER-LM**](projects/maser-lm/) | The MASER language model: exact, constant-memory generation (412M, 627M, 1.5B) | arXiv soon | coming soon | 412M and 627M done, 1.5B training |
| [**MASER-125M**](projects/maser-125m/) | A small open LLM trained from scratch on 50B public tokens | coming soon | coming soon | training |
| [**MASER for other modalities**](projects/maser-modalities/) | Bytes, books, images, video, audio | coming soon | coming soon | results available |
| [**MASER-TS**](projects/maser-ts/) | Time-series foundation model with constant memory and long context | coming soon | coming soon | zero-shot models training |
| [**MASER-converted**](projects/maser-converted/) | Existing open LLMs converted to MASER | - | coming soon (Hugging Face) | in progress |

## Why constant memory matters

A standard Transformer keeps the keys and values of every past token (the KV cache): memory grows
with length and with the number of users, and at long context it costs more than the weights.
MASER keeps a fixed-size state instead.

| Cache per sequence, bf16 | 2K tokens | 8K tokens | 32K tokens |
|---|---|---|---|
| Transformer (355M) | 192 MiB | 768 MiB | 3,072 MiB |
| **MASER (412M)** | **8.5 MiB** | **8.5 MiB** | **8.5 MiB** |

- **More users per GPU**: memory per user is fixed, so the cache no longer limits the batch.
- **Long inputs and endless streams**: no truncation, no memory blow-up, flat cost per token.
- **Predictable serving cost**: the same footprint for a short question or a very long session.

## Highlights

| Project | Result |
|---|---|
| MASER-LM | Val CE 3.355 vs 3.415 for a Transformer at equal training compute, with 8.5 MiB vs 768 MiB of cache at 8K |
| Modalities | Better or equal to the hierarchical baseline on enwik8, PG19, LibriSpeech audio, CIFAR-10, ImageNet 32x32 and Moving MNIST, with 2.5x to 54x less memory |
| Long context | Quality stays flat from 8K to 32K tokens of context (PG19: 1.460 bits/byte at 8K, 16K and 32K; audio: same NLL at 8K, 16K and 32K) |
| Scaling | MASER 627M: WikiText ppl 49.5, SciQ 71.5% zero-shot |

## FAQ

**Is the training code available?** No. This repository shares results and, later, weights and an
inference package.

**Is MASER an approximation of a Transformer?** No. It is its own architecture, trained end to end,
and generation is exact.

**Is it slower?** Decoding speed is on par with the baselines and stays flat as the sequence grows.

## Authors

Franck Junior Aboya Messou, Akihiro Fujii (Hosei University), Jinhua Chen, Keping Yu.

## Citation

Coming soon with the papers. Each project page will carry its own BibTeX entry.

## License

Text, tables and figures: [CC BY 4.0](LICENSE). Weights will carry their own license when released.
