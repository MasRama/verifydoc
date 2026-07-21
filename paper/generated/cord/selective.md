# Selective prediction by signal (raw confidence, test split)

| signal | e_aurc | auroc | coverage@2% | coverage@5% | e_aurc_ci |
|---|---|---|---|---|---|
| token_prob | 0.0414 | 0.8343 | 0.0182 | 0.8165 | [0.0237, 0.0621] |
| verbalized | 0.1183 | 0.5280 | 0.0000 | 0.0331 | [0.0864, 0.1527] |
| grounding | 0.0497 | 0.8752 | 0.0000 | 0.8893 | [0.0161, 0.0530] |
| consensus | 0.0426 | 0.6095 | 0.0000 | 1.0000 | [0.0177, 0.0529] |
| combined | 0.0340 | 0.6304 | 0.1624 | 1.0000 | [0.0154, 0.0572] |
| learned | 0.0352 | 0.6320 | 0.0892 | 1.0000 | [0.0174, 0.0571] |
