# Assignment 4 — Song Popularity Prediction

This notebook is part of the *Introduction to Big Data Analytics* course. The goal is to use logistic regression to estimate whether a song reaches the **Billboard Hot 100 Top 10** (`Top10 = 1`) or not (`Top10 = 0`).

## Dataset

The assignment uses `songs.csv`, containing song information and audio features. According to the assignment description, it includes Top 10 songs from 1990–2010 and a sample of other songs. The notebook expects the file to be named `songs.csv` in the same working directory. The CSV itself is **not included** here.

## What the notebook does

1. Loads the dataset with Pandas, inspects its dimensions, columns and target counts.
2. Excludes identifiers (`year`, `songtitle`, `artistname`, `songID`, `artistID`) and uses `Top10` as the target.
3. Splits the data into training and test sets with a fixed random seed and stratification.
4. Applies `StandardScaler`, fitted only on the training features.
5. Trains logistic regression and examines its positive and negative coefficients.
6. Evaluates test predictions using a classification report, confusion matrix and accuracy.
7. Calculates precision and recall directly from the confusion matrix.
8. Lists test songs whose predicted Top 10 probability is above 0.7, with their actual labels.
9. Plots the ROC curve and calculates AUC.

## Libraries

- Python 3
- pandas and NumPy
- scikit-learn
- Matplotlib

## Running the notebook

1. Place `songs.csv` in the same folder as `4_Songs_26_Solved.ipynb` (or update the `path` variable in the first code cell).
2. Open the notebook in Jupyter Notebook or Google Colab.
3. If using Colab, upload `songs.csv` to the session, or set `path` to its Drive location.
4. Run cells from top to bottom.

If the dataset contains new missing or nonnumeric feature values, handle those before fitting the model. The supplied notebook uses the assignment's numeric-feature setup and does not silently remove rows or impute data.

## What I learned / key ideas

- **Logistic regression** is used for binary classification and returns estimated class probabilities.
- **Scaling** prevents features with larger numerical ranges from dominating regularized model fitting; learn scaling parameters from training data only.
- **Coefficients** show how features are associated with the log-odds of a Top 10 hit within the model, not necessarily cause and effect.
- **Precision** is the share of predicted hits that really are hits; **recall** is the share of real hits the model correctly finds.
- **ROC and AUC** evaluate how well the predicted probabilities distinguish the two classes across different thresholds.

## Results and limitations

The notebook was completed and checked for Python syntax, but **no performance numbers or song names are reported here** because `songs.csv` was not provided for execution. The code prints results when run with the correct dataset. These results should be interpreted with the class balance and the limitations of the dataset in mind. A predicted probability is a model estimate, not a guarantee of chart success.
