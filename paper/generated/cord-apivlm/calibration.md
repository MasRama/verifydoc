# Calibration: signal x calibrator (test split)

| signal | calibrator | ece | adaptive_ece | brier | nll |
|---|---|---|---|---|---|
| token_prob | raw | 0.0574 | 0.1663 | 0.2500 | 0.6931 |
| token_prob | temperature | 0.0574 | 0.1663 | 0.2500 | 0.6931 |
| token_prob | platt | 0.0128 | 0.1468 | 0.2469 | 0.6869 |
| token_prob | isotonic | 0.0128 | 0.1468 | 0.2469 | 0.6869 |
| token_prob | histogram | 0.0128 | 0.1468 | 0.2469 | 0.6869 |
| verbalized | raw | 0.2986 | 0.2986 | 0.2467 | 0.7765 |
| verbalized | temperature | 0.1964 | 0.2133 | 0.2160 | 0.6220 |
| verbalized | platt | 0.0531 | 0.0493 | 0.1490 | 0.4445 |
| verbalized | isotonic | 0.0382 | 0.0527 | 0.1481 | 0.4669 |
| verbalized | histogram | 0.0303 | 0.0794 | 0.1494 | 0.4709 |
| grounding | raw | 0.2770 | 0.2731 | 0.2867 | 5.1762 |
| grounding | temperature | 0.1050 | 0.1555 | 0.2229 | 0.6376 |
| grounding | platt | 0.1200 | 0.1564 | 0.2113 | 0.6062 |
| grounding | isotonic | 0.0130 | 0.1063 | 0.1830 | 0.5132 |
| grounding | histogram | 0.0689 | 0.1102 | 0.1916 | 0.6769 |
| consensus | raw | 0.5206 | 0.5206 | 0.5129 | 13.0807 |
| consensus | temperature | 0.1266 | 0.1804 | 0.2593 | 0.7119 |
| consensus | platt | 0.0257 | 0.1310 | 0.2442 | 0.6914 |
| consensus | isotonic | 0.0251 | 0.1307 | 0.2440 | 0.6900 |
| consensus | histogram | 0.0251 | 0.1307 | 0.2440 | 0.6900 |
| combined | raw | 0.4121 | 0.4121 | 0.3567 | 1.1559 |
| combined | temperature | 0.2175 | 0.2574 | 0.2385 | 0.6691 |
| combined | platt | 0.1043 | 0.1180 | 0.1669 | 0.4960 |
| combined | isotonic | 0.0588 | 0.0890 | 0.1580 | 0.5189 |
| combined | histogram | 0.0418 | 0.0814 | 0.1800 | 1.2092 |
| learned | raw | 0.0731 | 0.0722 | 0.1366 | 0.4121 |
| learned | temperature | 0.0592 | 0.0602 | 0.1345 | 0.4020 |
| learned | platt | 0.0682 | 0.0587 | 0.1327 | 0.4064 |
| learned | isotonic | 0.0518 | 0.0765 | 0.1333 | 0.5437 |
| learned | histogram | 0.0530 | 0.0890 | 0.1438 | 0.5984 |
