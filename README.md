# Fuel-Gas-Emission
Prediction of NOx emissions.
# Fuel Gas Emission: NOx Prediction

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mahad-profile/Fuel-Gas-Emission/blob/main/notebooks/NOx_Prediction.ipynb)
![Python](https://img.shields.io/badge/Python-3.x-blue)
![License: Dataset CC BY 4.0](https://img.shields.io/badge/Dataset-CC%20BY%204.0-lightgrey)

Predicting hourly NOx emissions of a gas turbine from just **4 sensor readings** using machine learning.

> **Note:** This is a **simulated client case study** built on a public dataset. It is not a real client engagement.

---

## Table of Contents
1. [Scenario](#scenario)
2. [Dataset](#dataset)
3. [Approach](#approach)
4. [Results](#results)
5. [Key Insights and Recommendations](#key-insights-and-recommendations)
6. [NOx Predictor App](#nox-predictor-app)
7. [Limitations and Future Work](#limitations-and-future-work)
8. [Repository Structure](#repository-structure)
9. [How to Run](#how-to-run)
10. [Acknowledgements](#acknowledgements)

---

## Scenario
A power plant operator wants to estimate NOx emissions from existing plant data. A Predictive Emission Monitoring System (PEMS) can serve as a backup for costly continuous emission monitors. The operator also wants the system to be **cheap to run, using as few input sensors as possible**.

**Objectives**
1. Build a regression model that predicts NOx accurately.
2. Reduce the model to **at most 4 input features** without losing much accuracy.
3. Recommend how the operator should use the model.

## Dataset
- **Name:** Gas Turbine CO and NOx Emission Data Set
- **Source:** [UCI Machine Learning Repository](https://doi.org/10.24432/C5WC95)
- **Authors:** Kaya, H., Tüfekci, P., Uzun, E. (2019)
- **License:** CC BY 4.0
- **Used here:** a subset with 5,187 labelled rows (`train.csv`) and 2,224 unlabelled rows (`test.csv`). The full dataset has 36,733 rows.
- **Quality:** no missing values and no duplicate rows.

| Column | Meaning | Unit |
|---|---|---|
| AT / AP / AH | Ambient temperature / pressure / humidity | °C / mbar / % |
| AFDP | Air filter difference pressure | mbar |
| GTEP | Gas turbine exhaust pressure | mbar |
| TIT / TAT | Turbine inlet / after temperature | °C |
| TEY | Turbine energy yield | MWh |
| CDP | Compressor discharge pressure | bar* |
| CO | Carbon monoxide | mg/m³ |
| **NOX** | **Target: nitrogen oxides** | mg/m³ |

\* The source documents CDP in mbar, but its values (9.9 to 14.9) are only physically realistic as bar, so this project treats CDP as bar.

**Data limitation:** `test.csv` has no `NOX` column, so it cannot be used to measure accuracy. All metrics below come from a 20% hold-out split of `train.csv` (1,038 rows). `test.csv` is only used to generate predictions.

## Approach
1. **Data quality checks and exploratory analysis.**
2. **Model comparison:** four models trained on all 9 non-CO features (CO is excluded because it would require an additional gas analyzer).
3. **Hyperparameter tuning** of the best model (Histogram Gradient Boosting).
4. **Feature selection (9 to 4 features):** redundancy analysis (correlation, VIF) and a comparison of three selection methods. Selection used the training split only, keeping the hold-out set unbiased.
5. **Final 4-feature model**, interpreted with permutation importance.

## Results

### Step 1: Model comparison (all 9 features, hold-out validation)

| Model | CV R² | RMSE | MAE | R² |
|---|---|---|---|---|
| Hist Gradient Boosting | 0.885 | 3.39 | 2.17 | 0.905 |
| Random Forest | 0.886 | 3.54 | 2.16 | 0.896 |
| Ridge | 0.593 | 6.94 | 4.43 | 0.602 |
| Linear Regression | 0.594 | 6.95 | 4.49 | 0.602 |

Tree-based models reach an R² of about 0.90, while linear models reach only about 0.60, which shows that the sensor relationships are strongly non-linear. After tuning, Histogram Gradient Boosting reaches an RMSE of 3.34 and an R² of 0.908 with all 9 features. This tuned model is the reference for the next step.

### Step 2: Choosing 4 features

The six turbine sensors are strongly correlated with each other (0.74 to 0.99; GTEP, TEY and CDP are almost identical), so most of them add little information. Three ways of selecting 4 features were compared on the untouched hold-out set:

| Selection method | Features | RMSE | MAE | R² |
|---|---|---|---|---|
| All 9 features | AT, AP, AH, AFDP, GTEP, TIT, TAT, TEY, CDP | 3.34 | 2.14 | 0.908 |
| **Exhaustive search (4)** | **AT, AP, AH, TEY** | **3.82** | **2.40** | **0.880** |
| Top-4 importance | AT, GTEP, AH, TAT | 4.05 | 2.54 | 0.865 |
| Correlation pruning (4) | AT, AP, AH, GTEP | 4.38 | 2.58 | 0.842 |

**Exhaustive search** (all 255 combinations of 1 to 4 features, evaluated with 5-fold cross-validation) performed best and outperformed both shortcut methods.

![Error vs number of features](reports/figures/06_feature_selection_curve.png)

### Final model: AT, AP, AH, TEY

| Metric | Value |
|---|---|
| RMSE | **3.82** mg/m³ |
| MAE | **2.40** mg/m³ |
| R² | **0.880** |

About 84% of hold-out predictions fall within ±3.8 mg/m³. With an average NOx of about 67.7 mg/m³, the typical error is roughly 4 to 6%. Using 4 features instead of 9 costs only **0.028 of R²** (0.908 to 0.880).

![Actual vs predicted](reports/figures/07_actual_vs_predicted_4features.png)
![Feature importance](reports/figures/08_feature_importance_4features.png)

## Key Insights and Recommendations
1. **Four sensors are enough.** Three are ambient conditions (a low-cost weather station: AT, AP, AH) and one is TEY, the turbine's energy yield, which plants normally meter already. The remaining turbine sensors and the CO analyzer are not needed.
2. **Ambient temperature (AT) dominates**, followed by TEY. NOx and AT are negatively correlated (r = -0.65). This is a statistical pattern in this data, not proof of causation.
3. **Exhaustive search beat the shortcuts.** Importance scores are diluted when features are correlated: TEY ranked only 7th in the 9-feature model, but it becomes the second most important once its correlated twins are removed.
4. **Recommendation:** use the model as a *backup and validation tool* alongside the existing emission monitor, and track its errors over time. Do not use it as a full replacement before testing on genuinely new data.

## NOx Predictor App
A small web app lets a client enter the 4 readings and receive the estimated NOx.

- **Unit dropdown for every field:** temperature (°C, °F, K), pressure (mbar, hPa, kPa, Pa, bar, psi, atm, mmHg) and energy (MWh, kWh, GWh, GJ, MJ). Changing the unit converts the entered value automatically (e.g. 25 °C becomes 77 °F). The NOx result can be shown in mg/m³, µg/m³ or g/m³.
- **Allowed range under every field:** values outside the training range are blocked. They snap to the nearest limit when you leave the field, and Predict refuses them.
- **Operating-conditions notice:** the model was trained on one turbine in north-western Turkey (ambient temperature 2.2 to 34.5 °C).
- **Result card:** predicted NOx, a typical-error band, a LOWER / NORMAL / HIGHER level, and a position bar against 5,187 historical readings.

```bash
pip install -r requirements.txt
python src/train_model.py   # trains and saves models/nox_model.joblib
python app.py               # opens the app in your browser
```

## Limitations and Future Work
- **Single-region data.** The model was trained on one turbine in Turkey (ambient temperature 2.2 to 34.5 °C, pressure 996 to 1034 mbar). Tree-based models cannot extrapolate, so it must not be used for much hotter climates (for example Pakistan) without retraining on local plant data.
- **Random train/validation split.** The original data is time-ordered, so a time-based split would be a stricter test.
- **Single turbine and data subset.** The feature choice is based on this one dataset.
- **Close competition between subsets.** The top feature subsets are close (cross-validated RMSE 3.84 vs 3.87), so the final choice also leans on practicality (a weather station plus one turbine reading).
- **No labels for `test.csv`,** so its predictions are unverified.
- **Future work:** time-based validation, XGBoost / LightGBM, and SHAP explanations.

## Repository Structure
```
Fuel-Gas-Emission/
├── app.py                 # client prediction app (4 inputs, unit dropdowns)
├── src/train_model.py     # trains and saves the final 4-feature model
├── models/                # saved model
├── data/raw/              # train.csv, test.csv
├── notebooks/             # NOx_Prediction.ipynb
├── reports/
│   ├── figures/           # charts used in this README
│   ├── model_comparison.csv
│   ├── feature_selection_comparison.csv
│   └── predictions_test.csv
├── requirements.txt
└── README.md
```

## How to Run

**Google Colab:** click the badge at the top, choose *Runtime → Run all*, and upload `train.csv` and `test.csv` when prompted.

**Locally**
```bash
git clone https://github.com/mahad-profile/Fuel-Gas-Emission.git
cd Fuel-Gas-Emission
pip install -r requirements.txt
cp data/raw/*.csv notebooks/ && cd notebooks
jupyter notebook NOx_Prediction.ipynb
```

## Acknowledgements
**Dataset:** Kaya, H., Tüfekci, P., Uzun, E. (2019). *Gas Turbine CO and NOx Emission Data Set*. UCI Machine Learning Repository. https://doi.org/10.24432/C5WC95. Licensed under CC BY 4.0.

**Related paper:** *Predicting CO and NOx emissions from gas turbines: novel data and a benchmark PEMS*, Turkish Journal of Electrical Engineering and Computer Sciences, 27(6), 2019.
