# Retention Insights for Advisors

QM 47400 Predictive Analytics · Team 09 · *Enhancing Retention Rate: A Data-Driven Approach to Student Success*

A **decision-support tool** for university academic advisors. It helps advisors identify students who may benefit from additional support. Predictions are informational, do not guarantee outcomes, and never replace advisor judgment. The advisor makes the final decision.

- `index.html`: the whole dashboard (page, charts, interactions and data in one file; no server or sign-in needed)
- `data/`: the same summary data as readable JSON, so every number can be checked
- `.nojekyll`: tells GitHub Pages to serve the files as they are

## How it is organized

1. **Start here**: the three advisor questions (predicted outcome, explaining information, possible support options) and the model's limitations
2. **Student outcomes**: descriptive figures, full dataset (n = 4,424)
3. **Model performance**: Logistic Regression vs Random Forest, 5-fold cross-validation (training set, n = 2,654)
4. **Validation check**: actual vs predicted outcomes, validation set (n = 885)
5. **What the model looks at**: permutation importance (validation set, n = 885)
6. **Advisor playbook**: ideas to consider, not required steps
7. **Data & limits**

## Verified model results (unchanged)

| Metric | Logistic Regression | Random Forest |
|---|---:|---:|
| Macro F1 | 0.7027 | 0.6847 |
| Accuracy | 74.15% | 77.36% |
| Dropout precision | 86.46% | 81.93% |
| Dropout recall | 67.87% | 77.14% |

The locked test set is not used. No individual student records are included, and validation data appears only as group counts.
The tuition group sizes (528 / 3,896) are derived estimates, not counts printed in the notebook.

Data: Realinho et al. (2021), *Predict Students' Dropout and Academic Success*, UCI Machine Learning Repository.
