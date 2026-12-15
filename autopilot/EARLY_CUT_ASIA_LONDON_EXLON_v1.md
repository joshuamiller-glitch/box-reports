# EARLY_CUT_ASIA_LONDON_EXLON_v1 (EX-LON; relay order 1740Z; one check, no profit tables; research only)
## Short answer
- ASIA: refitting the live early-cut members with recent trades weighted more (half-life 90 / 60 days, or the last six months only) does NOT beat the live set. A TIME-TO-EVENT member (probability that the stop is hit within 300 s, same inputs, trees + linear) DOES, on both split tests: more right AND earlier. Post-October (test from 2026-11-01): right 0.920 against the live set's 0.815 (shrunk k = 25: 0.880 against 0.810), median fire second 251 against 457, 8.4 % of full-stop trades cut before the stop within 5 minutes against 3.9 %. Last six months (test from 2026-07-01): right 0.876 against 0.766 (shrunk 0.858 against 0.759), median fire 292 s against 1,101 s, 9.1 % against 2.3 % of stops cut within 5 minutes.
- LONDON: the time-to-event member is earlier (median fire 535 s against 1,954 s; 19 % of full-stop trades cut before the stop against 8 %) and about as right (0.549 against 0.553; half-life form 0.587), so "earlier and as right" holds on the last-six-months split; the post-October London split has only 60 test trades and 8 to 9 fires (no read). London right shares are about 0.55 in every variant: nothing near 0.80.
- STILL SMALL: even the best Asia member cuts only about 9 % of full-stop trades within 5 minutes (the stop is hit within 5 minutes on 12 per 100 trades since July and 27 per 100 since November in my test rows); the cut is earlier and more right, not yet a fix for the five-minute stops.

## Design (one check; the live early-cut label; unseen trades)
Session rows, folds and labels are the live V1 cut3 set's: per-second inputs secin_{AS,LO} (35 inputs), decision rows and label ybest (the best moment to cut a third) from oof_{AS,LO}_cut3_v1b.parquet. RIGHT = EX-GATE's cut_right (the trade ends at or below the cut price, exit counted; cut_right_cost beside it in the data). ACT RATE FIXED: line shifted per variant so the first-fire rate per trade on the test trades is 0.158 (the V1 LOW dial of the cut3 set), K = 5 consecutive seconds, S = 2 of 2 members (trees, logistic), once per trade; state-only baseline = open result x progress x age table. Walk-forward, not mod-5 folds: SPLIT 1 trains on nights before 2026-06-15 and tests from 2026-07-01 (last six months); SPLIT 2 trains before 2026-10-20 (recent weighting half-life 60 days; last-six-months-only variant = nights from 2026-04-20) and tests from 2026-11-01 (the post-October regime). Fits use a random 1 in 4 of the training rows (explicit), LightGBM 150 x 63 leaves and logistic C 0.05, NaN filled 0.0 for the linear member. Variants: live_oof = the live set's own out-of-fold scores on the test rows (mod-5 folds that include later months in training: an optimistic reference for the live set); A fixed; B half-life; C last six months only; H = stop within 300 s (V2_FAMILY_LABELS stop_300) trees + logistic, fixed and half-life. Shrunk right = (right x fires + p0 x 25) / (fires + 25), p0 = the fixed refit's pooled right.

## ASIA, split 1: test from 2026-07-01 (1817 test trades; train before 2026-06-15)
| variant | fires (per 100 trades) | right | shrunk right (k = 25) | median fire second | full-stop trades cut BEFORE the stop: total | by minute 1 | 2 | 5 | 10 |
|---|---|---|---|---|---|---|---|---|---|
| live_oof | 235 (12.9) | 0.766 | 0.759 | 1101 | 11.2 % | 0.4 % | 0.9 % | 2.3 % | 5.0 % |
| A_fixed | 241 (13.3) | 0.697 | 0.697 | 1087 | 9.1 % | 0.0 % | 0.0 % | 1.0 % | 3.4 % |
| B_halflife90d | 235 (12.9) | 0.749 | 0.744 | 1114 | 10.4 % | 0.0 % | 0.2 % | 1.6 % | 4.1 % |
| C_last6m_only | 229 (12.6) | 0.755 | 0.750 | 1080 | 10.5 % | 0.1 % | 0.2 % | 1.0 % | 3.5 % |
| H_stop300_fixed | 218 (12.0) | 0.876 | 0.858 | 292 | 16.4 % | 2.4 % | 4.7 % | 9.1 % | 12.2 % |
| H_stop300_halflife90d | 221 (12.2) | 0.869 | 0.851 | 323 | 16.0 % | 2.7 % | 4.5 % | 8.3 % | 11.7 % |
| state_only | 292 (16.1) | 0.781 | 0.774 | 148 | 18.0 % | 4.9 % | 8.8 % | 17.0 % | 17.3 % |

