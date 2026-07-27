e-Profits: A Business-Aligned Evaluation Metric for Profit-Sensitive Customer Churn Prediction

Source: https://arxiv.org/pdf/2507.08860
Date processed: July 27, 2026

Summary

The paper introduces e-Profits, a business-aligned evaluation metric for customer churn prediction models. Instead of measuring statistical accuracy (AUC, F1), it scores models by the actual financial profit their retention campaign would generate — because the two often disagree.

Key Method

e-Profits sums up per-customer profit contributions across a campaign. Each customer's contribution depends on three things: their lifetime value (from monthly revenue, margin, and retention probability), the cost of intervening (contact + offer cost), and a Kaplan-Meier survival-analysis estimate of how likely they are to stay. True positives net a profit (CLV minus intervention cost); false positives cost the wasted intervention; true/false negatives contribute zero since no action is taken.

Results

Across two real datasets (IBM Telco, Maven Telecom), the model with the best AUC (EBM) was consistently not the most profitable model — XGBoost and Random Forest won on actual profit instead. Spearman correlation between AUC rankings and profit rankings was only moderate (ρ≈0.39–0.49), and profit gains from using e-Profits for model selection were statistically significant (p≪0.001, Wilcoxon test).

Why This Matters

This is a direct challenge to a habit a lot of ML work falls into — optimizing for a clean statistical number instead of the thing that actually matters to the business. It's a good reminder that "best model" depends entirely on what metric you chose to define "best," and that choice is a business decision, not just a technical one.

What I Could Apply

This maps closely onto my own ML-08 work — I compared models by AUC (Random Forest 0.813 vs Logistic Regression 0.586), but AUC doesn't tell me anything about which model would actually save the most content from decline if FlyRank acted on its flags. A next-level version of my content-decline model could weight predictions by estimated traffic/revenue value per page, similar to how e-Profits weights by customer CLV.

Limitations

e-Profits assumes an intervention always successfully prevents churn (no true causal/uplift modeling), uses only tenure for customer heterogeneity, and requires business-specific cost/margin calibration to be accurate.
