# Calibration: signal x calibrator (test split)

| signal | calibrator | ece | adaptive_ece | brier | nll |
|---|---|---|---|---|---|
| token_prob | raw | 0.0957 | 0.1080 | 0.1206 | 0.4056 |
| token_prob | temperature | 0.1088 | 0.1175 | 0.1085 | 0.3563 |
| token_prob | platt | 0.0537 | 0.0560 | 0.0842 | 0.3137 |
| token_prob | isotonic | 0.0471 | 0.0536 | 0.0847 | 0.3316 |
| token_prob | histogram | 0.0535 | 0.0674 | 0.0887 | 0.3061 |
| verbalized | raw | 0.0610 | 0.0687 | 0.1246 | 0.4348 |
| verbalized | temperature | 0.0201 | 0.0556 | 0.1222 | 0.4106 |
| verbalized | platt | 0.0089 | 0.0414 | 0.1210 | 0.4067 |
| verbalized | isotonic | 0.0128 | 0.0490 | 0.1211 | 0.4470 |
| verbalized | histogram | 0.0101 | 0.0542 | 0.1214 | 0.4083 |
| grounding | raw | 0.0856 | 0.0856 | 0.0738 | 0.9794 |
| grounding | temperature | 0.0654 | 0.0791 | 0.0647 | 0.2365 |
| grounding | platt | 0.0426 | 0.0465 | 0.0533 | 0.2149 |
| grounding | isotonic | 0.0284 | 0.0434 | 0.0469 | 0.1985 |
| grounding | histogram | 0.0368 | 0.0535 | 0.0498 | 0.3263 |
| consensus | raw | 0.1541 | 0.1573 | 0.0875 | 0.5650 |
| consensus | temperature | 0.0892 | 0.0947 | 0.0751 | 0.5385 |
| consensus | platt | 0.0093 | 0.0461 | 0.0467 | 0.1955 |
| consensus | isotonic | 0.0271 | 0.0475 | 0.0478 | 0.2442 |
| consensus | histogram | 0.0271 | 0.0453 | 0.0478 | 0.2444 |
| combined | raw | 0.0826 | 0.0720 | 0.0512 | 0.2193 |
| combined | temperature | 0.0497 | 0.0355 | 0.0439 | 0.2192 |
| combined | platt | 0.0311 | 0.0371 | 0.0448 | 0.2016 |
| combined | isotonic | 0.0232 | 0.0376 | 0.0390 | 0.2944 |
| combined | histogram | 0.0228 | 0.0403 | 0.0389 | 0.2891 |
