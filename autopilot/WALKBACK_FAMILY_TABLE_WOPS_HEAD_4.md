# WALKBACK FAMILY TABLE asia2 (W-OPS; built by code/walkback_team_builder_wops.py from autopilot/WALKBACK_MEMBERS_*.csv; each month scored unseen once; research only)
Files: ['AS_cut60_CAT_2026-01.parquet', 'AS_cut60_CAT_2026-02.parquet', 'AS_cut60_CAT_2026-03.parquet', 'AS_cut60_CAT_2026-04.parquet', 'AS_cut60_CAT_2026-05.parquet', 'AS_cut60_CAT_2026-06.parquet', 'AS_cut60_CAT_2026-07.parquet', 'AS_cut60_CAT_2026-08.parquet', 'AS_cut60_CAT_2026-09.parquet', 'AS_cut60_CAT_2026-10.parquet', 'AS_cut60_CAT_2026-11.parquet', 'AS_cut60_CAT_2026-12.parquet', 'AS_cut60_ENET_2026-01.parquet', 'AS_cut60_ENET_2026-02.parquet', 'AS_cut60_ENET_2026-03.parquet', 'AS_cut60_ENET_2026-04.parquet', 'AS_cut60_ENET_2026-05.parquet', 'AS_cut60_ENET_2026-06.parquet', 'AS_cut60_ENET_2026-07.parquet', 'AS_cut60_ENET_2026-08.parquet']; rows 21819128; leak_check PENDING rows flagged.

### cut60 / AS / EXP: members 12, months 2026-01..2026-12 (team selected on 2026-01..2026-06; scored on 2026-07..2026-12); label base rate 0.022
| family | member | READS ALONE: AUC (later months) | AP | share of months above 0.5 | precision at the surest 5% | 10% | 20% | ADDS to the team | IN THE FINAL TEAM |
|---|---|---|---|---|---|---|---|---|---|
| BOOST (BOOST) | LGBM | 0.876 | 0.171 | 1.000 | 0.486 | 0.368 | 0.326 | 0.002 (gain) | no |
| BOOST (BOOST) | CAT | 0.875 | 0.162 | 1.000 | 0.244 | 0.285 | 0.250 | 0.002 (gain) | no |
| BOOST (BOOST) | XGB | 0.875 | 0.165 | 1.000 | 0.338 | 0.329 | 0.287 | 0.002 (gain) | no |
| FOREST (FOREST) | RF | 0.872 | 0.152 | 1.000 | 0.250 | 0.258 | 0.229 | 0.004 (drop) | YES |
| HAZARD (HAZARD) | HAZ | 0.870 | 0.159 | 1.000 | 0.229 | 0.354 | 0.285 | 0.000 (drop) | YES |
| LINEAR (LINEAR) | LOGIT | 0.870 | 0.153 | 1.000 | 0.249 | 0.240 | 0.257 | 0.000 (gain) | no |
| FOREST (FOREST) | ET | 0.869 | 0.152 | 1.000 | 0.399 | 0.304 | 0.248 | 0.002 (gain) | no |
| LINEAR (LINEAR) | ENET | 0.868 | 0.153 | 1.000 | 0.272 | 0.267 | 0.250 | -0.000 (drop) | YES |
| OTHER (OTHER) | TREE | 0.861 | 0.128 | 1.000 | 0.167 | 0.167 | 0.185 | 0.001 (gain) | no |
| MLP (MLP) | MLP | 0.854 | 0.131 | 1.000 | 0.238 | 0.241 | 0.201 | 0.000 (gain) | no |
| KNN (KNN) | KNN | 0.818 | 0.115 | 1.000 | 0.193 | 0.210 | 0.179 | -0.002 (gain) | no |
| SEQ (SEQ) | GRU16 |  |  | 0.000 | 0.118 | 0.118 | 0.118 | 0.000 (gain) | no |
FINAL TEAM (3 members, different families): HAZARD_DT:HAZ, RF:RF, ENET:ENET.
TEAM AVERAGE (calibrated): AUC 0.876, AP 0.164; acts per week and precision at LOW / MEDIUM / HIGH: 1.4 acts, 0.342 / 6.2 acts, 0.446 / 21.9 acts, 0.308
TEAM VOTE (2 of 3 members at their own dial threshold): LOW 1.0 acts, precision 0.444 / MEDIUM 12.2 acts, precision 0.380 / HIGH 20.4 acts, precision 0.322

