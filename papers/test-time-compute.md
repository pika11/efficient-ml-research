# Test-Time Compute Scaling

## Overview

Instead of training bigger models, use more compute at inference time. Let models "think longer" on hard problems.

## Key Results

| Approach | Result |
|----------|--------|
| Compute-optimal TTS | 4x more efficient than best-of-N |
| Small + TTS | Beats 14x larger model |
| Quality | Scales with inference budget |

## How It Works

- **Parallel Scaling**: Generate multiple outputs, aggregate best
- **Sequential Scaling**: Chain-of-thought, iterative refinement
- **Hybrid**: Combine both approaches
- **Adaptive**: Harder problems get more compute

This is exactly what **TRM (Tiny Recursion Models)** does - iterate to refine answers.

## Resources

- **Paper**: [Scaling LLM Test-Time Compute](https://arxiv.org/abs/2408.03314)
- **TRM Paper**: [Less is More](https://arxiv.org/abs/2510.04871)
- **Survey**: [Test-Time Scaling Survey](https://testtimescaling.github.io/)

## Product Ideas

1. **"Think Harder" Pricing** - Pay for compute time, not model size
2. **Adaptive Difficulty** - Easy questions instant, hard questions iterate
3. **Visible Reasoning** - Show users the model "thinking"
