# Asia early cut, fast fires at LOW (AS_cut3_h300s): first read, v2 (EX-LON, research only)

**v2 replaces v1 (v1 restored to its posted text, sha fba154201803).** Two corrections to v1, marked CORRECTION below: (1) the trades with no 3-minute trail reading are NOT mostly first entries after a reopen (only 17 % of 794 are within 30 minutes of the open; it is the lab's trail warm-up); (2) the pack's missing value is 0.0 for both members (manifest), so the missing-input test was redone with 0.0 (same result to within 0.005; 14 inputs raise the odds, 13 lower them, 8 unchanged). The count "32 inputs" in v1 should read 35.


**Plain answers.** (1) On the training rows the LOW dial in the first 60 seconds is NOT a coin: right share 0.72 (final-fit replay) / 0.73 (out-of-fold) on 304 / 271 fires, 0.78 / 0.79 when the trade is WITH the 3-minute trail (118 / 113 fires, all with a defined right), 0.60 AGAINST (20 fires), 0.69 when the trail reading is missing. Against a random second (0.54) and a coin (0.5) that is clearly better. Tonight's 4 fires, 0 right, is a result that the training rows give about 0.2 % of the time (0.22 to the power 4), so the live pack is NOT behaving like the replay: check the live inputs first (below). (2) The replay fires early more often than the out-of-fold set: LOW fires within 30 s on 17.7 per 100 trades (out-of-fold 11.8) and within 60 s on 21.9 (14.9); about 1 trade in 6 within 30 s, not 1 in 10. (3) Two thirds of the first-60-s fires (260 of 398 asked) are on trades whose 3-minute trail reading is missing at the fill (CORRECTION: the lab's trail warm-up is missing: it needs a long gap-free mid history; I checked the entry times: only 17 % of such trades are within 30 minutes of the open, so it is NOT a reopen effect; correction in ASIA_CUT_LIVE_INPUT_LOG_SPEC_EXLON_v1.md); their right share is 0.69 and 36 % of those fires have no defined right. (4) A missing input does not generally push the odds up: of the 35 inputs, 16 raise the odds when missing, 16 lower them and 3 leave them unchanged; the up-movers are small (+0.015 committee odds for a missing ES return, up to +0.066 for N3_dstopR which is never missing). (5) A minimum of 60 seconds before the dial may fire costs little (LOW 55.1 to 50.6 per 100 trades since 07-01, right 0.704 to 0.718) but does not by itself explain or cure 4-for-4 wrong.

Scope: Asia, dial LOW (and MEDIUM / HIGH below), plain vote at the frozen lines_vote.json, K = 5, first fire per trade, final-fit replay on every second of every Asia trade since 2026-07-01 (alive seconds only) and the stored out-of-fold scores on the same trades; denominator = ALL Asia trades since 07-01 (1,817). Right = EX-GATE cut_right (exit counted); every row carries "fires asked / fires with a defined right". WITH / AGAINST = the trade side against the trail side at the fill (ENTRY_TRAIL4_READINGS_ASIA_v2); "unknown" = trail reading missing at the fill. Fast / slow = 3-minute ATR relative (atr3_rel) at or above / below its median over all trades; unknown if missing. "Last six months first": the table is since 2026-07-01 (5.3 months); the last 60 days rows are in the floor table.

## a. LOW by seconds since the fill (since 2026-07-01)

| seconds since fill | final-fit: asked / defined | per 100 trades | right | out-of-fold: asked / defined | per 100 | right |
|---|---|---|---|---|---|---|
| 0-30 s | 321 / 242 | 17.7 | 0.727 | 214 / 214 | 11.8 | 0.738 |
| 30-60 s | 77 / 62 | 4.2 | 0.694 | 57 / 57 | 3.1 | 0.702 |
| 60-300 s | 265 / 209 | 14.6 | 0.679 | 186 / 186 | 10.2 | 0.731 |
| later | 339 / 281 | 18.7 | 0.705 | 240 / 240 | 13.2 | 0.729 |
| 0-60 s (both) | 398 / 304 | 21.9 | 0.720 | 271 / 271 | 14.9 | 0.731 |

### LOW, first 60 s and 60-300 s, by 3-min trail

| bucket | 3-min trail | final-fit asked / defined | per 100 | right | out-of-fold asked / defined | per 100 | right |
|---|---|---|---|---|---|---|---|
| 0-60 s (both) | WITH | 118 / 118 | 6.5 | 0.780 | 113 / 113 | 6.2 | 0.788 |
| 0-60 s (both) | AGAINST | 20 / 20 | 1.1 | 0.600 | 18 / 18 | 1.0 | 0.667 |
| 0-60 s (both) | unknown | 260 / 166 | 14.3 | 0.693 | 140 / 140 | 7.7 | 0.693 |
| 60-300 s | WITH | 104 / 104 | 5.7 | 0.692 | 92 / 92 | 5.1 | 0.728 |
| 60-300 s | AGAINST | 12 / 12 | 0.7 | 0.583 | 10 / 10 | 0.6 | 0.700 |
| 60-300 s | unknown | 149 / 93 | 8.2 | 0.677 | 84 / 84 | 4.6 | 0.738 |

