<div align="center">

<h1>Lung Sound Classification Using Fluctuation-Based Dispersion Entropy</h1>

**Listening to the lungs through signal processing and machine learning.**

MATLAB and Google Colab implementation for classifying lung sounds using Fluctuation-Based Dispersion Entropy (FDispEn) features extracted from the Discrete Wavelet Transform (DWT).

![MATLAB](https://img.shields.io/badge/MATLAB-0076A8?style=for-the-badge&logo=mathworks&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google_Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white)

<a href="https://doi.org/10.1109/SIML69834.2026.11621261">
  <img src="https://img.shields.io/badge/IEEE-Read_the_Paper-CE91B0?style=for-the-badge&logo=ieee&logoColor=white"/>
</a>

</div>

---

## Overview

Lung sounds carry useful information about respiratory health, but raw audio is difficult to analyze directly. This project transforms lung sound recordings into entropy-based features and uses machine learning classifiers to identify different lung sound categories.

This work is the basis of a first-author paper published in **IEEE Conference Proceedings (SIML 2026)**.

**Research Question:** Can entropy features extracted from wavelet sub-bands classify lung sounds more effectively than an alternative fractal-based feature (HFD)?

The classification pipeline consists of four main stages:

1. **Preprocessing:** Prepare lung sound signals for analysis.
2. **Decomposition:** Apply the Discrete Wavelet Transform (DWT).
3. **Feature Extraction:** Calculate Fluctuation-Based Dispersion Entropy (FDispEn).
4. **Classification:** Train and evaluate machine learning models.

## Results

Classification performance of the two feature extraction methods, as reported in the paper:

| Feature Extraction Method | Accuracy (%) | Precision (%) | Sensitivity (%) | F1-Score (%) |
| :------------------------ | -----------: | ------------: | --------------: | -----------: |
| **DWT-FDispEn**           |    **95.95** |     **96.40** |       **96.20** |    **95.95** |
| DWT-HFD                   |        93.94 |         94.48 |           94.40 |        94.40 |

**Key Result:** DWT-FDispEn achieved the highest performance across all reported metrics, improving classification accuracy by approximately **2.01 percentage points** compared with DWT-HFD.

### Best Classification Model

The best reported result was achieved using a **Support Vector Machine (SVM) with an RBF kernel**, obtaining **95.95% accuracy** with DWT-FDispEn features.

### Confusion Matrix

<p align="center">
  <img src="images/confusion_matrix.png" width="550" alt="Confusion matrix of the best model"/>
</p>

## Workflow

```text
Lung Sound
    |
    v
Preprocessing
    |
    v
Discrete Wavelet Transform (DWT)
    |
    v
FDispEn Feature Extraction
    |
    v
Machine Learning Classifier
    |
    v
Performance Evaluation
```

| Stage              | Description                                                                 | Tool                  |
| :----------------- | :-------------------------------------------------------------------------- | :-------------------- |
| Preprocessing      | Prepare raw lung sound signals for analysis                                 | MATLAB                |
| DWT Decomposition  | Decompose signals into frequency sub-bands using db4 wavelet at five levels | MATLAB                |
| Feature Extraction | Calculate FDispEn features from DWT outputs                                 | MATLAB                |
| Classification     | Train and compare machine learning models                                   | Python (Google Colab) |
| Evaluation         | Assess classification performance using evaluation metrics                  | Python (Google Colab) |

## Dataset

The dataset is **not included** in this repository. It can be accessed through the original dataset source:

[Download Lung Sound Dataset](https://doi.org/10.34740/kaggle/dsv/14636317)

| Attribute            | Details                                          |
| :------------------- | :----------------------------------------------- |
| Number of Samples    | 99                                               |
| Number of Classes    | 5                                                |
| Classes              | Normal, Wheezing, Crackle, Friction Rub, Stridor |
| Wavelet              | Daubechies 4 (db4)                               |
| Decomposition Levels | 5                                                |
| Validation           | [ISI SESUAI PAPER, mis. 10-fold cross-validation] |

## Models Evaluated

The following machine learning classifiers were explored:

- **Support Vector Machine (SVM):** Uses an RBF kernel and achieved the best reported accuracy of 95.95%.
- **Multilayer Perceptron (MLP):** Evaluated as a neural-network-based classification approach.
- **XGBoost:** Evaluated as a gradient-boosting classification approach.

## Project Structure

```text
lung-sound-classification/
├── notebooks/
│   ├── 01_dwt_fdispen.m
│   ├── 02_ml_evaluation_dwt_fdispen.ipynb
│   └── README.md
├── images/
│   └── confusion_matrix.png
├── LICENSE
└── README.md
```

| File                                 | Purpose                                                            |
| :----------------------------------- | :----------------------------------------------------------------- |
| `01_dwt_fdispen.m`                   | MATLAB script for DWT decomposition and FDispEn feature extraction |
| `02_ml_evaluation_dwt_fdispen.ipynb` | Notebook for training and evaluating SVM, MLP, and XGBoost models  |
| `notebooks/README.md`                | Additional notes about the notebooks                               |

## How to Run

### Requirements

- MATLAB with Wavelet Toolbox
- Python
- scikit-learn
- XGBoost
- pandas
- NumPy

### Step 1: Get the Dataset

Download the lung sound dataset from the original source linked above.

### Step 2: Extract Features in MATLAB

Open `notebooks/01_dwt_fdispen.m` in MATLAB and run the script to perform DWT decomposition and calculate FDispEn features.

### Step 3: Train and Evaluate Models

Open `notebooks/02_ml_evaluation_dwt_fdispen.ipynb` in Google Colab or Jupyter Notebook. Load the extracted features and run the notebook cells to train and evaluate the machine learning classifiers.

## Limitations

- **Limited Dataset Size:** The dataset contains 99 samples across five classes. This relatively small sample size may limit the generalizability of the classification results.
- **Small Performance Margin:** With 99 samples, a difference of about two percentage points corresponds to only a few samples, so the comparison between feature extraction methods should be interpreted with caution.
- **Dataset Diversity:** The evaluation is based on a single dataset. Performance on recordings from different devices, environments, and patient populations remains to be investigated.
- **Further Validation:** Additional evaluation using larger and more diverse datasets is needed before considering real-world clinical applications.

## Citation

If you use this implementation or build upon this research, please cite the original paper and dataset.

```text
Paper:
Lung Sound Classification Using FDispEn and Discrete Wavelet Transform.
IEEE Conference Proceedings, SIML 2026.
https://doi.org/10.1109/SIML69834.2026.11621261

Dataset:
https://doi.org/10.34740/kaggle/dsv/14636317
```

## Author

**Aurelia Ardhanisa Putri**

[LinkedIn](https://www.linkedin.com/in/aurelia-ardhanisa-putri-490029256/) · [GitHub](https://github.com/sweepyrel) · [aureliaardhanisap@gmail.com](mailto:aureliaardhanisap@gmail.com)

## License

Copyright (c) 2026 Aurelia Ardhanisa Putri. All rights reserved.

This repository is shared for viewing and academic reference only. If you would like to use, adapt, or build on this work, please contact me first at [aureliaardhanisap@gmail.com](mailto:aureliaardhanisap@gmail.com).
