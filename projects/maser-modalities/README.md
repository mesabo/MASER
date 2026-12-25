# MASER for other modalities: bytes, books, images, video, audio

[Back to all projects](../../README.md)

| | |
|---|---|
| Paper | coming soon |
| Weights | coming soon |
| Training code | not released |

## Summary

The same MASER design, unchanged, on raw bytes, pixels, video frames and audio tokens. Each model is
compared with PHOTON (a hierarchical baseline) at the same size, data and training budget.

## Results (100M-scale models, test set, lower is better)

| Data | Metric | MASER | PHOTON | MASER cache | PHOTON cache |
|---|---|---|---|---|---|
| enwik8 (bytes) | bits/byte | **1.308** | 1.543 | **3.2 MiB** | 84 MiB at 32K |
| PG19 (books, bytes) | bits/byte | **1.415** | 1.524 | **3.2 MiB** | 84 MiB at 32K |
| Moving MNIST (video) | bits/token | **0.510** | 0.523 | **4.9 MiB** | 267 MiB at 100 frames |
| CIFAR-10 (images) | bits/dim | **3.481** | 3.503 | **51.6 MiB** | 126.7 MiB |
| ImageNet 32x32 (images) | bits/dim | 2.956 | **2.954** | **51.6 MiB** | 126.7 MiB |
| LibriSpeech (audio codec) | bits/second | **1,473** | 1,528 | **3.2 MiB** | 94.6 MiB at 2 min |

### Long context

Bits/byte by context length (trained at 8K):

| Data | Model | 8K | 16K | 32K |
|---|---|---|---|---|
| enwik8 | MASER | **1.319** | **1.319** | **1.319** |
| enwik8 | PHOTON | 1.58 | 1.97 | 2.32 |
| PG19 | MASER | **1.460** | **1.460** | **1.460** |
| PG19 | PHOTON | 1.553 | 1.777 | 1.784 |

### Video streaming

On a 120-frame Moving MNIST stream, MASER reaches 0.490 bits/token vs 0.823 for PHOTON, with
constant memory.

## Citation

Coming soon.
