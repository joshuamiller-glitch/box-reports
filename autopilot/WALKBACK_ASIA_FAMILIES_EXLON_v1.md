# WALKBACK ASIA FAMILIES (label set 1), unseen months, FS_TEAM_V2 (EX-LON, v1, chain level, 12 Dec 2026)

CAPTURE FIRST. Asia, 12 monthly unseen cells (train on all months before; thresholds on 15 % of training trades held out of each fit; first-crossing replay at the next print). Dials: cut part 10 %, cut all 5 %, take rest 5 %, stop to entry 10 % of trades. Families: BOOST (LGBM, XGB, CAT), RF, ET, LOGIT, ENET, HAZ (discrete-time hazard), MLP, KNN (path-shape look-alikes, 40 neighbours), TREE (depth-5 rule list); teams: TEAM_A = LGBM+LOGIT+ET+KNN, TEAM_B = XGB..CAT+HAZ+RF+MLP (CAT used), TEAM_C = XGB+ENET+ET+KNN+MLP; avg = calibrated rank average, vote = k of n members above own threshold; minus_X = TEAM_A without member X (what X adds: lower after removal = X adds). SEQ (GRU) and Cox/AFT pending (venv ready). 12-month dollars at chain level (about 0.2-0.7 of exact). Asia gap 10.28M.

