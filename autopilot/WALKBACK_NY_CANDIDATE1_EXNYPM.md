# SHIP CANDIDATE 1: NY RUNNER STOP-TO-ENTRY TEAM, FIRST FULL CANDIDATE (EX-NYPM, 12 Dec 2026; research only; path / label simulation on EXGATE LS1 labels at Sunday cap lots, NOT exact; the relay codes, Josh installs)
BUNDLE: /mnt/l2/l2vast/_bundles/bundle_wb_nyrun_v001 (14 files, 5,474,745 bytes, SHA-256 of SHA256SUMS a55a4bfc24761edcdb6f88708cebb6736fb74866fbe3e1486ee0db5a32ba6ef6; BUNDLE_ID.txt inside); targets NYAM_run_stop_entry and NYPM_run_stop_entry, layout as bundle_v007_small (manifest.json, model files, test_vectors.csv with 1,000 rows, SHA256SUMS). Output form: regression, identity link, no calibration, unit stops per lot (as in WALKBACK_QUANTILE_OUTPUT_FORM_EXNYPM.md; tree JSON for ET and LightGBM, linear JSON for the ridge member). Parity of my numpy evaluator against the fitted models on the 1,000 vectors: max abs difference ET 2e-16, LightGBM 0, ridge 1e-7 (float32 inputs).
TEAM (three DIFFERENT families, vote 2 of 3, chosen on the months up to July and confirmed on August-December out of selection): Extra Trees (60 trees, depth at most 10), LightGBM (120 trees, the one boosted member), ridge regression; trained on the 30 inputs TEAM_NYPM_V1 + PRINTS, recency weights with a 6-month half-life (HL6, the history-test winner, WALKBACK_NY_HISTORY_TEST_EXNYPM_v2.md), post-half decision rows only, refit on ALL data 2024-07-01..2026-12-07 (NY AM 182,670 rows; NY PM 310,721 rows).
ACTION: after the half only (N10_half_done = 1): move the working stop order to the ENTRY PRICE at the first 5-second step where at least 2 of 3 members are at or above their own threshold; executes at the next print; at most once per trade; the stop never loosens; the cap underneath is unchanged. It is the safest action on the relay list (1: stop to entry on a runner): the trade cannot lose more than it would have with its stop.

## NY AM: HELD-OUT LAST 8 WEEKS (19 Oct - 7 Dec 2026; fit WITHOUT them, HL6; dial thresholds from the training scores only)
ENGINE over these 8 weeks: income 25,258 (path basis), worst day -16,252, largest loss -9,599, days below half 20 of the 34-35 days, +50 to full stop 0; perfect gap 680,490.
| dial | policy | acts | acts per week | capture | gain vs engine | worst day | largest loss | days below half | +50 to full stop |
|---|---|---|---|---|---|---|---|---|---|
| HIGH | avg | 55 | 6.88 | +0.0186 | +12,629 | -16,252 | -9,599 | 19 | 0 |
| HIGH | et | 56 | 7.00 | +0.0180 | +12,279 | -16,152 | -9,599 | 19 | 0 |
| HIGH | lg | 61 | 7.62 | +0.0277 | +18,833 | -16,252 | -9,599 | 19 | 0 |
| HIGH | rg | 62 | 7.75 | +0.0119 | +8,089 | -16,282 | -9,599 | 20 | 0 |
| HIGH | vote2of3 | 48 | 6.00 | +0.0179 | +12,179 | -16,252 | -9,599 | 19 | 0 |
| LOW | avg | 15 | 1.88 | +0.0217 | +14,760 | -16,252 | -9,599 | 20 | 0 |
| LOW | et | 13 | 1.62 | +0.0203 | +13,785 | -16,252 | -9,599 | 20 | 0 |
| LOW | lg | 9 | 1.12 | +0.0214 | +14,540 | -16,252 | -9,599 | 20 | 0 |
| LOW | rg | 20 | 2.50 | +0.0232 | +15,784 | -16,252 | -9,599 | 20 | 0 |
| LOW | vote2of3 | 13 | 1.62 | +0.0203 | +13,785 | -16,252 | -9,599 | 20 | 0 |
| MEDIUM | avg | 25 | 3.12 | +0.0267 | +18,153 | -16,252 | -9,599 | 19 | 0 |
| MEDIUM | et | 25 | 3.12 | +0.0234 | +15,919 | -16,252 | -9,599 | 19 | 0 |
| MEDIUM | lg | 18 | 2.25 | +0.0263 | +17,924 | -16,252 | -9,599 | 19 | 0 |
| MEDIUM | rg | 30 | 3.75 | +0.0220 | +14,963 | -16,252 | -9,599 | 19 | 0 |
| MEDIUM | vote2of3 | 22 | 2.75 | +0.0279 | +19,003 | -16,252 | -9,599 | 19 | 0 |

