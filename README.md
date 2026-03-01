# Spotify Song Popularity Analysis

## Overview
End-to-end data science project analyzing ~28,400 songs from the [Tidy Tuesday Spotify Songs](https://github.com/rfordatascience/tidytuesday/blob/master/data/2020/2020-01-21/readme.md) dataset. The analysis covers exploratory data analysis, K-Means clustering, and OLS regression modeling to predict song popularity from audio features and metadata.

## Key Findings
- **Speechiness** and **playlist genre** are the strongest predictors of song popularity
- Recent songs tend to be more popular across most genres
- A linear additive model (39 coefficients) outperformed complex interaction models (300+ coefficients) after cross-validation, demonstrating the importance of regularization against overfitting
- K-Means clustering (k=5) revealed audio feature groupings that do not align neatly with genre labels

## Repository Structure
```
├── README.md
├── requirements.txt
└── notebooks/
    ├── 01-main.ipynb          # Complete end-to-end analysis (data loading, cleaning, feature engineering, modeling, cross-validation)
    ├── 02-eda.ipynb            # Supporting EDA: additional marginal distributions and bivariate relationships
    ├── 03-clustering.ipynb     # Supporting clustering: K-Means with transformation experiments
    └── 04-modeling.ipynb       # Supporting modeling: detailed coefficient analysis and model comparison
```

The **Main notebook** (`01-main.ipynb`) is self-contained and covers the full pipeline. The three supporting notebooks provide deeper exploration of each analysis phase.

## Data
The dataset is loaded directly from the [Tidy Tuesday GitHub repository](https://raw.githubusercontent.com/rfordatascience/tidytuesday/master/data/2020/2020-01-21/spotify_songs.csv) in `01-main.ipynb`. Running the Main notebook generates intermediate CSV files consumed by the supporting notebooks.

**Run order**: `01-main.ipynb` first (generates data files), then any supporting notebook.

## Setup
```bash
pip install -r requirements.txt
```

## Tools and Acknowledgments
This analysis used Python (Pandas, Matplotlib, Seaborn, scikit-learn, statsmodels) for data manipulation, visualization, and modeling. Claude was used for debugging assistance and text refinement. All analytical decisions and interpretations are my own.
