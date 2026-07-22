# Grounding-conditioned vs pooled conformal on REAL frontier-VLM outputs

Per-field verbalized confidence + grounding from claude-sonnet-5 on CORD;
40-split marginal evaluation. Genuine model outputs, not simulation.

| n_fields | frac_grnd | alpha | cov_pooled | cov_grounded | cov_lift | risk_grounded | held |
|---|---|---|---|---|---|---|---|
| 1648 | 0.8028 | 0.0200 | 0.0000 | 0.0000 | 0.0000 | 0.0000 | True |
| 1648 | 0.8028 | 0.0500 | 0.0000 | 0.0000 | 0.0000 | 0.0000 | True |
| 1648 | 0.8028 | 0.1000 | 0.0000 | 0.0000 | 0.0000 | 0.0000 | True |
