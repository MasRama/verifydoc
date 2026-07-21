# Conformal abstention: guarantee vs forced review

| signal | alpha | threshold | test_coverage | achieved_risk | guarantee_held |
|---|---|---|---|---|---|
| token_prob | 0.0200 | 0.9134 | 0.8498 | 0.0040 | True |
| token_prob | 0.0500 | 0.8615 | 1.0000 | 0.0239 | True |
| verbalized | 0.0200 | inf | 0.0000 | 0.0000 | True |
| verbalized | 0.0500 | 0.8503 | 0.9966 | 0.0240 | True |
| grounding | 0.0200 | 0.7556 | 0.9283 | 0.0037 | True |
| grounding | 0.0500 | 0.0000 | 1.0000 | 0.0239 | True |
| consensus | 0.0200 | 0.2000 | 1.0000 | 0.0033 | True |
| consensus | 0.0500 | 0.2000 | 1.0000 | 0.0033 | True |
| combined | 0.0200 | 0.5876 | 0.9900 | 0.0000 | True |
| combined | 0.0500 | 0.5876 | 0.9900 | 0.0000 | True |
| learned | 0.0200 | 0.9960 | 0.9933 | 0.0000 | True |
| learned | 0.0500 | 0.9960 | 0.9933 | 0.0000 | True |
