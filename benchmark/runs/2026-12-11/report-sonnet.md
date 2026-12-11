# CLAUDE.md benchmark (directional)

- model: `sonnet`  runs/cell: 5
- metric: mean output tokens per prompt (word count in parens)
- baseline condition: `baseline` (no CLAUDE.md)

| Prompt | baseline | CLAUDE.md | lean |
|---|---|---|---|
| T1-async | 1233 (508w) | 1033 (428w) -16% | 977 (399w) -21% |
| T2-review | 422 (172w) | 360 (154w) -15% | 259 (104w) -39% |
| T3-rest | 722 (284w) | 636 (245w) -12% | 565 (218w) -22% |
| T4-prompt | 1053 (419w) | 1068 (416w) +1% | 948 (364w) -10% |
| T5-halluc | 79 (38w) | 58 (29w) -27% | 65 (32w) -19% |
| **total tok** | **3510** | **3154** **-10%** | **2814** **-20%** |

- baseline total cost: $0.1630
- CLAUDE.md total cost: $0.1694
- lean total cost: $0.1654

> Directional only: single-session means, output varies run-to-run. Negative % = fewer output tokens than baseline.