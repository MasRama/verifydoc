# Selective prediction by signal (raw confidence, test split)

| signal | e_aurc | auroc | coverage@2% | coverage@5% | e_aurc_ci |
|---|---|---|---|---|---|
| token_prob | 0.0020 | 0.9236 | 0.9659 | 1.0000 | [0.0003, 0.0041] |
| verbalized | 0.0253 | 0.4236 | 0.3618 | 1.0000 | [0.0079, 0.0483] |
| grounding | 0.0008 | 0.9708 | 0.9829 | 1.0000 | [0.0002, 0.0015] |
| consensus | 0.0000 | 0.9983 | 1.0000 | 1.0000 | [0.0000, 0.0000] |
| combined | 0.0000 | 0.9967 | 1.0000 | 1.0000 | [0.0000, 0.0001] |
| learned | 0.0000 | 0.9967 | 1.0000 | 1.0000 | [0.0000, 0.0001] |
