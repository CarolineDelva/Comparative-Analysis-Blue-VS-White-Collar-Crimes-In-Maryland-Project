

# DSAN-5000 • A Tale of Two Crimes 
## Caroline Delva, Melissa Lima

**Comparative analysis of blue-collar vs. white-collar crime in Maryland using classical stats, supervised models, and k-means clustering**

## Overview

This project investigates disparities in how blue-collar and white-collar crimes manifest across Maryland counties and how demographic factors (race, gender), attractiveness, and crime type relate to observed outcomes reported in the literature. We analyze:

* **Blue-collar crime** (FBI UCR, 2022; Maryland subset)
* **White-collar crime** (The New Inquiry’s WCCEWS dataset and derived features)

We combine **exploratory analysis**, **classical inference (ANOVA, t-tests, chi-square)**, **supervised learning** (linear regression with WLS, gradient boosting), and **unsupervised learning** (k-means) to assess patterns and to label counties as **low / mid / high risk** under different definitions.

> Reality check: white-collar crime is systematically **under-reported**. Treat comparisons across crime types with caution—signals differ partly because measurement differs.

---

## Key Findings (plain English)

* **Race & gender (blue-collar):** Arrest counts and offense values differ by race and by gender, with **males substantially higher** than females. Reported tests (e.g., one-way ANOVA and t-tests) show **p < .001** in multiple slices, indicating statistically detectable differences in the UCR data.
* **Age & county effects (blue-collar):** Offense values vary **significantly across age groups and across counties** (ANOVA p < .001).
* **White-collar geographic patterning:** Chi-square tests on binned counts and per-capita rates suggest **no strong county-level separation** (as reported), consistent with noisier and sparser measurement.
* **Supervised learning – white-collar:**

  * **OLS residuals show heteroskedasticity** → switching to **WLS** is appropriate.
  * WLS yields **R² ≈ 0.463** predicting white-collar rate per capita from **population density** (signal exists but is modest).
* **Supervised learning – blue-collar:**

  * Simple linear model on counts performs poorly (**MSE ≈ 322,439**) → **gradient boosting** with extra features improves fit (**R² ≈ 0.935**, **RMSE ≈ 146**).
  * Feature importance example: \~**68%** for crime\_rate\_per\_capita, \~**32%** for population\_density.
* **Unsupervised learning:**

  * **k-means (k=3)** on standardized features (per-capita rate, population density, counts) produces interpretable clusters:

    * low-rate / moderate-density / low-count,
    * higher-rate / low-density / high-count,
    * very low-rate / high-density / moderate-count.
  * For white-collar, clusters mostly reflect **data scarcity and density differences** more than clean geographic risk “hotspots”.

**Bottom line:** Blue-collar patterns are clearer and easier to model from publicly available data. White-collar patterns are blurred by reporting and detection gaps; any “risk map” should be treated as **indicative, not definitive**.

---

## Data Sources

* **Blue-collar:** FBI Uniform Crime Reporting (UCR) — *Uniform Crime Reporting Program Data: Arrests by Age, Sex, and Race, United States, 2022 (ICPSR 39062)*.
* **White-collar:** The New Inquiry **WCCEWS** dataset (white-collar crime early-warning system) + derived features.
* **Engineered features:** `population_density` = population / area\_km; various county-level aggregations and per-capita rates.

---

## Methods (what we actually did)

**Classical inference**

* One-way **ANOVA** across race, age, county for blue-collar offense values.
* **t-tests** for gender differences.
* **Chi-square** tests for binned white-collar counts and per-capita rates across counties.

**Supervised learning**

* **Linear Regression → WLS** (to address heteroskedastic residuals) for white-collar per-capita rate \~ population\_density.
* **Gradient Boosting Regression** for blue-collar counts with additional features (improves MSE and R² substantially).

**Unsupervised learning**

* **k-means (k=3)** on standardized features (per-capita rate, population density, counts) to classify counties into low/mid/high risk groupings.

**Validation**

* Standard train/test split where applicable, residual diagnostics (plots), and feature importance for tree-based models.

---

## Technical Details

### Requirements

* Python 3.10+
* Common DS stack: `pandas`, `numpy`, `scikit-learn`, `statsmodels`, `matplotlib` (and/or `plotly`), `scipy`, `jupyterlab`.

If you use a `requirements.txt`:

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```

### Project structure (suggested)

```
.
├─ data/
│  ├─ raw/                
│  └─ processed/         
├─ notebooks/
│  ├─ 01_eda.ipynb
│  ├─ 02_supervised_models.ipynb
│  └─ 03_kmeans_clustering.ipynb
├─ src/
│  ├─ preprocess.py
│  ├─ features.py
│  └─ modeling.py
├─ reports/
│  ├─ figures/
│  └─ DSAN5000_report.pdf  # if provided
└─ README.md
```

### Reproduce the analysis

```bash
# 1) Place raw data
#   - UCR Maryland subset (2022)
#   - White-collar dataset
# into data/raw/

# 2) Preprocess & feature engineering
python -m src.preprocess
python -m src.features

# 3) Run notebooks or scripts
jupyter lab
# open notebooks/01_eda.ipynb, 02_supervised_models.ipynb, 03_kmeans_clustering.ipynb
```

---

## Objective

Assess whether Maryland counties can be labeled **low/mid/high risk** for blue- vs. white-collar crimes and examine how race, gender, attractiveness, and crime type relate to outcomes reported in prior research. The goal is **not** to blame populations, but to surface measurable differences and data gaps that matter for policy.

---

## Call to Action

* Treat **white-collar** offenses with the same measurement rigor as blue-collar (standardized reporting, auditing, and public release).
* Use models **responsibly**: avoid simplistic policing/charging inferences; focus on **measurement improvement** and **equitable policy**.

---

## Limitations & Ethics (read before using the results)

* **Under-reporting and detection bias** for white-collar crime → weak signals, noisy labels.
* County-level analysis risks **ecological fallacy**; do not infer individual culpability.
* k-means clusters are **relative** to features supplied; they are not causal.
* Differences across race/gender likely reflect **social, policing, and judicial processes**, not inherent propensities.
* Reproducibility depends on **exact data pulls** (UCR updates annually). Document your versions.

---

## Report & Materials

* Full narrative write-up (PDF) and figures: add under `reports/` when finalized.
* Selected visualizations are generated in the notebooks.

---


## How to Cite

> *DSAN-5000: A Tale of Two Crimes — Comparative analysis of blue- vs. white-collar crime in Maryland.* (2025).




