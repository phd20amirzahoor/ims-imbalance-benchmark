# Class Imbalance Treatment for Bearing Degradation Classification under Chronology-Preserving Validation and Automatic Onset Detection: A NASA IMS Benchmark

Code, labels, split definitions and results for the paper:

> A. Zahoor, A. R. Bhatti, M. Farhan and R. Liaqat, "Class Imbalance Treatment for Bearing Degradation Classification under Chronology-Preserving Validation and Automatic Onset Detection: A NASA IMS Benchmark," submitted, 2026.

Corresponding author: Abdul Rauf Bhatti (bhatti_abdulrauf@gcuf.edu.pk), Department of Electrical Engineering and Technology, Government College University Faisalabad, Pakistan.

Download Link to NASA IMS Dataset: https://data.nasa.gov/dataset/ims-bearings/resource/7adad32f-5984-4a38-b1e3-e0dd2e462dc8
## Overview

The study evaluates whether class-imbalance treatment improves record-level pre-onset versus post-onset classification of the first NASA IMS run-to-failure bearing experiment once temporal leakage and onset uncertainty are controlled.

- **Onset:** one-sided CUSUM on a max-channel RMS health indicator (primary onset at record 1193), compared with three-sigma, PELT and Pettitt detectors, a 210-setting parameter sweep and per-bearing detection.
- **Labels:** nine alternative boundaries (1000-1700) for the sensitivity analysis.
- **Validation:** stratified random 80/20, forward 80/20, six-block chronological (primary) and forward chaining after the onset; per-channel leave-one-bearing-out.
- **Classifiers:** logistic regression, KNN, decision tree, random forest, Extra Trees, AdaBoost, ridge classifier, SVM (RBF) and SVM (polynomial), with identical features, 6-configuration grids, 3-fold chronological inner CV and seeds.
- **Imbalance conditions:** none, RUS, ROS, SMOTE, class weights, decision-threshold adjustment and BalancedRF.
- **Metrics:** accuracy, balanced accuracy, precision, recall, F1, MCC and PR-AUC, with seed and block-bootstrap confidence intervals, paired block-bootstrap tests with Holm correction and Wilcoxon tests.

## Repository structure

```
ims-imbalance-benchmark/
├── README.md
├── LICENSE
├── CITATION.cff
├── requirements.txt
├── .gitignore
├── config.py                  # paths, seeds, grids, boundaries, CUSUM settings
├── 01_extract_features.py     # 128 engineered features (+ raw-PCA input) from the IMS files
├── 02_onset_detection.py      # CUSUM onset, alternative detectors, sweep, per-bearing onsets
├── 03_experiments.py          # experiments E1-E6 (checkpointed in cache/exp)
├── 04_report.py               # rebuilds every table and figure in results/
├── export_labels_splits.py    # writes the label tables and chronological block indices to splits/
├── IMS_results.ipynb          # displays all results; can rerun the pipeline
├── data/
│   └── README.md              # how to download the IMS data (not included in this repository)
├── splits/                    # labels for every boundary and the six chronological blocks
└── results/
    ├── tables/                # CSV files behind every table in the paper
    └── figures/               # PNG files behind every figure in the paper
```

## Data

The raw NASA IMS bearing data are **not** redistributed here. Download them as described in [`data/README.md`](data/README.md) and set the path to the `1st_test` folder in `config.py`.

## Installation

Python 3.12 was used.

