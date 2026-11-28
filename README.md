<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/brand/hero-dark.webp">
    <img src="docs/brand/hero-light.webp" alt="Forecasting absenteeism: an earlier exploration with time-series analysis, feature engineering and machine learning. Beside the words, an illustration of a calendar with a few highlighted days flowing into a trend line with a dotted forecast and an uncertainty band, and two groups of plain pawn figures for two departments." width="100%">
  </picture>
</p>

<h1 align="center">Absenteeism Department ML Journey</h1>

<h3 align="center">Forecasting absenteeism for workforce planning, with time-series analysis, feature engineering and machine learning.</h3>
<p align="center"><em>An earlier learning exploration on confidential data, kept public to show where the later work started.</em></p>

<p align="center"><a href="reports/"><b>Read the reports</b></a> &nbsp;·&nbsp; <a href="https://github.com/soulipaco/Absenteeism-Model-Testing-ML-Journey"><b>The model-testing follow-up</b></a></p>

<p align="center">
  <img src="https://img.shields.io/badge/status-earlier_exploration-6b5bb5?style=flat-square&labelColor=1e2a32" alt="Status: earlier exploration">
  <img src="https://img.shields.io/badge/data-confidential,_not_included-6b5bb5?style=flat-square&labelColor=1e2a32" alt="Data: confidential, not included">
  <img src="https://img.shields.io/badge/Jupyter-notebooks-6b5bb5?style=flat-square&logo=jupyter&logoColor=white&labelColor=1e2a32" alt="Jupyter notebooks">
  <img src="https://img.shields.io/badge/Python-scikit--learn_·_XGBoost_·_LightGBM-6b5bb5?style=flat-square&logo=python&logoColor=white&labelColor=1e2a32" alt="Python: scikit-learn, XGBoost, LightGBM">
</p>

Absenteeism can significantly affect productivity in large organisations. This project analyses historical absenteeism data to find trends, patterns and predictive factors, so that workforce planning and resource allocation can rest on evidence.

<table>
  <tr>
    <td width="33%" valign="top"><b>What is here</b><br><sub>Two notebooks with their outputs, and the same analysis as PDF reports with visuals and key insights.</sub></td>
    <td width="34%" valign="top"><b>What is not</b><br><sub>The source data is confidential and intentionally not included, so the notebooks cannot be rerun as checked in. It is not a maintained production system: no pinned environment, tests or CI.</sub></td>
    <td width="33%" valign="top"><b>How to read it</b><br><sub>As an early stage of the work. The reproducible, tested systems that came later are in the <a href="https://github.com/soulipaco/technical-portfolio">technical portfolio</a>.</sub></td>
  </tr>
</table>

## Objectives

- Analyse absenteeism trends over time.
- Engineer features that improve model performance.
- Build and evaluate machine learning models for absenteeism prediction.

## What is inside

| Folder | Contents |
|---|---|
| [`notebooks/`](notebooks/) | The Jupyter notebooks: data preprocessing, feature engineering and the models. |
| [`reports/`](reports/) | PDF reports of the same work, with visuals and key insights for easy review. |
| [`data/`](data/) | A placeholder: the dataset is confidential and is not shared. |

## Methods

- **Time-series analysis:** trend, seasonality and residuals; ACF and PACF.
- **Feature engineering:** lag features and rolling windows.
- **Models:** Random Forest, XGBoost and LightGBM.
- **Evaluation:** MAE, MSE and R².

## Data

The dataset used in this project is **confidential** and cannot be shared. To repeat the analysis, use a similar absenteeism dataset, or get in touch to discuss the project.

## The stack

| | Its part here |
|---|---|
| ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) | pandas and NumPy for the data, scikit-learn, XGBoost and LightGBM for the models. |
| ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white) | The notebooks and their recorded outputs. |
| ![Matplotlib](https://img.shields.io/badge/Matplotlib_·_Seaborn-11557C?style=flat-square) | The charts in the notebooks and reports. |

---

<p align="center"><a href="https://github.com/soulipaco/technical-portfolio"><b>Technical portfolio</b></a>: the later, reproducible work &nbsp;·&nbsp; <a href="https://www.linkedin.com/in/onur-uslu-10621167/"><b>LinkedIn</b></a></p>
