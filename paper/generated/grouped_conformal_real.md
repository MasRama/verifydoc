# Grounding-conditioned vs pooled conformal on REAL documents

CORD train + full FUNSD; realistic extractor over real text layers; accept score is
verbalized (uninformative) confidence, grounding is the orthogonal signal.

| dataset | n_fields | frac_grnd | alpha | cov_pooled | cov_grounded | cov_lift | risk_grounded | held |
|---|---|---|---|---|---|---|---|---|
| cord(real,n=400) | 5385 | 0.9863 | 0.0200 | 0.0000 | 0.0000 | 0.0000 | 0.0000 | True |
| cord(real,n=400) | 5385 | 0.9863 | 0.0500 | 0.0000 | 0.0000 | 0.0000 | 0.0000 | True |
| cord(real,n=400) | 5385 | 0.9863 | 0.1000 | 0.0141 | 0.0385 | 0.0243 | 0.1340 | False |
| funsd(real,n=194) | 2563 | 0.9817 | 0.0200 | 0.2403 | 0.7058 | 0.4655 | 0.0196 | True |
| funsd(real,n=194) | 2563 | 0.9817 | 0.0500 | 0.9990 | 0.9805 | -0.0185 | 0.0193 | True |
| funsd(real,n=194) | 2563 | 0.9817 | 0.1000 | 0.9990 | 0.9805 | -0.0185 | 0.0193 | True |
