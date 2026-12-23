# Predicción de bancarrota empresarial · EDA en Python

<details>
<summary><b>🇬🇧 Read in English</b></summary>
<br>

**Corporate Bankruptcy Prediction · EDA in Python**


<p align="center">
  <a href="https://nataly-cardenas.github.io/bankruptcy-eda-python/"><img src="https://raw.githubusercontent.com/Nataly-Cardenas/Nataly-Cardenas/main/assets/proyectos/bankruptcy-eda-python-en.svg" width="100%" alt="Warning signs of bankruptcy: exploratory analysis in Python"/></a>
</p>

<p align="center">
  <a href="https://nataly-cardenas.github.io/bankruptcy-eda-python/"><img src="https://img.shields.io/badge/Read%20the%20book-0601AB?style=for-the-badge" alt="Read the book"/></a>
  <a href="https://github.com/Nataly-Cardenas/bankruptcy-dashboard-dash"><img src="https://img.shields.io/badge/Dashboard-2044FA?style=for-the-badge" alt="Dashboard"/></a>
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

> **Note:** These are associations, not causes. With this many companies, a difference can be significant and still be small.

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
| EDA in R | [bankruptcy-eda-r](https://github.com/Nataly-Cardenas/bankruptcy-eda-r) |
| Modeling | [bankruptcy-prediction-ml](https://github.com/Nataly-Cardenas/bankruptcy-prediction-ml) |
| Dashboard | [bankruptcy-dashboard-dash](https://github.com/Nataly-Cardenas/bankruptcy-dashboard-dash) |

## Authors

- **Laura Rivera** · [GitHub](https://github.com/lauraformore)
- **Natalý Cárdenas** · [GitHub](https://github.com/Nataly-Cardenas)

Department of Mathematics, Physics and Data Science, Universidad del Norte. Course: Data Visualization. Originally published at [lauraformore/BancarrotaEmpresarial_VIZ](https://github.com/lauraformore/BancarrotaEmpresarial_VIZ).

</details>

<details open>
<summary><b>🇪🇸 Español</b></summary>
<br>

<p align="center">
  <a href="https://nataly-cardenas.github.io/bankruptcy-eda-python/"><img src="https://raw.githubusercontent.com/Nataly-Cardenas/Nataly-Cardenas/main/assets/proyectos/bankruptcy-eda-python.svg" width="100%" alt="Señales de quiebra: análisis exploratorio en Python"/></a>
</p>

<p align="center">
  <a href="https://nataly-cardenas.github.io/bankruptcy-eda-python/"><img src="https://img.shields.io/badge/Leer%20el%20libro-0601AB?style=for-the-badge" alt="Leer el libro"/></a>
  <a href="https://github.com/Nataly-Cardenas/bankruptcy-dashboard-dash"><img src="https://img.shields.io/badge/Dashboard-2044FA?style=for-the-badge" alt="Dashboard"/></a>
  <a href="https://archive.ics.uci.edu/dataset/572/taiwanese+bankruptcy+prediction"><img src="https://img.shields.io/badge/Datos%20UCI-776EFE?style=for-the-badge" alt="Datos UCI"/></a>
  <img src="https://img.shields.io/badge/Python%20%C2%B7%20Jupyter%20Book-0601AB?style=for-the-badge" alt="Python y Jupyter Book"/>
</p>

Análisis exploratorio que busca **qué distingue a las empresas que quiebran** a partir de sus estados financieros. Usa el dataset *Taiwanese Bankruptcy Prediction*: 6.819 empresas de la Bolsa de Taiwán (1999–2009) y 95 ratios financieros. Es la base del modelo predictivo y del dashboard del proyecto.

## Hallazgos principales

Todo el análisis usa solo las 5.455 empresas de entrenamiento, para no filtrar información de la prueba.

- **La quiebra es poco frecuente:** 176 empresas, el 3,23 %.
- **81 de los 93 ratios numéricos difieren** entre empresas quebradas y solventes (Mann-Whitney U con corrección de Holm).
- **Más rentabilidad, menos quiebra; más deuda, más quiebra.** Son los dos grupos de variables más relacionados con el resultado.
- **Ningún ratio basta por sí solo:** la correlación más alta es moderada (|ρ| = 0,236), así que conviene combinar señales.
- **Hay mucha redundancia:** 55 pares de ratios tienen una correlación de 0,80 o más.

| Ratio | ρ de Spearman con la quiebra |
|---|:---:|
| *Persistent EPS in the Last Four Seasons* | −0,236 |
| *Net Income to Total Assets* | −0,232 |
| *Total debt/Total net worth* | +0,223 |
| *Borrowing dependency* | +0,222 |
| *Debt ratio %* | +0,220 |

> **Nota:** Son asociaciones, no causas. Con tantas empresas, una diferencia puede ser significativa y aun así pequeña.

## Qué incluye el análisis

| Sección | Contenido |
|---|---|
| ETL y calidad | Carga, estructura, valores faltantes y duplicados |
| División train / test | Partición 80/20 estratificada, antes de explorar |
| Univariado | Distribución, estadísticas, sesgo y valores atípicos de cada variable |
| Bivariado | Comparación con la quiebra, Mann-Whitney U, prueba exacta de Fisher y corrección de Holm |
| Multivariado | Correlaciones de Spearman y multicolinealidad |

## Archivos

| Archivo | Qué contiene |
|---|---|
| `EDA.ipynb` | El análisis completo, con sus salidas |
| `index.md` | Presentación, objetivos y marco teórico |
| `train_test_split.pkl` | División de entrenamiento y prueba que usa el modelado |
| `_config.yml`, `_toc.yml`, `style/` | Configuración y estilos del Jupyter Book |

## Cómo construir el libro

```bash
git clone https://github.com/Nataly-Cardenas/bankruptcy-eda-python.git
cd bankruptcy-eda-python
pip install -r requirements.txt
jupyter-book build .
```

El libro queda en `_build/html/index.html` y usa las salidas guardadas, sin volver a ejecutar el análisis. Para ejecutar el notebook, descarga los [datos de UCI](https://archive.ics.uci.edu/dataset/572/taiwanese+bankruptcy+prediction) y cambia la ruta de `read_csv()`.

## El proyecto completo

| Etapa | Repositorio |
|---|---|
| **EDA en Python** | este repositorio |
| EDA en R | [bankruptcy-eda-r](https://github.com/Nataly-Cardenas/bankruptcy-eda-r) |
| Modelado | [bankruptcy-prediction-ml](https://github.com/Nataly-Cardenas/bankruptcy-prediction-ml) |
| Dashboard | [bankruptcy-dashboard-dash](https://github.com/Nataly-Cardenas/bankruptcy-dashboard-dash) |

## Autoras

- **Laura Rivera** · [GitHub](https://github.com/lauraformore)
- **Natalý Cárdenas** · [GitHub](https://github.com/Nataly-Cardenas)

Departamento de Matemáticas, Física y Ciencia de Datos, Universidad del Norte. Asignatura: Visualización de Datos. Publicado originalmente en [lauraformore/BancarrotaEmpresarial_VIZ](https://github.com/lauraformore/BancarrotaEmpresarial_VIZ).

</details>
