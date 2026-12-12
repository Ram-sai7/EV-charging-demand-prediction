# EV_ML_24080366
# ⚡ Predicting EV Charging Demand Using Machine Learning

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Ram-sai7/EV-charging-demand-prediction/blob/main/code.ipynb)
![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-orange?logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-Gradient%20Boosting-green)
![License](https://img.shields.io/badge/License-CC0--1.0-lightgrey)

Predicting the **energy delivered (kWh) per EV charging session** using Linear Regression, Random Forest and XGBoost, trained on a dataset of **~1.97 million charging records**.

As EV adoption grows, accurate demand forecasting matters for **grid stability, energy management and charging infrastructure planning**. This project compares three models across two feature settings to find out what actually drives predictive accuracy.

---

## 📌 Key results

| Model | R² (Baseline) | R² (Tuned) |
|---|:---:|:---:|
| Linear Regression | 0.284 | 0.284 |
| Random Forest | 0.312 | **0.410** |
| **XGBoost** | **0.409** | **0.411** |

- 🏆 **XGBoost** gave the best overall performance, with Random Forest close behind after tuning
- 📈 **Hyperparameter tuning** helped Random Forest the most (+0.098 R²)
- ⏱️ **Charging duration** was by far the strongest predictor; engineered time features added little

---

## 🗂️ Dataset

Synthetic EV charging dataset from **Mendeley Data**, fully anonymised with no personal data.

| Column | Description |
|---|---|
| `connectionTime_decimal` | Hour of connection (decimal format) |
| `chargingDuration` | Session length in hours |
| `kWhDelivered` | Energy delivered: **target variable** |
| `dayIndicator` | Day index used to derive time features |

**~1.97M records · no missing values · 200k sampled for training**

---

## 🔬 Approach

1. **Exploratory data analysis:** distributions, correlations and scatter plots
2. **Preprocessing:** sampling and missing-value checks
3. **Feature engineering:** `hour`, `weekday` and `peakHour` derived from connection time
4. **Train/test split:** 80/20
5. **Two experiments:** with and without the engineered time features
6. **Modelling:** baseline training, then **GridSearchCV** hyperparameter tuning
7. **Evaluation:** MAE, RMSE and R² across all **12 trained models** (3 models × 2 feature sets × baseline/tuned)

---

## 🛠️ Tools

`Python` · `pandas` · `NumPy` · `scikit-learn` · `XGBoost` · `Matplotlib` · `Seaborn` · `Jupyter`

---

## ▶️ How to run

**Option 1: Google Colab (easiest)**
Click the **Open in Colab** badge at the top of this page.

**Option 2: Run locally**
```bash
git clone https://github.com/Ram-sai7/EV-charging-demand-prediction.git
cd EV-charging-demand-prediction
pip install numpy pandas matplotlib seaborn scikit-learn xgboost jupyter
```
Unzip `Electric Vehicle Charging Dataset.zip` into the same folder, then run:
```bash
jupyter notebook code.ipynb
```

---

## 📁 Project structure

```
├── code.ipynb                            # Full analysis and modelling notebook
├── Electric Vehicle Charging Dataset.zip # Dataset (unzip before running)
├── LICENSE
└── README.md
```

---

## 🔮 Future work

- Test the models on **real-world** EV charging data
- Add richer features: **weather, vehicle type, station location**
- Try **LSTM / deep learning** for sequential demand forecasting
- Use **SHAP** to explain model predictions

---

## 📚 References

- Shahriar et al. (2021). *Prediction of EV Charging Behavior Using Machine Learning.* IEEE Access.
- Shahriar et al. (2020). *Machine Learning Approaches for EV Charging Behavior: A Review.* IEEE Access.
- Bharathi et al. (2025). *Prediction of EV Charging Behaviour Using Data-Driven Methodology.* IEEE.
- S, A.D. et al. (2024). *Predictive Management of EV Charging Stations Using Machine Learning.* IEEE.
- Chen & Guestrin (2016). *XGBoost: A Scalable Tree Boosting System.* KDD '16.
- Pedregosa et al. (2011). *Scikit-learn: Machine Learning in Python.* JMLR, 12, 2825–2830.

---

👤 **Ram Sai Sayani**: MSc Data Science, University of Hertfordshire
[LinkedIn](https://www.linkedin.com/in/ramsaisayani) · [GitHub](https://github.com/Ram-sai7)
