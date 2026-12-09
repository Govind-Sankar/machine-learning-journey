# Day 20: Explainable phishing URL detection

* XGBoost
* Random Forest Classifier
* SHAP

**Dataset:** PhiUSIIL Phishing URL Dataset – https://archive.ics.uci.edu/dataset/967/phiusiil+phishing+url+dataset

## Outputs

| Model | Features | Accuracy | Train Time (s) | Predict Time (s) |
| --- | --- | --- | --- | --- |
| XGBoost (All) | 51 | 1.000000 | 1.298067 | 0.012290 |
| XGBoost (Top 10) | 10 | 1.000000 | 1.054990 | 0.009744 |
| Random Forest (All) | 51 | 0.999979 | 4.128712 | 0.054653 |
| Random Forest (Top 10) | 10 | 1.000000 | 1.633574 | 0.039651 |

## Images

![SHAP](./figs/shap_xgb.png)