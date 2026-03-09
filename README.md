# Telecom Customer Segmentation with K-Means and Hierarchical Clustering

Unsupervised clustering analysis of 1,000 telecom customers to identify distinct behavioral segments from demographic and service data.

<p align="center">
  <img src="figures/fig10_profiles.png" alt="Cluster profiles showing standardized feature means across four customer segments" width="700"/>
</p>
<p align="center"><em>Standardized feature means reveal four distinct customer profiles driven primarily by life-stage and income.</em></p>

---

## The Problem

Telecom providers manage millions of customers but often treat them as a single population when designing retention offers, pricing tiers, and service bundles. A one-size-fits-all approach wastes marketing budget on customers who don't need intervention and under-serves those at risk of churning.

The dataset contains 1,000 customers described by 11 features: geographic region, account tenure, age, household income, marital status, years at current address, education level, years employed, retirement status, gender, and household size. An existing four-category label (`custcat`: A, B, C, D) provides a baseline for comparison but was not used during clustering.

**Core question:** Can we identify natural customer segments from demographic and service data alone, and do those segments reveal actionable differences that a predefined classification misses?

---

## Why Clustering

Classification requires labeled training data and assumes the right categories are already known. Here, the goal is the opposite: discover structure the labels might not capture.

K-Means and agglomerative hierarchical clustering are well-suited because the features are all numeric (or binary-encoded), the dataset is small enough for exact distance computation, and both methods produce hard assignments that are straightforward to operationalize. Running two algorithms with different optimization strategies (K-Means minimizes within-cluster sum of squares globally; Ward linkage minimizes variance increase at each local merge) provides a built-in consistency check: if both methods find similar boundaries, the segments likely reflect real structure rather than algorithmic artifacts.

---

## The Approach

### Stage 1: Data Assessment

The dataset has 1,000 rows and 12 columns with zero missing values. Eleven columns are numeric; `custcat` is categorical.

Feature scales vary enormously: income ranges from 9 to 1,668 while gender and retire are binary (0/1). Without standardization, Euclidean distance would be dominated by income alone. All features were standardized to mean 0 and standard deviation 1 using `StandardScaler` before clustering.

### Stage 2: Exploratory Analysis

<p align="center">
  <img src="figures/fig1_distributions.png" alt="Histograms of continuous variables showing income skew and tenure uniformity" width="700"/>
</p>
<p align="center"><em>Tenure is roughly uniform (1-72 months); income is heavily right-skewed with a long tail past 500k.</em></p>

Key patterns from the distributions:
- **Income** is heavily right-skewed (mean 77.5, median 47, max 1,668). A few extreme values above 900 could pull cluster centroids.
- **Tenure** spans 1-72 months roughly uniformly, giving balanced representation of new and long-standing customers.
- **Age** is approximately normal, centered around 41.
- **Retire** is nearly all zeros (only 47 of 1,000 customers are retired).

<p align="center">
  <img src="figures/fig4_correlation.png" alt="Correlation heatmap showing age-employ and age-address relationships" width="600"/>
</p>
<p align="center"><em>Age, employment duration, and years at current address are moderately correlated, forming a joint life-stage signal.</em></p>

The existing `custcat` labels are reasonably balanced (C=281 is the largest, B=217 the smallest), and boxplots show that no single variable cleanly separates the four categories — distributions overlap heavily across all features. This confirms that the existing classification depends on a combination of features, and unsupervised clustering will likely find different boundaries.

<p align="center">
  <img src="figures/fig3_boxplots.png" alt="Boxplots of key variables by existing customer category showing heavy overlap" width="700"/>
</p>
<p align="center"><em>No single variable separates the existing A/B/C/D categories, suggesting they encode multi-feature or external logic.</em></p>

The strongest correlations are between age and employment duration, and age and years at current address. These variables contribute jointly to what amounts to a life-stage axis in the data.

### Stage 3: Model Selection

**Choosing k.** The elbow method (plotting inertia, or within-cluster sum of squares, against number of clusters) showed a gradual bend in the k=3-4 range rather than a sharp elbow. Inertia dropped from 8,859.07 at k=2 to 6,802.57 at k=4, with diminishing returns beyond k=5.

<p align="center">
  <img src="figures/fig5_elbow.png" alt="Elbow plot showing inertia decreasing with diminishing returns after k=4" width="600"/>
</p>
<p align="center"><em>Inertia decreases steadily with no sharp elbow; the rate of improvement slows around k=3-4.</em></p>

Silhouette analysis (measuring how well each point fits its assigned cluster versus the nearest neighboring cluster, on a scale from -1 to +1) peaked at k=2 (0.2098) but two segments is too coarse for actionable segmentation. At k=4 the silhouette score was 0.1802, and k=5 was nearly identical at 0.1806.