### LOW, first 60 s and 60-300 s, by 15-min trail

| bucket | 15-min trail | final-fit asked / defined | per 100 | right | out-of-fold asked / defined | per 100 | right |
|---|---|---|---|---|---|---|---|
| 0-60 s (both) | WITH | 81 / 81 | 4.5 | 0.765 | 79 / 79 | 4.3 | 0.772 |
| 0-60 s (both) | AGAINST | 54 / 54 | 3.0 | 0.778 | 49 / 49 | 2.7 | 0.816 |
| 0-60 s (both) | unknown | 263 / 169 | 14.5 | 0.680 | 143 / 143 | 7.9 | 0.678 |
| 60-300 s | WITH | 66 / 66 | 3.6 | 0.682 | 59 / 59 | 3.2 | 0.729 |
| 60-300 s | AGAINST | 42 / 42 | 2.3 | 0.738 | 38 / 38 | 2.1 | 0.763 |
| 60-300 s | unknown | 157 / 101 | 8.6 | 0.653 | 89 / 89 | 4.9 | 0.719 |

### LOW, first 60 s and 60-300 s, by volatility

| bucket | volatility | final-fit asked / defined | per 100 | right | out-of-fold asked / defined | per 100 | right |
|---|---|---|---|---|---|---|---|
| 0-60 s (both) | fast | 124 / 124 | 6.8 | 0.750 | 117 / 117 | 6.4 | 0.778 |
| 0-60 s (both) | slow | 14 / 14 | 0.8 | 0.786 | 14 / 14 | 0.8 | 0.714 |
| 0-60 s (both) | unknown | 260 / 166 | 14.3 | 0.693 | 140 / 140 | 7.7 | 0.693 |
| 60-300 s | fast | 89 / 89 | 4.9 | 0.674 | 78 / 78 | 4.3 | 0.718 |
| 60-300 s | slow | 27 / 27 | 1.5 | 0.704 | 24 / 24 | 1.3 | 0.750 |
| 60-300 s | unknown | 149 / 93 | 8.2 | 0.677 | 84 / 84 | 4.6 | 0.738 |

### MEDIUM and HIGH (final-fit replay), by seconds since fill

| dial | 0-30 s asked / defined, right | 30-60 s | 60-300 s | later |
|---|---|---|---|---|
| MEDIUM | 84 / 58, 0.828 (4.6 per 100) | 45 / 31, 0.839 (2.5 per 100) | 148 / 107, 0.832 (8.1 per 100) | 244 / 205, 0.878 (13.4 per 100) |
| HIGH | 27 / 21, 0.857 (1.5 per 100) | 23 / 19, 0.842 (1.3 per 100) | 81 / 53, 0.925 (4.5 per 100) | 118 / 96, 0.990 (6.5 per 100) |

## Minimum seconds since the fill before the dial may fire (final-fit replay; the trade may then fire later)

| dial | floor | since 07-01: asked / defined | per 100 | right | last 60 days: per 100 | right | median first-fire s (since 07-01) |
|---|---|---|---|---|---|---|---|
| LOW | 0 s | 1002 / 794 | 55.1 | 0.704 | 62.9 | 0.697 | 128 |
| LOW | 30 s | 960 / 762 | 52.8 | 0.711 | 58.8 | 0.708 | 158 |
| LOW | 60 s | 919 / 731 | 50.6 | 0.718 | 55.9 | 0.714 | 189 |
| LOW | 120 s | 856 / 683 | 47.1 | 0.720 | 50.2 | 0.728 | 272 |
| LOW | 300 s | 692 / 560 | 38.1 | 0.734 | 37.5 | 0.754 | 442 |
| MEDIUM | 0 s | 521 / 401 | 28.7 | 0.855 | 33.4 | 0.857 | 274 |
| MEDIUM | 30 s | 500 / 387 | 27.5 | 0.860 | 31.3 | 0.867 | 290 |
| MEDIUM | 60 s | 478 / 372 | 26.3 | 0.863 | 29.3 | 0.859 | 320 |
| MEDIUM | 120 s | 438 / 344 | 24.1 | 0.866 | 25.7 | 0.865 | 376 |
| MEDIUM | 300 s | 343 / 277 | 18.9 | 0.874 | 18.3 | 0.870 | 586 |
| HIGH | 0 s | 249 / 189 | 13.7 | 0.942 | 19.5 | 0.971 | 283 |
| HIGH | 30 s | 238 / 181 | 13.1 | 0.950 | 18.2 | 0.979 | 298 |
| HIGH | 60 s | 220 / 168 | 12.1 | 0.958 | 16.9 | 0.978 | 316 |
| HIGH | 120 s | 196 / 150 | 10.8 | 0.967 | 14.8 | 0.975 | 371 |
| HIGH | 300 s | 140 / 112 | 7.7 | 0.991 | 9.6 | 1.000 | 578 |