|                                                  |   capture_median |   dollars_vs_engine |   worst_day_min |   largest_loss_min |   days_below_half |   plus50_to_stop |   acts_per_week |
|:-------------------------------------------------|-----------------:|--------------------:|----------------:|-------------------:|------------------:|-----------------:|----------------:|
| ('cut60', 'CUT_ALL', 'CAT')                      |           -0.005 |              -68404 |          -46809 |             -10063 |                85 |                0 |           4.396 |
| ('cut60', 'CUT_ALL', 'ENET')                     |           -0.003 |              -72517 |          -47109 |             -13638 |                83 |                0 |           7.413 |
| ('cut60', 'CUT_ALL', 'ET')                       |           -0.003 |              -65767 |          -46809 |             -10063 |                88 |                0 |           5.171 |
| ('cut60', 'CUT_ALL', 'HAZ')                      |           -0.002 |              -78820 |          -44280 |             -13638 |                78 |                0 |           7.254 |
| ('cut60', 'CUT_ALL', 'KNN')                      |           -0.013 |             -224399 |          -42474 |             -10063 |                91 |                0 |          12.421 |
| ('cut60', 'CUT_ALL', 'LGBM')                     |           -0.01  |              -68058 |          -46809 |             -13638 |                87 |                0 |           3.919 |
| ('cut60', 'CUT_ALL', 'LOGIT')                    |           -0.003 |              -47505 |          -47109 |             -13638 |                84 |                0 |           6.438 |
| ('cut60', 'CUT_ALL', 'MLP')                      |           -0.007 |              -94057 |          -46809 |             -13638 |                79 |                0 |           4.412 |
| ('cut60', 'CUT_ALL', 'RF')                       |           -0.007 |              -97403 |          -46374 |             -10063 |                85 |                0 |           4.761 |
| ('cut60', 'CUT_ALL', 'TEAM_A_avg')               |           -0.007 |              -64246 |          -45386 |             -10063 |                85 |                0 |           6.244 |
| ('cut60', 'CUT_ALL', 'TEAM_A_minus_ET')          |           -0.001 |              -39700 |          -44487 |             -10063 |                83 |                0 |           5.887 |
| ('cut60', 'CUT_ALL', 'TEAM_A_minus_KNN')         |           -0.009 |              -96242 |          -46131 |             -10063 |                82 |                0 |           6.205 |
| ('cut60', 'CUT_ALL', 'TEAM_A_minus_LGBM')        |            0.002 |              -16334 |          -45386 |             -10063 |                84 |                0 |           6.454 |
| ('cut60', 'CUT_ALL', 'TEAM_A_minus_LOGIT')       |           -0.005 |              -68404 |          -44736 |             -10063 |                81 |                0 |           5.408 |
| ('cut60', 'CUT_ALL', 'TEAM_A_vote1of4')          |           -0.028 |             -355728 |          -42774 |             -13638 |                90 |                0 |          21.717 |
| ('cut60', 'CUT_ALL', 'TEAM_A_vote2of4')          |           -0.007 |              -61540 |          -46809 |             -13638 |                84 |                0 |           3.204 |
| ('cut60', 'CUT_ALL', 'TEAM_B_avg')               |           -0.008 |             -110400 |          -46809 |             -10063 |                84 |                0 |           5.069 |
| ('cut60', 'CUT_ALL', 'TEAM_B_vote2of4')          |           -0.002 |              -69984 |          -46374 |             -13638 |                84 |                0 |           3.758 |
| ('cut60', 'CUT_ALL', 'TEAM_C_avg')               |           -0.002 |              -89242 |          -46809 |             -10063 |                87 |                0 |           5.696 |
| ('cut60', 'CUT_ALL', 'TEAM_C_vote3of5')          |           -0.001 |              -12622 |          -46809 |             -10063 |                84 |                0 |           1.283 |
| ('cut60', 'CUT_ALL', 'TREE')                     |           -0.066 |             -707847 |          -45729 |             -13638 |                93 |                0 |          39.65  |
| ('cut60', 'CUT_ALL', 'XGB')                      |           -0.005 |              -17281 |          -46809 |             -10063 |                87 |                0 |           3.468 |
| ('cut60', 'CUT_PART', 'CAT')                     |           -0.001 |              -34821 |          -46809 |             -10063 |                82 |                0 |           7.183 |
| ('cut60', 'CUT_PART', 'ENET')                    |           -0.004 |              -52037 |          -44366 |             -10063 |                81 |                0 |          11.881 |
| ('cut60', 'CUT_PART', 'ET')                      |           -0.002 |              -26844 |          -45141 |             -10063 |                84 |                0 |           9.436 |
| ('cut60', 'CUT_PART', 'HAZ')                     |           -0.004 |              -76307 |          -44280 |             -10063 |                83 |                0 |          11.637 |
| ('cut60', 'CUT_PART', 'KNN')                     |           -0.007 |             -110735 |          -45074 |             -10063 |                81 |                0 |          12.573 |
| ('cut60', 'CUT_PART', 'LGBM')                    |           -0     |              -25660 |          -45134 |             -10063 |                86 |                0 |           7.604 |
| ('cut60', 'CUT_PART', 'LOGIT')                   |           -0.002 |              -38144 |          -44280 |             -10063 |                82 |                0 |          11.069 |
| ('cut60', 'CUT_PART', 'MLP')                     |           -0.003 |              -45281 |          -45723 |             -10063 |                78 |                0 |           8.537 |
| ('cut60', 'CUT_PART', 'RF')                      |           -0.007 |              -71136 |          -45243 |             -10063 |                80 |                0 |           8.917 |
| ('cut60', 'CUT_PART', 'TEAM_A_avg')              |            0.004 |                3500 |          -45509 |             -10063 |                80 |                0 |          10.508 |
| ('cut60', 'CUT_PART', 'TEAM_A_minus_ET')         |            0.002 |              -46678 |          -44583 |             -10063 |                80 |                0 |          10.402 |
| ('cut60', 'CUT_PART', 'TEAM_A_minus_KNN')        |            0     |              -10428 |          -44603 |             -10063 |                79 |                0 |          11.374 |
| ('cut60', 'CUT_PART', 'TEAM_A_minus_LGBM')       |           -0.005 |              -29498 |          -46168 |             -10063 |                84 |                0 |          10.903 |
| ('cut60', 'CUT_PART', 'TEAM_A_minus_LOGIT')      |           -0.002 |              -31848 |          -46308 |             -10063 |                80 |                0 |           9.656 |
| ('cut60', 'CUT_PART', 'TEAM_A_vote1of4')         |           -0.018 |             -187794 |          -41731 |             -10063 |                80 |                0 |          27.566 |
| ('cut60', 'CUT_PART', 'TEAM_A_vote2of4')         |            0.002 |               -9603 |          -44280 |             -10063 |                85 |                0 |           7.065 |
| ('cut60', 'CUT_PART', 'TEAM_B_avg')              |           -0.003 |              -57710 |          -45410 |             -10063 |                82 |                0 |          10.526 |
| ('cut60', 'CUT_PART', 'TEAM_B_vote2of4')         |           -0     |              -43466 |          -44969 |             -10063 |                82 |                0 |           7.294 |
| ('cut60', 'CUT_PART', 'TEAM_C_avg')              |           -0.004 |              -63105 |          -46884 |             -10063 |                81 |                0 |          11.698 |
| ('cut60', 'CUT_PART', 'TEAM_C_vote3of5')         |           -0.002 |               -9860 |          -46809 |             -10063 |                85 |                0 |           3.014 |
| ('cut60', 'CUT_PART', 'TREE')                    |           -0.031 |             -325112 |          -43821 |             -10063 |                83 |                0 |          45.187 |
| ('cut60', 'CUT_PART', 'XGB')                     |           -0     |              -20979 |          -46150 |             -10063 |                81 |                0 |           7.016 |
| ('run60', 'STOP_TO_ENTRY', 'CAT')                |            0     |                 637 |          -46809 |             -10063 |                84 |                0 |           0.134 |
| ('run60', 'STOP_TO_ENTRY', 'ENET')               |            0     |               -9597 |          -46809 |             -10063 |                84 |                0 |           0.313 |
| ('run60', 'STOP_TO_ENTRY', 'ET')                 |            0     |               -4887 |          -46809 |             -10063 |                84 |                0 |           0.098 |
| ('run60', 'STOP_TO_ENTRY', 'HAZ')                |            0     |               -2248 |          -46809 |             -10063 |                84 |                0 |           0.254 |
| ('run60', 'STOP_TO_ENTRY', 'KNN')                |            0     |                4158 |          -46809 |             -10063 |                84 |                0 |           0.103 |
| ('run60', 'STOP_TO_ENTRY', 'LGBM')               |            0     |                2059 |          -46809 |             -10063 |                84 |                0 |           0.094 |
| ('run60', 'STOP_TO_ENTRY', 'LOGIT')              |            0     |               -5851 |          -46809 |             -10063 |                84 |                0 |           0.295 |
| ('run60', 'STOP_TO_ENTRY', 'MLP')                |            0     |               -4540 |          -46809 |             -10063 |                84 |                0 |           0.276 |
| ('run60', 'STOP_TO_ENTRY', 'RF')                 |            0     |                   0 |          -46809 |             -10063 |                84 |                0 |           0     |
| ('run60', 'STOP_TO_ENTRY', 'TEAM_A_avg')         |            0     |                2525 |          -46809 |             -10063 |                84 |                0 |           0.052 |
| ('run60', 'STOP_TO_ENTRY', 'TEAM_A_minus_ET')    |            0     |                 590 |          -46809 |             -10063 |                84 |                0 |           0.074 |
| ('run60', 'STOP_TO_ENTRY', 'TEAM_A_minus_KNN')   |            0     |                -156 |          -46809 |             -10063 |                84 |                0 |           0.081 |
| ('run60', 'STOP_TO_ENTRY', 'TEAM_A_minus_LGBM')  |            0     |               -1432 |          -46809 |             -10063 |                83 |                0 |           0.107 |
| ('run60', 'STOP_TO_ENTRY', 'TEAM_A_minus_LOGIT') |            0     |                2164 |          -46809 |             -10063 |                84 |                0 |           0.062 |
| ('run60', 'STOP_TO_ENTRY', 'TEAM_A_vote1of4')    |            0     |               -5914 |          -46809 |             -10063 |                84 |                0 |           0.476 |
| ('run60', 'STOP_TO_ENTRY', 'TEAM_A_vote2of4')    |            0     |                1393 |          -46809 |             -10063 |                84 |                0 |           0.115 |
| ('run60', 'STOP_TO_ENTRY', 'TEAM_B_avg')         |            0     |              -10028 |          -46809 |             -10063 |                84 |                0 |           0.139 |
| ('run60', 'STOP_TO_ENTRY', 'TEAM_B_vote2of4')    |            0     |               -2277 |          -46809 |             -10063 |                84 |                0 |           0.083 |
| ('run60', 'STOP_TO_ENTRY', 'TEAM_C_avg')         |            0     |                -670 |          -46809 |             -10063 |                84 |                0 |           0.059 |
| ('run60', 'STOP_TO_ENTRY', 'TEAM_C_vote3of5')    |            0     |               -1935 |          -46809 |             -10063 |                84 |                0 |           0.022 |
| ('run60', 'STOP_TO_ENTRY', 'TREE')               |            0     |                6364 |          -46809 |             -10063 |                85 |                0 |           0.802 |
| ('run60', 'STOP_TO_ENTRY', 'XGB')                |            0     |                1160 |          -46809 |             -10063 |                84 |                0 |           0.069 |
| ('run60', 'TAKE_REST', 'CAT')                    |           -0.001 |               -9700 |          -46809 |             -10063 |                84 |                0 |           1.989 |
| ('run60', 'TAKE_REST', 'ENET')                   |           -0.001 |              -47391 |          -46809 |             -10063 |                84 |                0 |           3.82  |
| ('run60', 'TAKE_REST', 'ET')                     |            0     |                1029 |          -46809 |             -10063 |                84 |                0 |           1.773 |
| ('run60', 'TAKE_REST', 'HAZ')                    |            0.001 |              -13004 |          -46809 |             -10063 |                86 |                0 |           4.271 |
| ('run60', 'TAKE_REST', 'KNN')                    |            0.002 |               -6489 |          -46809 |             -10063 |                83 |                0 |           1.784 |
| ('run60', 'TAKE_REST', 'LGBM')                   |            0     |                3689 |          -46809 |             -10063 |                84 |                0 |           2.682 |
| ('run60', 'TAKE_REST', 'LOGIT')                  |           -0.001 |              -66091 |          -46809 |             -10063 |                84 |                0 |           3.781 |
| ('run60', 'TAKE_REST', 'MLP')                    |            0.001 |               -8827 |          -46809 |             -10063 |                85 |                0 |           2.401 |
| ('run60', 'TAKE_REST', 'RF')                     |            0.001 |               18880 |          -44280 |             -10063 |                82 |                0 |           2.251 |
| ('run60', 'TAKE_REST', 'TEAM_A_avg')             |           -0.001 |                1331 |          -46809 |             -10063 |                84 |                0 |           2.058 |
| ('run60', 'TAKE_REST', 'TEAM_A_minus_ET')        |           -0.001 |                6199 |          -46809 |             -10063 |                84 |                0 |           2.324 |
| ('run60', 'TAKE_REST', 'TEAM_A_minus_KNN')       |           -0     |                -653 |          -45574 |             -10063 |                84 |                0 |           2.494 |
| ('run60', 'TAKE_REST', 'TEAM_A_minus_LGBM')      |            0     |               15637 |          -46809 |             -10063 |                85 |                0 |           2.475 |
| ('run60', 'TAKE_REST', 'TEAM_A_minus_LOGIT')     |            0.001 |               15607 |          -45184 |             -10063 |                83 |                0 |           1.723 |
| ('run60', 'TAKE_REST', 'TEAM_A_vote1of4')        |            0.003 |              -61420 |          -46809 |             -10063 |                82 |                0 |           7.27  |
| ('run60', 'TAKE_REST', 'TEAM_A_vote2of4')        |            0     |                8206 |          -46809 |             -10063 |                84 |                0 |           1.682 |
| ('run60', 'TAKE_REST', 'TEAM_B_avg')             |            0.002 |               17020 |          -46809 |             -10063 |                85 |                0 |           2.203 |
| ('run60', 'TAKE_REST', 'TEAM_B_vote2of4')        |           -0     |               -1210 |          -46809 |             -10063 |                85 |                0 |           1.66  |
| ('run60', 'TAKE_REST', 'TEAM_C_avg')             |            0.002 |               12990 |          -46809 |             -10063 |                85 |                0 |           2.083 |
| ('run60', 'TAKE_REST', 'TEAM_C_vote3of5')        |           -0     |               -8252 |          -46809 |             -10063 |                84 |                0 |           0.435 |
| ('run60', 'TAKE_REST', 'TREE')                   |           -0     |              -11513 |          -44830 |             -10063 |                82 |                0 |          18.223 |
| ('run60', 'TAKE_REST', 'XGB')                    |           -0.001 |               -6730 |          -45264 |             -10063 |                84 |                0 |           2.037 |

