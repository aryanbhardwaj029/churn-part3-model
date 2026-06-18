# Part 3 Churn Model

## Files

- `churn_model.ipynb`: reproducible modeling workflow.
- `model.pkl`: serialized final model artifact with preprocessing pipeline, threshold, and feature schema.
- `metrics.json`: validation/test metrics and feature metadata.
- `error_analysis.md`: threshold, confusion matrix, and FP/FN examples.
- `model_card.md`: intended use, leakage controls, performance, and limitations.

## Leakage Controls

The model uses only `rfm_modeling_snapshot.csv` features known on or before `2025-09-30`. It excludes `customer_id`, `snapshot_date`, `churn_next_60d`, and `split` from predictors.
