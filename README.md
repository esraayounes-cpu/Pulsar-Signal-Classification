# Pulsar Signal Classification

Machine learning for classifying pulsar candidates from radio astronomy data.

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![Google Colab](https://img.shields.io/badge/Google-Colab-orange.svg)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-1.0+-green.svg)

---

## 📋 Project Overview

This project was developed as the **Capstone Project** for the **BRICS Astronomy Data Science Training Programme**.  
The goal was to apply machine learning skills to a real‑world astronomy problem: classifying pulsar candidates from radio telescope data.

Pulsars are rapidly rotating neutron stars that emit beams of radio waves. Detecting them is challenging because modern radio telescopes generate massive amounts of data, and real pulsar signals are extremely rare compared to Radio Frequency Interference (RFI) and noise. This project uses the **HTRU2 dataset** from the Parkes Radio Telescope to build and compare classification models.

---

## 📁 Dataset

| Property | Details |
|----------|---------|
| **Name** | HTRU2 (High Time Resolution Universe Survey) |
| **Telescope** | Parkes Radio Telescope, Australia (64m dish) |
| **Years** | 2009–2013 |
| **Total Candidates** | 17,898 |
| **Real Pulsars** | 1,639 (9.16%) |
| **Non-Pulsars** | 16,259 (90.84%) |
| **Features** | 8 numerical features |

### Feature Definitions

**Integrated Profile (IP)** – pulse shape:
- `Mean_IP` : mean amplitude
- `Std_IP` : signal variability
- `Kurtosis_IP` : peakedness (pulsars show high kurtosis)
- `Skewness_IP` : asymmetry (pulsars often asymmetric)

**DM-SNR Curve** – signal‑to‑noise ratio vs. Dispersion Measure (correction for interstellar delay):
- `Mean_DM_SNR` : average SNR
- `Std_DM_SNR` : SNR variation
- `Kurtosis_DM_SNR` : sharpness of the SNR peak
- `Skewness_DM_SNR` : asymmetry of the SNR distribution

📌 **Source:** [UCI Machine Learning Repository](https://archive.ics.uci.edu/ml/datasets/HTRU2)

---

## 🚀 Models Used

| Model | Description |
|-------|-------------|
| **Logistic Regression** | Baseline model – interpretable coefficients |
| **Random Forest** | Ensemble model with class weighting to handle imbalance |

---

## 📊 Results

| Model | Accuracy | Precision | Recall | F1‑Score | ROC‑AUC |
|-------|----------|-----------|--------|----------|---------|
| Logistic Regression | **97.96%** | **94.43%** | **82.62%** | **88.13%** | **97.10%** |
| Random Forest | **97.79%** | **87.61%** | **88.41%** | **88.01%** | **97.58%** |

> **Note:** Recall is the most critical metric here — in astronomy, missing a real pulsar is far worse than flagging some noise.

**Key Findings:**
- **Random Forest achieves higher recall (88.41%)** than Logistic Regression (82.62%), making it better at catching real pulsars.
- **Logistic Regression has higher precision (94.43%)** – meaning fewer false alarms, but at the cost of missing more real pulsars.
- **Kurtosis_IP** and **Skewness_IP** are the most important features – pulsars produce sharp, asymmetric signals.
- **Class imbalance** (only 9.2% pulsars) is the main challenge.

 

