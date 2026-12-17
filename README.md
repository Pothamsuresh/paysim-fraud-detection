# PaySim Fraud Detection

Detecting fraudulent mobile-money transactions with Logistic Regression, Random Forest and XGBoost, and checking whether the scores are too good to be true.

> PaySim is **simulated** data. These scores do not show real-world performance.

## Dataset
[PaySim on Kaggle](https://www.kaggle.com/datasets/ealaxi/paysim1): 6,362,620 transactions, 8,213 fraud cases (0.129%). Fraud occurs only in `TRANSFER` and `CASH_OUT`. The CSV is not included; check the licence on the dataset page.

## Approach
- SQL (SQLite) and charts for exploration
- Features from each transaction, including balance-consistency errors; `isFlaggedFraud` is not used
- Time-based 70/15/15 split (train / validation / test)
- Undersampling of the training set only (20 normal rows per fraud)
- Model chosen by validation PR-AUC; threshold chosen on validation data (highest precision with recall ≥ 90%)

## Results (test set)
| Model | Features | PR-AUC | Precision | Recall |
|---|---|---|---|---|
| Random Forest (selected) | all | 1.000 | 1.000 | 0.993 |
| XGBoost | all | 1.000 | 1.000 | 0.996 |
| Random Forest | without `err_orig`, `err_dest` | 0.945 | 0.776 | 0.898 |
| XGBoost | without `err_orig`, `err_dest` | 0.969 | 0.867 | 0.906 |

The near-perfect scores come from a simulator artefact: almost all fraud rows have perfectly consistent balances. The results without those features are the more honest ones.

## How to run
1. `pip install -r requirements.txt`
2. Download `PS_20174392719_1491204439457_log.csv` from Kaggle and put it next to the notebook.
3. `jupyter notebook financial_fraud_detection_paysim.ipynb`

On a small laptop, set `SAMPLE_ROWS = 1_000_000` for a quicker run (results will differ).

## Limits and next steps
- Synthetic data and a single time-based split.
- Fraud rate shifts over time: 0.058% in validation, 0.436% in test.
- Next: time-series cross-validation and a cost-based threshold.
