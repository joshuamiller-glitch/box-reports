# EVERY_SECOND_INTERVAL_TABLE_LONDON_EXLON_v1 (EX-LON; relay order 0245Z; a description on saved out-of-fold odds; no training, no sweeps, no income)
READ FIRST. Same out-of-fold calibrated odds as the ladder packs (members path and linear only: the state member does not vote; S = 2 of 2), the lines already chosen (PAY and PROTECT_ALT by the precision pages: lines per dial below; TIGHTEN on the plain 0.80 / 0.70 / 0.60; veto 0.80), labels at the carried engine decision row. Forms: RUN K=5 (the packs); CHECK EVERY I s = decide only at t = I, 2I, 3I ... seconds after the fill: the rung acts if its condition holds at that second (no run); PERSIST P s = every second but the condition must hold for P consecutive wall seconds. Per cell: (a) fires per 100 trades, and the share of Target trades touched (a rung acted); (b) per-trade share where the fire was RIGHT (PAY: no new best by more than 0.1 R afterwards; PROTECT_ALT: halved before a new best AND the trade does not end at the Target; TIGHTEN: the tightened stop is hit AND the trade does not then make a new best). Trees / logistic trained on a random 1 in 4 of the training rows; folds = interleaved calendar months; label thresholds pooled. Columns "with book / cross members": blank until they pass the gate.

2848 trades, 579 Target trades. NQ-own tape inputs: no gain.

## LOW (lines: PAY 0.70, PROTECT_ALT 0.90, TIGHTEN 0.80)
| rung | form | fires per 100 trades | Target trades touched | share RIGHT | with book / cross: fires / Target / right |
|---|---|---|---|---|---|
| PAY | run K=5 (reference) | 23.4 | 21.1% | 85.3% | |
| PAY | check every 30 s | 22.2 | 19.7% | 85.6% | |
| PAY | check every 45 s | 21.2 | 18.8% | 86.8% | |
| PAY | check every 60 s | 21.0 | 18.5% | 85.6% | |
| PAY | persist 30 s | 19.3 | 16.9% | 87.4% | |
| PAY | persist 45 s | 18.2 | 15.7% | 87.1% | |
| PAY | persist 60 s | 17.2 | 14.9% | 87.8% | |
| PROTECT_ALT | run K=5 (reference) | 0.4 | 0.3% | 80.0% | |
| PROTECT_ALT | check every 30 s | 0.4 | 0.3% | 80.0% | |
| PROTECT_ALT | check every 45 s | 0.4 | 0.3% | 80.0% | |
| PROTECT_ALT | check every 60 s | 0.4 | 0.3% | 80.0% | |
| PROTECT_ALT | persist 30 s | 0.2 | 0.2% | 85.7% | |
| PROTECT_ALT | persist 45 s | 0.2 | 0.2% | 85.7% | |
| PROTECT_ALT | persist 60 s | 0.2 | 0.2% | 83.3% | |
| TIGHTEN | run K=5 (reference) | 0.0 | 0.2% | 0.0% | |
| TIGHTEN | check every 30 s | 0.0 | 0.2% | 0.0% | |
| TIGHTEN | check every 45 s | 0.0 | 0.2% | 0.0% | |
| TIGHTEN | check every 60 s | 0.0 | 0.2% | 0.0% | |
| TIGHTEN | persist 30 s | 0.0 | 0.0% | n/a | |
| TIGHTEN | persist 45 s | 0.0 | 0.0% | n/a | |
| TIGHTEN | persist 60 s | 0.0 | 0.0% | n/a | |

## MEDIUM (lines: PAY 0.65, PROTECT_ALT 0.75, TIGHTEN 0.70)
| rung | form | fires per 100 trades | Target trades touched | share RIGHT | with book / cross: fires / Target / right |
|---|---|---|---|---|---|
| PAY | run K=5 (reference) | 26.4 | 24.4% | 81.4% | |
| PAY | check every 30 s | 25.4 | 23.0% | 81.9% | |
| PAY | check every 45 s | 24.3 | 21.1% | 82.5% | |
| PAY | check every 60 s | 24.1 | 20.7% | 82.6% | |
| PAY | persist 30 s | 21.9 | 19.0% | 84.6% | |
| PAY | persist 45 s | 20.5 | 17.3% | 85.0% | |
| PAY | persist 60 s | 19.6 | 16.4% | 85.7% | |
| PROTECT_ALT | run K=5 (reference) | 36.4 | 35.2% | 70.1% | |
| PROTECT_ALT | check every 30 s | 34.9 | 33.9% | 71.5% | |
| PROTECT_ALT | check every 45 s | 33.7 | 31.8% | 71.6% | |
| PROTECT_ALT | check every 60 s | 31.7 | 29.7% | 71.4% | |
| PROTECT_ALT | persist 30 s | 23.7 | 21.8% | 73.0% | |
| PROTECT_ALT | persist 45 s | 20.7 | 16.9% | 73.9% | |
| PROTECT_ALT | persist 60 s | 18.3 | 15.0% | 74.5% | |
| TIGHTEN | run K=5 (reference) | 0.2 | 0.5% | 28.6% | |
| TIGHTEN | check every 30 s | 0.2 | 0.5% | 28.6% | |
| TIGHTEN | check every 45 s | 0.2 | 0.3% | 50.0% | |
| TIGHTEN | check every 60 s | 0.2 | 0.3% | 33.3% | |
| TIGHTEN | persist 30 s | 0.0 | 0.2% | 0.0% | |
| TIGHTEN | persist 45 s | 0.0 | 0.2% | 0.0% | |
| TIGHTEN | persist 60 s | 0.0 | 0.2% | 0.0% | |

