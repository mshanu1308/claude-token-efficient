# Run 2026-12-11: current CLAUDE.md vs lean candidate

Harness: `benchmark/run.py` and `benchmark/eval.py`, unchanged method. N=5 per cell.
Models resolved by the CLI aliases `haiku`, `sonnet`, `opus` on this date.
Conditions: `baseline` (no file), `CLAUDE.md` (repo root at the time), `lean` (`profiles/CLAUDE.lean.md`).

**Outcome:** after this run, `lean` replaced the repo-root `CLAUDE.md`. In the tables
below, `CLAUDE.md` means the previous 6-line file and `lean` means the current one.

## Input cost per turn

Measured as total input tokens with the file minus without it, same one-word prompt.
Includes a fixed wrapper of about 135 tokens that any CLAUDE.md adds.

| File | Bytes | Input tokens per turn |
|---|---|---|
| `CLAUDE.md` | 352 | 253 |
| `profiles/CLAUDE.lean.md` | 270 | 229 |
| `RULES.md` | 448 | 301 |
| `profiles/CLAUDE.benchmark.md` | 525 | 312 |
| `profiles/CLAUDE.compressed.md` | 921 | 492 |
| `profiles/CLAUDE.analysis.md` | 1282 | 592 |
| `profiles/CLAUDE.coding.md` | 1337 | 603 |
| `profiles/RULES-IN-PROMPT.md` | 1220 | 617 |
| `profiles/CLAUDE.agents.md` | 1514 | 674 |
| `profiles/M-drona23-v8/CLAUDE.md` | 55 | 145 |

## Output tokens, mean per prompt summed over T1-T5

| Model | baseline | CLAUDE.md | lean |
|---|---|---|---|
| haiku | 4169 | 4297 (+3%) | 4395 (+5%) |
| sonnet | 3510 | 3154 (-10%) | 2814 (-20%) |
| opus | 4136 | 3956 (-4%) | 3430 (-17%) |

Excluding T4 (format test), haiku is 13692 / 13757 / 13399 total tokens over all runs, so flat.
Per-prompt tables: `report-{haiku,sonnet,opus}.md`.

## Behavior and correctness (`SEMANTIC.md`)

- Accuracy and key-point on T1-T3, T5: 100% for every condition on every model.
- Em-dash rate: lean is lowest or tied on every cell.
- Completeness (judge): T3 "What is a REST API?" drops with both files on sonnet and opus;
  lean drops slightly further (sonnet 20% to 0%, opus 60% to 40%). Judge scores move
  between re-runs on identical text, so treat completeness as noisy.
- One lean haiku T4 run had closing fluff (1 of 5).

## Reading it

- Lean gives about twice the output reduction of the current file on sonnet and opus,
  and costs 24 fewer input tokens per turn.
- Haiku does not respond to either file.
- Dollar cost per run is roughly flat for all conditions on these short prompts: the
  per-turn input overhead offsets the output saving. Savings need output-heavy work.

## Also fixed

`eval.py` rendered only `baseline` and `CLAUDE.md`, so every `--variant` condition
(including `compressed` in earlier runs) was silently left out of `SEMANTIC.md`.
It now derives conditions from the data.
