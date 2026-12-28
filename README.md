# UricProfileNet

**Proposed Title:** *UricProfileNet: A Cluster-Guided Mixture-of-Experts Neural Network for Personalised Hyperuricemia Profiling and Gout Classification*

**Course:** Health Care Analytics (`CSV0653J`)  
**Status:** Project scaffolding initialized — awaiting cohort confirmation and dataset acquisition (no data downloaded yet).

> **Academic Scope Notice:** This project is an academic research prototype built on cross-sectional public-use survey data (NHANES 2007–2018). Because `MCQ160N` records whether a participant was *previously told* they had gout, this system **cannot** predict future disease incidence, diagnose gout, or prescribe treatment.

## Planned Modeling Lineup
- **Unsupervised Phenotyping (3 Algorithms):** K-Means, Hierarchical Clustering (Ward), Gaussian Mixture Model (GMM — soft membership).
- **Supervised Classification (6 Models):**
  1. Logistic Regression (baseline)
  2. Random Forest (classical ensemble)
  3. XGBoost (gradient-boosted tabular baseline)
  4. Artificial Neural Network / MLP (PyTorch baseline)
  5. Standard Mixture of Experts (`Standard MoE`, ablation baseline)
  6. **UricProfileNet** (proposed Cluster-Guided MoE with alignment + load-balancing loss)

## Folder Structure
```text
UricProfileNet/
├── configs/config.yaml        # Reproducible paths, CV folds, and model settings
├── data/
│   ├── raw/                   # NHANES 2007–2018 .XPT files (gitignored)
│   ├── interim/               # Merged/harmonized intermediate tables
│   └── processed/             # Modeling-ready cohorts
├── notebooks/                 # Step-by-step EDA, clustering, and experiments
├── src/
│   ├── data/                  # Data download/loading, merging, preprocessing
│   ├── clustering/            # K-Means, Hierarchical, and GMM profiling
│   ├── models/                # Baselines, Standard MoE, and UricProfileNet
│   ├── evaluation/            # Metrics, calibration, stats tests, ablations
│   └── explainability/        # SHAP & expert routing analysis
├── app/                       # Streamlit interactive dashboard
├── outputs/
│   ├── figures/               # Charts and plots for report/paper
│   ├── tables/                # Result comparison tables
│   ├── models/                # Saved checkpoints and scalers (gitignored)
│   └── metrics/               # Fold-level evaluation metrics
├── docs/
│   ├── literature/            # Literature review notes & references
│   ├── report/                # Course project report
│   ├── paper/                 # IEEE-format research paper
│   └── presentation/          # Slides & viva preparation
├── requirements.txt
└── .gitignore
```

## Local Setup (VS Code, CPU Ready)
1. Open this folder in VS Code (`File -> Open Folder...`).
2. Press `Ctrl+Shift+P` → **Python: Select Interpreter** → select **Python 3.14.5** (`...\Programs\Python\Python314\python.exe`).
3. Dependencies are already installed locally (listed in `requirements.txt` for reproducibility / Google Colab).

## Dataset Policy
This project uses public-use **NHANES 2007–2018** data published by CDC/NCHS. Usage must comply with the **NCHS Data User Agreement** (statistical reporting/analysis only, strictly no re-identification attempts, and proper citation of each 2-year cycle).
