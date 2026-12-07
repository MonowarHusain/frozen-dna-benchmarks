# Datasets & Precomputed Artifacts

## 1. Raw Datasets

### Dataset A — NCBI Gene Family Sequences (`data/raw/test.csv`)
- **File:** [test.csv](raw/test.csv) (`3.79 MB`, `8,326` rows)
- **Columns:** `NCBIGeneID`, `Symbol`, `Description`, `GeneType`, `GeneGroupMethod`, `NucleotideSequence`
- **Filtering:**
  - Phase 1 syntactic clustering uses `7,299` QC-filtered sequences (`results/metrics/genomic_analysis_results.csv`).
  - Phase 1/2 supervised & foundation-model benchmarks drop classes with `< 10` samples, yielding **`8,325` sequences across 9 gene families**.
- **External Mirror (Google Drive):** [Dataset Folder](https://drive.google.com/drive/folders/1gqkxXNVLRgzw4QSjD15JqIrS6lRr9EaD)

### Dataset B — Official Genomic Benchmarks (`human_nontata_promoters`)
- Loaded programmatically in `notebooks/02_foundation_model_ablation_phase2.ipynb` via the `genomic-benchmarks` Python package (`4,000`-sequence balanced subset).

---

## 2. Precomputed Arrays (`data/processed/`)

| File | Shape & Dtype | Size | Git Status | Description |
| :--- | :--- | :---: | :---: | :--- |
| `hybrid_labels.npy` | `(8325,)`, `object` | 17 KB | Tracked | Ground-truth `GeneType` labels aligned with the 8,325 filtered sequences |
| `nucleotide_transformer_embeddings.npy` | `(8325, 512)`, `float32` | 17.0 MB | Tracked | Attention-masked mean-pooled embeddings from `InstaDeepAI/nucleotide-transformer-v2-50m-multi-species` (June 4 run) |
| `levenshtein_distance_matrix.npy` | `(8326, 8326)`, `float64` | 554.6 MB | **Gitignored** | Precomputed pairwise $O(N^2)$ Levenshtein edit-distance matrix |

> **Note on `levenshtein_distance_matrix.npy`:** Because GitHub enforces a 100 MB per-file limit, `data/processed/levenshtein_distance_matrix.npy` is excluded via `.gitignore`. Place the downloaded `.npy` file at `data/processed/levenshtein_distance_matrix.npy` locally (or download Dataset A from the Google Drive mirror above). An earlier May 18 snapshot of the NT embeddings is preserved at `archive/embeddings/nucleotide_transformer_embeddings_may18.npy`.
