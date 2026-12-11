# Rank-Based Reconstruction Analysis of EuroSAT Satellite Images Using SVD

## Overview

This project investigates the effect of retaining different numbers of principal components on the reconstruction of EuroSAT RGB satellite images using Principal Component Analysis (PCA) computed through Singular Value Decomposition (SVD).

The study examines reconstruction error, explained variance and class-wise reconstruction behavior using both raw and variance-normalized evaluation metrics.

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

The full-scale investigation extends the initial four-class proposal to all ten land-use categories while preserving the original class distribution.

## Methodology

The project applies dataset-level PCA through GPU-accelerated randomized SVD. A single PCA representation is fitted on training data for each random seed, and nested subsets of principal components are evaluated at different ranks.

```mermaid
flowchart TD
    A["EuroSAT RGB<br/>27,000 images"]
    B["Normalize and<br/>flatten images"]
    C["Stratified<br/>80/20 split"]

    D["Training set<br/>21,600 images"]
    E["Testing set<br/>5,400 images"]

    F["Randomized<br/>PCA / SVD"]
    G["Class-wise<br/>training variance"]

    H["Rank selection<br/>5, 10, 20<br/>40, 80, 120"]

    I["Projection and<br/>reconstruction"]
    J["Explained<br/>variance"]

    K["Raw MSE and<br/>relative L2 error"]
    L["Variance-<br/>normalized MSE"]

    M["Class-wise<br/>comparison"]
    N["Five-seed<br/>aggregation"]
    O["Final results"]

    A --> B --> C
    C --> D
    C --> E
    D --> F
    D --> G
    F --> H
    H --> I
    E --> I
    H --> J
    I --> K
    K --> L
    G --> L
    K --> M
    L --> M
    M --> N
    J --> N
    N --> O

    classDef input fill:#e3edf9,stroke:#527ba7,color:#172b4d
    classDef process fill:#f4f4f4,stroke:#888,color:#222
    classDef method fill:#fff0d9,stroke:#c28a38,color:#503810
    classDef result fill:#e3f2e8,stroke:#53966a,color:#20452c

    class A,D,E input
    class B,C,H,I process
    class F,G method
    class J,K,L,M,N,O result
```

**Evaluation Metrics:**

- Mean Squared Error (MSE)
- Mean relative L2 reconstruction error
- Cumulative explained variance
- Macro-average reconstruction MSE
- Variance-normalized class-wise MSE

PCA is fitted exclusively on training images to prevent data leakage. Class-wise variance is also calculated using training images from the corresponding random seed.

Variance-normalized MSE is calculated by dividing each class's test reconstruction MSE by its mean feature-wise training variance.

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

Reconstruction error decreases as more principal components are retained, with diminishing improvements per additional component at higher ranks.

### Explained Variance

![Explained Variance](results/full-experiments/figures/explained_variance_vs_rank.png)

At rank 120, approximately 90.26% of training variance is retained using only 120 of the original 12,288 feature dimensions.

### Class-Wise Reconstruction Analysis

![Class-wise MSE](results/full-experiments/figures/classwise_mse_log_scale.png)

Raw reconstruction errors differ substantially across land-use categories, with Industrial exhibiting the highest MSE and SeaLake the lowest at rank 120 across all five seeds.

### Variance-Normalized Reconstruction Analysis

![Variance-Normalized MSE](results/full-experiments/figures/normalized_mse_vs_rank.png)

Normalizing reconstruction error by within-class training variance allows categories with different levels of variability to be compared more meaningfully.

The analysis includes 300 normalized observations across ten classes, six ranks and five random seeds.

#### Class-Wise Comparison at Rank 120

