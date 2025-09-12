# BioActivity-ML 🧪🔬  
**QSAR-style machine learning to predict small-molecule bioactivity (pIC50 / active–inactive).**

This repo contains notebooks and utilities to build end-to-end bioactivity models: data curation, molecular featurization (e.g., **Morgan fingerprints**, RDKit descriptors), model training (Logistic/Linear models, **Random Forest**, **XGBoost**, **LightGBM**, **SVM**), evaluation, and exportable predictions.

---

## ✨ Features
- **Chem data prep**: SMILES curation, duplicates removal, salt stripping, standardization.  
- **Featurization**: Morgan/ECFP fingerprints, RDKit physchem descriptors, optional MACCS.  
- **Targets**:  
  - **Regression** → pIC50 (−log10 IC50)  
  - **Classification** → active/inactive thresholding  
- **Models**: Baselines (LogReg/Linear), tree-based (RF/XGB/LGBM), SVM, simple MLP.  
- **Evaluation**: ROC-AUC, PR-AUC, Accuracy/F1, RMSE/MAE + calibration & SHAP/feature importance.  
- **Reproducible notebooks** with clear, step-by-step workflow.

---


## 📦 Environment Setup

### Conda (recommended for RDKit)
```bash
conda create -n bioact python=3.10 -y
conda activate bioact
conda install -c conda-forge rdkit -y
pip install -r requirements.txt