<p align="center">
  <img src="figures/fig6_silhouette.png" alt="Silhouette scores across k values, highest at k=2 with k=4 at 0.1802" width="600"/>
</p>
<p align="center"><em>Silhouette score is highest at k=2 (0.2098); at k=4 it is 0.1802, still positive but reflecting overlapping boundaries.</em></p>

**Decision: k=4.** This balances the elbow inflection point with the practical need for granular segments and enables direct comparison against the four existing customer categories.

**Dendrogram analysis.** A dendrogram built from a 200-point subsample using Ward linkage shows the last few merges occurring at much larger distances than earlier ones, confirming that 3-5 clusters is a natural range for this data.

<p align="center">
  <img src="figures/fig8_dendrogram.png" alt="Ward linkage dendrogram with a suggested cut at 4 clusters" width="700"/>
</p>
<p align="center"><em>The dendrogram's large final merge distances confirm that 3-5 clusters capture the natural grouping structure.</em></p>

**Comparing linkage methods.** For hierarchical clustering, three linkage strategies were evaluated at k=4:

| Linkage  | Silhouette | Cluster sizes |
|----------|-----------|---------------|
| Ward     | 0.1523    | 305, 346, 47, 302 |
| Complete | 0.2170    | 230, 757, 1, 12 |
| Average  | 0.4042    | 7, 47, 945, 1 |

Complete and average linkage achieved higher silhouette scores but produced severely imbalanced clusters (one cluster with 757 or 945 members). Ward linkage was selected because it produces balanced, actionable segments and its variance-minimization objective is directly comparable to K-Means.

**Stability check.** K-Means inertia was identical (6,802.57) across n_init values of 5, 10, 20, and 30, confirming the solution is stable and not sensitive to random initialization.

### Stage 4: Results

**K-Means (k=4) produced four segments with sizes 346, 345, 47, and 262.** Hierarchical clustering with Ward linkage produced similar segments (305, 346, 47, 302), and both methods agreed on the overall partition boundaries when projected into PCA space.

<p align="center">
  <img src="figures/fig9_comparison.png" alt="Side-by-side PCA projections of K-Means and hierarchical clusters showing similar boundaries" width="700"/>
</p>
<p align="center"><em>Both algorithms find similar cluster boundaries, with the clearest separation along PC1 (28.6% of variance).</em></p>

The two principal components capture 43.7% of total variance (PC1: 28.6%, PC2: 15.0%), so the 2D projection loses over half the information. Overlap in the plot does not necessarily mean poor cluster quality; some separation lives in higher dimensions.

**Cluster centroids (original scale):**

| Cluster | n | Tenure | Age | Income | Employ | Address | Retire | Profile |
|---------|---|--------|-----|--------|--------|---------|--------|---------|
| 0 | 346 | 30.4 | 35.4 | 47.9 | 6.1 | 7.3 | 0.0 | Mid-career, moderate income, larger households |
| 1 | 345 | 23.9 | 35.7 | 51.7 | 6.3 | 7.4 | 0.0 | Younger accounts, small households |
| 2 | 47 | 52.0 | 66.0 | 37.2 | 23.6 | 24.8 | 1.0 | Retired, long-tenured, settled |
| 3 | 262 | 54.6 | 53.4 | 158.0 | 21.4 | 20.3 | 0.0 | High-income, established professionals |

The segmentation is driven primarily by two axes: **life-stage** (age, employment duration, tenure, years at address) and **income**.

**Cluster 2** is the smallest (47 customers) but the most cohesive: every member is retired, with a mean age of 66, 24.8 years at their current address, and the highest per-cluster silhouette score (0.3647). This group was not expected to form its own cluster, but the combination of retire=1 plus extreme values on age and address places these customers far from everyone else in standardized space.

**Clusters 0 and 1** are similar in age and income but differ in household size (reside: 3.6 vs. 1.4) and tenure (30.4 vs. 23.9 months). This suggests a split between established family households and newer single-occupant accounts.

**Cluster 3** stands out on income (mean 158.0 vs. 37-52 for others) and represents established, high-earning professionals with long tenures.

**Comparison to existing categories.** Cross-tabulating K-Means clusters against the original `custcat` labels shows every cluster contains a mix of all four categories:

| | A | B | C | D |
|---|---|---|---|---|
| Cluster 0 | 90 | 80 | 81 | 95 |
| Cluster 1 | 124 | 66 | 77 | 78 |
| Cluster 2 | 11 | 7 | 22 | 7 |
| Cluster 3 | 41 | 64 | 101 | 56 |

The unsupervised clusters capture different structure than the predefined labels. The original categories were likely defined using criteria beyond these 11 features.

**Evaluation metrics (K-Means vs. Hierarchical):**