## READING
- Every single family reads the perfect manager at about 0 on unseen Asia months: cuts -0.0 % to -1.3 % (-17k to -224k), runner -0.1 % to +0.2 %. KNN and the rule tree are the worst cutters (-224k, -708k): they over-fire (12 and 40 acts a week).
- Best found (BEST_OF_FOUND, tag LEAD, small): M-CUT TEAM_A average cut-part 10 %: +0.4 % (+3.5k, 10.5 acts a week); M-RUN take-the-rest by RF alone +0.1 % (+18.9k) and the mixed teams TEAM_B_avg / TEAM_C_avg +0.2 % (+17.0k / +13.0k, about 2.1 acts a week): the mixed teams are positive where single boosted trees are not.
- Votes: 3-of-5 of TEAM_C keeps cut-all losses small (-12.6k, 1.3 acts a week) but not positive.
- Add-value (TEAM_A cut-all): removing LGBM turns -64k into -16k (LGBM subtracts), removing ET -64k to -40k; removing logistic hurts (-68k). Take-rest: removing LGBM or LOGIT lifts +1.3k to +15.6k.
- Stop to entry: all members ~0 and 0.05-0.3 acts a week.

Member prediction files (calibrated on held-out training trades, isotonic): /mnt/l2/l2vast/_exlon_kofade/ff/wb/members/AS_<target>_<MEMBER>_<month>.parquet (264 files).