## NY PM: HELD-OUT LAST 8 WEEKS (19 Oct - 7 Dec 2026; fit WITHOUT them, HL6; dial thresholds from the training scores only)
ENGINE over these 8 weeks: income 88,251 (path basis), worst day -7,769, largest loss -9,519, days below half 13 of the 34-35 days, +50 to full stop 0; perfect gap 311,137.
| dial | policy | acts | acts per week | capture | gain vs engine | worst day | largest loss | days below half | +50 to full stop |
|---|---|---|---|---|---|---|---|---|---|
| HIGH | avg | 30 | 3.75 | +0.0089 | +2,755 | -7,769 | -9,519 | 13 | 0 |
| HIGH | et | 22 | 2.75 | +0.0103 | +3,195 | -7,769 | -9,519 | 12 | 0 |
| HIGH | lg | 31 | 3.88 | +0.0114 | +3,547 | -7,769 | -9,519 | 12 | 0 |
| HIGH | rg | 47 | 5.88 | +0.0011 | +354 | -7,769 | -9,519 | 13 | 0 |
| HIGH | vote2of3 | 20 | 2.50 | +0.0072 | +2,246 | -7,769 | -9,519 | 12 | 0 |
| LOW | avg | 0 | 0.00 | +0.0000 | +0 | -7,769 | -9,519 | 13 | 0 |
| LOW | et | 1 | 0.12 | +0.0035 | +1,080 | -7,769 | -9,519 | 13 | 0 |
| LOW | lg | 4 | 0.50 | +0.0111 | +3,460 | -7,769 | -9,519 | 13 | 0 |
| LOW | rg | 0 | 0.00 | +0.0000 | +0 | -7,769 | -9,519 | 13 | 0 |
| LOW | vote2of3 | 1 | 0.12 | +0.0035 | +1,080 | -7,769 | -9,519 | 13 | 0 |
| MEDIUM | avg | 6 | 0.75 | +0.0070 | +2,166 | -7,769 | -9,519 | 13 | 0 |
| MEDIUM | et | 4 | 0.50 | +0.0072 | +2,240 | -7,769 | -9,519 | 13 | 0 |
| MEDIUM | lg | 9 | 1.12 | +0.0189 | +5,881 | -7,769 | -9,519 | 12 | 0 |
| MEDIUM | rg | 3 | 0.38 | -0.0006 | -194 | -7,769 | -9,519 | 13 | 0 |
| MEDIUM | vote2of3 | 3 | 0.38 | +0.0072 | +2,240 | -7,769 | -9,519 | 13 | 0 |

## ROLLING 11 UNSEEN MONTHS (Feb-Dec 2026, expanding fit, the same team without the HL6 weights; team_search): NY AM vote 2 of 3 ET + LGBM + LOGIT: MEDIUM +122.3k, 142 acts (3.2 per week), 10 of 11 months positive, +54.1k on the 5 months out of selection; HIGH +83.8k, 554 acts (12.6 per week); NY PM MEDIUM +25.4k, 34 acts (0.8 per week), 8 of 11 months positive; HIGH +30.8k, 242 acts (5.5 per week).

## ACTION MAP AND STARTING DIAL (safest first): (1) STOP TO ENTRY ON A RUNNER = this bundle: start at MEDIUM on NY AM (about 3 acts a week, the held-out 8 weeks +19.0k, capture +0.028, the four numbers unchanged: worst day -16.3k = the engine's, largest loss -9.6k, days below half 19 against 20, +50 to full stop 0 against 0); HIGH adds acts (6 a week) and loses 7k of the gain (+12.2k), LOW is +13.8k on 1.6 acts a week. NY PM: ship at MEDIUM but expect almost nothing (0.4 acts a week, +2.2k over 8 weeks): the team is nearly inert there; HIGH (2.5 acts a week, +2.2k) does not add. (2) CUT HALF BEFORE THE HALF, (3) TAKE THE RUNNER, (4) CUT ALL: NOT in this bundle: they lose money on the rolling months (cuts) or read inconsistently (take the runner, NY AM +3.9k to +14.1k, NY PM negative); no dial recommended.

