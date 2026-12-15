# DAY_TREND_NYAM_EXGATE_v1 (EX-GATE, 21:24Z; a DAY-LEVEL read of the NY AM one-way day, and its use as an entry filter; research only; no profit tables)
## Plain answer
- ONE-WAY DAYS exist and are not rare: 92 of 615 NY days (15.0%; 38 up, 54 down) from 2024-06 to 2026-11-05. The first 10 / 20 / 30 minutes give a weak early read: on the 184 test days (from 2026-02-19; 22 one-way days) the model's top 10% of days (18 days) are one-way in the predicted direction 33% / 39% / 22% of the time at T = 10 / 20 / 30 minutes (6, 7 and 4 hits) against 12% of days that are one-way at all; catching 18-32% of the one-way days. That is about 2-3x the base rate, on 4-7 hits: small. The baseline (the 3-minute trail side at T on every day) is right on only 8-10% of days.
- AS AN ENTRY FILTER it does not do the job: entries AGAINST the predicted direction on the flagged days (3-5 per 100 of the entries after T at the top 10% of days; 8-9 at the top 20%) end at the full stop 20-29% of the time (non-fade books 22-42% on 17-63 entries), no better than the 3-minute rule's blocks (0.25-0.30 on 130-194 entries), and they catch only 3-10% of all full-stop entries after T (the rule 20-29%; the entry model at the rule's count 38-41% of non-fade). The entry model (pack pair, out-of-fold) at the SAME small count is far better on a (0.45-0.78). Cost: 2-10% of target trades flagged. So on this evidence the day read adds little to the entry model; it is a weak early read of the one-way day, not a strong filter. Not measured: a day read at T from more information (options, news), and intraday re-reads after T.
## Definition (stated once, from the data; the thresholds were fixed once before any evaluation and not tuned)
Session window 09:30-12:00 ET, per-second quote mid. M = mid(12:00) - mid(open). E = median over the previous 20 trading days (at least 10) of the 09:30-12:00 range (high - low); a day needs E. Direction d = sign(M). A day is ONE-WAY if all three hold: |M| >= 1.0 x E (the move is at least a typical whole session range); the retrace from the session's extreme in the direction of d, (extreme - |M|) / extreme, is <= 0.30; and the largest adverse move from the open is <= 0.25 x |M| (a clean fall or rise from the open with no deep pullback). Share: 15.0% of days.
## Read at T and entry filter
Features at T (T = 10 / 20 / 30 minutes after 09:30 ET, first-T-minute information only, signed toward the first-T-minute move): move / range / largest adverse move / Kendall tau (10-s) / speed / vol ratio vs the prior hour, gap to the prior RTH close, overnight range, prior-day range, distances to the prior-day high and low, the move in the hour before the open, NQ / ES / RTY z-scores of the first T minutes, signed flow, 3-minute trail side and distance at T (all in units of E). Not used: first-passage odds and an HMM regime (not built here). Model: logistic (C 0.1) + 5-seed small LightGBM, mean; trained on the days before 2026-02-19 (431 days, 70 one-way), tested after (184 days, 22 one-way, 11 up and 11 down): target = the day is one-way in the direction of the first-T-minute move (22 of 22 at T = 30; 19 of 22 at T = 10 and 20: 3 one-way days ran against the first move). Flagged days = the model's top 10% or 20% of the test days (by score, frozen on the test scores; 18 or 37 days). Filter flags = NY AM entries after T (to 12:00) on flagged days with side against the predicted direction. a = full-stop share of flagged, b = share of all full-stop entries (same set) caught, c = share of target trades flagged. 3-minute rule blocks and the entry model (the NY AM pack pair's month-fold out-of-fold scores: optimistic for it; non-fade books only) are shown on the same entries. Small samples: 18-37 flagged days, 17-90 filter flags; the figures are what they are.
## Tables (test days from 2026-02-19)
days: 615 with E; test days 184 (from 2026-02-19); one-way days 92 (15.0%), test one-way 22; up 11 down 11
## T = 10 minutes after the open (test days 184, one-way days 22, of them in the direction of the first-10-min move 19)
| row | days flagged | one-way days in the predicted direction | share of flagged | share of the 22 test one-way days caught |
|---|---|---|---|---|
| trail side at T on every day (baseline) | 184 | 18 | 0.098 | 0.818 |
| model, top 10% of days | 18 | 6 | 0.333 | 0.273 |
| model, top 20% of days | 37 | 8 | 0.216 | 0.364 |
**Entry filter, T = 10, model days = top 10% (18 days), all NY AM books: entries after T on test days n = 1055, full stops 290, target trades 496**
| row | flags | per 100 | a: full-stop share of flagged | b: share of all full stops caught | c: target trades flagged |
|---|---|---|---|---|---|
| day filter: entries AGAINST the predicted direction on the flagged days | 36 | 3.4 | 0.250 | 0.031 | 0.034 |
| 3-minute rule blocks | 194 | 18.4 | 0.304 | 0.203 | 0.188 |

