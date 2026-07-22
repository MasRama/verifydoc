# Selective prediction by signal (raw confidence, test split)

| signal | e_aurc | auroc | coverage@2% | coverage@5% | e_aurc_ci |
|---|---|---|---|---|---|
| token_prob | 0.3352 | 0.5000 | 0.0000 | 0.0000 | [0.3277, 0.3928] |
| verbalized | 0.1127 | 0.8567 | 0.0000 | 0.0348 | [0.0904, 0.1331] |
| grounding | 0.2232 | 0.7161 | 0.0000 | 0.0000 | [0.2043, 0.2683] |
| consensus | 0.3105 | 0.5495 | 0.0000 | 0.0000 | [0.3043, 0.3694] |
| combined | 0.1077 | 0.8370 | 0.0185 | 0.0601 | [0.0890, 0.1286] |
| learned | 0.0723 | 0.8973 | 0.0185 | 0.0647 | [0.0568, 0.0894] |
