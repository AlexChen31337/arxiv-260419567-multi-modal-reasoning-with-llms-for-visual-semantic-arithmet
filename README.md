# Multi-modal Reasoning with LLMs for Visual Semantic Arithmetic

> Unofficial implementation scaffold — arXiv:2604.19567

[![arXiv](https://img.shields.io/badge/arXiv-2604.19567-b31b1b.svg)](https://arxiv.org/abs/2604.19567)
[![Python](https://img.shields.io/badge/python-3.10%2B-blue)]()

## Paper

**Multi-modal Reasoning with LLMs for Visual Semantic Arithmetic**  
Chuou Xu, Liya Ji, Qifeng Chen  
[https://arxiv.org/abs/2604.19567](https://arxiv.org/abs/2604.19567)

### Abstract

Reinforcement learning (RL) as post-training is crucial for enhancing the reasoning
ability of large language models (LLMs) in coding and math. However, their capacity for
visual semantic arithmetic, inferring relationships from images, remains underexplored.
The classic text analogy "king"-"man"+"woman" = "queen" illustrates relational reasoning,
yet replacing text with images of "king" and "man" significantly reduces performance
because it requires commonsense knowledge and the extraction of concise concepts from
irrelevant visual details. This capability is important for service and domestic robotics
in unstructured environments, where robots must infer semantic relationships among
objects, agents, and actions. In a kitchen, recognizing from images that "powder" and
"cake" are related by "is made of" grounds symbolic relations in perception, enabling tool
substitution, task generalization, and improved semantic reasoning. Prior work approaches
semantic arithmetic by decoding image features after vector arithmetic, but suffers from
modality gaps and lacks systematic evaluation. In this paper, we formulate two novel
tasks, two-term subtraction and three-term operations, and construct the Image-Relation-
Pair Dataset (IRPD) for benchmarking. We further propose Semantic Arithmetic Reinforcement
Fine-Tuning (SAri-RFT), which post-trains large vision-language models (LVLMs) using a
verifiable function and Group Relative Policy Optimization (GRPO). Our method achieves
state-of-the-art results on IRPD and the real-world Visual7W-Telling dataset. By equipping
LVLMs with robust cross-modal relational reasoning, this work advances domestic robots'
ability to ground symbolic reasoning in perception, enhancing decision-making, tool
adaptability, and human-robot interaction in complex environments. Datasets and source
code are provided in the supplementary material.

---

## Overview

This repository provides a structured implementation scaffold for the above paper.
The core algorithms are stubbed out — contributions to complete the implementation are welcome.

## Project Structure

```
.
├── main.py              # Entry point (train / eval / infer)
├── requirements.txt     # Python dependencies
├── config.yaml          # Hyperparameter config
├── data/                # Dataset directory (not included)
└── outputs/             # Training outputs
```

## Quick Start

```bash
# Install dependencies
pip install -r requirements.txt

# Train (stub — implement main.py first)
python main.py --mode train --config config.yaml

# Eval
python main.py --mode eval --checkpoint outputs/checkpoints/best.pt
```

## Implementation Status

| Component | Status | Notes |
|-----------|--------|-------|
| Model architecture | 🚧 Stub | See `Model.forward()` in main.py |
| Training loop | 🚧 Stub | See `train()` in main.py |
| Data loading | 🚧 Stub | See `load_data()` in main.py |
| Evaluation | 🚧 Stub | See `Model.evaluate()` in main.py |

## Citation

```bibtex
@article{multi-modal2026,
  title={Multi-modal Reasoning with LLMs for Visual Semantic Arithmetic},
  author={Chuou Xu and Liya Ji and Qifeng Chen},
  journal={arXiv preprint arXiv:2604.19567},
  year={2026}
}
```

## License

MIT