**Entry filter, T = 10, model days = top 10% (18 days), non-fade NY AM books: entries after T on test days n = 704, full stops 205, target trades 369**
| row | flags | per 100 | a: full-stop share of flagged | b: share of all full stops caught | c: target trades flagged |
|---|---|---|---|---|---|
| day filter: entries AGAINST the predicted direction on the flagged days | 23 | 3.3 | 0.304 | 0.034 | 0.033 |
| 3-minute rule blocks | 184 | 26.1 | 0.304 | 0.273 | 0.244 |
| entry model (pack pair, out-of-fold), same count as the day filter | 23 | 3.3 | 0.783 | 0.088 | 0.000 |
| entry model, same count as the rule | 184 | 26.1 | 0.451 | 0.405 | 0.173 |

**Entry filter, T = 10, model days = top 20% (37 days), all NY AM books: entries after T on test days n = 1055, full stops 290, target trades 496**
| row | flags | per 100 | a: full-stop share of flagged | b: share of all full stops caught | c: target trades flagged |
|---|---|---|---|---|---|
| day filter: entries AGAINST the predicted direction on the flagged days | 90 | 8.5 | 0.200 | 0.062 | 0.093 |
| 3-minute rule blocks | 194 | 18.4 | 0.304 | 0.203 | 0.188 |

**Entry filter, T = 10, model days = top 20% (37 days), non-fade NY AM books: entries after T on test days n = 704, full stops 205, target trades 369**
| row | flags | per 100 | a: full-stop share of flagged | b: share of all full stops caught | c: target trades flagged |
|---|---|---|---|---|---|
| day filter: entries AGAINST the predicted direction on the flagged days | 63 | 8.9 | 0.222 | 0.068 | 0.098 |
| 3-minute rule blocks | 184 | 26.1 | 0.304 | 0.273 | 0.244 |
| entry model (pack pair, out-of-fold), same count as the day filter | 63 | 8.9 | 0.635 | 0.195 | 0.011 |
| entry model, same count as the rule | 184 | 26.1 | 0.451 | 0.405 | 0.173 |

## T = 20 minutes after the open (test days 184, one-way days 22, of them in the direction of the first-20-min move 19)
| row | days flagged | one-way days in the predicted direction | share of flagged | share of the 22 test one-way days caught |
|---|---|---|---|---|
| trail side at T on every day (baseline) | 184 | 19 | 0.103 | 0.864 |
| model, top 10% of days | 18 | 7 | 0.389 | 0.318 |
| model, top 20% of days | 37 | 12 | 0.324 | 0.545 |
**Entry filter, T = 20, model days = top 10% (18 days), all NY AM books: entries after T on test days n = 850, full stops 201, target trades 408**
| row | flags | per 100 | a: full-stop share of flagged | b: share of all full stops caught | c: target trades flagged |
|---|---|---|---|---|---|
| day filter: entries AGAINST the predicted direction on the flagged days | 28 | 3.3 | 0.286 | 0.040 | 0.022 |
| 3-minute rule blocks | 158 | 18.6 | 0.278 | 0.219 | 0.196 |

**Entry filter, T = 20, model days = top 10% (18 days), non-fade NY AM books: entries after T on test days n = 570, full stops 149, target trades 306**
| row | flags | per 100 | a: full-stop share of flagged | b: share of all full stops caught | c: target trades flagged |
|---|---|---|---|---|---|
| day filter: entries AGAINST the predicted direction on the flagged days | 17 | 3.0 | 0.412 | 0.047 | 0.020 |
| 3-minute rule blocks | 151 | 26.5 | 0.285 | 0.289 | 0.252 |
| entry model (pack pair, out-of-fold), same count as the day filter | 17 | 3.0 | 0.706 | 0.081 | 0.000 |
| entry model, same count as the rule | 151 | 26.5 | 0.391 | 0.396 | 0.199 |