### run60 / AS / EXP: members 11, months 2026-01..2026-12 (team selected on 2026-01..2026-06; scored on 2026-07..2026-12); label base rate 0.057
| family | member | READS ALONE: AUC (later months) | AP | share of months above 0.5 | precision at the surest 5% | 10% | 20% | ADDS to the team | IN THE FINAL TEAM |
|---|---|---|---|---|---|---|---|---|---|
| BOOST (BOOST) | LGBM | 0.790 | 0.253 | 1.000 | 0.435 | 0.420 | 0.409 | 0.004 (gain) | no |
| FOREST (FOREST) | ET | 0.787 | 0.246 | 1.000 | 0.443 | 0.395 | 0.403 | 0.002 (drop) | YES |
| FOREST (FOREST) | RF | 0.786 | 0.251 | 1.000 | 0.472 | 0.445 | 0.370 | 0.002 (gain) | no |
| BOOST (BOOST) | XGB | 0.786 | 0.249 | 1.000 | 0.395 | 0.423 | 0.442 | 0.004 (drop) | YES |
| BOOST (BOOST) | CAT | 0.785 | 0.249 | 1.000 | 0.575 | 0.473 | 0.404 | 0.004 (gain) | no |
| HAZARD (HAZARD) | HAZ | 0.783 | 0.238 | 1.000 | 0.291 | 0.366 | 0.398 | 0.000 (gain) | no |
| LINEAR (LINEAR) | LOGIT | 0.778 | 0.223 | 1.000 | 0.306 | 0.370 | 0.364 | 0.001 (drop) | YES |
| LINEAR (LINEAR) | ENET | 0.774 | 0.217 | 1.000 | 0.330 | 0.376 | 0.358 | -0.000 (gain) | no |
| OTHER (OTHER) | TREE | 0.763 | 0.196 | 1.000 | 0.314 | 0.314 | 0.359 | -0.001 (gain) | no |
| MLP (MLP) | MLP | 0.752 | 0.213 | 1.000 | 0.289 | 0.297 | 0.321 | -0.002 (gain) | no |
| KNN (KNN) | KNN | 0.744 | 0.210 | 1.000 | 0.375 | 0.375 | 0.346 | -0.002 (gain) | no |
FINAL TEAM (3 members, different families): ET:ET, LOGIT:LOGIT, BOOST:XGB.
TEAM AVERAGE (calibrated): AUC 0.792, AP 0.255; acts per week and precision at LOW / MEDIUM / HIGH: 1.1 acts, 0.448 / 2.8 acts, 0.493 / 7.4 acts, 0.510
TEAM VOTE (2 of 3 members at their own dial threshold): LOW 0.5 acts, precision 0.357 / MEDIUM 2.8 acts, precision 0.480 / HIGH 4.3 acts, precision 0.496

