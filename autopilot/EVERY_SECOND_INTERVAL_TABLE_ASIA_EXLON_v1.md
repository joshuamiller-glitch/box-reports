# EVERY_SECOND_INTERVAL_TABLE_ASIA_EXLON_v1 (EX-LON; relay order 0245Z; a description on saved out-of-fold odds; no training, no sweeps, no income)
READ FIRST. Same out-of-fold calibrated odds as the ladder packs (members path and linear only: the state member does not vote; S = 2 of 2), the lines already chosen (PAY and PROTECT_ALT by the precision pages: lines per dial below; TIGHTEN on the plain 0.80 / 0.70 / 0.60; veto 0.80), labels at the carried engine decision row. Forms: RUN K=5 (the packs); CHECK EVERY I s = decide only at t = I, 2I, 3I ... seconds after the fill: the rung acts if its condition holds at that second (no run); PERSIST P s = every second but the condition must hold for P consecutive wall seconds. Per cell: (a) fires per 100 trades, and the share of Target trades touched (a rung acted); (b) per-trade share where the fire was RIGHT (PAY: no new best by more than 0.1 R afterwards; PROTECT_ALT: halved before a new best AND the trade does not end at the Target; TIGHTEN: the tightened stop is hit AND the trade does not then make a new best). Trees / logistic trained on a random 1 in 4 of the training rows; folds = interleaved calendar months; label thresholds pooled. Columns "with book / cross members": blank until they pass the gate.

7115 trades, 1056 Target trades. NQ-own tape inputs: no gain.

## LOW (lines: PAY 0.85, PROTECT_ALT 0.90, TIGHTEN 0.80)
| rung | form | fires per 100 trades | Target trades touched | share RIGHT | with book / cross: fires / Target / right |
|---|---|---|---|---|---|
| PAY | run K=5 (reference) | 3.5 | 0.6% | 80.5% | |
| PAY | check every 30 s | 3.2 | 0.4% | 81.7% | |
| PAY | check every 45 s | 3.1 | 0.4% | 81.0% | |
| PAY | check every 60 s | 3.0 | 0.4% | 81.4% | |
| PAY | persist 30 s | 2.7 | 0.3% | 82.3% | |
| PAY | persist 45 s | 2.4 | 0.3% | 82.1% | |
| PAY | persist 60 s | 2.2 | 0.3% | 83.4% | |
| PROTECT_ALT | run K=5 (reference) | 8.1 | 4.3% | 80.3% | |
| PROTECT_ALT | check every 30 s | 7.7 | 3.9% | 80.0% | |
| PROTECT_ALT | check every 45 s | 7.4 | 3.3% | 80.9% | |
| PROTECT_ALT | check every 60 s | 7.2 | 3.2% | 81.6% | |
| PROTECT_ALT | persist 30 s | 5.9 | 1.8% | 85.0% | |
| PROTECT_ALT | persist 45 s | 5.3 | 1.5% | 84.7% | |
| PROTECT_ALT | persist 60 s | 4.9 | 1.3% | 84.5% | |
| TIGHTEN | run K=5 (reference) | 56.3 | 48.4% | 50.9% | |
| TIGHTEN | check every 30 s | 53.6 | 45.5% | 51.5% | |
| TIGHTEN | check every 45 s | 51.4 | 42.7% | 52.5% | |
| TIGHTEN | check every 60 s | 50.4 | 41.6% | 52.7% | |
| TIGHTEN | persist 30 s | 44.7 | 35.1% | 55.2% | |
| TIGHTEN | persist 45 s | 40.2 | 29.3% | 56.5% | |
| TIGHTEN | persist 60 s | 36.7 | 26.6% | 57.0% | |

## MEDIUM (lines: PAY 0.75, PROTECT_ALT 0.75, TIGHTEN 0.70)
| rung | form | fires per 100 trades | Target trades touched | share RIGHT | with book / cross: fires / Target / right |
|---|---|---|---|---|---|
| PAY | run K=5 (reference) | 15.9 | 8.0% | 74.9% | |
| PAY | check every 30 s | 15.1 | 7.0% | 75.4% | |
| PAY | check every 45 s | 14.6 | 6.2% | 76.1% | |
| PAY | check every 60 s | 14.2 | 5.8% | 76.2% | |
| PAY | persist 30 s | 12.2 | 3.7% | 78.7% | |
| PAY | persist 45 s | 11.1 | 2.7% | 79.8% | |
| PAY | persist 60 s | 10.2 | 2.5% | 80.2% | |
| PROTECT_ALT | run K=5 (reference) | 50.9 | 55.5% | 69.7% | |
| PROTECT_ALT | check every 30 s | 48.5 | 50.9% | 69.9% | |
| PROTECT_ALT | check every 45 s | 46.8 | 48.8% | 70.9% | |
| PROTECT_ALT | check every 60 s | 45.2 | 45.6% | 70.5% | |
| PROTECT_ALT | persist 30 s | 38.6 | 35.4% | 72.1% | |
| PROTECT_ALT | persist 45 s | 34.9 | 30.5% | 73.3% | |
| PROTECT_ALT | persist 60 s | 32.0 | 26.0% | 73.9% | |
| TIGHTEN | run K=5 (reference) | 62.5 | 54.6% | 48.6% | |
| TIGHTEN | check every 30 s | 59.8 | 51.3% | 49.3% | |
| TIGHTEN | check every 45 s | 57.9 | 49.3% | 49.8% | |
| TIGHTEN | check every 60 s | 56.6 | 48.0% | 50.4% | |
| TIGHTEN | persist 30 s | 51.1 | 41.8% | 52.5% | |
| TIGHTEN | persist 45 s | 46.7 | 36.7% | 53.8% | |
| TIGHTEN | persist 60 s | 43.0 | 33.0% | 54.7% | |

