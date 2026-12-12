# CANDIDATE: LONDON CUT-ALL, MLP, LIVE-COMPUTABLE INPUTS (EX-LON, v1, chain level, 12 Dec 2026)
LEAD WITH THE RESULT. Decision: London, before the half, at each 5-second step the MLP gives p = chance the perfect manager cuts within 60 s (EX-GATE v7_LO label set 1); when p is at or above the dial threshold the whole position is closed at the next print. Chain dollars (about 0.2-0.7 of exact; the earlier full-input version of this member was exact-checked by EX-GATE: +30.8k 2026, 15 worst days +31.0k, days below half 89 -> 81, only a 6-week window negative -3.1k). This candidate is the LIVE-COMPUTABLE refit (26 inputs: SMALL_FEATURE_BOOK_v4 base + N1, N2, N4, N5, N10, N11, F1-F6; no flow / pace / big-print / range inputs).
## Dial table (rolling unseen months Jan-Dec 2026, all London books; engine worst day -25,812, largest loss -9,899)
| dial (share of trades) | d_income 12 mo | months positive | acts / week | worst day | days below half (engine 89) | capture (median month) |
|---|---|---|---|---|---|---|
| LOW 5 % | +24.4k | 7 / 12 | 1.8 | -25,812 | 84 | +1.6 % |
| MEDIUM 10 % | +14.0k | 6 / 12 | 3.3 | -25,812 | 82 | +0.4 % |
| HIGH 20 % | +26.2k | 10 / 12 | 6.3 | -25,443 | 81 | +2.3 % |
## Held out (never in the fit): last 8 weeks (fit before 19 Oct) | last 6 weeks (fit before 26 Oct); gap 226,760 | 159,445
| dial | 8 weeks d_income (capture) | 6 weeks d_income (capture) | days below half 8w / 6w |
|---|---|---|---|
| LOW 5 % | -1.6k (-0.7 %) | +7.7k (+4.8 %) | 11 / 5 |
| MEDIUM 10 % | -5.8k (-2.6 %) | +10.8k (+6.8 %) | 10 / 5 |
| HIGH 20 % | +5.3k (+2.3 %) | +14.6k (+9.1 %) | 9 / 5 |
## By book (rolling, d_income | acts per week): LOW 5 %: LO-BOND +23.6k | 0.8, LO-CRUDE +4.4k | 2.7, kolnb09 -3.7k | 2.4; MEDIUM 10 %: LO-BOND +1.3k, LO-CRUDE +8.4k, kolnb09 +4.3k; HIGH 20 %: LO-BOND +5.8k | 3.9, LO-CRUDE +13.9k | 10.0, kolnb09 +6.5k | 6.5. Held out 8 weeks HIGH 20 %: LO-CRUDE +11.7k, LO-BOND -6.6k, kolnb09 +0.2k.
## Reading
- Positive over the 12 months at every dial, and positive on the last 6 weeks held out at every dial (+7.7k to +14.6k); the last 8 weeks is mixed (-5.8k to +5.3k): the 2-week difference is LO-BOND (negative in the 8-week window). HIGH 20 % is the most stable (10 of 12 months, positive on both held-out windows) at 6.3 acts a week; LOW 5 % has the fewest acts (1.8 a week) and +24.4k, mostly LO-BOND (+23.6k).
- Risk: worst day unchanged (-25.8k) and largest loss unchanged (-9.9k); days below half 89 -> 81-84. The exact-checked full-input member improved the 15 worst days by +31.0k: this refit has not been exact-replayed; flag list needed (ask EX-GATE).
- Proposed starting dial: MEDIUM/HIGH are the stable choices; LOW 5 % if the smallest footprint is wanted. TAG: LEAD (chain), full-input sibling CONFIRMED exact.
## Bundle (v007 form, NEW name): /mnt/l2/l2vast/_exlon_kofade/bundle_exlon_londoncut_mlp_v1/london_cutall/ : manifest.json (bands, thresholds, dials, dial_thresholds, dial_share, calibrated thresholds), model_mlp.json (MLP 32-16, imputation medians, isotonic calibration), test_vectors.csv (200 rows: features, z / p / c, ensemble, act_LOW / act_MEDIUM / act_HIGH, band); SHA256SUMS at the root: 4 files, 121,140 bytes, SHA-256 of SHA256SUMS 237419a712747b935bc571d3f7774067682adc6ed03d7f1f34f77aa10b4379fd. Dial thresholds on raw p: LOW 0.784, MEDIUM 0.711, HIGH 0.598 (act when p >= threshold; isotonic c is monotone, not used for the dial). Converter check: forward pass from the JSON reproduces the library to 5e-7 (z, c). Leak check PENDING (W-OPS).
## Inputs live-computable? All 26: the 13 base inputs are SMALL_FEATURE_BOOK_v4 (book = code 0/1/2); N1, N2, N4, N5, N10, N11 and F1-F6 have 12 London parity cases each in MODEL_TEAM_PARITY_EXLON_v2.csv (tape recomputed). 6 % of rows have a NaN input (missing 1-minute bar): imputed by the stored medians.
