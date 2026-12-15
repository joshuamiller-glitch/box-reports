# Asia early-cut (stop-300 member) retrained with momentum / first-passage inputs: EX-LON v1

Question: does adding EX-GATE's momentum (G2,G3,G4,G6) and first-passage (fp_, r1_, r2_, r3_) inputs to the Asia stop-300 member (trees + logistic) beat the current member? Same two walk-forward splits, same matched act rate (first fire per trade 0.158), K=5, right = cut_right. Rule: replace only if better on both splits.

| Variant | s1 right | s1 fires/100 | s1 median s | s2 right | s2 fires/100 | s2 median s |
|---|---|---|---|---|---|---|
| live set | 0.766 | 12.9 | 1101 | 0.815 | 11.6 | 457 |
| current stop-300 (fixed) | 0.876 | 12.0 | 292 | 0.920 | 10.8 | 251 |
| + momentum (fixed) | 0.854 | 13.2 | 366 | 0.878 | 10.5 | 187 |
| + first-passage (fixed) | 0.862 | 12.3 | 321 | 0.922 | 11.0 | 297 |
| + both (fixed) | 0.877 | 12.1 | 343 | 0.878 | 10.5 | 191 |
| + both (half-life) | 0.850 | 12.9 | 369 | 0.957 | 10.1 | 66 |
| + first-passage (half-life) | 0.838 | 12.9 | 386 | 0.938 | 10.3 | 60 |

Test trades: s1 1,817, s2 465 (s2 has 47-51 fires per variant, so differences of a few points are within noise).

Verdict: no replacement. Nothing beats the current member on both splits: on s1 the best new variant (0.877) equals it (0.876); on s2 only the half-life variants gain, with median fire seconds of 60-66 that need explaining before they can be trusted, and they lose on s1. Variants tried: 8 plus state-only reference. Mirror pack AS_cut3_h300s stays as built.
Files: serverC /mnt/l2/l2vast/_work_exlon/EARLYCUTMF_AS_cut3_{s1,s2}.json

## v2: checks on the half-life variants (lead request 2026-12-15)

Status: the half-life variants are NOT a result. Checks below.

1. Leak check (code read, early_cut_mf.py): the half-life weight is w0 * 2^(-(TEST_START - night)/HL_DAYS), so it depends only on the trade's date and the split's test start (not on exit, exit second or any later date). Training rows are nights before the split's train end (2026-10-20 for s2; test from 2026-11-01), the label is stop_300 on training trades only, and the extra features are forward-filled within a trade from earlier seconds. No exit-derived weight or feature, no date after the fire. No leak found.
2. Fire-second distribution and book mix (test trades; s2 / s1):

| Variant | split | fires | fire s p10 / p25 / p50 / p75 / p90 | fires <= 12 s | KO-FIB share | AS-FADE share | right | overlap with base-fixed fires | fires in trades later reaching target |
|---|---|---|---|---|---|---|---|---|---|
| live set | s2 | 54 | 193 / 265 / 457 / 1144 / 2169 | 0% | 0.28 | 0.30 | 0.815 | 0.44 | 4% |
| current member (base fixed) | s2 | 50 | 45 / 123 / 251 / 433 / 794 | 4% | 0.44 | 0.38 | 0.920 | 1.00 | 2% |
| base half-life | s2 | 49 | 17 / 71 / 196 / 343 / 844 | 6% | 0.45 | 0.39 | 0.918 | 0.73 | 2% |
| first-passage half-life | s2 | 48 | 11 / 30 / 60 / 232 / 502 | 15% | 0.42 | 0.42 | 0.938 | 0.58 | 0% |
| momentum + first-passage half-life | s2 | 47 | 13 / 31 / 66 / 180 / 573 | 11% | 0.45 | 0.32 | 0.957 | 0.60 | 0% |
| first-passage half-life | s1 | 235 | 50 / 198 / 386 / 860 / 2559 | 1% | 0.41 | 0.27 | 0.838 | 0.67 | 3% |
| momentum + first-passage half-life | s1 | 234 | 45 / 183 / 369 / 838 / 1892 | 3% | 0.38 | 0.30 | 0.850 | 0.64 | 2% |
| current member (base fixed) | s1 | 218 | 44 / 116 / 292 / 667 / 1439 | 3% | 0.47 | 0.30 | 0.876 | 1.00 | 1% |

3. Overlap: only 58-60% of the s2 half-life fires are on trades the current member also cuts (the rest are different trades, mostly cut earlier); 64-67% on s1.
4. Trades later reaching the target: 0-3% of fires for every variant, the same as the current member and the live set, so the earlier fires are not cutting winners.

Reading: the book mix is the same as the current member (KO-FIB 0.42-0.45), so the half-life variants are not just reading the book name. The early-fire shift appears only on s2 (median 60-66 s, 11-15% of fires within 12 s); on s1 the same variants fire at a median 369-386 s, a year-agnostic shift of the recent window, right 0.84-0.85 (below the current member). With 47-51 fires, 0.957 vs 0.920 is 2 trades. Not reproduced on both splits: no replacement, and not a lead. I did not run a first-fire-at-earliest-allowed-second check beyond the share of fires <= 12 s above.
