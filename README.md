# Retention Insights for Advisors

QM 47400 Predictive Analytics · Team 09 · Poster to Product prototype

An interactive dashboard that helps university academic advisors understand which students may need extra academic support. It uses the team's existing machine learning analysis.

- `index.html`: the whole dashboard (page, charts, interactions and data in one file; no server or sign-in needed)
- `data/`: the same summary data as readable JSON, so every number can be checked
- `.nojekyll`: tells GitHub Pages to serve the files as they are

## What the numbers are

| Label on the page | Source | n |
|---|---|---|
| Cross-validation | Notebook cells 23, 31, 32, 33 (5-fold CV on the training set) | 2,654 |
| Validation set | p2p_results.json and p2p_scored_rows.csv (selected Logistic Regression) | 885 |
| Descriptive | Notebook cells 4, 7, 8, 12 (full dataset) | 4,424 |

The locked test set is not used. No individual student records are included. The validation data appears only as group counts.
The tuition group sizes (528 / 3,896) are derived estimates, not counts printed in the notebook.

Data: Realinho et al. (2021), *Predict Students' Dropout and Academic Success*, UCI Machine Learning Repository.
