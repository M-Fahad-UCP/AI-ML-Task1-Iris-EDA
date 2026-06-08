# Task 1 — Exploring and Visualizing the Iris Dataset

**DevelopersHub Corporation — AI/ML Engineering Internship**

## Objective
Learn how to load, inspect, and visualize a dataset to understand data trends and
distributions. No predictive model is built here — the goal is to *understand the
data* through descriptive statistics and plots.

## Dataset
The classic **Iris** dataset: 150 flower samples across 3 species (*setosa*,
*versicolor*, *virginica*), each described by 4 numeric features (sepal
length/width, petal length/width). Loaded via **seaborn**, with a **scikit-learn**
fallback so the notebook also runs offline.

## What the notebook does
- Loads the data with pandas; prints `.shape`, column names, and `.head()`.
- Summary statistics with `.info()` and `.describe()`; class-balance check.
- **Visualizations:** scatter plots / pairplot (feature relationships),
  histograms (distributions), box plots (outliers), and a correlation heatmap.
- Built with **matplotlib** and **seaborn**.

## Key findings
- Clean, balanced data — 50 samples per species, no missing values.
- **Petal length & width** separate the species almost perfectly; *setosa* is
  linearly separable. Sepal features overlap much more.
- Petal length & width are highly correlated (~0.96).

## How to run
```bash
pip install -r requirements.txt
jupyter notebook Task1_Iris_EDA.ipynb   # or open in VS Code and "Run All"
```

## Files
- `Task1_Iris_EDA.ipynb` — the notebook (saved with outputs)
- `requirements.txt`, `.gitignore`
