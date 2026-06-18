# Part 3 Error Analysis

Optimized threshold on validation: `0.32`.

## Test Metrics

| threshold          | roc_auc            | average_precision | accuracy           | precision          | recall             | f1                 |
| ------------------ | ------------------ | ----------------- | ------------------ | ------------------ | ------------------ | ------------------ |
| 0.3200000000000001 | 0.8709963151927438 | 0.850497430408637 | 0.7886904761904762 | 0.7342995169082126 | 0.9047619047619048 | 0.8106666666666666 |

Confusion matrix order is `[[TN, FP], [FN, TP]]`: `[[113, 55], [16, 152]]`.

## 10 FP/FN Examples

| error_type     | customer_id | probability          | prediction | churn_next_60d | recency_days | frequency_180d | monetary_180d | ticket_count_90d | negative_ticket_rate_90d | sessions_30d | campaign_clicks_30d | last_visit_days_ago |
| -------------- | ----------- | -------------------- | ---------- | -------------- | ------------ | -------------- | ------------- | ---------------- | ------------------------ | ------------ | ------------------- | ------------------- |
| False Positive | CUST01246   | 0.9538000226020813   | 1          | 0              | 262          | 0              | 0.0           | 0                | 0.0                      | 1            | 3                   | 60                  |
| False Positive | CUST01017   | 0.9348999857902527   | 1          | 0              | 133          | 2              | 1167.28       | 0                | 0.0                      | 3            | 0                   | 13                  |
| False Positive | CUST00437   | 0.9280999898910522   | 1          | 0              | 151          | 1              | 729.22        | 0                | 0.0                      | 0            | 0                   | 33                  |
| False Positive | CUST01325   | 0.9233999848365784   | 1          | 0              | 186          | 0              | 0.0           | 0                | 0.0                      | 1            | 0                   | 43                  |
| False Positive | CUST01370   | 0.9125000238418579   | 1          | 0              | 161          | 2              | 1246.04       | 0                | 0.0                      | 2            | 0                   | 35                  |
| False Negative | CUST00184   | 0.025800000876188278 | 0          | 1              | 14           | 3              | 2456.91       | 0                | 0.0                      | 6            | 0                   | 6                   |
| False Negative | CUST01990   | 0.04690000042319298  | 0          | 1              | 59           | 4              | 3877.77       | 0                | 0.0                      | 11           | 1                   | 7                   |
| False Negative | CUST01655   | 0.10599999874830246  | 0          | 1              | 13           | 2              | 1358.99       | 0                | 0.0                      | 2            | 0                   | 7                   |
| False Negative | CUST00592   | 0.10679999738931656  | 0          | 1              | 20           | 1              | 627.36        | 0                | 0.0                      | 3            | 0                   | 1                   |
| False Negative | CUST01253   | 0.11150000244379044  | 0          | 1              | 99           | 2              | 2035.62       | 0                | 0.0                      | 13           | 1                   | 27                  |

False positives are customers predicted to churn who purchased in the label window. False negatives are customers predicted as retained who did not purchase in the label window.
