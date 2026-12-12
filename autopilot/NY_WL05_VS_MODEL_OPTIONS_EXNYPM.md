# NY: WHAT THE MODEL ADDS IF WL05 STAYS ON NODE + OFI vs IF THE MODEL REPLACES WL05 (EX-NYPM, 12 Dec 2026; path / label simulation at Sunday cap lots, NOT exact; the exact cell is requested from EX-GATE: flag lists autopilot/NY_RUNNER_FLAGS_NYAM_EXNYPM.csv (30.8 KB) and NY_RUNNER_FLAGS_NYPM_EXNYPM.csv (9.4 KB): every model act = book, day, entry_utc, side, lots, the 5-second step after the fill, window (rolling_unseen_month or last8_heldout))
Team = the shipped candidate (Extra Trees + LightGBM + ridge, vote 2 of 3, MEDIUM dial, 6-month half-life); rolling unseen months Jul 2025 - Nov 2026 (17 months, expanding fit, the same recipe as the bundle) and the last 8 weeks held out (fit without them). "WL05 only" = the stop moves to the entry price at the first step after the half on every NODE and OFI trade (the replay of v161; path vs exact: NODE 1.01, OFI 1.24 of the exact weekly delta). Option (a) = WL05 on NODE + OFI AND the model on the OTHER books. Option (b) = the model on EVERY NY book, WL05 off. The four numbers are on ALL trades of the window (343 days NY AM, 344 NY PM).

## NY AM
| window | option | income | gain vs engine | worst day | largest loss | days below half | acts | acts per week |
|---|---|---|---|---|---|---|---|---|
| 16 months Jul 2025-Nov 2026 | ENGINE | 777,295 | +0 | -28,618 | -9,759 | 194 of 343 | 0 | 0.0 |
| 16 months Jul 2025-Nov 2026 | WL05 only (NODE+OFI) | 851,931 | +74,635 | -28,618 | -9,759 | 196 of 343 | 1324 | 18.9 |
| 16 months Jul 2025-Nov 2026 | (a) WL05 NODE+OFI + model on other books | 892,538 | +115,243 | -28,618 | -9,759 | 193 of 343 | 1455 | 20.8 |
| 16 months Jul 2025-Nov 2026 | (b) model on every book, WL05 off | 951,930 | +174,635 | -28,618 | -9,759 | 192 of 343 | 301 | 4.3 |
| last 8 weeks held out | ENGINE | 25,258 | +0 | -16,252 | -9,599 | 20 of 34 | 0 | 0.0 |
| last 8 weeks held out | WL05 only (NODE+OFI) | 32,593 | +7,335 | -16,152 | -9,599 | 19 of 34 | 120 | 15.0 |
| last 8 weeks held out | (a) WL05 NODE+OFI + model on other books | 38,238 | +12,980 | -16,152 | -9,599 | 19 of 34 | 130 | 16.2 |
| last 8 weeks held out | (b) model on every book, WL05 off | 44,261 | +19,003 | -16,252 | -9,599 | 19 of 34 | 22 | 2.8 |

By book, 16 months (model acts and gain at MEDIUM; WL05 trades and gain where it applies):
| book | model acts | model gain | WL05 trades | WL05 gain |
|---|---|---|---|---|
| KO-NK2 | 17 | +3,565 | 0 | +0 |
| NY-BOLL | 22 | +15,214 | 0 | +0 |
| NY-EMA | 30 | +9,453 | 0 | +0 |
| NY-NODE | 113 | +82,732 | 926 | +50,092 |
| NY-OFI | 57 | +51,295 | 398 | +24,543 |
| konma04 | 45 | +6,985 | 0 | +0 |
| konmc01 | 17 | +5,389 | 0 | +0 |

By book, last 8 weeks (model acts and gain at MEDIUM; WL05 trades and gain where it applies):
| book | model acts | model gain | WL05 trades | WL05 gain |
|---|---|---|---|---|
| NY-EMA | 3 | +70 | 0 | +0 |
| NY-NODE | 9 | +8,600 | 97 | +4,635 |
| NY-OFI | 3 | +4,758 | 23 | +2,699 |
| konma04 | 4 | +2,000 | 0 | +0 |
| konmc01 | 3 | +3,575 | 0 | +0 |

## NY PM
| window | option | income | gain vs engine | worst day | largest loss | days below half | acts | acts per week |
|---|---|---|---|---|---|---|---|---|
| 16 months Jul 2025-Nov 2026 | ENGINE | 242,435 | +0 | -25,715 | -9,639 | 116 of 344 | 0 | 0.0 |
| 16 months Jul 2025-Nov 2026 | WL05 only (NODE+OFI) | 242,435 | +0 | -25,715 | -9,639 | 116 of 344 | 0 | 0.0 |
| 16 months Jul 2025-Nov 2026 | (a) WL05 NODE+OFI + model on other books | 288,343 | +45,908 | -25,715 | -9,639 | 112 of 344 | 91 | 1.3 |
| 16 months Jul 2025-Nov 2026 | (b) model on every book, WL05 off | 288,343 | +45,908 | -25,715 | -9,639 | 112 of 344 | 91 | 1.3 |
| last 8 weeks held out | ENGINE | 88,251 | +0 | -7,769 | -9,519 | 13 of 35 | 0 | 0.0 |
| last 8 weeks held out | WL05 only (NODE+OFI) | 88,251 | +0 | -7,769 | -9,519 | 13 of 35 | 0 | 0.0 |
| last 8 weeks held out | (a) WL05 NODE+OFI + model on other books | 91,711 | +3,460 | -7,769 | -9,519 | 13 of 35 | 5 | 0.6 |
| last 8 weeks held out | (b) model on every book, WL05 off | 91,711 | +3,460 | -7,769 | -9,519 | 13 of 35 | 5 | 0.6 |