### run60 / NYAM / EXP: members 11, months 2026-02..2026-12 (team selected on 2026-02..2026-06; scored on 2026-07..2026-12); label base rate 0.318
| family | member | READS ALONE: AUC (later months) | AP | share of months above 0.5 | precision at the surest 5% | 10% | 20% | ADDS to the team | IN THE FINAL TEAM |
|---|---|---|---|---|---|---|---|---|---|
| LINEAR (LINEAR) | LOGIT | 0.791 | 0.644 | 1.000 | 1.000 | 0.977 | 0.961 | 0.003 (drop) | YES |
| FOREST (FOREST) | ET | 0.789 | 0.666 | 0.833 | 0.971 | 0.973 | 0.987 | 0.003 (drop) | YES |
| LINEAR (LINEAR) | ENET | 0.787 | 0.637 | 0.833 | 1.000 | 1.000 | 0.937 | 0.003 (gain) | no |
| BOOST (BOOST) | LGBM | 0.783 | 0.663 | 0.833 | 0.983 | 0.990 | 0.973 | 0.003 (drop) | YES |
| FOREST (FOREST) | RF | 0.782 | 0.667 | 0.833 | 0.959 | 0.978 | 0.964 | 0.002 (gain) | no |
| BOOST (BOOST) | XGB | 0.780 | 0.661 | 1.000 | 0.981 | 0.979 | 0.976 | 0.003 (gain) | no |
| BOOST (BOOST) | CAT | 0.775 | 0.652 | 0.833 | 0.977 | 0.975 | 0.958 | 0.002 (gain) | no |
| SEQ (SEQ) | SEQ_MLP | 0.767 | 0.646 | 1.000 | 1.000 | 0.980 | 0.986 | 0.001 (gain) | no |
| HAZARD (HAZARD) | SURV | 0.761 | 0.621 | 1.000 | 1.000 | 0.984 | 0.971 | -0.003 (drop) | YES |
| MLP (MLP) | MLP | 0.714 | 0.555 | 0.833 | 1.000 | 0.964 | 0.883 | -0.003 (gain) | no |
| KNN (KNN) | KNN | 0.565 | 0.382 | 1.000 | 0.000 | 0.000 | 0.000 | 0.000 (gain) | no |
FINAL TEAM (4 members, different families): LOGIT:LOGIT, ET:ET, HAZARD_DT:SURV, BOOST:LGBM.
TEAM AVERAGE (calibrated): AUC 0.792, AP 0.666; acts per week and precision at LOW / MEDIUM / HIGH: 3.3 acts, 1.000 / 6.3 acts, 1.000 / 15.5 acts, 0.978
TEAM VOTE (3 of 4 members at their own dial threshold): LOW 0.0 acts, precision  / MEDIUM 1.3 acts, precision 1.000 / HIGH 4.3 acts, precision 0.962

### run60 / NYPM / EXP: members 11, months 2026-02..2026-12 (team selected on 2026-02..2026-06; scored on 2026-07..2026-12); label base rate 0.194
| family | member | READS ALONE: AUC (later months) | AP | share of months above 0.5 | precision at the surest 5% | 10% | 20% | ADDS to the team | IN THE FINAL TEAM |
|---|---|---|---|---|---|---|---|---|---|
| LINEAR (LINEAR) | LOGIT | 0.755 | 0.423 | 0.833 | 0.875 | 0.840 | 0.938 | 0.017 (drop) | YES |
| LINEAR (LINEAR) | ENET | 0.749 | 0.418 | 0.833 | 0.938 | 0.885 | 0.940 | 0.014 (gain) | no |
| BOOST (BOOST) | CAT | 0.749 | 0.428 | 1.000 | 0.938 | 0.912 | 0.917 | 0.004 (gain) | no |
| BOOST (BOOST) | LGBM | 0.742 | 0.427 | 0.833 | 1.000 | 0.970 | 0.927 | -0.001 (gain) | no |
| FOREST (FOREST) | ET | 0.740 | 0.432 | 0.833 | 0.867 | 0.942 | 0.907 | 0.002 (drop) | YES |
| FOREST (FOREST) | RF | 0.740 | 0.430 | 0.833 | 0.963 | 0.951 | 0.926 | 0.002 (gain) | no |
| BOOST (BOOST) | XGB | 0.731 | 0.420 | 0.833 | 0.875 | 0.917 | 0.914 | -0.003 (gain) | no |
| HAZARD (HAZARD) | SURV | 0.689 | 0.379 | 0.833 | 0.857 | 0.789 | 0.898 | -0.009 (gain) | no |
| MLP (MLP) | MLP | 0.677 | 0.304 | 0.833 | 1.000 | 0.923 | 0.656 | -0.005 (gain) | no |
| SEQ (SEQ) | SEQ_MLP | 0.674 | 0.350 | 0.833 | 0.941 | 0.923 | 0.952 | -0.012 (gain) | no |
| KNN (KNN) | KNN | 0.613 | 0.245 | 0.833 | 0.000 | 0.000 | 0.000 | -0.006 (gain) | no |
FINAL TEAM (2 members, different families): LOGIT:LOGIT, ET:ET.
TEAM AVERAGE (calibrated): AUC 0.757, AP 0.443; acts per week and precision at LOW / MEDIUM / HIGH: 2.5 acts, 0.933 / 5.0 acts, 0.900 / 7.2 acts, 0.930
TEAM VOTE (2 of 2 members at their own dial threshold): LOW 0.0 acts, precision  / MEDIUM 0.3 acts, precision 1.000 / HIGH 3.0 acts, precision 1.000