## HIGH (lines: PAY 0.60, PROTECT_ALT 0.60, TIGHTEN 0.60)
| rung | form | fires per 100 trades | Target trades touched | share RIGHT | with book / cross: fires / Target / right |
|---|---|---|---|---|---|
| PAY | run K=5 (reference) | 28.9 | 27.1% | 78.8% | |
| PAY | check every 30 s | 28.1 | 25.7% | 78.7% | |
| PAY | check every 45 s | 27.2 | 24.7% | 80.1% | |
| PAY | check every 60 s | 26.4 | 23.7% | 80.6% | |
| PAY | persist 30 s | 24.0 | 20.4% | 83.3% | |
| PAY | persist 45 s | 22.5 | 18.8% | 84.7% | |
| PAY | persist 60 s | 21.3 | 18.0% | 85.2% | |
| PROTECT_ALT | run K=5 (reference) | 65.3 | 66.0% | 66.3% | |
| PROTECT_ALT | check every 30 s | 62.7 | 62.5% | 65.2% | |
| PROTECT_ALT | check every 45 s | 60.5 | 59.8% | 64.8% | |
| PROTECT_ALT | check every 60 s | 58.3 | 56.3% | 65.2% | |
| PROTECT_ALT | persist 30 s | 44.9 | 41.6% | 68.6% | |
| PROTECT_ALT | persist 45 s | 39.5 | 35.6% | 68.4% | |
| PROTECT_ALT | persist 60 s | 35.1 | 29.9% | 67.8% | |
| TIGHTEN | run K=5 (reference) | 1.7 | 3.1% | 38.3% | |
| TIGHTEN | check every 30 s | 1.5 | 2.9% | 37.2% | |
| TIGHTEN | check every 45 s | 1.2 | 2.4% | 33.3% | |
| TIGHTEN | check every 60 s | 1.2 | 2.4% | 37.1% | |
| TIGHTEN | persist 30 s | 0.6 | 1.6% | 27.8% | |
| TIGHTEN | persist 45 s | 0.4 | 1.2% | 20.0% | |
| TIGHTEN | persist 60 s | 0.2 | 0.9% | 28.6% | |

## Does the table contradict the relay assumption (PAY / PROTECT on a slow clock, TIGHTEN on a fast one)? (reading at MEDIUM; fires per 100 trades / share right)
- PAY: run K=5 (reference): 26.4 / 81.4%; check every 30 s: 25.4 / 81.9%; check every 45 s: 24.3 / 82.5%; check every 60 s: 24.1 / 82.6%; persist 30 s: 21.9 / 84.6%; persist 45 s: 20.5 / 85.0%; persist 60 s: 19.6 / 85.7%
- PROTECT_ALT: run K=5 (reference): 36.4 / 70.1%; check every 30 s: 34.9 / 71.5%; check every 45 s: 33.7 / 71.6%; check every 60 s: 31.7 / 71.4%; persist 30 s: 23.7 / 73.0%; persist 45 s: 20.7 / 73.9%; persist 60 s: 18.3 / 74.5%
- TIGHTEN: run K=5 (reference): 0.2 / 28.6%; check every 30 s: 0.2 / 28.6%; check every 45 s: 0.2 / 50.0%; check every 60 s: 0.2 / 33.3%; persist 30 s: 0.0 / 0.0%; persist 45 s: 0.0 / 0.0%; persist 60 s: 0.0 / 0.0%

## PLAIN READING (London): does the table contradict the relay's assumption?
- PAY and PROTECT_ALT: the same pattern as Asia: a slower clock fires less and is right more often. At MEDIUM, London PAY 26.4 -> 19.6 fires per 100 trades (run K=5 -> persist 60 s) and right 81.4 -> 85.7 %; PROTECT_ALT 36.4 -> 18.3 and 70.1 -> 74.5 %. This supports the relay's assumption for PAY / PROTECT (a slow clock is no worse and slightly more right).
- TIGHTEN in London fires on almost no trades (0.0-0.2 per 100) at every form: there is nothing to compare; the 'fast clock for TIGHTEN' assumption cannot be tested here.
- Nothing here is a gate. Book / cross columns blank (no gain on the profit-taking questions).
