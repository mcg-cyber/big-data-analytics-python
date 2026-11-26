# Clustering Assignment

This notebook explores unsupervised learning using two datasets: Palmer Penguins and MovieLens films.

## Contents

**Part 1 – Palmer Penguins**

- Load and clean penguin measurements.
- Explore the data with scatter plots and pair plots.
- Use K-Means to group the penguins into three clusters.
- Compare the clusters with the known species using cross-tabulations.
- Compare the original measurements with MaxAbsScaler and MinMaxScaler.
- Plot the clusters and their centroids.

**Part 2 – MovieLens films**

- Load movie genre data from `movieLens.txt`.
- Use the genre flags for hierarchical clustering with complete linkage.
- Display full and truncated dendrograms.
- Extract clusters by cutting the dendrogram at distance 2.7.
- Compare cluster sizes, film titles, and common genres.
- Experiment with different cut heights and linkage methods.

## Files

- `26_5_Clustering_Solved.ipynb` – completed notebook
- `movieLens.txt` – film metadata and binary genre indicators
- `README.md` – project notes and instructions

## How to run

1. Open `26_5_Clustering_Solved.ipynb` in Google Colab or Jupyter.
2. Keep `movieLens.txt` in the same working directory as the notebook. In Colab, upload the text file to the session's Files area before running Part 2.
3. Run the cells in order. The notebook contains a `%pip install -q palmerpenguins` cell to install the penguin dataset loader.
4. If using local Jupyter, install the other packages if needed:

   ```bash
   pip install numpy pandas matplotlib seaborn scipy scikit-learn palmerpenguins
   ```

The notebook has no stored outputs; run it to generate the charts and tables.

## Results and observations

In the MovieLens dataset, there are **1,682 films**. Complete-linkage clustering at a distance threshold of **2.7** produces **7 clusters** with **646, 100, 264, 9, 322, 136, and 205** films. Some clusters mainly contain genres such as drama or comedy, but many films belong to several genres, so the groups are not perfectly separated.

Changing the cut height also changes the number of clusters. With complete linkage, thresholds of 2.0, 2.5, 2.7, and 3.0 produce 32, 14, 7, and 3 clusters respectively.

For the penguin dataset, the notebook compares the clustering before and after scaling. The cross-tabulations and cluster-purity calculations help check which preprocessing method corresponds most closely to the species labels. Those results should be inspected after running Part 1.

## Notes

K-Means finds groups from numerical features, without using the species labels during training. Hierarchical clustering builds a tree of similarities, and the chosen cut height determines the final groups. The results can be affected by feature scaling, the number of clusters, and the clustering method.
