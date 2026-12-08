# Deep Learning Age Estimation & Dataset Bias Analysis

MSc Computer Science (Data Science) research project, TU Dublin, 2025 — Arya Milind Gothankar.

## Overview

Exploratory facial age regression and age-group classification using PyTorch. The project compares custom CNN architectures, variable convolution kernels, batch normalisation, autoencoder representations and ResNet-18 transfer learning. Additional experiments investigate the effect of dataset composition on age prediction using balanced and female-only training subsets.

## Workflow

```mermaid
flowchart LR
 A[Age-labelled images] --> B[Preprocessing and splitting]
 B --> C[Custom CNN]
 B --> D[Autoencoder transfer]
 B --> E[ResNet-18]
 C --> F[Age regression or classification]
 D --> F
 E --> F
 F --> G[Evaluation and bias experiments]
```

## Historical results

| Experiment | Recorded metric |
|---|---:|
| CNN regression | MAE 10.21 years |
| CNN classification | 65.85% test accuracy |
| CNN with batch normalisation | 63.19% test accuracy |
| Balanced CNN | 53.85% recorded test accuracy |
| Biased CNN | 50.58% recorded test accuracy |
| Later kernel experiment | 61.67% recorded test accuracy |

See [results](results/experimental_results.csv) for provenance and additional runs. These are transcribed historical outputs, not independently reproduced benchmarks. Different splits and label mappings limit comparisons.

## Notebooks

1. [CNN experiments](notebooks/01_cnn_age_estimation.ipynb): regression, classification and architectural variations.
2. [Transfer learning](notebooks/02_transfer_learning.ipynb): autoencoder and ResNet-18 experiments.
3. [Dataset bias](notebooks/03_dataset_bias_analysis.ipynb): estimated gender labels, dataset balancing and comparative evaluation.
4. [Demonstration](notebooks/04_model_demonstration.ipynb): historical Colab inference examples; private download IDs replaced.

## Setup

From the repository root, create a Python environment (Python 3.10 suggested):

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
jupyter notebook
```

Dependencies are inferred from imports and are not version locked or installation tested. DeepFace may require additional compatible TensorFlow/Keras dependencies. Obtain authorised data separately (see [data](data/README.md)), configure paths relative to the repository root and use trusted matching checkpoints (see [models](models/README.md)). Jupyter may start kernels in the notebook directory; set the working directory to the repository root before executing. The Colab demo requires its own environment and authorised local files or replacement download IDs. Review cells individually: these are historical experiments, not a validated run-all pipeline.

## Limitations and responsible use

- Age-group mappings and evaluation splits vary across experiments; results are not all directly comparable.
- Some transfer learning runs perform poorly; overfitting is visible in historical logs.
- Full-dataset evaluations can overlap training data and must not be interpreted as held-out accuracy.
- Gender labels inferred by DeepFace are noisy proxies, not verified demographic attributes. Aggregate accuracy does not establish fairness across groups.
- Facial images, private Drive IDs, model weights and notebook outputs are excluded. Results are retained separately as text metrics.
- Original notebooks may contain incomplete or failing experimental cells and checkpoint overwrites. No training or inference was rerun for this release.
- Research demonstration only; not suitable for age verification, access control or consequential decisions.

## Release status

Archived research implementation, prepared for portfolio review. No dataset or model redistribution rights are asserted. Review institutional and third-party rights before making the repository public.
