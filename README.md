# SINAI at HISEMOTIONS 2026

System description for the [HISEMOTIONS 2026](https://github.com/albinasarymsakova/HISEMOTIONS_2026) shared task at IberLEF 2026: multi-label emotion detection in Early Modern Spanish epistolary texts.

## System Overview

Our approach combines three main components:

- **bert_siglo_oro**: a RoBERTa-based model with domain-adaptive pretraining on the *Post Scriptum* corpus of Early Modern Spanish and Portuguese correspondence.
- **Bias-correcting data augmentation**: additional *Post Scriptum* fragments annotated using GPT-OSS-120b via Helmholtz Blablador, with prompts calibrated against the human-annotated development set.
- **Three-phase fine-tuning pipeline**: joint training on noisy and augmented data (Phase 1), refinement on the gold development set with per-class threshold calibration (Phase 2), and retraining on combined data with fixed thresholds (Phase 3).

Two model variants with complementary inductive biases are combined into a final ensemble by probability averaging with per-class thresholds.

**Best result:** Macro-F1 = 0.4529 on the official test set (5th out of 10 teams).

## Repository Structure

```
sinai-hisemotions-2026/
├── model1_hisemotions2026.ipynb   # Model 1: LR 5e-6, 10 epochs, dev repeat x3
├── model2_hisemotions2026.ipynb   # Model 2: LR 3e-6, 12 epochs, dev repeat x5
└── requirements.txt
```

## Requirements

The notebooks are designed to run on **Google Colab** with no additional installations required. All dependencies (PyTorch, Transformers, scikit-learn, pandas, numpy) are pre-installed in the Colab environment.

> **Important:** Do not run `pip install transformers==4.40.0` — it breaks the `bert_siglo_oro` tokenizer. Use Colab's default Transformers version.

## Data

The dataset is available at the official task repository:
https://github.com/albinasarymsakova/HISEMOTIONS_2026

The `bert_siglo_oro` model must be placed at:

```
/content/drive/MyDrive/HISEMOTIONS_2026/bertin/modelo_dapt/bert_siglo_oro
```

## Usage

The notebooks are designed for Google Colab with Google Drive mounted. Open either notebook in Colab, mount your Drive, and run all cells sequentially.

## Models and Additional Data

The `bert_siglo_oro` model and the additionally annotated fragments used in this system are available upon request. Contact the authors at 
cesar.espinr@ug.edu.ec.

## Reference

If you use this code, please cite:

> Espin-Riofrio, C., Montejo-Ráez, A. (2026). SINAI at HISEMOTIONS in IberLEF 2026: Three-Phase Fine-Tuning of a Domain-Adaptive BERT for Historical Emotion Detection. In *Proceedings of IberLEF 2026*, CEUR-WS.org.

## Authors

- César Espin-Riofrio — University of Guayaquil
- Arturo Montejo-Ráez — University of Jaén
