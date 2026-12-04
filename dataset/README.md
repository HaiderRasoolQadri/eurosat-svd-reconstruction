# Dataset — EuroSAT RGB

This project uses the complete EuroSAT RGB dataset for rank-based reconstruction analysis using Principal Component Analysis (PCA) computed through Singular Value Decomposition (SVD).

## Dataset Sources

- Official repository: https://github.com/phelber/EuroSAT
- Kaggle dataset: https://www.kaggle.com/datasets/apollo2506/eurosat-dataset

## Dataset Information

| Property | Description |
|---|---|
| Dataset | EuroSAT RGB |
| Total images | 27,000 |
| Land-use categories | 10 |
| Image dimensions | 64 × 64 × 3 |
| Features per image | 12,288 |
| Training images | 21,600 |
| Testing images | 5,400 |
| Train/test split | Stratified 80/20 |
| Normalization | [0, 1] |
| Random seeds | 42, 43, 44, 45, 46 |

## Class Distribution

| Land-use category | Number of images |
|---|---:|
| AnnualCrop | 3,000 |
| Forest | 3,000 |
| HerbaceousVegetation | 3,000 |
| Highway | 2,500 |
| Industrial | 2,500 |
| Pasture | 2,000 |
| PermanentCrop | 2,500 |
| Residential | 3,000 |
| River | 2,500 |
| SeaLake | 3,000 |
| **Total** | **27,000** |

The original class distribution is preserved. No oversampling, undersampling or synthetic data generation is applied.

## Local Dataset Setup

Download the EuroSAT RGB dataset and extract it into the `data/` directory.

The expected directory structure is:

```text
data/
├── README.md
└── EuroSAT/
    ├── AnnualCrop/
    ├── Forest/
    ├── HerbaceousVegetation/
    ├── Highway/
    ├── Industrial/
    ├── Pasture/
    ├── PermanentCrop/
    ├── Residential/
    ├── River/
    └── SeaLake/
```

Update the dataset path in the notebook when executing it locally.

## Kaggle Setup

The experiments were conducted on Kaggle using the EuroSAT dataset and an NVIDIA Tesla T4 GPU.

The dataset path used during experimentation was:

```text
/kaggle/input/datasets/apollo2506/eurosat-dataset/EuroSAT
```

Preprocessed data and experimental artifacts are also maintained in a private, versioned Kaggle dataset for research continuation. Access to this private dataset is not required to reproduce the experiments from the original EuroSAT dataset.

## Licence and Attribution

The EuroSAT repository documents an MIT licence. Relevant original imagery attribution and source-data terms must also be respected.

The original dataset and preprocessed image arrays are not included in this GitHub repository.

## Reference

Helber, P., Bischke, B., Dengel, A., and Borth, D. (2019). EuroSAT: A Novel Dataset and Deep Learning Benchmark for Land Use and Land Cover Classification. IEEE Journal of Selected Topics in Applied Earth Observations and Remote Sensing, 12(7), 2217–2226.
