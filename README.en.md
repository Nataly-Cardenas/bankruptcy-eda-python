# Corporate Bankruptcy Prediction · EDA in Python

[Español](README.md) · **English**

<p align="center">
  <a href="https://nataly-cardenas.github.io/bankruptcy-eda-python/"><img src="https://raw.githubusercontent.com/Nataly-Cardenas/Nataly-Cardenas/main/assets/proyectos/bankruptcy-eda-python-en.svg" width="100%" alt="Warning signs of bankruptcy: exploratory analysis in Python"/></a>
</p>

<p align="center">
  <a href="https://nataly-cardenas.github.io/bankruptcy-eda-python/"><img src="https://img.shields.io/badge/Read%20the%20book-0601AB?style=for-the-badge" alt="Read the book"/></a>
  <a href="https://dashboardvisualitation.vercel.app"><img src="https://img.shields.io/badge/Dashboard-2044FA?style=for-the-badge" alt="Dashboard"/></a>
  <a href="https://archive.ics.uci.edu/dataset/572/taiwanese+bankruptcy+prediction"><img src="https://img.shields.io/badge/UCI%20data-776EFE?style=for-the-badge" alt="UCI data"/></a>
  <img src="https://img.shields.io/badge/Python%20%C2%B7%20Jupyter%20Book-0601AB?style=for-the-badge" alt="Python and Jupyter Book"/>
</p>

Exploratory analysis of **what sets bankrupt companies apart**, based on their financial statements. It uses the *Taiwanese Bankruptcy Prediction* dataset: 6,819 companies listed on the Taiwan Stock Exchange (1999–2009) and 95 financial ratios. It is the foundation for the project's predictive model and dashboard.

*The notebook and the book are in Spanish.*

## Main findings

The whole analysis uses only the 5,455 training companies, so no information leaks from the test set.

- **Bankruptcy is rare:** 176 companies, 3.23%.
- **81 of the 93 numeric ratios differ** between bankrupt and solvent companies (Mann-Whitney U with Holm correction).
- **More profitability, less bankruptcy; more debt, more bankruptcy.** These are the two groups of variables most related to the outcome.
- **No single ratio is enough:** the highest correlation is moderate (|ρ| = 0.236), so signals should be combined.
- **There is a lot of redundancy:** 55 pairs of ratios have a correlation of 0.80 or higher.

| Ratio | Spearman ρ with bankruptcy |
|---|:---:|
| *Persistent EPS in the Last Four Seasons* | −0.236 |
| *Net Income to Total Assets* | −0.232 |
| *Total debt/Total net worth* | +0.223 |
| *Borrowing dependency* | +0.222 |
| *Debt ratio %* | +0.220 |

> [!NOTE]
> These are associations, not causes. With this many companies, a difference can be significant and still be small.

## What the analysis covers

| Section | Contents |
|---|---|
| ETL and quality | Loading, structure, missing values and duplicates |
| Train / test split | Stratified 80/20 split, before exploring |
| Univariate | Distribution, statistics, skewness and outliers of each variable |
| Bivariate | Comparison against bankruptcy, Mann-Whitney U, Fisher's exact test and Holm correction |
| Multivariate | Spearman correlations and multicollinearity |

## Files

| File | What it contains |
|---|---|
| `EDA.ipynb` | The full analysis, with its outputs |
| `index.md` | Introduction, objectives and theoretical framework |
| `train_test_split.pkl` | Train/test split used for modeling |
| `_config.yml`, `_toc.yml`, `style/` | Jupyter Book configuration and styles |

## Building the book

```bash
git clone https://github.com/Nataly-Cardenas/bankruptcy-eda-python.git
cd bankruptcy-eda-python
pip install -r requirements.txt
jupyter-book build .
```

The book is written to `_build/html/index.html` and uses the saved outputs, without running the analysis again. To run the notebook, download the [UCI data](https://archive.ics.uci.edu/dataset/572/taiwanese+bankruptcy+prediction) and change the `read_csv()` path.

## The full project

| Stage | Repository |
|---|---|
| **EDA in Python** | this repository |
| EDA in R | [BancarrotaEmpresarial_R](https://github.com/lauraformore/BancarrotaEmpresarial_R) |
| Modeling | [bankruptcy-prediction-ml](https://github.com/Nataly-Cardenas/bankruptcy-prediction-ml) |
| Dashboard | [DASH_VIZ](https://github.com/lauraformore/DASH_VIZ) |

## Authors

- **Laura Rivera** · [GitHub](https://github.com/lauraformore)
- **Natalý Cárdenas** · [GitHub](https://github.com/Nataly-Cardenas)

Department of Mathematics, Physics and Data Science, Universidad del Norte. Course: Data Visualization. Originally published at [lauraformore/BancarrotaEmpresarial_VIZ](https://github.com/lauraformore/BancarrotaEmpresarial_VIZ).
