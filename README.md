# Mall Customer Segmentation --- Unsupervised Learning PR 1

This project explores customer segmentation using three unsupervised
learning algorithms on the **Mall Customer Segmentation** dataset:

-   K-Means Clustering
-   Agglomerative Hierarchical Clustering (Ward linkage)
-   DBSCAN (Density-Based Spatial Clustering of Applications with Noise)

The work follows the seven tasks outlined in the **Red & White Skill
Education --- PR 1** project definition. The primary clustering analysis
uses `Annual_Income` and `Spending_Score`, standardised with
`StandardScaler`.

## Project Overview

The project covers data inspection and exploratory data analysis,
feature scaling and selection, model fitting, cluster visualisation,
algorithm comparison, and business interpretation. It also includes a
four-feature K-Means extension.

## Dataset

-   **File:** `Mall_Customers.csv`
-   **Source:** [Kaggle --- Customer Segmentation
    Tutorial](https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python)
-   **Records:** 200 customers
-   **Original columns:** 5

### Data preparation

The notebook:

-   Inspects the dataset structure, descriptive statistics, missing
    values, and duplicate records.
-   Removes `CustomerID`, which is an identifier rather than a
    behavioural feature.
-   Renames `Annual Income (k$)` to `Annual_Income` and
    `Spending Score (1-100)` to `Spending_Score`.
-   Encodes `Gender` as `Female = 0` and `Male = 1`.
-   Standardises `Age`, `Annual_Income`, and `Spending_Score` with
    `StandardScaler`; the binary `Gender` column is not scaled.
-   Uses the scaled `Annual_Income` and `Spending_Score` columns for the
    primary two-feature clustering analysis.

## Algorithms and Analysis

### 1. K-Means Clustering

-   Uses the Elbow Method and Silhouette Score to assess the number of
    clusters.
-   Fits the final model with **five clusters**.
-   Visualises customer assignments and cluster centroids.
-   Builds cluster profiles using average age, annual income, and
    spending score.
-   Assigns descriptive segment names based on the observed income and
    spending profiles.

### 2. Agglomerative Hierarchical Clustering

-   Uses **Ward linkage** to build the hierarchical clustering
    structure.
-   Displays a dendrogram with an illustrative cut for five clusters.
-   Fits an Agglomerative Clustering model with five clusters.
-   Visualises the resulting groups and compares their profiles with
    K-Means.

### 3. DBSCAN

-   Uses a 4-nearest-neighbour distance plot to help estimate `eps`.
-   Tests the specified combinations of `eps` and `min_samples`.
-   Reviews the number of clusters, noise points, and silhouette score
    for eligible results.
-   Fits the selected DBSCAN configuration and visualises clusters
    separately from noise points (`-1`).

## Model Comparison and Business Insights

The project compares the three algorithms using visualisations and
clustering evaluation metrics:

-   Silhouette Score
-   Davies--Bouldin Index
-   Calinski--Harabasz Index

It also includes a business insight report that translates the K-Means
customer profiles into targeted marketing recommendations.

A four-feature K-Means extension is included to explore clustering with
additional prepared features.

## Repository Contents

The repository is expected to contain:

  File or folder         Description
  ---------------------- ------------------------------------------------------
  `UL_PR1.ipynb`         Complete executed Jupyter Notebook
  `UL_PR1.html`          HTML export for viewing the notebook without Jupyter
  `Mall_Customers.csv`   Dataset used for the analysis
  `requirements.txt`     Python package dependencies
  `screenshots/`         Key plots generated during the analysis

## Key Plot Screenshots

The `screenshots/` folder contains the following visual outputs:

  -------------------------------------------------------------------------
  Screenshot                            Description
  ------------------------------------- -----------------------------------
  `01_univariate_distributions.png`     Univariate feature distributions

  `01_univariate_distributions_2.png`   Additional univariate distribution

  `01_univariate_distributions_3.png`   Additional univariate distribution

  `02_pairplot_and_correlation.png`     Pairplot and correlation heatmap

  `02_pairplot_and_correlation_2.png`   Additional pairplot/correlation
                                        output

  `03_elbow_method.png`                 K-Means Elbow Method

  `04_silhouette_scores.png`            K-Means silhouette scores

  `05_kmeans_clusters.png`              K-Means clusters and centroids

  `06_ward_dendrogram.png`              Ward linkage dendrogram

  `07_hierarchical_clusters.png`        Agglomerative hierarchical clusters

  `08_kmeans_vs_hierarchical.png`       K-Means and hierarchical comparison

  `09_dbscan_k_distance.png`            DBSCAN 4-NN distance plot

  `10_dbscan_clusters.png`              DBSCAN clusters and noise points

  `11_three_algorithm_comparison.png`   Three-algorithm comparison
  -------------------------------------------------------------------------

## Technologies Used

-   Python
-   Jupyter Notebook
-   pandas
-   NumPy
-   Matplotlib
-   Seaborn
-   scikit-learn
-   SciPy

## Setup and Execution

### 1. Clone or download the repository

Download the project files and open a terminal in the project directory.

### 2. Install dependencies

``` bash
pip install -r requirements.txt
```

### 3. Check the dataset location

Make sure `Mall_Customers.csv` is in the same directory as
`UL_PR1.ipynb`.

### 4. Open the notebook

Launch Jupyter Notebook:

``` bash
jupyter notebook
```

Open `UL_PR1.ipynb`.

### 5. Run the analysis

In Jupyter, select **Kernel → Restart Kernel and Run All Cells**.
Confirm that all cells execute successfully and that the expected tables
and plots are displayed.

Alternatively, open `UL_PR1.html` to view the exported notebook without
running the code.

------------------------------------------------------------------------

**Project:** Unsupervised Learning --- PR 1\
**Topic:** Mall Customer Segmentation\
**Institution:** Red & White Skill Education
