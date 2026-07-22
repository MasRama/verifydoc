# Grounding-conditioned vs pooled conformal on REAL documents

CORD train + full FUNSD; realistic extractor over real text layers; accept score is
verbalized (uninformative) confidence, grounding is the orthogonal signal.

| dataset | n_fields | frac_grnd | alpha | cov_pooled | cov_grounded | cov_lift | risk_grounded | held |
|---|---|---|---|---|---|---|---|---|
| cord(real,n=400) | 5385 | 0.7244 | 0.0200 | 0.0000 | 0.0000 | 0.0000 | 0.0000 | True |
| cord(real,n=400) | 5385 | 0.7244 | 0.0500 | 0.0000 | 0.0804 | 0.0804 | 0.0527 | True |
| cord(real,n=400) | 5385 | 0.7244 | 0.1000 | 0.0141 | 0.7229 | 0.7088 | 0.0694 | True |
| funsd(real,n=194) | 2563 | 0.8755 | 0.0200 | 0.2403 | 0.8445 | 0.6043 | 0.0152 | True |
| funsd(real,n=194) | 2563 | 0.8755 | 0.0500 | 0.9990 | 0.8745 | -0.1245 | 0.0154 | True |
| funsd(real,n=194) | 2563 | 0.8755 | 0.1000 | 0.9990 | 0.9545 | -0.0446 | 0.0224 | True |
