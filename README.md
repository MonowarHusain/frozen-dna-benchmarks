# Frozen DNA Benchmarks: Genomic Foundation Models vs. Classical *k*-mer Representations

[![Open Phase 1 in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MonowarHusain/frozen-dna-benchmarks/blob/main/notebooks/01_classical_baseline_course_phase.ipynb)
[![Open Phase 2 in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MonowarHusain/frozen-dna-benchmarks/blob/main/notebooks/02_foundation_model_ablation_phase2.ipynb)

Comparative benchmark evaluating **frozen genomic foundation model embeddings** (`InstaDeepAI/nucleotide-transformer-v2-50m-multi-species`) against **classical *k*-mer TF-IDF representations**, **Levenshtein edit-distance clustering**, and **early/late feature fusion** across multi-class gene family and promoter sequence classification tasks.

---

## Key Findings

### Phase 1: Classical Syntactic Clustering & Supervised Baselines (Dataset A)
- **Unsupervised Clustering:**
  - *k*-mer TF-IDF clustering (`K-Means`: ARI `0.0749`, `GMM`: ARI `0.0508`, `Agglomerative Ward`: ARI `0.0428`) — see [clustering_robustness_check.csv](results/metrics/clustering_robustness_check.csv).
  - **UMAP Topological Manifold on $O(N^2)$ Levenshtein Distances:** ARI `0.3484` ($p < 0.0010$ over 1,000 random label permutations).
- **Supervised Classification (4-mer TF-IDF + Neural Sequence Baselines):**
  - `LightGBM`: **83.72%** accuracy (top classical model)
  - `Voting Ensemble (SVM + RF + XGB)`: **83.08%** accuracy
  - `HistGradientBoosting`: **82.82%** accuracy
  - `Stacked Ensemble`: **82.81%** accuracy
  - `XGBoost`: **80.75%** accuracy | `CatBoost`: **80.72%** accuracy | `SVM`: **80.21%** accuracy
  - `Extra Trees`: **79.34%** accuracy | `Random Forest`: **77.26%** accuracy
  - `Deep MLP`: **74.05%** accuracy | `Hybrid CNN-LSTM`: **66.67%–68.71%** accuracy

### Phase 2: Frozen Foundation Model Ablation & Fusion (Datasets A & B)
Comparing LightGBM classifiers trained on frozen 512-dim Nucleotide Transformer embeddings (**Semantic Only**), 4-mer TF-IDF features (**Syntactic Only**), and **Early / Late Fusion**:

| Configuration | Dataset A (Gene Families, 8,325 seqs) | Dataset B (`human_nontata_promoters`, 4,000 seqs) |
| :--- | :---: | :---: |
| **Semantic Only** (Frozen NT-v2-50m) | 47.03% (49.01% initial run) | 60.50% (F1: 0.5861 tuned) |
| **Early Fusion** (NT + TF-IDF concat) | 82.04% | — |
| **Late Fusion** (Probability ensemble) | 82.10%–82.22% | F1: 0.8439 (Acc: 84.38% tuned) |
| **Syntactic Only** (4-mer TF-IDF) | **84.62%** (F1: 0.8462) | **84.50%** (83.38% initial) |

---

## Repository Structure

```text
frozen-dna-benchmarks/
├── README.md
├── LICENSE
├── requirements.txt
├── .gitignore
├── notebooks/                                   # Primary research notebooks
│   ├── 01_classical_baseline_course_phase.ipynb # Phase 1: Levenshtein, UMAP, k-mer NLP & 22 ML/DL baselines
│   ├── 02_foundation_model_ablation_phase.ipynb # Phase 2 (initial): NT-v2-50m embeddings & ablation
│   └── 02_foundation_model_ablation_phase2.ipynb# Phase 2 (complete): Dataset A & B grid-search & fusion
├── data/                                        # Datasets & precomputed arrays (see data/README.md)
│   ├── README.md
│   ├── raw/
│   │   └── test.csv                             # Dataset A: 8,326 NCBI gene sequences
│   └── processed/
│       ├── hybrid_labels.npy                    # Filtered labels (8,325 sequences, 9 classes)
│       ├── nucleotide_transformer_embeddings.npy# Frozen NT-v2-50m embeddings (8,325 x 512, float32)
│       └── levenshtein_distance_matrix.npy      # Local only (554.6 MB, gitignored; 8,326 x 8,326)
├── results/
│   ├── metrics/
│   │   ├── clustering_robustness_check.csv      # K-Means vs. GMM vs. Agglomerative ARI summary
│   │   └── genomic_analysis_results.csv         # 7,299-sequence QC clustering & UMAP coordinates
│   └── figures/
│       ├── classical_baselines/                 # Phase 1 plots, confusion matrices, ROC, UMAP (21 PNGs)
│       └── foundation_ablation/                 # Phase 2 comparison charts & confusion matrices (5 PNGs)
└── archive/                                     # Legacy platform variants, snapshots, and early stubs
    ├── dna_clustering_architecture.py
    ├── colab/                                   # Early Colab notebooks
    ├── kaggle/                                  # Early Kaggle RAPIDS GPU notebook
    ├── embeddings/                              # Earlier May 18 NT embedding snapshot
    └── snapshots/                               # Intermediate notebook snapshots
```

---

## Setup & Reproduction

1. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```
   > **Note:** Phase 1 UMAP manifold experiments optionally use RAPIDS (`cudf` / `cuml`) on CUDA GPUs, and Phase 2 embedding extraction uses `InstaDeepAI/nucleotide-transformer-v2-50m-multi-species` via Hugging Face `transformers` on GPU.

2. **Dataset & Cached Artifacts:**
   See [data/README.md](data/README.md) for dataset sources, shapes, and instructions for the gitignored 554.6 MB `levenshtein_distance_matrix.npy`.

3. **Run Notebooks:**
   - Start with [notebooks/01_classical_baseline_course_phase.ipynb](notebooks/01_classical_baseline_course_phase.ipynb) for classical syntactic clustering, UMAP manifold discovery, and supervised *k*-mer / neural baselines.
   - Continue with [notebooks/02_foundation_model_ablation_phase2.ipynb](notebooks/02_foundation_model_ablation_phase2.ipynb) for frozen Nucleotide Transformer embeddings, early/late fusion, and Dataset B (`genomic-benchmarks`) evaluation.