## b. Missing inputs

Inputs that are NaN by design in the first seconds in the TRAINING rows (share of seconds, 0-30 s / 30-60 s / 60-300 s): F5_j65 0.17 / 0.16 / 0.15; F3_rty5 0.12 / 0.11 / 0.09; F4_ym5 0.12 / 0.10 / 0.09; F1_es5 0.07 / 0.06 / 0.04; F6_esnq5 0.07 / 0.06 / 0.04; F2_es2 0.05 / 0.04 / 0.02. All other pack inputs (the path inputs N1..N12, chg10R, flow300, ...) are never NaN in the training rows, even in the first seconds (they are filled). So the pack has seen NaN only for the cross-market inputs F1-F6; a live NaN in any other input is outside its training experience.
CORRECTION (missing value): what the pack does: the manifest sets the missing value to 0.0 for both members (the shipped pack feeds 0.0, not NaN, to the trees and to the logistic member; the logistic member reads it as raw zero before the standardisation, not the mean). I ran the test both ways (NaN to the trees, 0.0 to the trees): the results are the same to within 0.005. Effect of setting ONE input to NaN on the 398 LOW fires in the first 60 s (since 07-01), mean change of the odds after the isotonic calibration:

| input | NaN share in these fires | trees odds | anchor odds | committee odds | fires still above both lines |
|---|---|---|---|---|---|
| N3_dstopR | 0.00 | +0.025 | +0.126 | +0.066 | 0.99 |
| age_s | 0.00 | +0.032 | +0.000 | +0.021 | 1.00 |
| F1_es5 | 0.17 | +0.010 | +0.020 | +0.015 | 0.96 |
| F2_es2 | 0.12 | +0.017 | +0.007 | +0.015 | 0.98 |
| et_min_cont | 0.00 | -0.003 | +0.034 | +0.013 | 0.98 |
| opT | 0.00 | +0.010 | +0.011 | +0.011 | 0.98 |
| bookc | 0.00 | -0.033 | -0.046 | -0.043 | 0.67 |
| wR | 0.00 | -0.009 | -0.093 | -0.051 | 0.49 |
| T_over_R | 0.00 | -0.052 | -0.123 | -0.100 | 0.27 |
| N8_pace30 | 0.00 | -0.049 | -0.143 | -0.110 | 0.15 |
| N12_rng60R | 0.00 | -0.179 | -0.109 | -0.168 | 0.12 |

With the 0.0 fill the shipped pack uses: 14 of the 35 inputs raise the committee odds by more than 0.001 when missing, 13 lower them, 8 change them by less than 0.001 (the NaN version: 16 up, 16 down, 3 unchanged). The largest rise is N3_dstopR (+0.066, never missing live), then age_s (+0.021), F3_rty5 (+0.014), F1_es5 (+0.011) (these are missing in 12 to 18 % of these fires already in training). The ones that matter live in the first minute are the cross-market returns (F1-F6): a missing return moves the committee odds by about +0.015, small against the odds at the fire (0.13 to 0.21) and the line (0.122): it can tip a fire that is just above the line, but it does not create fires by itself (96 to 98 % of the fires stay above the lines). Tonight's two fires with one missing input: I cannot tell which input was missing; a missing cross-market input explains at most +0.015.

## What the relay can decide tonight (my reading, research only)

- The training rows do not say that early LOW fires on with-trend trades are bad (0.78 right, 118 fires); they say the fire rate in the first 60 s is high on trades without a trail reading (first entries after the open). The 4-for-4 wrong live therefore points at the LIVE INPUTS or at the session-start trades, not at the early-time bucket itself. Replay tonight's six fills through the Python twin on the raw events (the live fires with the calculator inputs) and compare the committee odds at the fire with the live odds (0.21, 0.13, 0.15, 0.17).
- A minimum 60 s before LOW may fire costs 4.6 trades per 100 and raises the right share by 0.014; a minimum of 300 s costs 17 per 100 and raises it by 0.03: small effects, so it is a choice for caution, not a measured cure.
- Not yet done: (c) the retrain with the four trail readings and seconds since fill, lines per time bucket, and the pseudo-forward test; (d) the same table for NY AM, NY PM and London.

Files: /mnt/l2/l2vast/_work_exlon/FAST_FIRES_AS_h300s_v2.csv, FAST_FIRES_NAN_TEST.csv, FAST_FIRES_NAN_SHARE_BY_SECONDS.csv, FAST_FIRES_FLOOR_TEST.csv; scripts fast_fires.py, floor_test.py.
