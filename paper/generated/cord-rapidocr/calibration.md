# Calibration: signal x calibrator (test split)

| signal | calibrator | ece | adaptive_ece | brier | nll |
|---|---|---|---|---|---|
| token_prob | raw | 0.3068 | 0.3043 | 0.2877 | 1.8498 |
| token_prob | temperature | 0.0963 | 0.1537 | 0.2082 | 0.6063 |
| token_prob | platt | 0.0980 | 0.1249 | 0.1963 | 0.5813 |
| token_prob | isotonic | 0.1067 | 0.1488 | 0.2006 | 1.2121 |
| token_prob | histogram | 0.0687 | 0.1328 | 0.2006 | 0.8964 |
| verbalized | raw | 0.1415 | 0.1981 | 0.2500 | 0.6931 |
| verbalized | temperature | 0.1415 | 0.1981 | 0.2500 | 0.6931 |
| verbalized | platt | 0.0311 | 0.1195 | 0.2309 | 0.6546 |
| verbalized | isotonic | 0.0311 | 0.1195 | 0.2309 | 0.6546 |
| verbalized | histogram | 0.0311 | 0.1195 | 0.2309 | 0.6546 |
| grounding | raw | 0.2638 | 0.2638 | 0.2423 | 3.7864 |
| grounding | temperature | 0.1265 | 0.1707 | 0.1596 | 0.4947 |
| grounding | platt | 0.0425 | 0.1013 | 0.1136 | 0.3811 |
| grounding | isotonic | 0.0267 | 0.0908 | 0.1118 | 0.3739 |
| grounding | histogram | 0.0414 | 0.1034 | 0.1175 | 0.5380 |
| consensus | raw | 0.3585 | 0.3585 | 0.3585 | 9.9055 |
| consensus | temperature | 0.0311 | 0.1195 | 0.2309 | 0.6546 |
| consensus | platt | 0.0311 | 0.1195 | 0.2309 | 0.6546 |
| consensus | isotonic | 0.0311 | 0.1195 | 0.2309 | 0.6546 |
| consensus | histogram | 0.0311 | 0.1195 | 0.2309 | 0.6546 |
| combined | raw | 0.3252 | 0.3252 | 0.3029 | 2.8066 |
| combined | temperature | 0.2896 | 0.2621 | 0.1982 | 0.5909 |
| combined | platt | 0.2292 | 0.2108 | 0.1630 | 0.5564 |
| combined | isotonic | 0.0306 | 0.0972 | 0.1127 | 0.3756 |
| combined | histogram | 0.0338 | 0.1407 | 0.1746 | 0.6830 |
| learned | raw | 0.2562 | 0.2204 | 0.1554 | 0.4886 |
| learned | temperature | 0.1776 | 0.1630 | 0.1419 | 0.4470 |
| learned | platt | 0.1659 | 0.1440 | 0.1164 | 0.4084 |
| learned | isotonic | 0.0761 | 0.0919 | 0.0822 | 0.6131 |
| learned | histogram | 0.0861 | 0.0889 | 0.0833 | 0.6082 |
