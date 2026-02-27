# androgen-receptor-ml
Machine learning classification of androgen receptor binders using Random Forest, cross-validation and class balancing strategies.

# 🧬 Classification of Androgen Receptor Binders Using Random Forest

---

**Author:** Marco Corona  
**Course:** 26255 Molecular Dynamics and Machine Learning  
**Institution:** Technical University of Denmark (DTU)  
**Year:** 2025  

---

## 📖 Project Overview

This project investigates the prediction of **androgen receptor (AR) binding** using machine learning models trained on molecular descriptor data.

The objective is to reproduce and analyze parts of:

> Grisoni et al., *Machine Learning Consensus To Predict the Binding to the Androgen Receptor within the CoMPARA Project*, J. Chem. Inf. Model., 2019.

### 🎯 Main Focus

- Random Forest classification  
- Handling class imbalance  
- Hyperparameter tuning using cross-validation  
- Evaluation beyond simple accuracy  

---

## 🗂 Dataset

**Source:** UCI Machine Learning Repository  
**Dataset:** QSAR Androgen Receptor Dataset  

- 1687 chemical compounds  
- Binary classification:
  - **Binder (positive)**
  - **Non-binder (negative)**  

---

## ⚙️ Methods

### 🔹 Data Processing

- Parsing molecular descriptor strings  
- Feature matrix construction (`X`)  
- Target extraction (`y`)  
- Stratified 75/25 train–test split  

### 🔹 Model

- `RandomForestClassifier` (Scikit-learn)

### 🔹 Evaluation Metrics

- Accuracy  
- Sensitivity (Recall for binders)  
- Specificity  
- Non-Error Rate (NER)  
- Confusion Matrix  

---

## ⚖️ Handling Class Imbalance

Two strategies were compared:

### 1️⃣ Original Unbalanced Dataset

- Very high training accuracy  
- Poor sensitivity for minority class  
- Strong bias toward majority class  

### 2️⃣ Manual Undersampling

- Balanced sensitivity and specificity  
- Improved detection of binders  
- Reduced dataset size  
- Increased overfitting risk  

---

## 📊 Key Insights

- Accuracy alone is misleading in imbalanced datasets.  
- Sensitivity is critical in toxicological risk prediction.  
- Undersampling improves minority detection but discards valuable data.  
- Cross-validation improves parameter selection but does not fully eliminate imbalance bias.  

---

## 🛠 Technologies Used

- Python  
- Pandas  
- NumPy  
- Scikit-learn  
- Matplotlib  

---

## 🚀 How to Run

```bash
pip install -r requirements.txt
jupyter notebook androgen_rf_analysis.ipynb
