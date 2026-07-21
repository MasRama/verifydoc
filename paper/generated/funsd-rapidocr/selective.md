# Selective prediction by signal (raw confidence, test split)

| signal | e_aurc | auroc | coverage@2% | coverage@5% | e_aurc_ci |
|---|---|---|---|---|---|
| token_prob | 0.3217 | 0.4637 | 0.0103 | 0.0103 | [0.2632, 0.3939] |
| verbalized | 0.3141 | 0.5000 | 0.0000 | 0.0000 | [0.2786, 0.4172] |
| grounding | 0.2297 | 0.6446 | 0.0000 | 0.0000 | [0.1915, 0.3265] |
| consensus | 0.3141 | 0.5000 | 0.0000 | 0.0000 | [0.2786, 0.4172] |
| combined | 0.2396 | 0.6443 | 0.0000 | 0.0000 | [0.1878, 0.3208] |
| learned | 0.2430 | 0.6380 | 0.0000 | 0.0000 | [0.1910, 0.3216] |
