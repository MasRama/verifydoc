# Calibration: signal x calibrator (test split)

| signal | calibrator | ece | adaptive_ece | brier | nll |
|---|---|---|---|---|---|
| token_prob | raw | 0.1148 | 0.1207 | 0.0957 | 0.3012 |
| token_prob | temperature | 0.1421 | 0.1518 | 0.0853 | 0.2850 |
| token_prob | platt | 0.0527 | 0.0187 | 0.0348 | 0.1170 |
| token_prob | isotonic | 0.0230 | 0.0192 | 0.0383 | 0.2571 |
| token_prob | histogram | 0.0129 | 0.0228 | 0.0416 | 0.1395 |
| verbalized | raw | 0.0286 | 0.0774 | 0.1038 | 0.3660 |
| verbalized | temperature | 0.0549 | 0.0793 | 0.1062 | 0.3700 |
| verbalized | platt | 0.0430 | 0.0750 | 0.1047 | 0.3673 |
| verbalized | isotonic | 0.0419 | 0.0720 | 0.1050 | 0.3673 |
| verbalized | histogram | 0.0440 | 0.0973 | 0.1044 | 0.3657 |
| grounding | raw | 0.0856 | 0.0711 | 0.0655 | 0.3134 |
| grounding | temperature | 0.0675 | 0.0605 | 0.0439 | 0.1371 |
| grounding | platt | 0.0513 | 0.0146 | 0.0230 | 0.1106 |
| grounding | isotonic | 0.0017 | 0.0064 | 0.0056 | 0.0237 |
| grounding | histogram | 0.0023 | 0.0023 | 0.0090 | 0.0277 |
| consensus | raw | 0.1705 | 0.1705 | 0.0605 | 0.2222 |
| consensus | temperature | 0.0608 | 0.0608 | 0.0329 | 0.1070 |
| consensus | platt | 0.0111 | 0.0111 | 0.0113 | 0.0607 |
| consensus | isotonic | 0.0114 | 0.0114 | 0.0114 | 0.3140 |
| consensus | histogram | 0.0114 | 0.0114 | 0.0114 | 0.3140 |
| combined | raw | 0.1062 | 0.0925 | 0.0210 | 0.1197 |
| combined | temperature | 0.0114 | 0.0114 | 0.0114 | 0.2552 |
| combined | platt | 0.0109 | 0.0109 | 0.0105 | 0.0503 |
| combined | isotonic | 0.0107 | 0.0107 | 0.0101 | 0.1693 |
| combined | histogram | 0.0113 | 0.0113 | 0.0112 | 0.1825 |
| learned | raw | 0.0006 | 0.0199 | 0.0110 | 0.0553 |
| learned | temperature | 0.0026 | 0.0183 | 0.0111 | 0.0553 |
| learned | platt | 0.0111 | 0.0111 | 0.0109 | 0.0574 |
| learned | isotonic | 0.0114 | 0.0114 | 0.0113 | 0.1927 |
| learned | histogram | 0.0002 | 0.0195 | 0.0112 | 0.0622 |
