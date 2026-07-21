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
| grounding | raw | 0.0882 | 0.0816 | 0.0761 | 1.0679 |
| grounding | temperature | 0.0663 | 0.0761 | 0.0668 | 0.2475 |
| grounding | platt | 0.0429 | 0.0470 | 0.0545 | 0.2359 |
| grounding | isotonic | 0.0281 | 0.0468 | 0.0485 | 0.2854 |
| grounding | histogram | 0.0292 | 0.0482 | 0.0494 | 0.3670 |
| consensus | raw | 0.1541 | 0.1573 | 0.0875 | 0.5650 |
| consensus | temperature | 0.0892 | 0.0947 | 0.0751 | 0.5385 |
| consensus | platt | 0.0093 | 0.0461 | 0.0467 | 0.1955 |
| consensus | isotonic | 0.0271 | 0.0475 | 0.0478 | 0.2442 |
| consensus | histogram | 0.0271 | 0.0453 | 0.0478 | 0.2444 |
| combined | raw | 0.0845 | 0.0724 | 0.0516 | 0.2203 |
| combined | temperature | 0.0517 | 0.0360 | 0.0446 | 0.2210 |
| combined | platt | 0.0323 | 0.0367 | 0.0451 | 0.2023 |
| combined | isotonic | 0.0232 | 0.0376 | 0.0390 | 0.2944 |
| combined | histogram | 0.0212 | 0.0387 | 0.0373 | 0.2452 |
| learned | raw | 0.0131 | 0.0256 | 0.0424 | 0.1744 |
| learned | temperature | 0.0250 | 0.0311 | 0.0431 | 0.1796 |
| learned | platt | 0.0269 | 0.0309 | 0.0368 | 0.1869 |
| learned | isotonic | 0.0200 | 0.0427 | 0.0362 | 0.2394 |
| learned | histogram | 0.0211 | 0.0446 | 0.0371 | 0.2058 |