```bash
git clone https://github.com/<user>/ims-imbalance-benchmark.git
cd ims-imbalance-benchmark
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

## Reproducing the results

```bash
python 01_extract_features.py run1      # about 3 min; peak memory about 1.5 GB
python 02_onset_detection.py run1       # about 10 s
for e in E1 E5 E4 E6 E3 E2b E2a; do python 03_experiments.py $e --budget=100000; done   # about 1 h on one CPU core
python 04_report.py                     # about 2 min; writes results/tables and results/figures
python export_labels_splits.py          # writes splits/
```

`03_experiments.py` saves checkpoints in `cache/exp`, so an interrupted run can be resumed. Alternatively, open `IMS_results.ipynb`, set the `RUN_*` flags to `True` and run all cells. With all flags set to `False`, the notebook only displays the stored results.

## Experiments

| ID  | Experiment | Paper section |
|-----|------------|---------------|
| Onset | Automatic onset detection and label uncertainty | 2.4, 3.1 |
| E1  | Nine classifiers × seven imbalance conditions, six-block chronological validation | 3.3, 3.4 |
| E2a / E2b | Representations, PCA, time/frequency and bearing ablations | 3.6 |
| E3  | Sensitivity to the onset boundary (1000-1700) | 3.5 |
| E4  | Forward chaining after the onset | 3.7 |
| E5  | Validation protocols (random, forward, blocked) | 3.2 |
| E6  | Per-channel localisation and leave-one-bearing-out | 3.8 |
| Cost | Runtime and memory | 3.9 |

## Paper tables and figures

| Paper | File in `results/` |
|-------|--------------------|
| Table 2 | `tables/onset_methods_run1.csv`, `tables/onset_primary_run1.csv` |
| Table 3 | `tables/T7b_E3_class_composition_and_label_changes.csv` |
| Table 4 | `tables/T6b_E5_protocol_comparison_mean_over_classifiers.csv` |
| Table 5 | `tables/T2b_E1_mcc_matrix.csv` |
| Table 6 | `tables/T2_E1_all_metrics_ci.csv` |
| Table 7 | `tables/T4_E1_paired_significance_vs_none.csv` |
| Table 8 | `tables/T5_E1_wilcoxon_across_classifiers.csv` |
| Table 9 | `tables/T7c_E3_boundary_mean_over_classifiers.csv` |
| Table 10 | `tables/T8b_E2_representation_mean_over_classifiers.csv` |
| Table 11 | `tables/T9_E4_forward_chaining_recall.csv` |
| Table 12 | `tables/T10b_E6_localisation_mean_over_classifiers.csv` |
| Table 13 | `tables/T11_cost_E1_by_method.csv`, `tables/T11b_cost_E1_per_model.csv`, `tables/cost_extraction_run1.csv` |
| Figure 3 | `figures/fig_onset_run1.png` |
| Figure 4 | `figures/fig_onset_sweep_run1.png` |
| Figure 5 | `figures/fig_E5_leakage_protocols.png` |
| Figure 6 | `figures/fig_E1_pr_curves.png` |
| Figure 7 | `figures/fig_E1_metrics_by_method_ci.png` |
| Figure 8 | `figures/fig_E3_boundary_sensitivity.png` |
| Figure 9 | `figures/fig_E4_forward_chaining.png` |

Additional outputs: `T2c_E1_bacc_matrix.csv`, `T2d_E1_prauc_matrix.csv`, `T3_E1_confusion_matrices.csv`, `onset_per_bearing_run1.csv`, `fig_E1_mcc_heatmap.png`, `fig_E1_confusion_none.png`, `fig_E1_confusion_rus.png`, `fig_E2_representations.png` and `fig_E6_localisation.png`.

## Labels and splits

`splits/` contains:

- `labels_all_boundaries.csv`: one row per record (index and file timestamp) with a 0/1 label for every boundary (1000, 1100, 1193, 1300, 1400, 1435, 1500, 1552, 1700). Label 1 (post-onset) is assigned to records with index ≥ boundary.
- `blocks_six_fold.csv`: the chronological block (0-5) of every record used by the primary six-block protocol.

## Seeds

Five seeds were used in the main experiments and three in the boundary analysis. The values are listed in `config.py`.

## License

The code is released under the MIT License (see `LICENSE`). The NASA IMS data are subject to the terms of their original source.

## Citation

If you use this code, please cite the paper (see `CITATION.cff`) and the IMS dataset:

> J. Lee, H. Qiu, G. Yu, J. Lin and Rexnord Technical Services, "IMS bearing dataset," University of Cincinnati Intelligent Maintenance Systems Center, NASA Prognostics Data Repository, 2007.
