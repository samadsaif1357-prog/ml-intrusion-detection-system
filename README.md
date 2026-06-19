# 🛡️ AI-Based Intrusion Detection System Using Random Forest

> **Enhancing Network Security through Machine Learning — A Comparative Analysis on NSL-KDD and UNSW-NB15 Datasets**

---

## 📌 Overview

This project designs and evaluates an **AI-powered Intrusion Detection System (IDS)** using the **Random Forest** algorithm. The system classifies network traffic as either **normal** or **attack** using two widely-used cybersecurity benchmark datasets: **NSL-KDD** and **UNSW-NB15**.

Traditional signature-based IDS tools fail to detect unknown or evolving threats. This project demonstrates how machine learning — specifically Random Forest — can achieve near-perfect detection accuracy across both balanced and imbalanced, real-world-like datasets.

---

## 🎯 Research Objectives

- Build a binary IDS model using the Random Forest algorithm
- Evaluate and compare model performance across NSL-KDD and UNSW-NB15
- Assess the impact of dataset complexity and class imbalance on detection performance

---

## 📊 Results at a Glance

| Dataset | Accuracy | Attack Precision | Attack Recall | Attack F1-Score | Total Errors |
|---|---|---|---|---|---|
| **NSL-KDD** | **99.91%** | 1.00 | 1.00 | 1.00 | 22 |
| **UNSW-NB15** | **99.83%** | 0.96 | 0.99 | 0.98 | 10 |

> Random Forest achieved outstanding performance on both datasets — including the more complex and imbalanced UNSW-NB15.

---

## 🗂️ Datasets

| Dataset | Normal Records | Attack Records | Notes |
|---|---|---|---|
| NSL-KDD | 67,343 | 58,630 | Balanced, structured benchmark dataset |
| UNSW-NB15 | 28,994 | 1,006 | Modern traffic, more realistic, class-imbalanced |

- **NSL-KDD** — An improved version of the KDD Cup 1999 dataset. Well-structured and balanced, widely used in IDS research.
- **UNSW-NB15** — A modern dataset containing current attack behaviours including Exploits, Reconnaissance, Shellcode, Backdoors and DoS attacks. More realistic and challenging.

---

## ⚙️ Methodology

**Environment:** Python on Kaggle Notebooks

**Preprocessing steps:**
- One-hot encoding for categorical features (protocol type, service, flag)
- Binary label conversion — all attack types mapped to a single `attack` class
- 80/20 train-test split with stratified sampling to preserve class distribution
- Dropped IP address columns from UNSW-NB15 to reduce memory usage
- Random sample of 30,000 records used for UNSW-NB15 due to compute constraints

**Model:** Random Forest Classifier (binary classification)

**Evaluation Metrics:** Accuracy, Precision, Recall, F1-Score, Confusion Matrix

**Libraries used:**
- `pandas` — data loading and preparation
- `scikit-learn` — Random Forest model training and evaluation
- `matplotlib` — confusion matrix visualisation

---

## 🔍 Key Findings

- Random Forest is **highly effective for binary intrusion detection**, even on complex and imbalanced datasets
- **NSL-KDD** yielded slightly higher accuracy due to its balanced and structured nature
- **UNSW-NB15** presented a harder challenge due to class imbalance (28,994 normal vs. 1,006 attack records), but the model still achieved 99.83% accuracy with only **2 false negatives**
- Results confirm that **accuracy alone is insufficient** for imbalanced datasets — Precision, Recall, F1-Score and Confusion Matrix analysis are essential
- Data preprocessing quality (encoding, label conversion, sampling) had a significant impact on model performance

---

## 📁 Project Structure

```
ml-intrusion-detection-system/
├── notebooks/
│   └── ids_model.ipynb          # Main Jupyter notebook (Kaggle)
├── data/
│   └── README.md                # Dataset info (not uploaded due to size)
└── README.md
```

> **Note:** The raw datasets (NSL-KDD and UNSW-NB15) are not included due to file size. They are publicly available and can be downloaded from Kaggle:
> - [NSL-KDD Dataset](https://www.kaggle.com/datasets/hassan06/nslkdd)
> - [UNSW-NB15 Dataset](https://www.kaggle.com/datasets/mrwellsdavid/unsw-nb15)

---

## 🚀 Future Work

- Extend to **multi-class attack classification** (DoS, Probe, R2L, U2R)
- Compare Random Forest against other algorithms: XGBoost, SVM, Neural Networks, Deep Learning
- Apply class imbalance techniques (SMOTE, undersampling) for improved minority class detection
- Evaluate on additional real-world and streaming datasets
- Explore feature selection and dimensionality reduction techniques

---

## 👤 Author

**Saif Abdul Samad**
BSc Cybersecurity — Bath Spa University RAK
ISC2 Certified in Cybersecurity (CC)

[![GitHub](https://img.shields.io/badge/GitHub-samadsaif1357--prog-black?logo=github)](https://github.com/samadsaif1357-prog)

---

## 📚 References

- Breiman, L. (2001) 'Random forests', *Machine Learning*, 45(1), pp. 5–32.
- Buczak, A.L. and Guven, E. (2016) 'A survey of data mining and machine learning methods for cyber security intrusion detection', *IEEE Communications Surveys & Tutorials*, 18(2), pp. 1153–1176.
- Moustafa, N. and Slay, J. (2015) 'UNSW-NB15: a comprehensive data set for network intrusion detection systems', *MilCIS*, pp. 1–6.
- Tavallaee, M. et al. (2009) 'A detailed analysis of the KDD CUP 99 data set', *IEEE CISDA*, pp. 1–6.
- He, H. and Garcia, E.A. (2009) 'Learning from imbalanced data', *IEEE Transactions on Knowledge and Data Engineering*, 21(9), pp. 1263–1284.