## ASIA, split 2: test from 2026-11-01 (465 test trades; train before 2026-10-20)
| variant | fires (per 100 trades) | right | shrunk right (k = 25) | median fire second | full-stop trades cut BEFORE the stop: total | by minute 1 | 2 | 5 | 10 |
|---|---|---|---|---|---|---|---|---|---|
| live_oof | 54 (11.6) | 0.815 | 0.810 | 457 | 10.1 % | 0.0 % | 0.3 % | 3.9 % | 6.8 % |
| A_fixed | 55 (11.8) | 0.800 | 0.800 | 408 | 11.0 % | 0.0 % | 0.3 % | 2.6 % | 7.5 % |
| B_halflife90d | 51 (11.0) | 0.804 | 0.803 | 521 | 11.4 % | 0.6 % | 0.6 % | 2.3 % | 6.5 % |
| C_last6m_only | 54 (11.6) | 0.833 | 0.823 | 462 | 12.7 % | 0.3 % | 1.3 % | 3.6 % | 8.1 % |
| H_stop300_fixed | 50 (10.8) | 0.920 | 0.880 | 251 | 14.0 % | 2.6 % | 3.6 % | 8.4 % | 12.0 % |
| H_stop300_halflife90d | 49 (10.5) | 0.918 | 0.878 | 196 | 13.6 % | 3.2 % | 4.9 % | 9.7 % | 10.7 % |
| state_only | 3 (0.6) | 0.667 | 0.786 | 117 | 0.6 % | 0.3 % | 0.6 % | 0.6 % | 0.6 % |

## LONDON, split 1: test from 2026-07-01 (608 test trades; train before 2026-06-15)
| variant | fires (per 100 trades) | right | shrunk right (k = 25) | median fire second | full-stop trades cut BEFORE the stop: total | by minute 1 | 2 | 5 | 10 |
|---|---|---|---|---|---|---|---|---|---|
| live_oof | 94 (15.5) | 0.553 | 0.543 | 1954 | 8.2 % | 0.0 % | 0.0 % | 0.0 % | 0.0 % |
| A_fixed | 91 (15.0) | 0.505 | 0.505 | 1988 | 4.3 % | 0.0 % | 0.0 % | 0.0 % | 0.0 % |
| B_halflife90d | 90 (14.8) | 0.522 | 0.519 | 1912 | 5.4 % | 0.0 % | 0.0 % | 0.0 % | 0.8 % |
| C_last6m_only | 90 (14.8) | 0.544 | 0.536 | 2226 | 5.1 % | 0.0 % | 0.0 % | 0.0 % | 0.4 % |
| H_stop300_fixed | 91 (15.0) | 0.549 | 0.540 | 535 | 19.5 % | 5.8 % | 8.2 % | 10.1 % | 13.2 % |
| H_stop300_halflife90d | 92 (15.1) | 0.587 | 0.570 | 495 | 19.8 % | 5.8 % | 7.4 % | 10.1 % | 14.0 % |
| state_only | 63 (10.4) | 0.222 | 0.303 | 503 | 17.5 % | 0.8 % | 1.9 % | 5.8 % | 8.9 % |

## LONDON, split 2: test from 2026-11-01 (60 test trades; train before 2026-10-20)
| variant | fires (per 100 trades) | right | shrunk right (k = 25) | median fire second | full-stop trades cut BEFORE the stop: total | by minute 1 | 2 | 5 | 10 |
|---|---|---|---|---|---|---|---|---|---|
| live_oof | 9 (15.0) | 0.778 | 0.574 | 327 | 20.0 % | 0.0 % | 5.7 % | 5.7 % | 11.4 % |
| A_fixed | 8 (13.3) | 0.500 | 0.500 | 334 | 11.4 % | 0.0 % | 0.0 % | 2.9 % | 5.7 % |
| B_halflife90d | 8 (13.3) | 0.625 | 0.530 | 941 | 14.3 % | 0.0 % | 0.0 % | 0.0 % | 5.7 % |
| C_last6m_only | 9 (15.0) | 0.556 | 0.515 | 350 | 17.1 % | 2.9 % | 2.9 % | 5.7 % | 11.4 % |
| H_stop300_fixed | 8 (13.3) | 0.875 | 0.591 | 605 | 17.1 % | 2.9 % | 2.9 % | 5.7 % | 8.6 % |
| H_stop300_halflife90d | 8 (13.3) | 0.875 | 0.591 | 652 | 17.1 % | 0.0 % | 0.0 % | 5.7 % | 5.7 % |
| state_only | 8 (13.3) | 0.250 | 0.439 | 407 | 8.6 % | 0.0 % | 0.0 % | 0.0 % | 2.9 % |

## Which Asia books drive it (EX-GATE's finding: KO-FIB and AS-FADE)
Five-minute stops per 100 trades of the book in my test rows: split 1 (from July): KO-FIB 19.8, AS-RSI 20.0, AS-FADE 14.6, AS-PNF 12.2, KO-V3B16 6.2, KO-RVWB 2.0; split 2 (from November): KO-FIB 43.4, AS-RSI 39.4, AS-PNF 33.3, AS-FADE 31.2, KO-V3B16 21.4, KO-RVWB 4.4. Cuts before the stop inside 5 minutes (split 1 / split 2): live set KO-FIB 17 / 5, AS-FADE 2 / 3, AS-PNF 5 / 2; time-to-event member (fixed) KO-FIB 52 / 12, AS-FADE 30 / 10, AS-PNF 10 / 3; state-only table KO-FIB 74, AS-FADE 66 in split 1. The gain is in KO-FIB and AS-FADE.

## Caveats
- Test windows are walk-forward on the same history the lines and labels were designed on; split 2 is small (465 Asia trades, about 50 fires per variant; London 60 trades). The shrunk number is the one to quote. One check, no profit tables.
- The live set's reference (live_oof) is mod-5 out-of-fold: later months were in its training, so it is if anything favoured against the walk-forward refits.
- Data: /mnt/l2/l2vast/_work_exlon/EARLYCUT_{AS,LO}_cut3_{s1,s2}.json and the fire-time files EARLYCUT_{AS,LO}_cut3_{s1,s2}_<variant>.parquet (book, entry_ns, fire_second, t_wall, exit_word, exit_second, cut_right); code early_cut.py.
