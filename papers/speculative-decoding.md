# Speculative Decoding

## Overview

Use a small "draft" model to propose tokens, large model verifies in parallel. 2-3x faster with zero quality loss.

## Key Results

| Metric | With Speculative | Without |
|--------|------------------|---------|
| Latency | 2-3x lower | Baseline |
| Quality | Identical | Baseline |
| Throughput | 2-3x higher | Baseline |

## How It Works

1. **Draft Model** (small, fast): Proposes N candidate tokens
2. **Target Model** (large, accurate): Verifies all N in parallel
3. **Accept/Reject**: Keep tokens that match, regenerate rest
4. **Net Effect**: Multiple tokens per forward pass

## Key Techniques

- **EAGLE-3**: State-of-the-art, uses lightweight prediction head
- **Self-Speculative**: Draft model is pruned version of target
- **Mirror-SD** (Apple): Cross-device parallelism (GPU + NPU)

## Resources

- **Code**: [EAGLE GitHub](https://github.com/SafeAILab/EAGLE)
- **Papers**: [Speculative Decoding Papers](https://github.com/hemingkx/SpeculativeDecodingPapers)

## Product Ideas

1. **Low-Latency Chat** - Perceived instant responses
2. **Streaming Code Completion** - IDE integration where latency matters
3. **Real-Time Translation** - Live conversation translation
