# Churn Model Card

## Model

Final model: `XGBoost` pipeline saved to `model.pkl`; baseline is logistic regression.

## Intended Use

Rank customers by 60-day churn risk after the `2025-09-30` snapshot for retention prioritization.

## Training Data

Uses `rfm_modeling_snapshot.csv`, which contains pre-snapshot customer, RFM, support, and web/campaign features. The target `churn_next_60d`, `customer_id`, `snapshot_date`, and `split` are excluded from predictors.

## Performance

| model               | threshold          | roc_auc            | average_precision  | accuracy           | precision          | recall             | f1                 |
| ------------------- | ------------------ | ------------------ | ------------------ | ------------------ | ------------------ | ------------------ | ------------------ |
| Logistic Regression | 0.5                | 0.8849914965986394 | 0.8787447640566757 | 0.8005952380952381 | 0.791907514450867  | 0.8154761904761905 | 0.8035190615835777 |
| XGBoost             | 0.3200000000000001 | 0.8709963151927438 | 0.850497430408637  | 0.7886904761904762 | 0.7342995169082126 | 0.9047619047619048 | 0.8106666666666666 |

## Top Feature Importance

| feature                           | importance           |
| --------------------------------- | -------------------- |
| num__recency_days                 | 0.1454399973154068   |
| num__last_visit_days_ago          | 0.047269999980926514 |
| num__negative_ticket_rate_90d     | 0.03886999934911728  |
| num__monetary_180d                | 0.035999998450279236 |
| num__return_rate_180d             | 0.03454999998211861  |
| num__frequency_180d               | 0.03237999975681305  |
| num__cart_adds_30d                | 0.02776999957859516  |
| num__campaign_clicks_30d          | 0.02428000047802925  |
| num__product_views_30d            | 0.024159999564290047 |
| num__sessions_30d                 | 0.02387000061571598  |
| cat__acquisition_channel_Referral | 0.022949999198317528 |
| num__abandoned_carts_30d          | 0.022910000756382942 |
| cat__loyalty_tier_Gold            | 0.0225600004196167   |
| cat__loyalty_tier_Silver          | 0.022369999438524246 |
| cat__age_group_35-44              | 0.021740000694990158 |

## Limitations

The model estimates association, not causal lift from campaigns. Monitor drift in churn rate, calibration, and campaign response before automating high-cost interventions.