### value_stop_entry / NYAM / EXP: members 10, months 2026-02..2026-12 (team selected on 2026-02..2026-06; scored on 2026-07..2026-12); label base rate 161.372
| family | member | READS ALONE: AUC (later months) | AP | share of months above 0.5 | precision at the surest 5% | 10% | 20% | ADDS to the team | IN THE FINAL TEAM |
|---|---|---|---|---|---|---|---|---|---|
| BOOST (BOOST) | XGB | 0.238 |  | 0.833 |  |  |  | 0.041 (gain) | no |
| LINEAR (LINEAR) | ENET | 0.214 |  | 0.833 |  |  |  | 0.028 (gain) | no |
| LINEAR (LINEAR) | LOGIT | 0.214 |  | 0.833 |  |  |  | 0.028 (gain) | no |
| BOOST (BOOST) | LGBM | 0.189 |  | 1.000 |  |  |  | 0.015 (gain) | no |
| SEQ (SEQ) | SEQ_MLP | 0.177 |  | 0.833 |  |  |  | 0.021 (gain) | no |
| FOREST (FOREST) | ET | 0.166 |  | 0.833 |  |  |  | 0.024 (gain) | no |
| FOREST (FOREST) | RF | 0.161 |  | 0.833 |  |  |  | 0.022 (drop) | YES |
| KNN (KNN) | KNN | 0.124 |  | 0.833 |  |  |  | -0.001 (gain) | no |
| BOOST (BOOST) | CAT | 0.123 |  | 1.000 |  |  |  | -0.017 (drop) | YES |
| MLP (MLP) | MLP | 0.096 |  | 0.833 |  |  |  | 0.003 (gain) | no |
FINAL TEAM (2 members, different families): RF:RF, BOOST:CAT.

### value_stop_entry / NYPM / EXP: members 8, months 2026-02..2026-12 (team selected on 2026-02..2026-06; scored on 2026-07..2026-12); label base rate 132.852
| family | member | READS ALONE: AUC (later months) | AP | share of months above 0.5 | precision at the surest 5% | 10% | 20% | ADDS to the team | IN THE FINAL TEAM |
|---|---|---|---|---|---|---|---|---|---|
| FOREST (FOREST) | RF | 0.069 |  | 0.333 |  |  |  | 0.033 (gain) | no |
| BOOST (BOOST) | CAT | 0.062 |  | 0.333 |  |  |  | 0.008 (gain) | no |
| LINEAR (LINEAR) | LOGIT | 0.045 |  | 0.333 |  |  |  | 0.008 (gain) | no |
| LINEAR (LINEAR) | ENET | 0.043 |  | 0.333 |  |  |  | 0.007 (drop) | YES |
| FOREST (FOREST) | ET | 0.042 |  | 0.500 |  |  |  | 0.009 (drop) | YES |
| BOOST (BOOST) | XGB | 0.028 |  | 0.333 |  |  |  | 0.005 (gain) | no |
| BOOST (BOOST) | LGBM | 0.008 |  | 0.500 |  |  |  | 0.001 (gain) | no |
| KNN (KNN) | KNN | -0.014 |  | 0.333 |  |  |  | -0.018 (drop) | YES |
FINAL TEAM (3 members, different families): ENET:ENET, ET:ET, KNN:KNN.
