# Profiling Countries by Happiness Drivers (World Happiness Report, 2015–2019)

## 1. Repository Structure
- `01_data_cleaning.ipynb`: Data harmonization, entity mapping, missing value imputation, and within-year Z-score standardization.
- `02_clustering_modeling.ipynb`: PCA, UMAP, K-means ($k=3$), Ward hierarchical clustering, HDBSCAN continuum check, ANOVA $\eta^2$, Random Forest, and subsampling stability.
- `03_visual_storytelling_figures.ipynb`: Generates publication-ready 300 DPI figures in `figures/`.
- `PBI_Finals.pbix` & `happiness_theme.json`: 4-page interactive Power BI dashboard.
- `data_raw/`: Original WHR annual CSV files (`2015.csv`–`2019.csv`).
- `data_processed/`: Cleaned datasets, cluster assignments, and validation metrics.
- `figures/`: Static visualizations used in the IEEE paper and presentation slides.

## 2. Reproduction Order
1. Install dependencies: `pip install -r requirements.txt`
2. Run notebooks sequentially:
   - `01_data_cleaning.ipynb` $\rightarrow$ outputs `data_processed/happiness_clean.csv`
   - `02_clustering_modeling.ipynb` $\rightarrow$ outputs clustered data and metric CSVs in `data_processed/`
   - `03_visual_storytelling_figures.ipynb` $\rightarrow$ outputs `01_*.png` through `08_*.png` in `figures/`
3. To refresh `PBI_Finals.pbix`, open Power BI Desktop $\rightarrow$ **Transform data > Edit parameters** $\rightarrow$ update `FolderPath` to your local `data_processed/` path.

## 3. Figure Index
- `01_feature_distributions.png`: Raw indicator distributions across 2015–2019.
- `02_pca_scree_biplot.png`: PCA explained variance scree plot and feature loadings biplot.
- `03_cluster_validation_dendrogram.png`: Elbow inertia, Silhouette ($k=2..8$), and Ward dendrogram.
- `04_data_profiling_and_prep.png`: 164-country panel coverage and within-year Z-score alignment.
- `05_eda_multivariate_profiles.png`: GDP vs. Happiness gradient and standardized distributions by cluster.
- `06_technique_explanation_and_validation.png`: K-means partition in PCA space and validation metrics.
- `07_definition_shift_and_boundary_test.png`: 2017–2018 $|\Delta Z|$ spike and country-level boundary proximity test.
- `08_results_profiles_and_rq3_churn.png`: Standardized cluster profile heatmap and pair-year cluster switches.