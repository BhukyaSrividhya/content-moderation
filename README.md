#ShieldSG: Adversarially Robust Toxicity Detection using BERT

**Attention-Head Suppression Framework for Robust Toxicity Moderation under Adversarial Attacks**

[![Python](https://img.shields.io/badge/Python-3.10+-blue)](#)
[![PyTorch](https://img.shields.io/badge/PyTorch-2.x-orange)](#)
[![HuggingFace](https://img.shields.io/badge/🤗-Transformers-yellow)](#)
[![Adversarial Accuracy](https://img.shields.io/badge/Adversarial%20Acc-89.4%25-brightgreen)](#)
[![License: MIT](https://img.shields.io/badge/License-MIT-lightgrey)](#)

ShieldSG is a BERT-based toxicity detection framework designed to improve the robustness of transformer models against adversarial text attacks. The project combines attention-head interpretability, selective head suppression, adversarial training, and game-theoretic optimization to build a reliable and efficient content moderation system.

---

## 🚀 Features

The framework begins with a fine-tuned BERT model for toxic comment classification, then goes a layer deeper by performing attention-head analysis to identify which transformer heads are vulnerable to attack and which are crucial for correct classification. Semantic adversarial attacks are generated using TextAttack to evaluate how robust the model actually is under realistic conditions, and selective attention-head suppression is applied to improve that robustness without sacrificing accuracy.

To decide the optimal defense strategy rather than guessing, the project introduces a game-theoretic attacker–defender framework that models the interaction as a sequential game. Robustness is further strengthened through adversarial training, dynamic re-suppression, and randomized inference, giving the final model layered defenses rather than a single fix.

---


## 🔬 Research Highlights

Using interpretability techniques, the project identifies which attention heads are vulnerable to adversarial manipulation versus which are essential for accurate classification. It then optimizes transformer defenses through a Stackelberg game-theoretic framework, treating the attacker and defender as strategic players rather than tuning defenses by trial and error. Together, these pieces demonstrate an effective trade-off between model accuracy and adversarial robustness — improving one without meaningfully sacrificing the other.

---

## 📄 Research

This project is based on our research paper, *"ShieldSG: A Game-Theoretic Framework for Adversarially Robust Transformer-Based Toxicity Detection,"* which investigates interpretable and robust transformer defenses against semantic adversarial attacks for content moderation systems.

---

## Features

- 🔍 **Attention-head interpretability** — activation-patching analysis across all 144 heads of BERT-base
- ⚔️ **Adversarial attack suite** — PGD (embedding-space) and BERT-Attack (semantic word-substitution)
- 🛡️ **Selective suppression defense** — disables only vulnerable heads, preserving clean accuracy
- 🎮 **Game-theoretic optimization** — Stackelberg equilibrium solver to find the provably optimal suppression strategy
- 🔄 **Adaptive attacker-defender simulation** — stress-tests defenses over 20 rounds of adaptive attacks
- 🧪 **Adversarial fine-tuning + randomized inference** — final hardening stage for deployment-ready robustness

---
## Installation

```bash
git clone https://github.com/<your-username>/ShieldSG.git
cd ShieldSG

python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

pip install -r requirements.txt
```

**Requirements**
- Python 3.10+
- PyTorch 2.x
- transformers >= 5.2.0
- GPU recommended (developed/tested on NVIDIA Tesla P100, 16GB VRAM)

---

## Usage

Run the pipeline phase by phase, or end-to-end.

```bash
# 1. Prepare data (Jigsaw + ToxiGen, stratified 70/15/15 split)
python data/prepare_datasets.py

# 2. Train baseline BERT classifier
python baseline/train.py --model bert-base-uncased --epochs 3

# 3. Attention-head importance mapping (activation patching)
python interpretability/head_importance.py --checkpoint baseline/best_model.pt

# 4. Generate adversarial attacks
python attacks/run_attacks.py --method bert-attack --n_samples 1000
python attacks/run_attacks.py --method pgd --n_samples 1000

# 5. Detect vulnerable heads + run suppression sweep
python suppression/vulnerability_scan.py
python suppression/suppression_sweep.py --heads 1 3 5 10 15 20 30

# 6. Solve for the game-theoretic equilibrium defense
python game_theory/solve_equilibrium.py

# 7. Adversarial fine-tuning + final hardening
python hardening/adversarial_finetune.py --alpha 0.5
python hardening/final_eval.py
```
Each script writes outputs (checkpoints, plots, metrics) to `outputs/<phase_name>/`.

---
## Datasets

| Dataset | Size | Role |
|---|---|---|
| [Jigsaw Toxic Comment Classification](https://www.kaggle.com/c/jigsaw-toxic-comment-classification-challenge) | ~160,000 | Primary training/eval (in-domain) |
| [ToxiGen](https://arxiv.org/abs/2203.09509) | 9,900 | Out-of-domain robustness evaluation |

Datasets are not included in this repo — download links are in `data/README.md`.

---

## Methodology

1. Train a baseline BERT toxicity classifier
2. Map every attention head's contribution to clean classification (activation patching)
3. Generate adversarial examples (PGD + BERT-Attack) and identify which heads attackers exploit
4. Sweep suppression configurations (1 → 30 heads) to find the empirical robustness/accuracy trade-off
5. Model the attacker-defender interaction as a Stackelberg game to solve for the equilibrium suppression strategy
6. Stress-test with 20 rounds of adaptive attacks, then harden via adversarial fine-tuning + randomized inference

Full details, equations, and ablations are in the paper.

---
## 🛠️ Tech Stack
The project is built in Python using PyTorch and Hugging Face Transformers as the core deep learning stack, with BERT as the base model. TextAttack is used for adversarial attack generation, Scikit-learn supports the interpretability and probing analysis, and all training was carried out on Kaggle GPU infrastructure.

## Results

| Metric | Baseline | ShieldSG (Defended) |
|---|---|---|
| Clean accuracy (Jigsaw) | 96.76% | 95.1% |
| Adversarial accuracy | 0.0% | **89.4%** |
| Cross-domain F1 (ToxiGen) | 0.1768 | — |
| Inference latency | 0.0164s | 0.0095s (**−41.8%**) |


---
## Team
Department of Computer Science and Engineering, VNIT Nagpur
Anshul Agarwal · **Srividhya Bhukya** . Harshitha Sudha · Hasnika Reddy · Kavya Namburi

---

## License

MIT — see [`LICENSE`](./LICENSE).