| Metric | K-Means | Hierarchical (Ward) | Direction |
|--------|---------|-------------------|-----------|
| Silhouette Score | 0.1802 | 0.1523 | Higher is better |
| Calinski-Harabasz Index | 204.86 | 181.52 | Higher is better |
| Davies-Bouldin Index | 1.6291 | 1.7258 | Lower is better |

K-Means outperforms hierarchical clustering on all three metrics. Silhouette scores in the 0.15-0.18 range indicate identifiable but overlapping clusters, which is typical for customer demographic data where segments grade into each other rather than forming discrete groups.

Per-cluster silhouette scores for K-Means: Cluster 0 = 0.1653, Cluster 1 = 0.2369, Cluster 2 = 0.3647, Cluster 3 = 0.0920. Cluster 3 (high-income) has the weakest cohesion, likely because income's long tail creates internal spread within the segment.

---

## Key Takeaways

1. **Four segments, two drivers.** Customer variation is organized primarily along life-stage and income axes. Age, employment duration, tenure, and address years move together; income provides an independent second dimension.

2. **Retired customers are a distinct micro-segment.** The 47 retired customers (4.7% of the base) cluster tightly together with the highest cohesion score (0.3647). Their long tenure (52 months) and low income (37.2) suggest they are loyal but price-sensitive — candidates for retention offers rather than upsell campaigns.

3. **High earners are identifiable but loosely grouped.** Cluster 3 (income mean 158.0) has the weakest cohesion (silhouette 0.0920), meaning there is significant internal variation. This segment likely contains sub-groups that would emerge with additional behavioral data.

4. **The existing classification captures different information.** Unsupervised clusters do not recover the A/B/C/D labels, which means either (a) those labels encode business logic beyond demographics, or (b) they were assigned using features not present in this dataset. Both possibilities suggest the data-driven segments offer a complementary view.

5. **Both algorithms agree on structure.** K-Means and Ward hierarchical clustering find similar boundaries, increasing confidence that the four-segment partition reflects genuine data structure rather than algorithmic bias.

---

## Next Steps

1. **Address income skew.** A few customers have incomes above 900, far beyond the median of 47. Log-transforming income before standardizing would compress the tail and may produce tighter clusters, particularly for Cluster 3 (silhouette 0.0920).

2. **Add behavioral features.** The current feature set is entirely demographic. Incorporating call/data usage, billing history, and complaint records would likely sharpen segment boundaries and reveal the behavioral differences that make segmentation actionable for churn prevention.

3. **Try density-based clustering.** DBSCAN does not require a fixed k and can identify irregularly shaped clusters and outliers. This could surface the sub-structure within Cluster 3 and handle the income outliers more gracefully than K-Means.

4. **Validate against business outcomes.** Linking segments to churn rates, average revenue per user, or customer lifetime value would test whether the statistical clusters correspond to meaningful business differences.

5. **Explore soft assignments.** Gaussian Mixture Models assign each customer a probability of belonging to each segment rather than a hard label. For customers near cluster boundaries (especially between Clusters 0 and 1, which share similar demographics), probabilistic assignment would better capture ambiguity.

---

## Tech Stack and Project Structure

**Libraries:** pandas, NumPy, scikit-learn, SciPy, Matplotlib, Seaborn

**Methods:** K-Means clustering, agglomerative hierarchical clustering (Ward linkage), PCA for dimensionality reduction, silhouette/Calinski-Harabasz/Davies-Bouldin evaluation metrics

```
k_clustering/
├── telecom_segmentation.ipynb   # Full analysis notebook
├── data/
│   └── Telecust1.csv           # 1,000 customers, 12 features
├── figures/
│   ├── fig1_distributions.png  # Continuous variable histograms
│   ├── fig2_categorical.png    # Categorical variable bar charts
│   ├── fig3_boxplots.png       # Variables by existing category
│   ├── fig4_correlation.png    # Feature correlation heatmap
│   ├── fig5_elbow.png          # Elbow method (inertia vs. k)
│   ├── fig6_silhouette.png     # Silhouette score vs. k
│   ├── fig7_kmeans_pca.png     # K-Means clusters in PCA space
│   ├── fig8_dendrogram.png     # Hierarchical clustering dendrogram
│   ├── fig9_comparison.png     # K-Means vs. hierarchical side-by-side
│   ├── fig10_profiles.png      # Cluster profile plot
│   └── fig11_sizes.png         # Cluster size distributions
├── .gitignore
└── README.md
```

**Data source:** [Telecust1 — Customer Segmentation](https://www.kaggle.com/datasets/prathamtripathi/customersegmentation) (Kaggle)

---

## Related Project

**[Customer Segmentation with Decision Trees](https://github.com/iNoahCodeGuy/Customer_Segmentation_decision_trees)** — applies supervised classification to a similar segmentation problem. Comparing the two projects highlights when labeled data justifies a supervised approach vs. when unsupervised discovery is more appropriate: here, clustering reveals natural structure without relying on predefined categories.
