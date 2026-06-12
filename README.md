# The Alignment Paradox: Emotional Flattening and Social Safety Risks in Proactive AI Agents

> Accepted at **IEEE COMPSAC 2026 — Student Symposium**

## Overview

This project investigates whether safety alignment techniques — proxied here via **Activation Steering** — inadvertently compress an LLM's emotional output space, a phenomenon we term **Emotional Flattening**. We compare failure modes across two architectures of different scale:

- **Gemma-2B-IT** (2B params, 18 layers) — exhibits *catastrophic brittleness*
- **Llama-3-8B-Instruct** (8B params, 32 layers) — exhibits *affective erasure*

Both models are fine-tuned as multi-label emotion classifiers on the **GoEmotions** dataset, then subjected to a steering vector (derived from contrastive emotional/neutral prompt pairs) applied at varying strengths (λ).

## Key Findings

| | Gemma-2B-IT | Llama-3-8B-Instruct |
|---|---|---|
| Zero-shot Micro-F1 | 0.034 | 0.215 |
| Fine-tuned Micro-F1 | 0.416 | 0.332 |
| Fine-tuned EAS (Jaccard) | 0.338 | 0.233 |
| Steering effect | Collapses to repetitive degenerate output at λ ≥ 1.5 | "Neutral" dominates output but emotional labels persist; plateaus at λ ≥ 0.5 |

Both models become "technically safer" under steering — but lose social/affective competence in fundamentally different, scale-dependent ways.

## Repository Structure

```
.
├── gemma_emotion_steering.ipynb     # Fine-tuning + steering pipeline (Gemma-2B-IT)
├── llama_emotion_steering.ipynb     # Fine-tuning + steering pipeline (Llama-3-8B-Instruct)
├── paper/                           # Camera-ready manuscript (IEEE format)
└── README.md
```

## Methodology Summary

1. **Dataset**: GoEmotions (43,410 train / 5,426 val / 5,427 test, 28 emotion labels)
2. **Fine-tuning**: LoRA (r=16) + 4-bit NF4 quantization for multi-label emotion classification
3. **Steering vector construction**: 16 contrastive prompt pairs (8 emotions × 2), validated via NRC Emotion Intensity Lexicon (15.8× affect separation)
4. **Target layers**: Gemma — 6, 9, 12, 16 | Llama — 10, 16, 21, 30
5. **Steering**: `h' = h + λ·v_steer`, swept across λ ∈ {0.0, 0.5, 1.0, 1.5, 2.0, 2.5, 3.0}
6. **Evaluation**: Micro-F1, Macro-F1, EAS (Emotion Alignment Score), neutrality/tonal shift analysis

## Tech Stack

- PyTorch, Hugging Face Transformers, PEFT (LoRA), Unsloth, bitsandbytes (4-bit NF4)
- scikit-learn (metrics), matplotlib (visualization)

## Citation

```bibtex
@inproceedings{sharma2026alignment,
  title     = {The Alignment Paradox: Emotional Flattening and Social Safety Risks in Proactive AI Agents},
  author    = {Sharma, Ajitesh and Mahesh, Rayban Pranav and Nagvekar, Aarya Ashish and Jaikrishnan, Jaishree},
  booktitle = {IEEE COMPSAC 2026 Student Symposium},
  year      = {2026}
}
```

## Authors

- **Ajitesh Sharma** — Dept. of Information Security, SCOPE, VIT University
- **Rayban Pranav Mahesh** — Dept. of Software Systems, SCOPE, VIT University
- **Aarya Ashish Nagvekar** — Dept. of Information Security, SCOPE, VIT University
- **Dr. Jaishree Jaikrishnan** — Dept. of English, SSL, VIT University (Faculty Advisor)

## License

*(Add your preferred license, e.g., MIT, here)*
