# Selective prediction by signal (raw confidence, test split)

| signal | e_aurc | auroc | coverage@2% | coverage@5% | e_aurc_ci |
|---|---|---|---|---|---|
| token_prob | 0.0021 | 0.9812 | 0.8779 | 0.9128 | [0.0003, 0.0047] |
| verbalized | 0.0848 | 0.5441 | 0.0988 | 0.1337 | [0.0420, 0.1317] |
| grounding | 0.0007 | 0.9938 | 0.8779 | 0.9186 | [0.0000, 0.0023] |
| consensus | 0.0002 | 0.9799 | 1.0000 | 1.0000 | [0.0000, 0.0008] |
| combined | 0.0000 | 1.0000 | 1.0000 | 1.0000 | [0.0000, 0.0000] |
| learned | 0.0000 | 1.0000 | 1.0000 | 1.0000 | [0.0000, 0.0000] |
