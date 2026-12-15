# ASIA_ENTRY_NAN_COST_EXGATE_v1 (EX-GATE; cost of feeding NaN to the SHIPPED Asia pack v1r, per input group; research only)
MEASURED: the shipped pack members (trees + logistic + isotonic, no retraining) scored on the 5,691 Asia entries of the training table with one group set to NaN (trees: missing handling; logistic: stored median impute), versus real values; flags counted at the pack's two frozen dial lines; right share = share of flagged entries that are full stops (lab_full_stop). "6m" = entries from 2026-06-14.
NOT MEASURED / CAVEAT: the shipped members were fitted on these same entries, so the figures are IN-SAMPLE (right shares are higher than the out-of-fold ones in the pack page); only the CHANGE between rows is the information. Out-of-fold NaN cost: unknown (members fitted per fold are not shipped). Single groups only plus all-at-once; no pairs.
| scenario | flags/100 6m d1 | right 6m d1 | flags/100 all d1 | right all d1 | flags/100 6m d2 | right 6m d2 | right all d2 | corr with real | flags changed d1 (of 5,691) |
|---|---|---|---|---|---|---|---|---|---|
| real values | 10.0 | 0.834 | 7.4 | 0.818 | 8.3 | 0.842 | 0.846 | 1.000 | 0 |
| book depth all (bk_imb1/5/10, spread, pull) NaN | 12.0 | 0.803 | 8.7 | 0.782 | 9.5 | 0.841 | 0.814 | 0.990 | 74 |
| book beyond level 1 (bk_imb5/10, bk_pull5) NaN | 11.4 | 0.812 | 8.5 | 0.790 | 9.3 | 0.836 | 0.814 | 0.992 | 62 |
| sweep counts NaN | 8.1 | 0.855 | 5.9 | 0.843 | 6.5 | 0.883 | 0.882 | 0.987 | 86 |
| ES / RTY / NQ z-scores NaN | 9.9 | 0.832 | 7.3 | 0.807 | 8.2 | 0.840 | 0.845 | 0.998 | 18 |
| rg_ratioU/B NaN | 10.1 | 0.795 | 7.4 | 0.799 | 8.4 | 0.844 | 0.842 | 0.990 | 52 |
| lv_d_rth_hi/lo NaN | 10.0 | 0.834 | 7.4 | 0.818 | 8.3 | 0.842 | 0.846 | 1.000 | 0 |
| DS_* NaN | 10.0 | 0.834 | 7.5 | 0.803 | 8.1 | 0.838 | 0.836 | 0.989 | 70 |
| ALL the above NaN | 10.7 | 0.799 | 7.9 | 0.772 | 8.3 | 0.842 | 0.823 | 0.975 | 106 |
Reading: lv_d_rth_hi/lo cost nothing (always NaN in Asia). ES/RTY z-scores cost almost nothing (18 flags changed). The range ratios, depth, and DS_* groups each move 50-75 of 5,691 flags and lower the right share by about 0.01-0.04 at dial 1; sweep counts NaN lowers the flag rate (8.1 vs 10.0 per 100) while raising right share, so the line would need re-reading. Everything NaN: flag rate roughly stable (10.7 vs 10.0 per 100, 6m), right share 0.799 vs 0.834 at dial 1 (in-sample). The firing floor (>=5 per 100) holds in every row. Tonight the cheapest to leave NaN: lv_d_rth, ES/RTY z, then rg_ratio; most costly to leave: depth and DS_*. Dial lines were not re-fitted for any NaN row.
CSV: ASIA_ENTRY_NAN_COST_EXGATE_v1.csv
