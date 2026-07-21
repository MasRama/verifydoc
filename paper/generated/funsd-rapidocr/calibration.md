# Calibration: signal x calibrator (test split)

| signal | calibrator | ece | adaptive_ece | brier | nll |
|---|---|---|---|---|---|
| token_prob | raw | 0.3033 | 0.3343 | 0.3992 | 2.0715 |
| token_prob | temperature | 0.0273 | 0.1592 | 0.2516 | 0.6964 |
| token_prob | platt | 0.0533 | 0.1493 | 0.2517 | 0.6967 |
| token_prob | isotonic | 0.0324 | 0.1438 | 0.2463 | 0.6855 |
| token_prob | histogram | 0.0534 | 0.1583 | 0.2518 | 1.2098 |
| verbalized | raw | 0.0128 | 0.1410 | 0.2500 | 0.6931 |
| verbalized | temperature | 0.0128 | 0.1410 | 0.2500 | 0.6931 |
| verbalized | platt | 0.0273 | 0.1381 | 0.2506 | 0.6943 |
| verbalized | isotonic | 0.0273 | 0.1381 | 0.2506 | 0.6943 |
| verbalized | histogram | 0.0273 | 0.1381 | 0.2506 | 0.6943 |
| grounding | raw | 0.3358 | 0.3486 | 0.3474 | 5.1829 |
| grounding | temperature | 0.0678 | 0.1763 | 0.2413 | 0.6756 |
| grounding | platt | 0.0651 | 0.1634 | 0.2365 | 0.6657 |
| grounding | isotonic | 0.0880 | 0.1705 | 0.2410 | 0.6765 |
| grounding | histogram | 0.0811 | 0.1487 | 0.2337 | 0.6575 |
| consensus | raw | 0.5128 | 0.5128 | 0.5128 | 14.1698 |
| consensus | temperature | 0.0861 | 0.1449 | 0.2572 | 0.7078 |
| consensus | platt | 0.0273 | 0.1381 | 0.2506 | 0.6943 |
| consensus | isotonic | 0.0273 | 0.1381 | 0.2506 | 0.6943 |
| consensus | histogram | 0.0273 | 0.1381 | 0.2506 | 0.6943 |
| combined | raw | 0.4375 | 0.4375 | 0.4268 | 4.2464 |
| combined | temperature | 0.1284 | 0.1852 | 0.2471 | 0.6873 |
| combined | platt | 0.0452 | 0.1585 | 0.2393 | 0.6718 |
| combined | isotonic | 0.0956 | 0.1432 | 0.2468 | 0.6887 |
| combined | histogram | 0.0714 | 0.1240 | 0.2380 | 0.6700 |
| learned | raw | 0.0408 | 0.0998 | 0.2374 | 0.6676 |
| learned | temperature | 0.0766 | 0.1001 | 0.2384 | 0.6697 |
| learned | platt | 0.0755 | 0.0993 | 0.2383 | 0.6695 |
| learned | isotonic | 0.0768 | 0.1010 | 0.2393 | 0.6719 |
| learned | histogram | 0.0710 | 0.1285 | 0.2425 | 0.6802 |
