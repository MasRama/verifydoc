# Grounding-conditioned vs pooled conformal (controlled study, alpha=0.05)

Uninformative accept score + provenance-predictive correctness (the real-VLM regime).
Coverage is the fraction of fields auto-accepted; risk_grounded is the achieved
selective risk of the grounding-conditioned policy (must stay <= alpha).

| p_grnd | acc_grnd | acc_ungrnd | cov_pooled | cov_grounded | cov_lift | risk_grounded | held |
|---|---|---|---|---|---|---|---|
| 0.6000 | 0.9700 | 0.5500 | 0.0002 | 0.5960 | 0.5958 | 0.0296 | True |
| 0.5000 | 0.9500 | 0.4000 | 0.0000 | 0.3332 | 0.3332 | 0.0482 | True |
| 0.4000 | 0.9800 | 0.5000 | 0.0000 | 0.3993 | 0.3993 | 0.0198 | True |
| 0.7000 | 0.9600 | 0.6000 | 0.0014 | 0.6680 | 0.6667 | 0.0394 | True |