## OVERLAP WITH WL05 (v161: WL05 on NODE and OFI): with WL05 on, the stop is already at the entry price after the half on NODE and OFI, so the team's action there is a no-op: it ADDS on the OTHER NY AM books (BOLL, konmc01, konma04, EMA; the rolling split gives +26.6k at MEDIUM over 10 unseen months, BOLL +17.8k) and nothing on NODE / OFI. The alternative "model INSTEAD of WL05 on NODE / OFI" read +71.5k vs +57.9k over 10 months in the path replay (+13.5k better) but needs an exact check (requested from EX-GATE): NOT recommended for Sunday. The exact engine agrees on the books where blanket stop-to-entry loses (EMA -14.0k, NK2 -20.8k, konma04 -17.2k history, BOLL +10.6k): the team picks the few trades on those books where it pays, never the blanket rule.

## LIVE NOTES: (a) inputs: the 30 TEAM_NYPM_V1 + PRINTS inputs must be computed on the fill-print rule (parity file MODEL_TEAM_PARITY_EXNYPM.csv, 70 NY decisions, matches to 1e-9); N3 dist_to_stop is the engine's working stop state. (b) The training rows are the per-second label grid (last print of each second): the live inputs differ by 0.03-0.05 stops (grid-vs-live noise, a flag, not a leak). (c) The thresholds are in manifest.json per member per dial; if a feature is missing, use 0. (d) Weekly retrain: see the paragraph in WALKBACK_NY_HISTORY_TEST_EXNYPM_v1.md (HL6, add the new week each Sunday, refuse the new bundle if the last 8 weeks at MEDIUM turn negative).

## EXACT-ENGINE CORRECTION (EX-GATE, EXGATE_NYOPT_*_v1.csv, posted 20:5xZ; supersedes the path recommendation above) 
The exact engine orders the NY AM options (a) +40.2k > (b) +25.8k > WL05 on every book -4.3k (Jul 2025 - Dec 2026, vs the K10 base; last 8 weeks (a) +5.1k, (b) -4.7k), NOT (b) > (a) as my path replay did. By book (exact, history): WL05 beats the model's flags on NODE (+35.0k vs +23.3k; last 8 weeks +13.1k vs +0.1k) and OFI (+21.1k vs +18.5k); on the other books the flags lose less than blanket WL05 (FIB -12.2k vs -18.1k, NK2 -4.3k vs -16.8k, EMA -3.9k vs -14.0k, konma04 -1.3k vs -13.4k, konmc01 -1.0k vs -8.7k) but only BOLL is positive (+6.7k, against +10.6k for WL05); worst day and largest loss unchanged (-9.8k). NY PM: the flags +12.5k against WL05 +27.9k (DELTA +0.4k vs +12.9k). ARITHMETIC: WL05 on NODE+OFI alone is +56.1k (35.0 + 21.1) in the exact engine; (a) = +40.2k means the model's flags on the OTHER books net about -16k (BOLL +6.7k, the rest -22.7k). So the exact result is: THE MODEL DOES NOT ADD TO WL05 AS CODED IN v161 (WL05 on NODE + OFI) and is worse than it on NODE and OFI; ship candidate 1 as built (value-regression team on every book) is NOT supported by the exact engine. NEW RECOMMENDATION: keep v161 as it is (WL05 on NODE and OFI only); do not ship the runner model on the other books or on NODE / OFI. WHY THE PATH SIMULATION WAS WRONG: it was right on the always-on WL05 replay (NODE 1.01, OFI 1.24 of the exact weekly delta) but over-stated the model's per-trade flags about three-fold (NODE flags path +82.7k vs exact +23.3k): the model was trained on, and selected by, the path-simulated gain of a stop-to-entry at each step (the target is the path's own outcome), so it learned the simulator's optimism (a runner that 'returns to entry' in the 1-second path may not stop out at entry in the engine because the engine's later locks, trails and next-print fills differ); a target built from exact per-step outcomes (EX-GATE exact cells at flagged steps) would be needed to train it honestly.
