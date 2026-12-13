# 🏈 Beyond Straight-Line Speed: Combine Braking and Rookie WR Separation

\<p align="center">
&#x20; \<strong>Can a wide receiver's braking mechanics help explain the separation he creates?\</strong>
\</p>

\<p align="center">
&#x20; \<img src="images/project_cover.png" alt="NFL Combine Braking and Rookie WR Separation Project Cover" width="100%">
\</p>

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/Competition-NFL%20Big%20Data%20Bowl%202027-orange](https://img.shields.io/badge/Competition-NFL%20Big%20Data%20Bowl%202027-orange)">
&#x20; \<img src="[https://img.shields.io/badge/Language-Python-blue](https://img.shields.io/badge/Language-Python-blue)">
&#x20; \<img src="[https://img.shields.io/badge/Analysis-Statistical%20Modeling-purple](https://img.shields.io/badge/Analysis-Statistical%20Modeling-purple)">
&#x20; \<img src="[https://img.shields.io/badge/Status-Completed-success](https://img.shields.io/badge/Status-Completed-success)">
\</p>

---

## 📌 Project Overview

Straight-line speed is an important athletic attribute, but wide receivers also need to decelerate, change direction, and create separation from defenders.

This project investigates whether **Combine route deceleration is associated with rookie wide receiver separation on regular-season OUT routes**.

Using NFL Combine and player-tracking data, the study applies feature engineering, statistical analysis, multiple linear regression, leave-one-out cross-validation (LOOCV), and sensitivity analysis to explore the relationship between movement mechanics and on-field performance.

The analysis is exploratory and focuses on identifying useful signals rather than establishing causality.

## 🎯 Research Question

> Is Combine route deceleration associated with rookie wide receiver separation, after accounting for Combine weight?

### Key Objectives

- Investigate the association between Combine route deceleration and rookie OUT-route separation.
- Engineer a movement-based feature from Combine tracking data.
- Quantify the relationship using correlation and regression.
- Evaluate predictive performance using LOOCV.
- Examine model residuals, influential observations, and sensitivity.
- Understand the limitations of movement-based performance analysis.

---

## 📊 Key Findings

| Metric                           |  Result |
| -------------------------------- | ------: |
| Wide receivers analyzed          |      46 |
| Rookie OUT-route observations    |   1,310 |
| Spearman correlation (ρ)         | +0.3328 |
| Correlation p-value              |  0.0238 |
| Regression R²                    |  0.2416 |
| Adjusted R²                      |  0.2063 |
| Deceleration coefficient         | +0.1592 |
| Deceleration coefficient p-value |  0.0084 |
| LOOCV MAE                        |  0.2616 |
| LOOCV RMSE                       |  0.3539 |
| Mean-baseline MAE                |  0.3020 |
| Mean-baseline RMSE               |  0.3967 |

### Interpretation

The analysis found a positive association between the engineered Combine deceleration feature and mean rookie OUT-route separation.

After adjusting for Combine weight, the deceleration coefficient remained positive and statistically significant in the selected sample.

The regression model also performed modestly better than a mean-only baseline under leave-one-out cross-validation.

**The results suggest a potentially useful movement signal, but they do not prove that braking mechanics cause greater separation.**

---

## 📈 Visual Analysis

### 1. Combine Deceleration vs. Rookie Separation

\<p align="center">
&#x20; \<img src="images/figure_1_deceleration_vs_separation.png" width="100%" alt="Combine Deceleration vs Rookie Separation">
\</p>

The scatterplot examines the relationship between the engineered deceleration feature and mean separation on OUT routes. The positive trend is visible, although substantial player-to-player variation remains.

### 2. Actual vs. Predicted Separation

\<p align="center">
&#x20; \<img src="images/figure_2_actual_vs_predicted.png" width="100%" alt="Actual vs Predicted Separation">
\</p>

LOOCV predictions follow the central range of actual separation values but tend to compress extreme outcomes. The model is not precise for every player.

### 3. Residuals vs. Fitted Values

\<p align="center">
&#x20; \<img src="images/figure_3_residuals_vs_fitted.png" width="100%" alt="Residuals vs Fitted Values">
\</p>

Residual diagnostics are used to examine systematic patterns and assess the behavior of regression errors.

### 4. Normal Q-Q Plot

\<p align="center">
&#x20; \<img src="images/figure_4_residuals_qq.png" width="100%" alt="Normal Q-Q Plot of Regression Residuals">
\</p>

The Q-Q plot is used to evaluate departures from normality, particularly in the tails of the residual distribution.

---

## 🧪 Methodology

### Step 1 — Data Preparation

Competition datasets were used to connect Combine measurements, player information, player-play records, and regular-season tracking outcomes.

### Step 2 — Cohort Construction

- Focused on wide receivers.
- Used draft year as a proxy for rookie season.
- Selected OUT-route observations with available separation.
- Retained players with at least 10 qualifying OUT routes.
- Final analytical cohort: 46 players.

### Step 3 — Feature Engineering

Combine tracking data from the `DAGGER_ROUTE_LEFT` drill was used to calculate consecutive speed-change rates.

The most negative observed rate was identified for each attempt, and these attempt-level values were averaged per player to construct the deceleration feature.

This is an observed tracking-based proxy, not a direct measurement of maximum braking capacity.

### Step 4 — Statistical Analysis

- Spearman rank correlation
- Bootstrap confidence interval estimation
- Multiple linear regression
- Regression coefficient interpretation
- Residual diagnostics
- Influential observation analysis
- Sensitivity analysis

### Step 5 — Predictive Evaluation

The regression model was evaluated using Leave-One-Out Cross-Validation (LOOCV).

Model performance was compared with a mean-only baseline using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R²

### Step 6 — Robustness Checks

Sensitivity analyses were performed by excluding selected influential observations and high-residual players.

The positive deceleration coefficient remained positive across the examined variants, although model fit varied.

---

## 🛠️ Technologies Used

\<p>
&#x20; \<img src="[https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white](https://img.shields.io/badge/Python-3776AB?style=for-the-badge\&logo=python\&logoColor=white)">
&#x20; \<img src="[https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white](https://img.shields.io/badge/Pandas-150458?style=for-the-badge\&logo=pandas\&logoColor=white)">
&#x20; \<img src="[https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white](https://img.shields.io/badge/NumPy-013243?style=for-the-badge\&logo=numpy\&logoColor=white)">
&#x20; \<img src="[https://img.shields.io/badge/SciPy-8CAAE6?style=for-the-badge&logo=scipy&logoColor=white](https://img.shields.io/badge/SciPy-8CAAE6?style=for-the-badge\&logo=scipy\&logoColor=white)">
&#x20; \<img src="[https://img.shields.io/badge/Statsmodels-4051B5?style=for-the-badge](https://img.shields.io/badge/Statsmodels-4051B5?style=for-the-badge)">
&#x20; \<img src="[https://img.shields.io/badge/Scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white](https://img.shields.io/badge/Scikit--learn-F7931E?style=for-the-badge\&logo=scikitlearn\&logoColor=white)">
&#x20; \<img src="[https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge)">
\</p>

- Python
- Pandas
- NumPy
- SciPy
- Statsmodels
- Scikit-learn
- Matplotlib
- Seaborn
- Kaggle Notebooks

---

## 📂 Repository Structure

```text
nfl-combine-rookie-wr-separation/
│
├── README.md
├── LICENSE
├── .gitignore
│
├── notebooks/
│   └── nfl_big_data_bowl_2027_analysis.ipynb
│
├── reports/
│   └── project_summary.pdf
│
├── images/
│   ├── project_cover.png
│   ├── figure_1_deceleration_vs_separation.png
│   ├── figure_2_actual_vs_predicted.png
│   ├── figure_3_residuals_vs_fitted.png
│   └── figure_4_residuals_qq.png
│
└── src/
    └── README.md
```

---

## 📄 Project Report

📑 [View the Project Summary PDF](reports/project_summary.pdf)

💻 [Explore the Jupyter Notebook](notebooks/nfl_big_data_bowl_2027_analysis.ipynb)

🏆 [NFL Big Data Bowl 2027 Competition](https://www.kaggle.com/competitions/nfl-big-data-bowl-2027)

---

## ⚠️ Limitations

- The analytical cohort is relatively small, containing 46 players.
- Draft year is used as a proxy for rookie season.
- The minimum qualifying OUT-route threshold may introduce selection bias.
- Player-level mean separation hides play-to-play variation.
- The engineered deceleration measure may be affected by tracking noise and drill execution.
- LOOCV provides internal validation, not independent external validation.
- Observational relationships cannot establish causality.

The findings should therefore be interpreted as exploratory evidence.

---

## 🔍 Conclusion

This project explores how Combine route deceleration relates to rookie wide receiver separation.

The analysis identifies a positive association and modest predictive improvement over a mean-only baseline. However, considerable variability remains, and the model does not accurately capture all high- and low-separation outcomes.

The findings highlight the potential value of examining movement mechanics alongside traditional athletic measurements while emphasizing the importance of careful statistical interpretation.

---

## 👨‍💻 Author

**Garaga Sravan Revanth**

Aspiring Data Engineer | Data Analytics | Python | SQL | Azure

\<p>
&#x20; \<a href="[https://github.com/RevanthGaraga7](https://github.com/RevanthGaraga7)">GitHub Profile\</a>
\</p>

---

\<p align="center">   \<i>Exploring the relationship between athletic movement and football performance through data.\</i> \</p>
