# Calibration: signal x calibrator (test split)

| signal | calibrator | ece | adaptive_ece | brier | nll |
|---|---|---|---|---|---|
| token_prob | raw | 0.0244 | 0.0329 | 0.0220 | 0.0993 |
| token_prob | temperature | 0.0120 | 0.0244 | 0.0219 | 0.0890 |
| token_prob | platt | 0.0084 | 0.0119 | 0.0209 | 0.0787 |
| token_prob | isotonic | 0.0123 | 0.0132 | 0.0211 | 0.1563 |
| token_prob | histogram | 0.0042 | 0.0163 | 0.0217 | 0.1594 |
| verbalized | raw | 0.0614 | 0.0713 | 0.0291 | 0.1527 |
| verbalized | temperature | 0.0118 | 0.0381 | 0.0243 | 0.1261 |
| verbalized | platt | 0.0066 | 0.0280 | 0.0236 | 0.1153 |
| verbalized | isotonic | 0.0022 | 0.0291 | 0.0233 | 0.1127 |
| verbalized | histogram | 0.0021 | 0.0262 | 0.0235 | 0.1920 |
| grounding | raw | 0.0343 | 0.0314 | 0.0264 | 0.3397 |
| grounding | temperature | 0.0750 | 0.0750 | 0.0412 | 0.1539 |
| grounding | platt | 0.0263 | 0.0228 | 0.0196 | 0.0759 |
| grounding | isotonic | 0.0120 | 0.0090 | 0.0179 | 0.0620 |
| grounding | histogram | 0.0052 | 0.0231 | 0.0204 | 0.3232 |
| consensus | raw | 0.1973 | 0.1973 | 0.0675 | 0.2476 |
| consensus | temperature | 0.0801 | 0.0801 | 0.0407 | 0.1366 |
| consensus | platt | 0.0003 | 0.0041 | 0.0030 | 0.0127 |
| consensus | isotonic | 0.0001 | 0.0057 | 0.0033 | 0.0176 |
| consensus | histogram | 0.0000 | 0.0067 | 0.0034 | 0.0955 |
| combined | raw | 0.1129 | 0.1129 | 0.0221 | 0.1298 |
| combined | temperature | 0.0102 | 0.0069 | 0.0041 | 0.0151 |
| combined | platt | 0.0067 | 0.0029 | 0.0029 | 0.0121 |
| combined | isotonic | 0.0003 | 0.0060 | 0.0032 | 0.0137 |
| combined | histogram | 0.0002 | 0.0047 | 0.0034 | 0.0223 |
| learned | raw | 0.0002 | 0.0064 | 0.0033 | 0.0220 |
| learned | temperature | 0.0002 | 0.0063 | 0.0033 | 0.0220 |
| learned | platt | 0.0002 | 0.0064 | 0.0033 | 0.0220 |
| learned | isotonic | 0.0005 | 0.0005 | 0.0031 | 0.0125 |
| learned | histogram | 0.0002 | 0.0064 | 0.0033 | 0.0223 |