By book, 16 months (model acts and gain at MEDIUM; WL05 trades and gain where it applies):
| book | model acts | model gain | WL05 trades | WL05 gain |
|---|---|---|---|---|
| NP-DELTA | 40 | +20,051 | 0 | +0 |
| NP-DOW | 51 | +25,857 | 0 | +0 |

By book, last 8 weeks (model acts and gain at MEDIUM; WL05 trades and gain where it applies):
| book | model acts | model gain | WL05 trades | WL05 gain |
|---|---|---|---|---|
| NP-DELTA | 3 | +3,460 | 0 | +0 |
| NP-DOW | 2 | +0 | 0 | +0 |

READ (NY AM): (b) beats (a) by +59.4k over 16 months (+174.6k vs +115.2k; the engine over the same months +777k) and by +6.0k over the last 8 weeks (+19.0k vs +13.0k), with 4.3 acts a week instead of 20.8: on NODE the model gains +82.7k against +50.1k for WL05 and on OFI +51.3k against +24.5k. In both options the worst day (-28.6k) and the largest loss (-9.8k) are the engine's: a stop to entry only helps trades that were already up. Days below half: 194 engine, 192 (b), 193 (a). (NY PM: no WL05 book, so (a) and (b) are the same: +45.9k over 16 months, 1.3 acts a week; +3.5k over the last 8 weeks.)

RECOMMENDATION (path level): (b) with a WL05 fallback: the model on every NY book, and WL05 on NODE and OFI KEPT as the fallback that runs when the model cannot score (a missing live input, a missing model file, a crashed sidecar): that is the same as (a) in a failure and as (b) in normal running. Why: the model does what WL05 does on NODE and OFI with a fifth of the interventions (it leaves the runners that keep running alone: WL05 cuts them at entry, the model does not) and adds on the other books; it keeps the same four numbers; the cost of being wrong is limited to the gain (the stop is moved to entry, never loosened, so no new loss). The risk of (b) is that the exact engine disagrees: the exact check on the flag lists decides: if EX-GATE's exact cell shows the model on NODE / OFI worse than WL05, go back to (a). If the relay wants the smallest change for Sunday: (a), which is v161 plus the model on the other books (+40.6k over 16 months, +6.0k vs (b) on the last 8 weeks).

## ACTION MAP OF THE BUNDLE (bundle_wb_nyrun_v002), IN PROSE: (1) what output triggers what: each of the three members (Extra Trees, LightGBM, ridge) outputs, for the trade at this 5-second step, the expected gain in stops per lot of moving the working stop order to the ENTRY PRICE now; a member votes yes when its output is at or above its own threshold for the chosen dial (thresholds in manifest.json); two yes votes out of three = ACT. The only action is STOP TO ENTRY, only when the half has been sold (N10_half_done = 1), at most once per trade, executed at the next print; the stop never moves away from the price. (2) Dial and starting dial: LOW = the member thresholds at the top 5 percent of the training scores (about 1.6 acts a week on NY AM), MEDIUM = top 10 percent (about 3-4 acts a week; held-out 8 weeks +19.0k NY AM; rolling +122k at the 11 months), HIGH = top 20 percent (6-13 acts a week, gain a third lower). START AT MEDIUM on NY AM and NY PM. (3) What the cap floor underneath limits: nothing is added: the trade keeps its cap lots and its original stop until the model acts; stop-to-entry can only reduce what the trade can lose from that point to zero, so the worst-day and largest-loss numbers cannot get worse than the engine's. (4) FAILURE MODES: a feature NaN or missing live: the code feeds 0 (the training convention) and, if more than 3 of the 30 inputs are missing or the sidecar is down or a score is not finite, the DEFAULT ACTION IS NONE for the model (the working stop stays as the engine has it; with WL05 kept as the fallback on NODE and OFI the v161 rule still runs); a member that fails to load: the vote becomes 2 of the remaining 2 (both must agree) or none if fewer than 2 load; a decision after the live exit: ignored; the first-live-week check: acts per week on NY AM should be 2-6 at MEDIUM: more than 12 a week means an input is wrong (compare N1, N2, N4, N5, N10, N11 to the parity file); zero acts in a week with 5 or more trades reaching the half is also a flag. (5) NOT in the bundle: cut half, cut all, take the runner, M-SIZE (leads that lose or are inconsistent).
