# Alzheimer’s Disease Retinal Classification using TRSNet

## Project Overview
This project focuses on detecting early signs of **Alzheimer’s Disease (AD)** from **retinal fundus images**. The goal is to distinguish between **Normal** and **Synthetic AD** subjects by extracting visual and statistical biomarkers from retinal layers (RNFL and GCL).  
The project combines **synthetic data generation**, **feature extraction**, and a **transfer learning model (TRSNet)** to build a lightweight and interpretable pipeline suitable for clinical analysis.

---

## Dataset
- **Normal retinal images** were taken from publicly available datasets and verified for healthy retinal patterns.  
- **Synthetic AD images** were generated based on **clinical literature** describing the thinning of the Retinal Nerve Fiber Layer (RNFL) and Ganglion Cell Layer (GCL).  
- Feature extraction metrics such as:
  - `RNFL_mean_total`
  - `GCL_mean_total`
  - `RNFL_lr_asym`
  - `GCL_lr_asym`
  - were computed using custom scripts (saved as `etdrs_features.csv` and `synthetic_ad_test.csv`).

---

##  Synthetic Data Generation
1. Calculated **RNFL and GCL** layer means and asymmetries from Normal images.  
2. Applied clinically observed degradation (10–30% RNFL/GCL thinning) to simulate **AD-like retinal features**.  
3. Stored all synthetic samples in `synthetic_ad_test.csv` for validation and model comparison.  
4. Verified distribution balance between Normal and Synthetic AD (200 total samples).

---

##  Model Architecture (TRSNet)
The model follows a **Transfer Learning + ANN fusion** approach:
- **Base model:** Pretrained TRSNet (lightweight CNN backbone)
- **Feature fusion:** Flatten + Dense(256) + ReLU + Dropout(0.3)
- **Classifier head:** Dense(1) → Sigmoid activation for binary classification (Normal vs AD)
- **Loss:** Binary Cross-Entropy  
- **Optimizer:** Adam (learning rate = 1e-4)  
- **Metric:** Accuracy, AUC, and confusion matrix

---

##  How to Run
1. Clone or download this repository.
2. Open the notebook:  
