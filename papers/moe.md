# Mixture of Experts (MoE)

## Overview

MoE models only activate a small subset of parameters per token, decoupling model capacity from inference cost.

## Key Results

| Metric | MoE | Dense Model |
|--------|-----|-------------|
| Active Params | 10-20% | 100% |
| Inference Speed | 10x faster | Baseline |
| Token Cost | 1/10th | Baseline |
| Total Capacity | Trillions possible | Limited by compute |

## How It Works

- **Experts**: Multiple specialized sub-networks
- **Router**: Learns which experts to activate per input
- **Sparse Activation**: Only 2-8 experts active per token (out of 64+)
- **Conditional Compute**: Hard problems use more experts

## Key Models

- **Mixtral 8x7B**: 8 experts, 2 active, performs like 40B dense
- **DeepSeek MoE**: Cost-effective reasoning
- **Grok**: xAI's MoE architecture

## Resources

- **Model**: [Mixtral-8x7B](https://huggingface.co/mistralai/Mixtral-8x7B-v0.1)
- **Survey**: [MoE in LLMs](https://arxiv.org/abs/2507.11181)

## Product Ideas

1. **Smart Router API** - Route queries to specialized experts
2. **Multi-Tenant Platform** - Shared base, per-customer experts
3. **Domain-Specific Routing** - Math expert, code expert, writing expert