## HIGH (lines: PAY 0.65, PROTECT_ALT 0.60, TIGHTEN 0.60)
| rung | form | fires per 100 trades | Target trades touched | share RIGHT | with book / cross: fires / Target / right |
|---|---|---|---|---|---|
| PAY | run K=5 (reference) | 29.5 | 22.9% | 62.6% | |
| PAY | check every 30 s | 28.3 | 20.7% | 63.9% | |
| PAY | check every 45 s | 27.3 | 19.6% | 64.2% | |
| PAY | check every 60 s | 26.7 | 18.8% | 64.5% | |
| PAY | persist 30 s | 23.9 | 15.1% | 67.0% | |
| PAY | persist 45 s | 22.3 | 12.6% | 69.4% | |
| PAY | persist 60 s | 21.0 | 10.3% | 71.0% | |
| PROTECT_ALT | run K=5 (reference) | 72.6 | 80.2% | 64.8% | |
| PROTECT_ALT | check every 30 s | 69.9 | 77.4% | 65.0% | |
| PROTECT_ALT | check every 45 s | 67.9 | 74.2% | 65.1% | |
| PROTECT_ALT | check every 60 s | 66.5 | 72.5% | 65.3% | |
| PROTECT_ALT | persist 30 s | 59.1 | 63.4% | 66.6% | |
| PROTECT_ALT | persist 45 s | 54.4 | 57.3% | 66.6% | |
| PROTECT_ALT | persist 60 s | 50.9 | 51.7% | 66.4% | |
| TIGHTEN | run K=5 (reference) | 68.3 | 62.7% | 46.9% | |
| TIGHTEN | check every 30 s | 65.5 | 58.3% | 47.5% | |
| TIGHTEN | check every 45 s | 63.3 | 56.2% | 48.0% | |
| TIGHTEN | check every 60 s | 62.3 | 54.2% | 48.7% | |
| TIGHTEN | persist 30 s | 57.1 | 48.9% | 49.9% | |
| TIGHTEN | persist 45 s | 52.8 | 43.7% | 51.2% | |
| TIGHTEN | persist 60 s | 48.9 | 39.1% | 52.0% | |

## Does the table contradict the relay assumption (PAY / PROTECT on a slow clock, TIGHTEN on a fast one)? (reading at MEDIUM; fires per 100 trades / share right)
- PAY: run K=5 (reference): 15.9 / 74.9%; check every 30 s: 15.1 / 75.4%; check every 45 s: 14.6 / 76.1%; check every 60 s: 14.2 / 76.2%; persist 30 s: 12.2 / 78.7%; persist 45 s: 11.1 / 79.8%; persist 60 s: 10.2 / 80.2%
- PROTECT_ALT: run K=5 (reference): 50.9 / 69.7%; check every 30 s: 48.5 / 69.9%; check every 45 s: 46.8 / 70.9%; check every 60 s: 45.2 / 70.5%; persist 30 s: 38.6 / 72.1%; persist 45 s: 34.9 / 73.3%; persist 60 s: 32.0 / 73.9%
- TIGHTEN: run K=5 (reference): 62.5 / 48.6%; check every 30 s: 59.8 / 49.3%; check every 45 s: 57.9 / 49.8%; check every 60 s: 56.6 / 50.4%; persist 30 s: 51.1 / 52.5%; persist 45 s: 46.7 / 53.8%; persist 60 s: 43.0 / 54.7%

## PLAIN READING (Asia): does the table contradict the relay's assumption (PAY / PROTECT on a slow clock, TIGHTEN on a fast one)?
- It does NOT support the second half. Every rung behaves the same way: a slower clock fires on fewer trades, touches fewer Target trades and is right slightly more often. At MEDIUM, Asia PAY: 15.9 -> 10.2 fires per 100 trades (run K=5 -> persist 60 s) and right 74.9 -> 80.2 %; PROTECT_ALT 50.9 -> 32.0 and 69.7 -> 73.9 %; TIGHTEN 62.5 -> 43.0 and 48.6 -> 54.7 %. At LOW the Target trades touched by TIGHTEN fall from 48.4 % (K=5) to 26.6 % (persist 60 s) and by PROTECT_ALT from 4.3 % to 1.3 %.
- Check-every-I (decide only every 30 / 45 / 60 s, no run) is close to the K=5 run: about 4-10 % fewer fires and +0.5 to +2 points of right. Persistence (the condition must hold for 30-60 s) cuts fires by 25-40 % and raises right by 3-8 points: it is the stronger filter of the two forms.
- TIGHTEN on a fast clock is NOT better here: its per-trade right share is lowest (about 49-51 %) on the fastest form and highest (about 55-57 %) on persist 60 s, i.e. the data prefer a slow clock for TIGHTEN too; the faster the clock the more Target trades are touched (48 % at LOW).
- Nothing here is a gate; it describes the saved out-of-fold odds. Book / cross columns are blank: those members did not pass (they add nothing to the AUC on the profit-taking questions).
