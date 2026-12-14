# Rotten Tomatoes | Predictive Analytics

A group project exploring movie metadata and building a binary classifier to predict whether a film is classified as **Fresh** or **Rotten** on Rotten Tomatoes.

This repository preserves the original analytical work and the group's modeling decisions. The publication update focuses on repository organization and documentation; it does not replace the original notebooks or silently change their analytical methodology.

## Project objective

The project uses structured movie metadata and engineered features to classify films into two categories:

- **Fresh** — Tomatometer rating of 60% or higher.
- **Rotten** — Tomatometer rating below 60%.

The work combines exploratory data analysis, data preparation, feature engineering, K-Means clustering, and supervised classification. An important part of the modeling work was practicing **manual hyperparameter tuning with XGBoost**, comparing the manually selected configuration with the original model.

## Analytical workflow

1. Inspect and prepare the Rotten Tomatoes movie dataset.
2. Select one record per movie title using the project's audience-count criterion.
3. Create broader content-rating and genre categories.
4. Engineer entity-level clustering features for directors, authors, actors, and production companies.
5. Explore relationships between movie metadata and Tomatometer status.
6. Train and compare classification models, including Decision Tree, Random Forest, and XGBoost.
7. Manually tune the XGBoost configuration and review its performance against the original configuration.

The historical notebooks are retained to document how the analysis evolved. The refactored notebook provides a more compact reading path while keeping the original modeling approach and reported results.

## Reported model results

The following figures are recorded in the existing refactored notebook. They are presented as **notebook-reported results**, not as a newly rerun or independently revalidated benchmark in this repository publication step.

| Metric | Original XGBoost | Manually tuned XGBoost |
|---|---:|---:|
| Train accuracy | 80.04% | 77.39% |
| Test accuracy | 72.68% | **74.37%** |
| Train/test accuracy gap | 7.35 pp | **3.02 pp** |
| Fresh recall | 79.14% | **80.95%** |
| Fresh F1-score | 75.57% | **77.12%** |

The manually tuned configuration reduced the train/test accuracy gap and improved the reported test accuracy. The purpose of the exercise was not to introduce the most complex model, but to understand how manual parameter choices affect model performance and generalization.

## Repository structure

```text
rotten-tomatoes-predictive-analytics/
├── README.md
├── requirements.txt
├── .gitignore
├── images/
│   └── decision_tree.png
└── notebooks/
    ├── 01_rotten_tomatoes_full_analysis_xgboost.ipynb
    ├── 02_rotten_tomatoes_refactored.ipynb
    └── archive/
        ├── historical_versions/
        └── recovered_checkpoints/
```

- `01_rotten_tomatoes_full_analysis_xgboost.ipynb` — the detailed, consolidated notebook containing the original EDA, clustering, model comparisons, and manual XGBoost tuning.
- `02_rotten_tomatoes_refactored.ipynb` — the more structured notebook, with reusable functions and a clearer end-to-end sequence.
- `archive/` — earlier project versions and unique notebook snapshots retained for traceability.
- `images/decision_tree.png` — the decision-tree visualization supplied with the project files.

## Dataset

The project uses the **Rotten Tomatoes Movies and Critic Reviews Dataset** published by Stefano Leone on Kaggle:

[Dataset on Kaggle](https://www.kaggle.com/datasets/stefanoleone992/rotten-tomatoes-movies-and-critic-reviews-dataset)

The dataset was collected from Rotten Tomatoes in October 2020, as described in the original project materials.

The CSV files are **not included in this repository** at this stage. Download `rotten_tomatoes_movies.csv` from the source above and place it in the repository root, next to this README. The notebooks expect to find the CSV files in their current working directory; start Jupyter from the repository root before opening a notebook. The full-analysis notebook creates `rt_movies_clean.csv` during its workflow, and the refactored notebook can use either the original or the cleaned file.

The source dataset's license and redistribution terms should be confirmed from its Kaggle dataset page before the data files are committed to this repository. The public availability of a dataset does not by itself establish permission to redistribute it.

## Run the notebooks

1. Clone the repository.
2. Create and activate a Python environment.
3. Install the libraries listed in `requirements.txt`:

   ```bash
   pip install -r requirements.txt
   ```

4. Download the source CSV from Kaggle and place `rotten_tomatoes_movies.csv` in the repository root.
5. Start Jupyter from the repository root:

   ```bash
   jupyter lab
   ```

6. Open either notebook in `notebooks/`.

The notebook metadata records Python 3.13.9. Exact dependency versions have not yet been captured in a lockfile; `requirements.txt` therefore lists the imported libraries without version pins.

## Methodological notes and scope

- The target is derived from the Tomatometer rating using the 60% threshold described in the project.
- Clustering features are based on audience-related information for directors, authors, actors, and production companies.
- The refactored notebook explicitly documents that clustering is built before the train/test split using the filtered dataset. This should be considered when interpreting the reported test metrics.
- Audience-related variables and metadata availability determine the scope of the prediction task. The project should be interpreted within that context, not as a production-ready model for predicting future critical reception.
- The reported metrics and methodological choices remain subject to the validation work documented separately from this repository organization update.

## Project status

The current publication preserves the existing notebooks and makes their development easier to review. Further data-quality checks, methodological validation, environment pinning, and documentation refinements can be recorded as the project is reviewed.