**Entry filter, T = 20, model days = top 20% (37 days), all NY AM books: entries after T on test days n = 850, full stops 201, target trades 408**
| row | flags | per 100 | a: full-stop share of flagged | b: share of all full stops caught | c: target trades flagged |
|---|---|---|---|---|---|
| day filter: entries AGAINST the predicted direction on the flagged days | 73 | 8.6 | 0.233 | 0.085 | 0.088 |
| 3-minute rule blocks | 158 | 18.6 | 0.278 | 0.219 | 0.196 |

**Entry filter, T = 20, model days = top 20% (37 days), non-fade NY AM books: entries after T on test days n = 570, full stops 149, target trades 306**
| row | flags | per 100 | a: full-stop share of flagged | b: share of all full stops caught | c: target trades flagged |
|---|---|---|---|---|---|
| day filter: entries AGAINST the predicted direction on the flagged days | 53 | 9.3 | 0.283 | 0.101 | 0.098 |
| 3-minute rule blocks | 151 | 26.5 | 0.285 | 0.289 | 0.252 |
| entry model (pack pair, out-of-fold), same count as the day filter | 53 | 9.3 | 0.547 | 0.195 | 0.016 |
| entry model, same count as the rule | 151 | 26.5 | 0.391 | 0.396 | 0.199 |

## T = 30 minutes after the open (test days 184, one-way days 22, of them in the direction of the first-30-min move 22)
| row | days flagged | one-way days in the predicted direction | share of flagged | share of the 22 test one-way days caught |
|---|---|---|---|---|
| trail side at T on every day (baseline) | 184 | 15 | 0.082 | 0.682 |
| model, top 10% of days | 18 | 4 | 0.222 | 0.182 |
| model, top 20% of days | 37 | 9 | 0.243 | 0.409 |
**Entry filter, T = 30, model days = top 10% (18 days), all NY AM books: entries after T on test days n = 714, full stops 162, target trades 333**
| row | flags | per 100 | a: full-stop share of flagged | b: share of all full stops caught | c: target trades flagged |
|---|---|---|---|---|---|
| day filter: entries AGAINST the predicted direction on the flagged days | 32 | 4.5 | 0.281 | 0.056 | 0.033 |
| 3-minute rule blocks | 137 | 19.2 | 0.248 | 0.210 | 0.210 |

**Entry filter, T = 30, model days = top 10% (18 days), non-fade NY AM books: entries after T on test days n = 475, full stops 120, target trades 254**
| row | flags | per 100 | a: full-stop share of flagged | b: share of all full stops caught | c: target trades flagged |
|---|---|---|---|---|---|
| day filter: entries AGAINST the predicted direction on the flagged days | 19 | 4.0 | 0.421 | 0.067 | 0.024 |
| 3-minute rule blocks | 130 | 27.4 | 0.254 | 0.275 | 0.264 |
| entry model (pack pair, out-of-fold), same count as the day filter | 19 | 4.0 | 0.474 | 0.075 | 0.000 |
| entry model, same count as the rule | 130 | 27.4 | 0.354 | 0.383 | 0.232 |

**Entry filter, T = 30, model days = top 20% (37 days), all NY AM books: entries after T on test days n = 714, full stops 162, target trades 333**
| row | flags | per 100 | a: full-stop share of flagged | b: share of all full stops caught | c: target trades flagged |
|---|---|---|---|---|---|
| day filter: entries AGAINST the predicted direction on the flagged days | 60 | 8.4 | 0.217 | 0.080 | 0.084 |
| 3-minute rule blocks | 137 | 19.2 | 0.248 | 0.210 | 0.210 |

**Entry filter, T = 30, model days = top 20% (37 days), non-fade NY AM books: entries after T on test days n = 475, full stops 120, target trades 254**
| row | flags | per 100 | a: full-stop share of flagged | b: share of all full stops caught | c: target trades flagged |
|---|---|---|---|---|---|
| day filter: entries AGAINST the predicted direction on the flagged days | 40 | 8.4 | 0.275 | 0.092 | 0.083 |
| 3-minute rule blocks | 130 | 27.4 | 0.254 | 0.275 | 0.264 |
| entry model (pack pair, out-of-fold), same count as the day filter | 40 | 8.4 | 0.450 | 0.150 | 0.020 |
| entry model, same count as the rule | 130 | 27.4 | 0.354 | 0.383 | 0.232 |
