# Customer Behaviour & Segmentation

An exploratory analysis of an 800-response online shopping survey using Python.

## Business question

How do respondents describe their shopping behaviour, satisfaction, review perceptions, and product-category choices? Can simple segments help frame follow-up questions?

## Method

- Standardized selected categorical fields and converted rating fields to numeric values.
- Filled 157 missing `Product_Search_Method` responses with the mode.
- Compared survey responses using grouped summaries and charts.
- Created three rule-based groups and explored three K-Means clusters using purchase-frequency code, shopping satisfaction, and rating accuracy.

## Findings in the saved notebook

- Rule-based groups: 135 frequent buyers, 345 occasional shoppers, and 320 at-risk customers.
- K-Means cluster sizes: 318, 245, and 237.
- Cluster 0 has the highest average rating-accuracy score (3.11) and the lowest average satisfaction (1.60).
- Cluster 1 has the highest purchase-frequency code (4.59) and average satisfaction of 3.74.
- Cluster 2 has the highest average satisfaction (4.13), the lowest rating-accuracy score (2.80), and the lowest purchase-frequency code (1.89).
- Mean satisfaction is 3.04 for respondents answering “Yes” to recommendation helpfulness and 3.04 for “No”; “Sometimes” averages 2.96. This does not support a meaningful satisfaction lift.

These are descriptive results from the survey sample. They do not establish causation or represent all online shoppers.

## Limitations and reproducibility

The notebook is an exploratory survey analysis, not market-basket analysis: it does not calculate association rules. Cluster IDs are arbitrary, and the clustering has not been validated on another sample. The source CSV (`Amazon.csv`) is not currently in this repository, so the notebook cannot be rerun from this repository alone. Add the authorized source data or a shareable sample, plus a requirements file, before calling the project fully reproducible.

## Files

- [Customer Behaviour and Segmentation.ipynb](Customer%20Behaviour%20and%20Segmentation.ipynb) — cleaned notebook with corrected interpretations.
- [ML_Project_Amazon.pdf](ML_Project_Amazon.pdf) — existing report; its title and claims should be reviewed against the corrected notebook before reuse.
