# Data-Driven Unsupervised Characterisation of Alzheimer’s Disease Heterogeneity from Tau PET Likelihood Attribution Maps

Analysis notebooks: PCA of the heatmaps, selection of the clustering configuration, description of the clusters and post hoc clinical analysis.

## Notebooks

| Notebook | What it does | Outputs |
|---|---|---|
| `01_pca.ipynb` | PCA, loading maps of the first 3 components, correlation between PCs and LL_AD - LL_CN | `outputs/01_pca/` |
| `02_grid_search.ipynb` | Grid search over PCA quota, clustering method and k; depth-based ranking (Kendall, Tukey) | `outputs/02_grid_search/` |
| `03_clustering.ipynb` | PC scatter plots, mean maps, LL per cluster, misclassified subjects, SSIM, sensitivity analysis | `outputs/03_clustering/` |
| `04_coassignment.ipynb` | Co-assignment (consensus) matrix, consensus groups and their stability | `outputs/04_coassignment/` |
| `05_clinical_analysis.ipynb` | Clinical, demographic, genetic, plasma and MRI variables across the K-Means clusters (k = 4), at patient level | `outputs/05_clinical_analysis/` |

## Run order

Run the notebooks following their numbers. Each step motivates the choices made in the next one:

1. **`01_pca.ipynb`**: explore the main directions of variation of the heatmaps.
2. **`02_grid_search.ipynb`**: compare the clustering configurations and rank them.
3. **`03_clustering.ipynb`**: analyse the selected configurations (Ward and K-Means, k = 4 and 5, PCA 10%).
4. **`04_coassignment.ipynb`**: check how consistently the maps are grouped together across many configurations.
5. **`05_clinical_analysis.ipynb`**: characterise the final clusters (K-Means, k = 4) with the clinical variables.

No notebook reads the files produced by another one: each loads the data and recomputes what it needs. The order is therefore the logical order of the analysis, and any notebook can also be run on its own, from the first cell to the last.

## Data

The data are **not** included in this folder. The notebooks expect:

```
tau_pet_heatmaps_for_thesis/
├── train/
│   ├── metadata_heatmaps_train.csv
│   ├── AD/arrays/<heatmap_id>.npz
│   └── CN/arrays/<heatmap_id>.npz
├── val/       (same structure)
├── test/      (same structure)
└── data/clinical/                      (only for notebook 05)
    ├── 01_heatmaps_slice_level.csv
    └── 02_subject_phase_level.csv
```

Before running, set `OUTPUT_ROOT` in the data loading cell of **each** notebook to the path of the data folder above. Run the notebooks with this folder (the one containing this README) as working directory, because output paths are relative.

## Setup

The analysis was run with Python 3.14 and these package versions:

```bash
python -m venv .venv
source .venv/bin/activate
pip install numpy==2.5.3 pandas==3.0.6 scipy==1.18.1 scikit-learn==1.9.1 \
            matplotlib==3.11.2 statsmodels==0.15.0 jupyterlab ipykernel
```

Optional: `pip install openpyxl` to let notebook 02 save its ranking as an Excel file (without it, a CSV is saved).

## Notes

- Cluster numbers returned by the algorithms are arbitrary. Clusters are named from their mean LL_AD - LL_CN, from *Strongly CN-like* to *Strongly AD-like*; with k = 5 there is an additional *Left Strongly AD-like* cluster.
- Notebooks 01-04 work on single heatmaps (slices). In notebook 05 each patient and PET phase is assigned to the cluster containing most of their slices.
- Saved outputs are overwritten when a notebook is run again.
