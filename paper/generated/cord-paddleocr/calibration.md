# Calibration: signal x calibrator (test split)

| signal | calibrator | ece | adaptive_ece | brier | nll |
|---|---|---|---|---|---|
| token_prob | raw | 0.2641 | 0.2508 | 0.2469 | 1.0664 |
| token_prob | temperature | 0.1199 | 0.1648 | 0.2002 | 0.5915 |
| token_prob | platt | 0.1629 | 0.1577 | 0.1959 | 0.5934 |
| token_prob | isotonic | 0.1344 | 0.1459 | 0.1943 | 0.9008 |
| token_prob | histogram | 0.0371 | 0.0933 | 0.1891 | 0.7167 |
| verbalized | raw | 0.1753 | 0.1948 | 0.2500 | 0.6931 |
| verbalized | temperature | 0.1753 | 0.1948 | 0.2500 | 0.6931 |
| verbalized | platt | 0.0225 | 0.1411 | 0.2198 | 0.6315 |
| verbalized | isotonic | 0.0225 | 0.1411 | 0.2198 | 0.6315 |
| verbalized | histogram | 0.0225 | 0.1411 | 0.2198 | 0.6315 |
| grounding | raw | 0.2607 | 0.2607 | 0.2447 | 4.7090 |
| grounding | temperature | 0.0801 | 0.1365 | 0.1690 | 0.5177 |
| grounding | platt | 0.0194 | 0.0752 | 0.1376 | 0.4406 |
| grounding | isotonic | 0.0238 | 0.0781 | 0.1374 | 0.4405 |
| grounding | histogram | 0.0299 | 0.0874 | 0.1429 | 0.6120 |
| consensus | raw | 0.3247 | 0.3247 | 0.3247 | 8.9711 |
| consensus | temperature | 0.0225 | 0.1411 | 0.2198 | 0.6315 |
| consensus | platt | 0.0225 | 0.1411 | 0.2198 | 0.6315 |
| consensus | isotonic | 0.0225 | 0.1411 | 0.2198 | 0.6315 |
| consensus | histogram | 0.0225 | 0.1411 | 0.2198 | 0.6315 |
| combined | raw | 0.2991 | 0.2994 | 0.2847 | 2.6709 |
| combined | temperature | 0.2396 | 0.2244 | 0.2113 | 0.6508 |
| combined | platt | 0.1842 | 0.1667 | 0.1810 | 0.8118 |
| combined | isotonic | 0.1101 | 0.1140 | 0.1544 | 0.4963 |
| combined | histogram | 0.0353 | 0.1508 | 0.1943 | 0.7352 |
| learned | raw | 0.1902 | 0.1884 | 0.1639 | 0.5090 |
| learned | temperature | 0.1429 | 0.1464 | 0.1558 | 0.4855 |
| learned | platt | 0.1069 | 0.0850 | 0.1306 | 0.4522 |
| learned | isotonic | 0.0567 | 0.0681 | 0.1148 | 0.3896 |
| learned | histogram | 0.0745 | 0.0985 | 0.1346 | 0.7547 |
