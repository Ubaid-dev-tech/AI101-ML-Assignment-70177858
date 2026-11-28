# Dataset: Breast Cancer Wisconsin (Diagnostic)

## Source
- **UCI Machine Learning Repository**: ID 17
  - URL: https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic
  - Direct Files: `wdbc.data`, `wdbc.names`
- **Scikit-learn**: Accessible via `sklearn.datasets.load_breast_cancer`

## Description
Features are computed from a digitized image of a fine-needle aspirate (FNA) of a breast mass. They describe characteristics of the cell nuclei present in the image.
- **Instances**: 569 samples (357 Benign, 212 Malignant)
- **Features**: 30 real-valued input features (10 nuclear features across mean, standard error, and worst)
- **Target**: Diagnosis (M = malignant, B = benign)

## How to Obtain
1. Run `python -c "from sklearn.datasets import load_breast_cancer; data = load_breast_cancer()"`
   OR
2. Download `wdbc.data` and `wdbc.names` from the UCI repository link above and place them in this folder.
