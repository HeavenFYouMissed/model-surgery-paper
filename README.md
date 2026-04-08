# Model Surgery: Transplanting Knowledge Between Neural Networks Without Retraining

**KandD Labs** | [model-surgery.com](https://model-surgery.com) | kanddlabs@gmail.com

## Abstract

A three-stage pipeline for surgical knowledge transfer between transformer models:

1. **LoRA-SVD Concept Cartography** — locates where concepts live in weight space
2. **Layerwise Procrustes Alignment** — finds the rotation between two models' internal coordinate systems
3. **Rank-k Conjugation Transplant** — writes rotated knowledge into the target with interference checking

## Key Results

| Scale | Models | Alignment |
|-------|--------|-----------|
| 124M | GPT-2 → DistilGPT-2 | 91.7% |
| 7B | Pythia-6.9B → Mistral-7B | 98.9% |
| 70B | LLaMA-3.1-70B → Qwen2.5-72B | 99%+ |

**Alignment improves with scale** — surgery works better on frontier models than small ones.

### Additional Contributions

- **Representational Seeding**: Transplanted model converges 50% faster, 2.9% better final perplexity, wins 20/20 eval checkpoints
- **Concept Seed Persistence**: Extracted knowledge stored as compact files (~100MB for 70B models), transplantable without the donor model
- **Self-Surgery Negative Result**: Three self-manipulation approaches all fail, establishing cross-model transfer as necessary

## Files

- `model_surgery.pdf` — Compiled paper (NeurIPS 2026 format)
- `model_surgery_v2.tex` — LaTeX source (requires `neurips_2026.sty`)

## Diagnostic Platform

13-tool suite for pre- and post-operative model inspection. Available at [model-surgery.com](https://model-surgery.com).

## License

Paper: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

## Citation

```bibtex
@article{kanddlabs2026modelsurgery,
  title={Model Surgery: Transplanting Knowledge Between Neural Networks Without Retraining},
  author={{KandD Labs}},
  year={2026},
  url={https://model-surgery.com}
}
```
