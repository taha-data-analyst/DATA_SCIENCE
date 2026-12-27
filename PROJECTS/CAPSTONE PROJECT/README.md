# Game Market Analytics: Python + Power BI

A training capstone using a saved export of RAWG video-game records. The project explores rating patterns and compares a Random Forest regressor with a simple mean-rating baseline.

## Business question

Which game attributes are associated with higher user ratings, and does a model predict held-out ratings better than a mean-only estimate?

## Data

The matching workbook contains **1,000 games and 23 columns**: 19 source fields plus four derived fields, including release year, game age, popularity score and rating category. It has 1,000 unique game IDs and no missing or exact duplicate rows.

Place `games_final_dataset.xlsx` beside the notebook before running it. The workbook is not included in this repository. The analysis uses the saved export and makes no live API requests.

## Method

- Validate row counts, IDs, missing values and duplicate records.
- Review rating, genre, release-year and engagement patterns.
- Use an 80/20 train/test split with `random_state=42`.
- Compare a 100-tree Random Forest with a mean-rating baseline on the same test rows.
- Interpret feature importance as model association, not causal impact.

## Results

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Mean-rating baseline | 0.438 | 0.546 | -0.001 |
| Random Forest | 0.234 | 0.313 | 0.672 |

The Random Forest improves on the baseline on this holdout split. The result is preliminary because it uses one split and has not been validated with cross-validation. Metacritic score was the highest-importance feature in the saved fit; this does not mean changing a critic score would cause a user rating to change.

## Run the notebook

1. Install Python with pandas, openpyxl, NumPy, scikit-learn, Matplotlib and Jupyter.
2. Put `games_final_dataset.xlsx` in the same folder as `capstone-game-analysis.ipynb`.
3. Run the notebook from top to bottom.

## Security

The old downloadable archive has been removed from the current branch because its PDF exposed a RAWG credential. The affected key must be revoked or rotated and must not be reused. Git history can retain old file objects even after removal, so rotating the key is required.

## Project files

- [Clean analysis notebook](capstone-game-analysis.ipynb)
- [Portfolio repository](https://github.com/taha-data-analyst/taha-data-analyst)
