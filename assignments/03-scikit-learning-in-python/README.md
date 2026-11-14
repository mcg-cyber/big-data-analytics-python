# Supervised Learning — KNN Classification and Linear Regression

Jupyter notebook solution for **Assignment 4**. The work follows the two parts of the provided notebook: **(1) VIP customer classification with k-nearest neighbors** and **(2) ecommerce customer spending with linear regression**. The regularization section is explicitly deferred in the original assignment.

## Files

- `3Ass_Knn_Regression26_Solved.ipynb` — notebook with executable solutions, visualizations, and explanations.
- `vip_client.csv` — required dataset for Part 1, **not included in this repository**.
- `Ecommerce.xlsx` — required dataset for Part 2, **not included in this repository**.

## Running in Google Colab

1. Upload the notebook to [Google Colab](https://colab.research.google.com/).
2. In the **Files** sidebar, upload `vip_client.csv` and `Ecommerce.xlsx` into the runtime's `/content` directory. They should be in the same working directory as the notebook.
3. Run the notebook **from the top**, using **Runtime → Run all**. The notebook loads both datasets with relative paths.
4. Review the generated tables, plots, model scores, and interpretation statements before submitting or committing your work.

Note: Files uploaded into the Colab runtime can disappear after the runtime is reset or disconnected, so reupload them as needed.

## Requirements

- Python 3
- pandas, NumPy, Matplotlib, Seaborn, scikit-learn
- openpyxl (for `.xlsx` reading)

In a regular Python environment, install dependencies with:

```bash
python -m pip install pandas numpy matplotlib seaborn scikit-learn openpyxl jupyter
```

## Part 1 — VIP customer classification

The `vip_client.csv` file should contain:

| Column | Description |
| --- | --- |
| `count` | Average number of monthly visits |
| `sum` | Average purchase amount |
| `vip` | VIP indicator: 1 for VIP; 0 for non-VIP |

The notebook inspects the data, plots VIP and non-VIP customers, marks customers A–E, fits a five-neighbor classifier, predicts the five labels, and compares predictions across different k values. Classifications and graphical conclusions are calculated from the CSV at runtime.

**Customer feature values:** A `(3.4, 30)`, B `(3.2, 40)`, C `(3.7, 33)`, D `(3.5, 50)`, E `(1.5, 60)`.

## Part 2 — Ecommerce spending regression

The `Ecommerce.xlsx` file should contain the numerical columns:

- `Avg. Session Length`
- `Time on App`
- `Time on Website`
- `Length of Membership`
- `Yearly Amount Spent` (target)

The notebook loads and explores the data, creates a pairplot, checks feature correlations, performs a **60/40 train/test split** (`random_state=101`), and trains a linear regression model. It reports coefficients, predictions, residuals, test R²/MSE/RMSE, and five-fold cross-validation statistics. It then drops the feature with the smallest standardized coefficient impact, fits a second model, and compares the two.

**Interpretation notes:** Coefficients represent associations when holding other predictors constant, not demonstrated causal effects. Since features have different units, standardized coefficient impacts are used when deciding which feature to remove. Quantiles of five cross-validation scores are not a formal 99% statistical confidence interval.

## Data and reproducibility

The source datasets were not provided with the notebook. No scores, predicted VIP labels, plots, or dataset-specific conclusions are presented as precomputed results; they are generated when the data files are supplied and the notebook is executed. The `.ipynb` is saved without cell/notebook metadata, cached outputs, or execution counts.

To keep datasets out of Git, use a `.gitignore` containing:

```gitignore
vip_client.csv
Ecommerce.xlsx
.ipynb_checkpoints/
__pycache__/
```

Only include the datasets in a public repository if you have permission to redistribute them.
