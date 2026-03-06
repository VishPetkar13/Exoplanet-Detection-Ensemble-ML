# 🔭 Ensemble Machine Learning to Detect Exoplanets

> MSc Research Project — Data Analytics | National College of Ireland, 2024  
> **Author:** Vishal Petkar &nbsp;|&nbsp; **Supervisor:** Cristina Hava Muntean  
> **Grade:** First-Class Honours (1:1)

---

## 📋 Table of Contents

- [Project Overview](#-project-overview)
- [Repository Structure](#-repository-structure)
- [Research Methodology](#-research-methodology)
- [Models Implemented](#-models-implemented)
- [Results Summary](#-results-summary)
- [Getting Started](#-getting-started)
- [Dataset](#-dataset)
- [Trained Models](#-trained-models)
- [Execution Order](#-execution-order)
- [Thesis Document](#-thesis-document)
- [Technologies Used](#-technologies-used)
- [Acknowledgements](#-acknowledgements)

---

## 🌌 Project Overview

This research investigates the application of **ensemble machine learning** to detect exoplanets by analysing stellar **transit light curves** obtained from NASA's Kepler, K2, and TESS missions.

When an exoplanet transits its host star, it causes a measurable dip in the star's brightness. By training machine learning models to recognise these characteristic dips — known as **Threshold Crossing Events (TCEs)** — this project builds a voting-based ensemble that classifies whether a given light curve represents a confirmed exoplanet or a false positive signal.

Four ML models were trained and evaluated: **CNN**, **Random Forest**, **K-Nearest Neighbours (K-NN)**, and **Support Vector Machine (SVM)**. The best-performing ensemble combined **CNN + K-NN + Random Forest**, achieving:

| Metric | Value |
|---|---|
| Accuracy | 0.62 |
| Precision | 0.66 |
| Recall (Sensitivity) | 0.70 |
| Specificity | 0.51 |
| F1 Score | 0.68 |

---

## 📁 Repository Structure

```
Exoplanet-Detection-Ensemble-ML/
│
├── notebooks/                          # All Jupyter notebooks (run in order)
│   ├── 01_Lightkurve_generation_file.ipynb
│   ├── 02_Kepler_dataAnalysis.ipynb
│   ├── 03_CNN.ipynb
│   ├── 04_Random_Forest.ipynb
│   ├── 05_KNN.ipynb
│   ├── 06_SVM_lightcurve.ipynb
│   └── 07_Ensemble_lightcurve_code.ipynb
│
├── models/                             # Trained and saved model files
│   ├── random_forest_Training_70_30.pkl
│   ├── svm_binned_training_70_30.pkl
│   └── CNN_Training_70_30.h5
│
├── data/                               # Data reference folder
│   └── README_data.md                  # Instructions for downloading dataset
│
├── docs/                               # Project documentation
│   └── x21216461_MSc_Research_Report_Vishal_Petkar_final.pdf
│
├── requirements.txt                    # Python dependencies
└── README.md                           # This file
```

> **Note:** The lightcurve image data used for training and testing is stored on Google Drive due to file size constraints. See the [Dataset](#-dataset) and [Trained Models](#-trained-models) sections for access links.

---

## 🔬 Research Methodology

The research follows a structured pipeline from raw astronomical data through to ensemble model evaluation:

1. **Data Selection** — Confirmed exoplanet and false positive data downloaded from the [NASA Exoplanet Archive](https://exoplanetarchive.ipac.caltech.edu/)
2. **Data Exploration & EDA** — Cleaning null values, analysing discovery methods, orbital periods, stellar distances
3. **Light Curve Generation** — Using the `lightkurve` Python module to download flux data for TOI/KIC star IDs, flatten, fold, and bin the curves
4. **Model Training** — Four individual ML models trained at 70/30 and 80/20 train-test splits
5. **Ensemble Voting** — Three trained models loaded into an ensemble script using majority-vote classification
6. **Evaluation** — Metrics computed: accuracy, precision, recall, specificity, F1 score

---

## 🤖 Models Implemented

| Model | Description |
|---|---|
| **CNN** | Keras/TensorFlow CNN with GPU acceleration (NVIDIA), binary classification on 256×256 light curve images |
| **Random Forest** | 170 decision trees, 20-fold cross-validation, `random_state=42` |
| **K-Nearest Neighbours** | Scikit-learn `KNeighborsClassifier`, 20-fold cross-validation, flattened image arrays |
| **SVM** | Linear kernel SVM with standardisation pipeline, 10-fold cross-validation |
| **Ensemble** | Majority-vote combination of CNN + RF + KNN (or SVM), evaluated on held-out test data |

---

## 📊 Results Summary

Four case studies were conducted across different train-test splits and model combinations:

| Case Study | Models | Train Split | Accuracy | Precision | Recall | F1 |
|---|---|---|---|---|---|---|
| 1 | CNN + SVM + RF | 70/30 | 0.57 | 0.68 | 0.49 | 0.57 |
| 2 | CNN + SVM + RF | 80/20 | 0.57 | 0.66 | 0.44 | 0.53 |
| **3** | **CNN + K-NN + RF** | **70/30** | **0.62** | **0.66** | **0.70** | **0.68** |
| 4 | CNN + K-NN + RF | 80/20 | 0.60 | 0.60 | 0.79 | 0.68 |

**Key finding:** The **CNN + K-NN + Random Forest** ensemble with a **70/30 train-test split** delivered the best overall performance, demonstrating that K-NN is better suited than SVM for this classification task when recall is prioritised.

---

## 🚀 Getting Started

### Prerequisites

- Python **3.9.16**
- NVIDIA GPU recommended for CNN training (Google Colab can be used as an alternative)

### Installation

```bash
# Clone the repository
git clone https://github.com/VishPetkar13/Exoplanet-Detection-Ensemble-ML.git
cd Exoplanet-Detection-Ensemble-ML

# Install dependencies
pip install -r requirements.txt
```

### requirements.txt includes:
```
lightkurve
numpy
pandas
matplotlib
seaborn
scikit-learn
tensorflow
keras
joblib
jupyter
openpyxl
```

---

## 📦 Dataset

The dataset was sourced from the **NASA Exoplanet Archive**:
🔗 [https://exoplanetarchive.ipac.caltech.edu/](https://exoplanetarchive.ipac.caltech.edu/)

Two CSV bundles are required:
- Confirmed exoplanet data (Kepler, K2, TESS)
- Confirmed false positive data (Kepler, K2, TESS)

Extract the relevant columns (TIC/KIC IDs, orbital period, discovery method, stellar distance, stellar temperature) and place them in the `data/` folder before running the notebooks.

The generated lightcurve image files (634 confirmed planets + 596 false positives) used for model training and testing are available on Google Drive:

🔗 [Access Lightcurve Data & Models on Google Drive](https://drive.google.com/drive/folders/1bHKSrFBcqKJlM1fjqJnrFaDe0S0o9z2M?usp=drive_link)

---

## 💾 Trained Models

Pre-trained model files are available both in the `models/` folder of this repository and on Google Drive (link above):

| File | Model | Train Split |
|---|---|---|
| `random_forest_Training_70_30.pkl` | Random Forest | 70/30 |
| `svm_binned_training_70_30.pkl` | SVM | 70/30 |
| `CNN_Training_70_30.h5` | CNN | 70/30 |

To load and use these models directly, run `07_Ensemble_lightcurve_code.ipynb` — it will load all three and run the voting ensemble against test data.

---

## ▶️ Execution Order

The notebooks must be run in the following order:

```
1. 01_Lightkurve_generation_file.ipynb   → Downloads and generates light curve images
2. 02_Kepler_dataAnalysis.ipynb          → EDA and data visualisation
3. 03_CNN.ipynb                          → Train and save CNN model
4. 04_Random_Forest.ipynb               → Train and save Random Forest model
5. 05_KNN.ipynb                         → Train and save K-NN model
6. 06_SVM_lightcurve.ipynb              → Train and save SVM model
7. 07_Ensemble_lightcurve_code.ipynb    → Load models, run ensemble, evaluate
```

> ⚠️ Step 1 requires an active internet connection to download lightcurve data from [MAST](https://mast.stsci.edu/). Steps 3–6 can be run independently once lightcurves are generated.

---

## 📄 Thesis Document

The full MSc research report is available in the `docs/` folder:

📘 [`x21216461_MSc_Research_Report_Vishal_Petkar_final.pdf`](./docs/x21216461_MSc_Research_Report_Vishal_Petkar_final.pdf)

**Abstract:** This research presents an ensemble machine learning approach to classify stellar light curves as exoplanets or false positives, using combined data from NASA's Kepler, K2, and TESS missions. Four models (CNN, SVM, K-NN, Random Forest) were trained and evaluated across multiple train-test configurations. The best-performing ensemble (CNN + K-NN + RF, 70/30 split) achieved an accuracy of 0.62, recall of 0.70, and F1 score of 0.68.

---

## 🛠️ Technologies Used

![Python](https://img.shields.io/badge/Python_3.9.16-3776AB?style=flat&logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat&logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?style=flat&logo=keras&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=flat&logo=scikit-learn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter_Notebook-F37626?style=flat&logo=jupyter&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0?style=flat&logoColor=white)

**Key libraries:** `lightkurve` · `joblib` · `OpenCV` · `sklearn.metrics`  
**Hardware:** Intel Core i5-5200U · 16GB RAM · NVIDIA GeForce 940M (CUDA)  
**OS:** Windows 10 Home 64-bit

---

## 🙏 Acknowledgements

This research has made use of the **NASA Exoplanet Archive**, operated by the California Institute of Technology under contract with the National Aeronautics and Space Administration under the Exoplanet Exploration Program.

Lightcurve data was accessed via the [MAST Portal](https://mast.stsci.edu/) using the `lightkurve` Python package.

Supervised by **Cristina Hava Muntean**, School of Computing, National College of Ireland.

---

<p align="center">
  <i>MSc Data Analytics · National College of Ireland · 2023–2024</i><br/>
  <a href="https://github.com/VishPetkar13">github.com/VishPetkar13</a> &nbsp;|&nbsp;
  <a href="https://linkedin.com/in/vishalpetkar">linkedin.com/in/vishalpetkar</a>
</p>
