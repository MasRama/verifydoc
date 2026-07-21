# Conformal abstention: guarantee vs forced review

| signal | alpha | threshold | test_coverage | achieved_risk | guarantee_held |
|---|---|---|---|---|---|
| token_prob | 0.0200 | 0.9308 | 0.8165 | 0.0486 | False |
| token_prob | 0.0500 | 0.9170 | 0.8678 | 0.0705 | False |
| verbalized | 0.0200 | inf | 0.0000 | 0.0000 | True |
| verbalized | 0.0500 | inf | 0.0000 | 0.0000 | True |
| grounding | 0.0200 | 0.9048 | 0.8612 | 0.0365 | False |
| grounding | 0.0500 | 0.7143 | 0.8992 | 0.0570 | False |
| consensus | 0.0200 | inf | 0.0000 | 0.0000 | True |
| consensus | 0.0500 | 0.2000 | 1.0000 | 0.0494 | True |
| combined | 0.0200 | 0.6793 | 0.9793 | 0.0358 | False |
| combined | 0.0500 | 0.4801 | 0.9984 | 0.0494 | True |
| learned | 0.0200 | 0.9319 | 0.9793 | 0.0341 | False |
| learned | 0.0500 | 0.6041 | 0.9968 | 0.0479 | True |