| Category | Raw MSE | Normalized MSE (Mean ± SD) |
|---|---:|---:|
| Residential | 0.004690 | 0.284724 ± 0.013826 |
| Industrial | 0.009785 | 0.275614 ± 0.004891 |
| River | 0.001636 | 0.152568 ± 0.005728 |
| Forest | 0.000144 | 0.130387 ± 0.005326 |
| PermanentCrop | 0.002629 | 0.127165 ± 0.007298 |
| Highway | 0.002576 | 0.126573 ± 0.003728 |
| Pasture | 0.000567 | 0.113098 ± 0.005329 |
| HerbaceousVegetation | 0.001532 | 0.101179 ± 0.006549 |
| AnnualCrop | 0.001513 | 0.054909 ± 0.002116 |
| SeaLake | 0.000096 | 0.011016 ± 0.000699 |

Categories are ordered by mean normalized MSE in descending order. Lower values indicate better reconstruction relative to within-class training variability.

### Visual Reconstruction

![Visual Reconstruction](results/full-experiments/visual_reconstruction_all_classes.png)

Visual comparisons illustrate the reconstruction quality of held-out satellite images at different ranks.

## Key Findings

- Increasing rank from 5 to 120 reduced mean test reconstruction MSE by approximately 63%.
- Rank 120 retained 90.26% of training variance while reducing feature dimensionality by 99.02%.
- Reconstruction improvements per additional component decreased at higher ranks.
- Industrial exhibited the highest raw reconstruction MSE at rank 120 across all five seeds.
- After variance normalization, Residential exhibited the highest mean normalized MSE at rank 120, exceeding Industrial in four out of five seeds.
- Forest moved from ninth to fourth in the descending error ranking after variance normalization, highlighting the limitations of raw MSE for class-wise comparisons.
- SeaLake exhibited the lowest mean reconstruction error under both raw and normalized MSE.
- Reconstruction differences across land-use categories persisted after variance normalization.

## Experimental Validation

The experimental pipeline includes:

- An initial feasibility experiment using 800 images.
- CPU and GPU numerical consistency checks.
- Randomized SVD approximation sensitivity analysis.
- Five-seed robustness evaluation.
- Train/test split integrity verification.
- Monotonic reconstruction error checks.
- Variance-normalization consistency checks.

All final numerical validation checks passed.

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
│       ├── experiment_config.json
│       ├── normalization_config.json
│       ├── class_variance_all_seeds.csv
│       ├── normalized_mse_all_seeds.csv
│       ├── normalized_mse_summary.csv
│       ├── normalized_mse_table.csv
│       ├── raw_vs_normalized_mse_k120.csv
│       ├── industrial_residential_comparison.csv
│       └── Other experimental results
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
4. Verify the dataset and output paths.
5. Execute the original experimental cells sequentially.
6. Use the generated image arrays, class-wise results and split indices to execute the variance-normalization analysis.

A compatible CUDA-enabled PyTorch environment is required for GPU-based PCA fitting. The additional variance-normalization analysis can be performed on CPU without refitting PCA.

The restoration cells in the notebook reference private Kaggle storage. For independent reproduction, use the corresponding locally generated artifacts and adjust the restoration paths.

Experimental configurations, numerical results, split indices and figures are available in `results/full-experiments/`.

Preprocessed image arrays and PCA parameters are maintained in private, versioned Kaggle storage. The original dataset is not included in this repository.

## Limitations

- Randomized SVD provides an approximate decomposition.
- Pixel-level reconstruction metrics do not directly measure geographic or semantic information preservation.
- Pixel variance correlation analysis was limited to the primary random seed, while variance-normalized reconstruction analysis covers all five seeds.
- Variance normalization improves class-wise comparability but does not eliminate all sources of reconstruction differences.
- Repeated random train/test splits do not establish geographic generalization.
- Observed differences between class-wise means do not establish statistical significance.
- Feature dimensionality reduction does not represent actual file compression.

## References

- Helber et al. (2019). [EuroSAT: A Novel Dataset and Deep Learning Benchmark for Land Use and Land Cover Classification](https://arxiv.org/abs/1709.00029).
- [Scikit-learn PCA Documentation](https://scikit-learn.org/stable/modules/generated/sklearn.decomposition.PCA.html).
- [PyTorch Randomized PCA Documentation](https://docs.pytorch.org/docs/stable/generated/torch.pca_lowrank.html).
