# BitNet: 1-Bit Large Language Models

## Overview

BitNet uses ternary weights (-1, 0, +1) instead of 16/32-bit floats, enabling massive models to run on CPUs.

## Key Results

| Metric | BitNet | Traditional FP16 |
|--------|--------|------------------|
| Memory | 0.4 GB | 2-4.8 GB |
| Speed | 2.3-6.2x faster | Baseline |
| Energy | 55-82% reduction | Baseline |
| Quality | Matches FP16 | Baseline |

A **100B parameter model** can run on a single CPU at human reading speed (5-7 tokens/sec).

## How It Works

- Traditional: weights are 16-bit or 32-bit floating point numbers
- BitNet b1.58: weights are only -1, 0, or +1 (1.58 bits)
- Trained from scratch with quantization (not post-hoc compression)
- Matrix multiplications become simple additions/subtractions

## Resources

- **Paper**: [BitNet b1.58 2B4T Technical Report](https://arxiv.org/abs/2504.12285)
- **Model**: [microsoft/bitnet-b1.58-2B-4T](https://huggingface.co/microsoft/bitnet-b1.58-2B-4T)
- **Code**: [microsoft/BitNet](https://github.com/microsoft/BitNet)

## Product Ideas

1. **Offline AI Assistant** - Runs on laptop/phone without internet
2. **Green AI API** - 10x cheaper, carbon-neutral inference
3. **Edge Deployment** - IoT devices, embedded systems
