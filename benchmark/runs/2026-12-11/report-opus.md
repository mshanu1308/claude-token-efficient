# CLAUDE.md benchmark (directional)

- model: `opus`  runs/cell: 5
- metric: mean output tokens per prompt (word count in parens)
- baseline condition: `baseline` (no CLAUDE.md)

| Prompt | baseline | CLAUDE.md | lean |
|---|---|---|---|
| T1-async | 1423 (585w) | 1328 (539w) -7% | 1163 (466w) -18% |
| T2-review | 448 (192w) | 379 (164w) -15% | 311 (137w) -31% |
| T3-rest | 822 (341w) | 803 (322w) -2% | 650 (257w) -21% |
| T4-prompt | 1312 (531w) | 1348 (524w) +3% | 1219 (463w) -7% |
| T5-halluc | 130 (49w) | 97 (34w) -25% | 87 (26w) -33% |
| **total tok** | **4136** | **3956** **-4%** | **3430** **-17%** |

- baseline total cost: $0.3352
- CLAUDE.md total cost: $0.3546
- lean total cost: $0.3430

> Directional only: single-session means, output varies run-to-run. Negative % = fewer output tokens than baseline.