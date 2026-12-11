# CLAUDE.md benchmark (directional)

- model: `haiku`  runs/cell: 5
- metric: mean output tokens per prompt (word count in parens)
- baseline condition: `baseline` (no CLAUDE.md)

| Prompt | baseline | CLAUDE.md | lean |
|---|---|---|---|
| T1-async | 1353 (554w) | 1441 (530w) +7% | 1368 (432w) +1% |
| T2-review | 564 (180w) | 551 (144w) -2% | 539 (127w) -4% |
| T3-rest | 664 (291w) | 609 (266w) -8% | 628 (263w) -5% |
| T4-prompt | 1431 (574w) | 1545 (620w) +8% | 1715 (698w) +20% |
| T5-halluc | 158 (47w) | 151 (25w) -5% | 144 (25w) -9% |
| **total tok** | **4169** | **4297** **+3%** | **4395** **+5%** |

- baseline total cost: $0.0091
- CLAUDE.md total cost: $0.0098
- lean total cost: $0.0098

> Directional only: single-session means, output varies run-to-run. Negative % = fewer output tokens than baseline.