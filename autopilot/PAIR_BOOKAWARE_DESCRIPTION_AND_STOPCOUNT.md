# BOOK-AWARE PAIR VARIANT (DESCRIPTION ONLY, NOT A RECOMMENDATION) AND STOP-COUNT HIT RATES (EX-LON, 12 Dec 2026; chain numbers on capped lots; exact needs EX-GATE)

## (1) WHAT A BOOK-AWARE VARIANT WOULD NEED. The pair drops by clock: any cluster signal inside 60 minutes after a counted stop at count >= 3. Variant definitions that can be checked exactly: V-A = a dropped signal of book KO-FIB with plan lots >= 9 (live lots after cap and clip) is NOT dropped but taken at half size (round half up, min 1); V-B = same for AS-PNF >= 9 lots; V-C = both. Everything else unchanged (counted stop = stop order at >= 0.9 R; pause 60 min; half after the third stop). Chain change = +0.5 x the dropped trade result (winners retained at half, losers retained at half), sign only:
| variant | window | trades un-dropped | their full result $ | chain change in pair value $ |
|---|---|---|---|---|
| V-A KO-FIB >=9 lots | 32 weeks | 37 | -105611 | -52805 |
| V-A KO-FIB >=9 lots | last 13 weeks | 26 | -98422 | -49211 |
| V-B AS-PNF >=9 lots | 32 weeks | 23 | +24501 | +12251 |
| V-B AS-PNF >=9 lots | last 13 weeks | 12 | +29694 | +14847 |
| V-C both | 32 weeks | 60 | -81109 | -40555 |
| V-C both | last 13 weeks | 38 | -68728 | -34364 |
Reading: the sign of V is the sign of the dropped KO-FIB / AS-PNF results, which is NOT known at the third stop (stop count, third-stop time and stopped lots do not predict it). A variant picked by looking at these nights is fitted to them; it needs a held-out test (EX-GATE: 69 nights; hold out the last 9 weeks).

## (2) STOP COUNT ON THE 69 EXACT NIGHTS (counted stops at the end of the night from the engine tape lists, by session key; exact deltas EX-GATE). Armed nights only, hit rate = share of armed nights where the exact pair delta is negative
| counted stops in the night | armed nights | cost money | hit rate | mean exact delta | total exact delta |
|---|---|---|---|---|---|
| 3 | 8 | 4 | 50% | -2876 | -23005 |
| 4 | 8 | 3 | 38% | -1589 | -12715 |
| 5 to 6 | 6 | 1 | 17% | +5254 | +31521 |
| 7 or more | 5 | 0 | 0% | +12064 | +60320 |
| 4 or fewer | 16 | 7 | 44% | -2232 | -35720 |
| 5 or more | 11 | 1 | 9% | +8349 | +91841 |
CAVEAT: the count is the whole night final count (known only at the end), not the count at the moment of the first drop; the number of stops at the time of the third stop is by definition 3 for every armed night, so the final count says only that a night with many stops is a bad night for the clusters and the pause then saves money (the more it keeps losing, the more dropped losers). It is NOT a live predictor.
## (3) EXACT RESULT (EX-GATE, EXGATE_PV_variants_rows_v1.csv; income delta vs plain PAIR60; dropped signal taken at half instead; live lots >= 8 KO-FIB, >= 6 AS-PNF in his cap-10k cell)
| variant | last 13 weeks | 32 weeks | 32 weeks without the last 9 weeks | whole history (Jul 2024 - Dec 2026) |
|---|---|---|---|---|
| V-A8 KO-FIB >= 8 lots | -29.2k | -52.3k | -18.1k | -28.7k |
| V-B6 AS-PNF >= 6 lots | +9.1k | +11.2k | +1.8k | -12.6k |
| V-C86 both | -20.1k | -41.1k | -16.3k | -41.3k |
The >= 9 versions (PVA, PVB, PVC) un-drop only 9 KO-FIB and 6 AS-PNF signals (rows in the file). CHAIN vs EXACT: signs match on all three (chain V-A -52.8k, V-B +12.3k, V-C -40.6k over 32 weeks; exact -52.3k, +11.2k, -41.1k: same size here). The KO-FIB exemption loses in every window, including the held-out 32 weeks without the last 9 (-18.1k) and the whole history (-28.7k); the AS-PNF gain is in the last 9 weeks only (whole history -12.6k): a recent-regime effect, not a rule. Description only, no recommendation.
