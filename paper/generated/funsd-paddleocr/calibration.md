# Calibration: signal x calibrator (test split)

| signal | calibrator | ece | adaptive_ece | brier | nll |
|---|---|---|---|---|---|
| token_prob | raw | 0.3567 | 0.3884 | 0.4337 | 1.7918 |
| token_prob | temperature | 0.0507 | 0.1525 | 0.2526 | 0.6983 |
| token_prob | platt | 0.0936 | 0.1533 | 0.2468 | 0.6870 |
| token_prob | isotonic | 0.0542 | 0.1321 | 0.2511 | 0.6953 |
| token_prob | histogram | 0.0535 | 0.1139 | 0.2421 | 0.6779 |
| verbalized | raw | 0.0397 | 0.1349 | 0.2500 | 0.6931 |
| verbalized | temperature | 0.0397 | 0.1349 | 0.2500 | 0.6931 |
| verbalized | platt | 0.0553 | 0.1400 | 0.2515 | 0.6961 |
| verbalized | isotonic | 0.0553 | 0.1400 | 0.2515 | 0.6961 |
| verbalized | histogram | 0.0553 | 0.1400 | 0.2515 | 0.6961 |
| grounding | raw | 0.3242 | 0.3187 | 0.3254 | 4.8572 |
| grounding | temperature | 0.1053 | 0.2078 | 0.2415 | 0.6762 |
| grounding | platt | 0.1270 | 0.1991 | 0.2367 | 0.6660 |
| grounding | isotonic | 0.0890 | 0.1651 | 0.2258 | 0.6445 |
| grounding | histogram | 0.0973 | 0.1664 | 0.2321 | 0.6582 |
| consensus | raw | 0.5397 | 0.5397 | 0.5397 | 14.9120 |
| consensus | temperature | 0.1130 | 0.1634 | 0.2612 | 0.7157 |
| consensus | platt | 0.0553 | 0.1400 | 0.2515 | 0.6961 |
| consensus | isotonic | 0.0553 | 0.1400 | 0.2515 | 0.6961 |
| consensus | histogram | 0.0553 | 0.1400 | 0.2515 | 0.6961 |
| combined | raw | 0.4449 | 0.4449 | 0.4245 | 3.3265 |
| combined | temperature | 0.1461 | 0.2009 | 0.2500 | 0.6936 |
| combined | platt | 0.0742 | 0.1862 | 0.2378 | 0.6701 |
| combined | isotonic | 0.0773 | 0.1414 | 0.2302 | 0.6548 |
| combined | histogram | 0.0665 | 0.1188 | 0.2297 | 0.6521 |
| learned | raw | 0.0639 | 0.1586 | 0.2327 | 0.6574 |
| learned | temperature | 0.0941 | 0.1580 | 0.2338 | 0.6595 |
| learned | platt | 0.0969 | 0.1579 | 0.2338 | 0.6594 |
| learned | isotonic | 0.1163 | 0.1404 | 0.2397 | 0.6746 |
| learned | histogram | 0.1248 | 0.1409 | 0.2494 | 0.9558 |
