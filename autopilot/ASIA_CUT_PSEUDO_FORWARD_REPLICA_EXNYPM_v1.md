# ASIA_CUT_PSEUDO_FORWARD_REPLICA_EXNYPM_v1: independent replication of EX-LON's Asia stop-300 pseudo-forward (EX-NYPM, 15 Dec 2026; research only; counts and shares)

Target (EARLY_CUT_PSEUDO_FORWARD_ASIA_LONDON_EXLON_v1): Asia stop-300 head trained before 2026-11-05, read on the 465 trades of 2026-11-05..12-09: right 0.920 (50 fires, 10.8 per 100), live set 0.815 (54 fires), random second 0.535.
My code (/mnt/l2/l2vast/_exnypm_box1/asia_pseudo_forward.py, serverC copy asia_pf_full.py): per-second inputs = the 35 numeric columns of EX-LON's secin tables (without the stored V_* model outputs and labels), label = fail300 (stop within 300 s) from the same tables; training = every 25th second of the trades with entry night before 2026-11-05 (full history 2024-07 on: 6,425 trades, 1.01 M rows); head = mean of 5-seed LightGBM (200 trees, 16 leaves) and a standardised logistic (C 0.1); live set = the committee rebuilt from the stored out-of-fold members of the h300s pack (calibrated, logit stack of stacking.json); fire = K = 5 consecutive seconds, once per trade, cutoff found by bisection so the first-fire rate equals the stated rate on the 465 test trades; random second = 3 seeds; right = cut proxy: the trade's final result in R <= its open result at the fire second (EX-LON's cut_right is not on box 1; the proxy reproduces his live row: 0.808-0.820 vs 0.815, random 0.567-0.575 vs 0.535). Shrunk k = 25 toward the random-second right.

| operating point | row | fires (per 100) | right | shrunk k 25 | median fire second | target trades touched | full stops cut | December fires / right |
|---|---|---|---|---|---|---|---|---|
| 10.8 per 100 (EX-LON's actual) | live set (rebuilt committee) | 50 (10.8) | 0.820 | 0.736 | 207 | 1 | 42 | 12 / 0.917 |
| 10.8 per 100 | stop-300 head, full history | 50 (10.8) | 0.840 | 0.749 | 170 | 1 | 40 | 7 / 0.857 |
| 10.8 per 100 | random second (3 seeds) | 50 (10.8) | 0.567 | 0.567 | 523 | 7.0 | 32.7 | 16 / 0.599 |
| 15.8 per 100 (the set first-fire rate) | live set | 73 (15.7) | 0.808 | 0.749 | 211 | 1 | 64 | 18 / 0.944 |
| 15.8 per 100 | stop-300 head, full history | 73 (15.7) | 0.795 | 0.739 | 170 | 1 | 56 | 12 / 0.833 |
| 15.8 per 100 | random second | 73 (15.7) | 0.575 | 0.575 | 484 | 9.7 | 47.0 | 23 / 0.633 |
| 15.8 per 100 (first pass, 2026 training only: 3,107 trades) | stop-300 head | 73 | 0.795 | 0.725 | 177 | 1 | 57 | 13 / 0.846 |

## Match / differences
- MATCHED: the live set (0.82 vs 0.815), the random second (0.57 vs 0.535), the ordering head and live far above random, the head firing earlier than the live set (median 170 vs 207-211 s; EX-LON: 266 vs 457 s), 40-42 of 50 fires at full stops, one target trade touched.
- NOT REPLICATED: the head's right share. I get 0.840 at 50 fires (42 of 50) against EX-LON's 0.920 (46 of 50) and 0.795 at the 15.8 rate (58 of 73) where the live set reads 0.808: the head is at the live set's level, +0.02 at best, not +0.105. The gap is 4 fires of 50 (1.6 standard errors of one share at n = 50): it is not excluded by sampling noise, but it is not a replication either. Possible reasons: his members use inputs beyond the 35 secin columns (momentum, robust speed, first-passage inputs of EX-GATE), his stop-300 head is a different tree / logistic set and not my LightGBM / logistic, my right is a proxy of cut_right.
- Verdict: the Asia pseudo-forward is a POSITIVE but small-sample result for the head vs random second (0.84-0.92 vs 0.57), and an equality with the live set in my replication (0.84 vs 0.82 at 10.8 per 100; 0.795 vs 0.808 at 15.8): the claim 'the head beats the live set out of time by 0.10' is not supported by this independent build. Sample: 465 trades, 50-73 fires, December only 7-18 fires.
