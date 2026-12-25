# MASER-125M: a small open LLM with constant memory

[Back to all projects](../../README.md)

| | |
|---|---|
| Paper | coming soon |
| Weights | coming soon (Hugging Face) |
| Training code | not released |

## Summary

A 135M-parameter MASER language model trained from scratch on 50B tokens of public data, with an 8K
training context and a constant-size state at generation. Small enough to run on a laptop, with the
same memory footprint for a short prompt or a very long session.

| | |
|---|---|
| Parameters | 135M |
| Training tokens | 50B |
| Context at training | 8,192 tokens |
| Data | FineWeb-Edu (dedup), Cosmopedia v2, FineMath (all public, via Hugging Face) |
| Tokenizer | GPT-NeoX |

## Status

Data prepared (50B training tokens). Training starts in late December 2026. Evaluation on standard
benchmarks (HellaSwag, ARC, PIQA, WikiText, long-context) will follow.

## Citation

Coming soon.
