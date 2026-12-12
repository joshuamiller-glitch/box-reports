# CAUSAL RUNNER-TIGHTEN GATE (EX-LON, 12 Dec 2026): the gate uses ONLY what is known at the FIRST ROW AFTER THE HALF (no look-ahead), a fixed threshold set on training legs, W-OPS price_tight pricing (observed exit, fee 4.84, a tick), chain level, runner lots as in the label files; Asia + London; label = tighten-to-entry beats holding on that leg

## A. LEAVE-ONE-WEEK-OUT (weights from the other 31 weeks, top 20% of the training legs' own scores as the threshold): flagged 623 of 3108 legs; gain over the live runner +35989 (Asia -4761, London +15369); weeks positive 19 of 32; by book: AS-FADE +2620 (n 101); AS-PNF -4942 (n 119); KO-NK2 +0 (n 1); KO-RVWB -2439 (n 102); LO-CRUDE +8648 (n 11); NP-DELTA -2915 (n 29); NP-DOW -3019 (n 12); NY-BOLL +13159 (n 46); NY-EMA +0 (n 1); NY-NODE +7732 (n 55); NY-OFI +9843 (n 85); kolnb09 +6721 (n 51); konma04 +581 (n 10); ALL-LEGS mechanical tighten +119141

## B. FIXED WEIGHTS, TRAINED ON THE 20 WEEKS BEFORE 14 SEP 2026 AND APPLIED FORWARD TO THE 12 RECENT WEEKS (no refit): flagged 245 of 1278 legs; gain over the live runner +61998 (Asia +29362, London +13914); weeks positive 9 of 12; by book: AS-FADE +812 (n 27); AS-PNF +11480 (n 59); KO-NK2 -820 (n 13); KO-RVWB +17070 (n 34); LO-BOND +1791 (n 5); LO-CRUDE +10562 (n 1); NP-DELTA -6693 (n 11); NP-DOW +0 (n 1); NY-BOLL +8221 (n 19); NY-EMA +0 (n 1); NY-NODE +7824 (n 17); NY-OFI +9615 (n 39); kolnb09 +1561 (n 17); konma04 +575 (n 1); ALL-LEGS mechanical tighten +172128

## C. THE LIVE RECIPE MODEL (fit on all 32 weeks): features, mean, scale, coefficient (standardized features), intercept, threshold
| feature | mean | scale | coefficient |
|---|---|---|---|
| exc_over_stop | 0.4126 | 0.3286 | -0.0680 |
| run_max_over_stop | 0.4287 | 0.3287 | -0.0295 |
| pullback_over_stop | 0.0161 | 0.0333 | +0.3790 |
| progress_to_target | 0.5024 | 0.1331 | -1.0265 |
| delta_30s_pts | 11.9781 | 10.3698 | -0.0825 |
| delta_60s_pts | 13.2615 | 12.4891 | +0.0729 |
| first_push_max_pts | 26.7842 | 12.4368 | -0.1340 |
| pullback_after_first_push_pts | 1.0591 | 1.9777 | -0.6101 |
| seconds_since_run_max | 4.0193 | 56.4629 | -0.0448 |
| partial_second | 916.6963 | 1697.1698 | -0.1486 |
| stop_pts | 73.6406 | 27.4119 | +0.1123 |
| target_pts | 51.3240 | 22.7736 | -0.4059 |
| b_AS-FADE | 0.1097 | 0.3125 | +0.3017 |
| b_AS-PNF | 0.0550 | 0.2280 | +0.3223 |
| b_AS-RSI | 0.0286 | 0.1668 | -0.6465 |
| b_KO-FADE | 0.0132 | 0.1141 | -0.2920 |
| b_KO-FIB | 0.0264 | 0.1603 | -0.3901 |
| b_KO-NK2 | 0.0293 | 0.1686 | -0.0151 |
| b_KO-NPA04 | 0.0293 | 0.1686 | -0.8949 |
| b_KO-RVWB | 0.0766 | 0.2659 | +0.3761 |
| b_KO-V3B16 | 0.0167 | 0.1283 | -0.4970 |
| b_LO-BOND | 0.0708 | 0.2565 | +0.1634 |
| b_LO-CRUDE | 0.0534 | 0.2249 | -0.0039 |
| b_NP-BOND | 0.0209 | 0.1431 | -0.4078 |
| b_NP-DELTA | 0.0618 | 0.2407 | +0.2776 |
| b_NP-DOW | 0.0383 | 0.1919 | +0.0756 |
| b_NY-BOLL | 0.0180 | 0.1330 | +0.1940 |
| b_NY-EMA | 0.0280 | 0.1650 | -0.0179 |
| b_NY-FIB | 0.0138 | 0.1168 | -0.3517 |
| b_NY-NODE | 0.1486 | 0.3557 | -0.0575 |
| b_NY-OFI | 0.0553 | 0.2286 | +0.3285 |
| b_kolnb09 | 0.0367 | 0.1880 | +0.1652 |
| b_konma04 | 0.0467 | 0.2109 | +0.0304 |
| b_konmc01 | 0.0228 | 0.1494 | +0.1008 |
intercept -0.7978; score = 1 / (1 + exp(-(intercept + sum(coef x (feature - mean) / scale)))); THRESHOLD (top 20% of the fit legs' scores) = 0.6166; class_weight balanced