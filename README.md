# Efficient ML Research: The "Less is More" Paradigm

A curated collection of ML breakthroughs where small, efficient models beat larger ones through clever techniques.

## Why This Matters

2025 marks a paradigm shift: **efficiency beats scale**. MIT Technology Review named small language models a [Top 10 Breakthrough Technology](https://www.technologyreview.com/2025/01/03/1108800/small-language-models-ai-breakthrough-technologies-2025/).

The key insight: **Small models + smart techniques can match or beat models 10-100x larger.**

## Breakthroughs Covered

| Technique | Core Idea | Gain |
|-----------|-----------|------|
| [BitNet](papers/bitnet.md) | 1-bit weights | 100B model on CPU |
| [Mamba/SSMs](papers/mamba.md) | Linear-time attention | Million-token context |
| [Mixture of Experts](papers/moe.md) | Sparse activation | 10x faster inference |
| [Test-Time Compute](papers/test-time-compute.md) | Think longer at inference | Small model beats 14x larger |
| [Speculative Decoding](papers/speculative-decoding.md) | Draft + verify | 2-3x faster, same quality |
| [SmolVLM](papers/smolvlm.md) | Tiny vision-language | 256M beats 80B |
| [On-Device RAG](papers/on-device-rag.md) | Local retrieval | Private knowledge bases |
| [Knowledge Distillation](papers/distillation.md) | Compress models | 90% smaller, 97% quality |

## Quick Links

### Papers
- [TRM: Less is More](https://arxiv.org/abs/2510.04871) - Tiny recursive models for reasoning
- [BitNet b1.58](https://arxiv.org/abs/2504.12285) - 1-bit LLMs
- [Mamba](https://arxiv.org/abs/2312.00752) - State space models
- [Test-Time Compute Scaling](https://arxiv.org/abs/2408.03314) - Inference-time reasoning

### Models (HuggingFace)
- [BitNet b1.58 2B4T](https://huggingface.co/microsoft/bitnet-b1.58-2B-4T)
- [SmolVLM-256M](https://huggingface.co/HuggingFaceTB/SmolVLM-256M-Instruct)
- [Mixtral-8x7B](https://huggingface.co/mistralai/Mixtral-8x7B-v0.1)

### Code
- [bitnet.cpp](https://github.com/microsoft/BitNet) - Run 1-bit LLMs on CPU
- [Mamba](https://github.com/state-spaces/mamba) - State space models
- [EAGLE](https://github.com/SafeAILab/EAGLE) - Speculative decoding
- [LightRAG](https://github.com/HKUDS/LightRAG) - Fast retrieval-augmented generation

## Product Opportunities

See [RESEARCH_BREAKTHROUGHS.md](RESEARCH_BREAKTHROUGHS.md) for detailed analysis of how each breakthrough could be turned into apps/services.

### Quickest to Build
1. **"Think Harder" API** - Charge for inference compute, not model size
2. **Local AI Chat** - BitNet model running entirely offline
3. **Private Knowledge Base** - On-device RAG for enterprise

### Highest Impact
1. **Green AI API** - Sustainable inference at 1/10th the cost
2. **Long Document Intelligence** - Mamba-based legal/research tools
3. **Edge Vision Apps** - SmolVLM on mobile devices

## Related Projects

- [trm-experiments](https://github.com/pika11/trm-experiments) - Working TRM implementation with examples

## Contributing

Found a paper or technique that fits the "less is more" theme? Open a PR!

## License

MIT
