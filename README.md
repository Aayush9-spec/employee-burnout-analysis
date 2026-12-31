# Employee Burnout Analysis and Prediction

TIRTC DIY Project (December 2026) — Aayush Kumar Singh

## What this project does

This supervised regression study predicts Burn Rate (0–1) from provided workforce wellness data. The notebook contains data checks, training-only exploratory charts, a leakage-safe preprocessing pipeline, five-fold model comparison, hyperparameter tuning, held-out evaluation, permutation importance, aggregate fairness auditing and supportive recommendations.

## Reproduce the analysis

1. Obtain the supplied `2.Dataset_Workforce Wellness Analytics.xlsx` from the program. Place it next to the notebook or in a local `data/` folder. The original employee-level data is deliberately omitted from this public-ready repository because it includes sensitive workforce wellness information.
2. Create a virtual environment (Python 3.11 or 3.12 recommended).

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   pip install -r requirements.txt
   jupyter notebook
   ```

   On Windows, activate with `.venv\\Scripts\\activate`.
3. Open `Employee_Burnout_Analysis_and_Prediction.ipynb` and select **Run All**.

## Verified results

| Model | Mean CV RMSE |
|---|---:|
| Dummy mean | 0.1990 |
| Ridge | 0.0714 |
| Random Forest | 0.0610 |
| Histogram Gradient Boosting | 0.0595 |
| Tuned histogram gradient boosting | 0.0593 |

On the 4,326 held-out records, the tuned model achieved **MAE 0.0462**, **RMSE 0.0583**, and **R² 0.9106**. The strongest predictive features were Mental Fatigue Score and Resource Allocation according to test-set permutation importance. Results may differ slightly with library versions.

## Responsible use

The study examines associations in a snapshot dataset. Fatigue may have been measured concurrently with burnout, so this is not validated evidence of future burnout prediction. Use only for voluntary, confidential support and aggregate wellbeing planning, never employee ranking, punishment or automated employment decisions. Gender is excluded from the predictors and used only for aggregate error auditing. Do not publish the raw dataset unless its owner explicitly authorizes sharing.
