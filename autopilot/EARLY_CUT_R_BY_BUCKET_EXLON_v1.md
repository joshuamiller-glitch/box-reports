# R of the early cut computed from the bare path, per time bucket and session (EX-LON v1, research only)

**Definition (my assumption, not the live cut's stored exit R, which does not exist in my data):** the cut sells HALF the position at the open result at the fire second (opR) and the other half is held to the bare trade's exit (bare_R, EX-GATE V2B table). R gained by cutting, per fire = 0.5 x (opR at the fire - bare_R); holding everything = 0 by construction. Positive = the cut paid. No costs, no slippage, no fill price effects, one sale at the fire second. Shares: "positive" = share of fires with delta > 0. 95 % interval = bootstrap of the fires (2,000 draws). "R per 100 trades" = sum of the deltas / trades of the window x 100. Every row carries "fires asked / fires with both opR and bare_R defined". Windows: Asia since 2026-07-01 (final-fit replay of the shipped h300s at the LOW vote lines: the live rate), London / NY AM / NY PM since 2026-06-10 (stored out-of-fold live sets at their LOW lines; NY from EX-NYPM's caches; the NY V1 LOW dial is the tightest line).

**Plain answer.** The early cut is R-neutral to slightly negative in every session: Asia -0.005 R per fire (interval -0.054 to +0.052; -0.22 R per 100 trades), London -0.033 (-0.082 to +0.010; -0.28 per 100), NY AM -0.048 (-0.121 to +0.017; -0.40 per 100), NY PM -0.072 (-0.152 to +0.003; -1.35 per 100). Intervals include 0 for all but the single buckets noted below, so the honest reading is "no gain in R from the cut", not "a loss". The right shares (0.52 to 0.80) and the share of fires where the cut paid (0.52 to 0.80) do not translate into R: the cut pays on many fires by a little and loses on the others by more, and on average the trades the cut leaves are about as bad as the cut price: at the fire the open R is -0.29 on average (Asia) and the trades end at -0.28 on average.

| session | bucket | asked / defined | mean R gained per fire | 95 % interval | share of fires positive | R per 100 trades | mean open R at the fire | mean final bare R |
|---|---|---|---|---|---|---|---|---|
| Asia LOW (h300s, final-fit replay) | 0-30 s | 321 / 247 | -0.033 | -0.143 to +0.068 | 0.72 | -0.445 | -0.179 | -0.113 |
| Asia LOW (h300s, final-fit replay) | 30-60 s | 77 / 62 | +0.026 | -0.147 to +0.173 | 0.69 | +0.090 | -0.200 | -0.253 |
| Asia LOW (h300s, final-fit replay) | 60-300 s | 265 / 209 | +0.038 | -0.074 to +0.194 | 0.68 | +0.438 | -0.229 | -0.305 |
| Asia LOW (h300s, final-fit replay) | later | 339 / 281 | -0.020 | -0.081 to +0.039 | 0.70 | -0.302 | -0.453 | -0.414 |
| Asia LOW (h300s, final-fit replay) | all | 1002 / 799 | -0.005 | -0.054 to +0.052 | 0.70 | -0.218 | -0.290 | -0.280 |
| London v1b (stored out-of-fold) | 0-30 s | 0 / 0 | - | - to - | - | +0.000 | - | - |
| London v1b (stored out-of-fold) | 30-60 s | 0 / 0 | - | - to - | - | +0.000 | - | - |
| London v1b (stored out-of-fold) | 60-300 s | 0 / 0 | - | - to - | - | +0.000 | - | - |
| London v1b (stored out-of-fold) | later | 63 / 62 | -0.033 | -0.082 to +0.012 | 0.52 | -0.282 | -0.309 | -0.244 |
| London v1b (stored out-of-fold) | all | 63 / 62 | -0.033 | -0.079 to +0.010 | 0.52 | -0.282 | -0.309 | -0.244 |
| NY AM LOW (live_p, out-of-fold) | 0-30 s | 27 / 18 | -0.031 | -0.184 to +0.119 | 0.67 | -0.030 | -0.485 | -0.423 |
| NY AM LOW (live_p, out-of-fold) | 30-60 s | 37 / 23 | +0.121 | 0.022 to +0.194 | 0.91 | +0.149 | -0.598 | -0.841 |
| NY AM LOW (live_p, out-of-fold) | 60-300 s | 124 / 80 | -0.117 | -0.250 to -0.011 | 0.75 | -0.500 | -0.707 | -0.473 |
| NY AM LOW (live_p, out-of-fold) | later | 76 / 35 | -0.009 | -0.104 to +0.068 | 0.89 | -0.017 | -0.841 | -0.823 |
| NY AM LOW (live_p, out-of-fold) | all | 264 / 156 | -0.048 | -0.121 to +0.017 | 0.79 | -0.398 | -0.695 | -0.600 |
| NY PM LOW (live_p, out-of-fold) | 0-30 s | 41 / 40 | -0.075 | -0.221 to +0.084 | 0.53 | -0.452 | -0.190 | -0.039 |
| NY PM LOW (live_p, out-of-fold) | 30-60 s | 14 / 13 | +0.000 | -0.249 to +0.236 | 0.69 | +0.001 | -0.369 | -0.370 |
| NY PM LOW (live_p, out-of-fold) | 60-300 s | 46 / 36 | -0.048 | -0.192 to +0.087 | 0.69 | -0.260 | -0.519 | -0.423 |
| NY PM LOW (live_p, out-of-fold) | later | 48 / 36 | -0.119 | -0.256 to -0.001 | 0.75 | -0.642 | -0.745 | -0.507 |
| NY PM LOW (live_p, out-of-fold) | all | 149 / 125 | -0.072 | -0.152 to +0.003 | 0.66 | -1.354 | -0.463 | -0.319 |

Exceptions with an interval away from zero: NY AM 30-60 s +0.121 (+0.022 to +0.194, 23 fires) and 60-300 s -0.117 (-0.250 to -0.011, 80 fires); NY PM later -0.119 (-0.256 to -0.001, 36 fires): a few buckets out of 20, as chance gives.

Not done / limits: (a) the live cut sells a half at the live fill and the rest runs under the live management, which my bare path does not include; its own exit R is not stored. (b) The Asia rows use the final-fit replay (in-sample for 82 % of the trades); the other three are out-of-fold. (c) London has no fires before 300 s. (d) The graded cut (MEDIUM / HIGH sells more) is not computed.

Files: /mnt/l2/l2vast/_work_exlon/EARLY_CUT_R_BY_BUCKET.csv; script cutR.py.
