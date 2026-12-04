# Rank-Based Reconstruction Analysis of EuroSAT Satellite Images Using SVD

## Overview

This project investigates the effect of retaining different numbers of principal components on the reconstruction of EuroSAT RGB satellite images using Principal Component Analysis (PCA) computed through Singular Value Decomposition (SVD).

The study analyzes reconstruction error, explained variance and differences in reconstruction behavior across land-use categories.

### Research Question

How does the number of retained SVD components (k) affect reconstruction error on EuroSAT RGB images, and does this effect differ across land-use categories?

## Dataset and Experimental Configuration

| Parameter | Description |
|---|---|
| Dataset | EuroSAT RGB |
| Total images | 27,000 |
| Land-use categories | 10 |
| Image dimensions | 64 × 64 × 3 |
| Features per image | 12,288 |
| Training images | 21,600 |
| Testing images | 5,400 |
| Data split | Stratified 80/20 |
| Evaluated ranks | 5, 10, 20, 40, 80, 120 |
| Reference rank | 20 |
| Random seeds | 42–46 |
| Implementation | Python, PyTorch, scikit-learn |
| Computing environment | Kaggle — NVIDIA Tesla T4 |

**Dataset sources:**

- [Official EuroSAT Repository](https://github.com/phelber/EuroSAT)
- [EuroSAT on Kaggle](https://www.kaggle.com/datasets/apollo2506/eurosat-dataset)

The full-scale investigation extends the initial four-class proposal to all ten land-use categories.

## Methodology

The project applies dataset-level PCA through GPU-accelerated
randomized SVD. A single PCA representation is fitted on
training data for each random seed, and nested subsets of
principal components are evaluated at different ranks.

```mermaid
flowchart TD
    A["EuroSAT RGB Dataset<br/>27,000 Images | 10 Categories"]
    B["Normalization and Flattening"]
    C["Stratified 80/20 Split"]
    D["Training Set<br/>21,600 Images"]
    E["Testing Set<br/>5,400 Images"]
    F["GPU-Accelerated Randomized PCA/SVD"]
    G["Rank Selection<br/>k = 5, 10, 20, 40, 80, 120"]
    H["Projection and Reconstruction"]
    I["Reconstruction Error"]
    J["Explained Variance"]
    K["Class-Wise Analysis"]
    L["Five-Seed Robustness Analysis"]
    M["Results and Interpretation"]

    A --> B --> C
    C --> D
    C --> E
    D --> F --> G
    G --> H
    E --> H
    H --> I
    G --> J
    I --> K
    I --> L
    J --> L
    K --> L
    L --> M

    classDef input fill:#e3edf9,stroke:#527ba7,color:#172b4d
    classDef process fill:#f4f4f4,stroke:#888,color:#222
    classDef method fill:#fff0d9,stroke:#c28a38,color:#503810
    classDef result fill:#e3f2e8,stroke:#53966a,color:#20452c

    class A,D,E input
    class B,C,G,H process
    class F method
    class I,J,K,L,M result
```

**Evaluation Metrics:** Mean Squared Error (MSE), mean
relative reconstruction error, cumulative explained variance,
and macro-average reconstruction error.

PCA is fitted on training data only to prevent data leakage.
The original class distribution is preserved.

## Experimental Results

Results are aggregated across five random seeds.

| Rank | Test MSE (Mean ± SD) | Relative Error (%) | Explained Variance (%) |
|---:|---:|---:|---:|
| 5 | 0.006669 ± 0.000086 | 16.37 | 72.64 |
| 10 | 0.005629 ± 0.000077 | 14.57 | 76.94 |
| 20 | 0.004644 ± 0.000067 | 13.08 | 81.05 |
| 40 | 0.003745 ± 0.000053 | 11.78 | 84.83 |
| 80 | 0.002917 ± 0.000041 | 10.41 | 88.34 |
| 120 | 0.002468 ± 0.000036 | 9.59 | 90.26 |

### Reconstruction Error

![Reconstruction MSE](results/full-experiments/figures/reconstruction_mse_vs_rank.png)

### Explained Variance

![Explained Variance](results/full-experiments/figures/explained_variance_vs_rank.png)

### Class-Wise Reconstruction Analysis

![Class-wise MSE](results/full-experiments/figures/classwise_mse_log_scale.png)

### Visual Reconstruction

![Visual Reconstruction](results/full-experiments/visual_reconstruction_all_classes.png)

## Key Findings

- Increasing rank from 5 to 120 reduced mean test reconstruction MSE by approximately 63%.
- Rank 120 retained 90.26% of training variance while reducing feature dimensionality by 99.02%.
- Industrial had the highest reconstruction MSE at rank 120 across all five seeds, while SeaLake had the lowest.
- SeaLake achieved the greatest proportional MSE reduction (85.77%), while Residential achieved the smallest (35.36%).
- Reconstruction improvements per additional component decreased at higher ranks.
- The experimental results remained consistent across five random train/test splits.

## Repository Structure

```text
eurosat-svd-reconstruction/
├── README.md
├── requirements.txt
├── .gitignore
├── data/
│   └── README.md
├── notebooks/
│   ├── eurosat-svd-feasibility-checkpoint.ipynb
│   └── eurosat-svd-full-experiments.ipynb
├── results/
│   ├── baseline_results.csv
│   ├── baseline_reconstruction.png
│   └── full-experiments/
│       ├── figures/
│       ├── tables/
│       ├── splits/
│       └── Experimental results
└── docs/
```

## Reproducing the Experiments

Clone the repository:

```bash
git clone https://github.com/HaiderRasoolQadri/eurosat-svd-reconstruction.git
cd eurosat-svd-reconstruction
```

Install the required libraries:

```bash
pip install -r requirements.txt
```

### Kaggle Execution

1. Import the full-experiments notebook from the `notebooks/` directory.
2. Attach the EuroSAT RGB dataset.
3. Enable a GPU accelerator.
4. Verify dataset and output paths.
5. Execute the experimental cells sequentially.

A compatible CUDA-enabled PyTorch environment is required for GPU execution.

The experimental configuration, software versions, numerical results and figures are available in `results/full-experiments/`.

Preprocessed data and PCA parameters are maintained in private Kaggle storage. The original dataset is not included in this repository.

## Limitations

- Randomized SVD provides an approximate decomposition.
- Pixel-level reconstruction metrics do not directly measure geographic information preservation.
- Pixel variance correlation analysis was limited to the primary random seed.
- Random train/test splits do not establish geographic generalization.
- Feature dimensionality reduction does not represent actual file compression.

## References

- Helber et al. (2019). [EuroSAT: A Novel Dataset and Deep Learning Benchmark for Land Use and Land Cover Classification](https://arxiv.org/abs/1709.00029).
- [Scikit-learn PCA Documentation](https://scikit-learn.org/stable/modules/generated/sklearn.decomposition.PCA.html).
- [PyTorch Randomized PCA Documentation](https://docs.pytorch.org/docs/stable/generated/torch.pca_lowrank.html).
