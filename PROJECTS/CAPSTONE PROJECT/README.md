# Game Performance Analytics

An end-to-end learning project that collects game records from the RAWG API, explores the resulting data, and models user ratings.

## Question

How are game ratings related to critic scores and player-engagement measures, and how accurately can a model predict ratings for held-out records?

## Method

- Collect up to 1,000 games from paginated RAWG API requests.
- Clean missing values and create analysis features.
- Explore genres, releases, ratings, and relationships among numeric variables.
- Fit a Random Forest regressor with an 80/20 train/test split.
- Compare the Random Forest with a mean-prediction baseline using the same holdout set.

## Current results

The saved notebook reports Random Forest holdout scores of MAE 0.234, RMSE 0.313, and R² 0.672. It reports feature importance of 36.5% for Metacritic score, 17.3% for review count, and 12.8% for rating count. Feature importance describes the fitted model; it does not establish causal effects.

The baseline comparison code has been added, but its output has not yet been saved. Run the notebook and update this section before claiming the Random Forest beats the baseline. The model has one holdout split and no cross-validation, so its score should be treated as preliminary.

## Reproducibility

The notebook reads its RAWG credential from the `RAWG_API_KEY` environment variable. Never place API credentials in a notebook, URL, screenshot, or committed file. Set the environment variable privately before running data collection.

The archive includes the notebook, Power BI report, and PDF. The notebook collects data from RAWG when rerun; API availability, rate limits, and the dataset returned can change over time. The saved metrics reflect the collected sample and split in the notebook.

## Files

- [Capstone project archive](Capstone_Project.zip)
