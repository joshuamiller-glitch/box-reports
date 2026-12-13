# MSIZE_PARITY_CASES v2: 12 ASIA ENTRIES, every raw ingredient, input, member output, ensemble and flag (EX-LON, 12 Dec 2026; bundle_exlon_msize_v6/ASIA_start_half)

Entries are real Asia engine entries of 2026 (tape recomputed). Decision second E = the engine entry second (entry_utc). Windows use NQ prints with timestamp strictly before E. NOTE ON PRECISION: inputs are printed to 6 digits, the model reads full precision; ensembles recomputed from the printed inputs can differ by about 1e-4 (one rank-table step; W-OPS saw 9e-5 on cases 1, 4, 6, 7, 8, 11) while the flags stay the same; the ensemble shown is the full-precision value. Printed inputs are rounded to 6 digits; the stored ensemble was computed from full-precision inputs; flags are exact. Compare flags exactly and ensembles to 1e-3 on this file (1e-6 on test_vectors.csv). Input order = manifest order: S1 er20, S2 range2R, S3 sess_min, S4 stops_so_far, S5 book code, S6 flow30, S7 flow60, S8 flow300, S9 volrate, T_over_R, R (stop pts), side, hr (ET decimal hours at the entry minute), tosess_end (minutes to 02:00 ET session end, Asia). Dials: ensemble >= LOW 0.95 / MEDIUM 0.90 / HIGH 0.80 -> half size (ASIA only). Each member output is z (raw score), p (probability) and c = the member rank (empirical cdf of its training scores, from the bundle table); ensemble = mean of the three c.

## Case 1: AS-FADE, night label 2026-10-26, trade 12, entry 2026-10-26 00:10:47 UTC, side 1, R 45 pts
- S1 er20 = 0.197296: last completed 5-minute bar label 2026-10-26T00:05:00.000000000 (bars labelled by open), close_last 29188.25, close 20 bars earlier 29268.5; ER = |close_last - close_20| / sum of the 20 absolute 5-minute close changes.
- S2 range2R = 0.688889: two completed 1-minute bars before the entry minute, high 29196.75, low 29165.75, / R 45.
- S3 sess_min = 130.783 (minutes from 18:00 ET session open to E). S4 stops_so_far = 1 (counted full stops of the night, all Asia books, closed before E). S5 book code = 5.
- S6/S7/S8 flow30/60/300 = 0.626140 / 0.500657 / 0.259729: side x (buy - sell)/(buy + sell) contracts: 30 s buy 535.0 sell 123.0; 60 s buy 571.0 sell 190.0; 300 s buy 1489.0 sell 875.0; side 1.
- S9 volrate = 2.798480: contracts per second (E-60,E) 12.683333 / (E-1800,E) 4.532222, clipped at 10.
- Entry inputs: T_over_R 1.0000, R 45, side 1, hr 20.1667, tosess_end 350.00.
- Members (z, p, rank c): LightGBM -2.826012 / 0.055935 / 0.338568; logistic -2.273755 / 0.093320 / 0.507586; extra trees 0.101237 / 0.101237 / 0.504924. Ensemble (mean of the three ranks c) = 0.450359. Flags LOW / MEDIUM / HIGH = 0 / 0 / 0.

## Case 2: KO-V3B16, night label 2026-11-13, trade 99, entry 2026-11-13 04:57:06 UTC, side -1, R 60 pts
- S1 er20 = 0.258031: last completed 5-minute bar label 2026-11-13T04:50:00.000000000 (bars labelled by open), close_last 28392.5, close 20 bars earlier 28454.75; ER = |close_last - close_20| / sum of the 20 absolute 5-minute close changes.
- S2 range2R = 0.208333: two completed 1-minute bars before the entry minute, high 28391.25, low 28378.75, / R 60.
- S3 sess_min = 357.100 (minutes from 18:00 ET session open to E). S4 stops_so_far = 4 (counted full stops of the night, all Asia books, closed before E). S5 book code = 6.
- S6/S7/S8 flow30/60/300 = -0.250000 / -0.319588 / -0.107692: side x (buy - sell)/(buy + sell) contracts: 30 s buy 40.0 sell 24.0; 60 s buy 64.0 sell 33.0; 300 s buy 252.0 sell 203.0; side -1.
- S9 volrate = 0.912512: contracts per second (E-60,E) 1.616667 / (E-1800,E) 1.771667, clipped at 10.
- Entry inputs: T_over_R 1.0000, R 60, side -1, hr 23.9500, tosess_end 123.00.
- Members (z, p, rank c): LightGBM -2.945441 / 0.049952 / 0.297312; logistic -2.286501 / 0.092247 / 0.499867; extra trees 0.052996 / 0.052996 / 0.164493. Ensemble (mean of the three ranks c) = 0.320557. Flags LOW / MEDIUM / HIGH = 0 / 0 / 0.

## Case 3: KO-FADE, night label 2026-06-09, trade 46, entry 2026-06-09 03:24:02 UTC, side 1, R 60 pts
- S1 er20 = 0.189732: last completed 5-minute bar label 2026-06-09T03:15:00.000000000 (bars labelled by open), close_last 29540.25, close 20 bars earlier 29497.75; ER = |close_last - close_20| / sum of the 20 absolute 5-minute close changes.
- S2 range2R = 0.183333: two completed 1-minute bars before the entry minute, high 29533.75, low 29522.75, / R 60.
- S3 sess_min = 324.033 (minutes from 18:00 ET session open to E). S4 stops_so_far = 3 (counted full stops of the night, all Asia books, closed before E). S5 book code = 4.
- S6/S7/S8 flow30/60/300 = -0.483871 / -0.276596 / -0.229358: side x (buy - sell)/(buy + sell) contracts: 30 s buy 16.0 sell 46.0; 60 s buy 51.0 sell 90.0; 300 s buy 210.0 sell 335.0; side 1.
- S9 volrate = 1.292392: contracts per second (E-60,E) 2.350000 / (E-1800,E) 1.818333, clipped at 10.
- Entry inputs: T_over_R 2.0000, R 60, side 1, hr 23.4000, tosess_end 156.00.
- Members (z, p, rank c): LightGBM -2.709168 / 0.062435 / 0.376098; logistic -2.668567 / 0.064854 / 0.312483; extra trees 0.069201 / 0.069201 / 0.285600. Ensemble (mean of the three ranks c) = 0.324727. Flags LOW / MEDIUM / HIGH = 0 / 0 / 0.

## Case 4: KO-FIB, night label 2026-06-29, trade 4, entry 2026-06-28 22:07:35 UTC, side 1, R 30 pts
- S1 er20 = 0.065444: last completed 5-minute bar label 2026-06-28T22:00:00.000000000 (bars labelled by open), close_last 29496.75, close 20 bars earlier 29445.0; ER = |close_last - close_20| / sum of the 20 absolute 5-minute close changes.
- S2 range2R = 1.058333: two completed 1-minute bars before the entry minute, high 29513.75, low 29482.0, / R 30.
- S3 sess_min = 7.583 (minutes from 18:00 ET session open to E). S4 stops_so_far = 0 (counted full stops of the night, all Asia books, closed before E). S5 book code = 0.
- S6/S7/S8 flow30/60/300 = 0.456000 / 0.010239 / 0.010813: side x (buy - sell)/(buy + sell) contracts: 30 s buy 91.0 sell 34.0; 60 s buy 148.0 sell 145.0; 300 s buy 1262.0 sell 1235.0; side 1.
- S9 volrate = 1.925942: contracts per second (E-60,E) 4.883333 / (E-1800,E) 2.535556, clipped at 10.
- Entry inputs: T_over_R 4.0000, R 30, side 1, hr 18.1167, tosess_end 473.00.
- Members (z, p, rank c): LightGBM -1.173464 / 0.236229 / 0.931062; logistic -1.527000 / 0.178433 / 0.885015; extra trees 0.180761 / 0.180761 / 0.914826. Ensemble (mean of the three ranks c) = 0.910301. Flags LOW / MEDIUM / HIGH = 0 / 1 / 1.

## Case 5: KO-FADE, night label 2026-03-26, trade 58, entry 2026-03-26 00:28:02 UTC, side 1, R 60 pts
- S1 er20 = 0.326805: last completed 5-minute bar label 2026-03-26T00:20:00.000000000 (bars labelled by open), close_last 24403.5, close 20 bars earlier 24336.75; ER = |close_last - close_20| / sum of the 20 absolute 5-minute close changes.
- S2 range2R = 0.266667: two completed 1-minute bars before the entry minute, high 24403.5, low 24387.5, / R 60.
- S3 sess_min = 148.033 (minutes from 18:00 ET session open to E). S4 stops_so_far = 0 (counted full stops of the night, all Asia books, closed before E). S5 book code = 4.
- S6/S7/S8 flow30/60/300 = -0.409091 / -0.043478 / -0.005102: side x (buy - sell)/(buy + sell) contracts: 30 s buy 13.0 sell 31.0; 60 s buy 77.0 sell 84.0; 300 s buy 585.0 sell 591.0; side 1.
- S9 volrate = 1.065520: contracts per second (E-60,E) 2.683333 / (E-1800,E) 2.518333, clipped at 10.
- Entry inputs: T_over_R 2.0000, R 60, side 1, hr 20.4667, tosess_end 332.00.
- Members (z, p, rank c): LightGBM -2.599926 / 0.069143 / 0.415225; logistic -3.202259 / 0.039081 / 0.097950; extra trees 0.058022 / 0.058022 / 0.200426. Ensemble (mean of the three ranks c) = 0.237867. Flags LOW / MEDIUM / HIGH = 0 / 0 / 0.

## Case 6: KO-FIB, night label 2026-01-22, trade 40, entry 2026-01-21 23:06:47 UTC, side 1, R 30 pts
- S1 er20 = 0.081828: last completed 5-minute bar label 2026-01-21T23:00:00.000000000 (bars labelled by open), close_last 25559.25, close 20 bars earlier 25540.0; ER = |close_last - close_20| / sum of the 20 absolute 5-minute close changes.
- S2 range2R = 0.408333: two completed 1-minute bars before the entry minute, high 25564.0, low 25551.75, / R 30.
- S3 sess_min = 6.783 (minutes from 18:00 ET session open to E). S4 stops_so_far = 0 (counted full stops of the night, all Asia books, closed before E). S5 book code = 0.
- S6/S7/S8 flow30/60/300 = 0.344828 / 0.317647 / 0.183206: side x (buy - sell)/(buy + sell) contracts: 30 s buy 39.0 sell 19.0; 60 s buy 56.0 sell 29.0; 300 s buy 310.0 sell 214.0; side 1.
- S9 volrate = 2.202073: contracts per second (E-60,E) 1.416667 / (E-1800,E) 0.643333, clipped at 10.
- Entry inputs: T_over_R 4.0000, R 30, side 1, hr 18.1000, tosess_end 474.00.
- Members (z, p, rank c): LightGBM -2.205558 / 0.099253 / 0.562151; logistic -1.787427 / 0.143388 / 0.774820; extra trees 0.158187 / 0.158187 / 0.862124. Ensemble (mean of the three ranks c) = 0.733032. Flags LOW / MEDIUM / HIGH = 0 / 0 / 0.

## Case 7: KO-FADE, night label 2026-03-12, trade 43, entry 2026-03-11 23:06:02 UTC, side -1, R 60 pts
- S1 er20 = 0.577157: last completed 5-minute bar label 2026-03-11T23:00:00.000000000 (bars labelled by open), close_last 24846.0, close 20 bars earlier 24964.75; ER = |close_last - close_20| / sum of the 20 absolute 5-minute close changes.
- S2 range2R = 0.120833: two completed 1-minute bars before the entry minute, high 24849.75, low 24842.5, / R 60.
- S3 sess_min = 66.033 (minutes from 18:00 ET session open to E). S4 stops_so_far = 1 (counted full stops of the night, all Asia books, closed before E). S5 book code = 4.
- S6/S7/S8 flow30/60/300 = 0.555556 / 0.600000 / 0.053030: side x (buy - sell)/(buy + sell) contracts: 30 s buy 4.0 sell 14.0; 60 s buy 7.0 sell 28.0; 300 s buy 250.0 sell 278.0; side -1.
- S9 volrate = 0.214417: contracts per second (E-60,E) 0.583333 / (E-1800,E) 2.720556, clipped at 10.
- Entry inputs: T_over_R 2.0000, R 60, side -1, hr 19.1000, tosess_end 414.00.
- Members (z, p, rank c): LightGBM -3.650287 / 0.025326 / 0.117381; logistic -3.004018 / 0.047245 / 0.184722; extra trees 0.061623 / 0.061623 / 0.228906. Ensemble (mean of the three ranks c) = 0.177003. Flags LOW / MEDIUM / HIGH = 0 / 0 / 0.

## Case 8: KO-RVWB, night label 2026-02-10, trade 22, entry 2026-02-10 05:55:59 UTC, side 1, R 60 pts
- S1 er20 = 0.319328: last completed 5-minute bar label 2026-02-10T05:50:00.000000000 (bars labelled by open), close_last 25351.5, close 20 bars earlier 25313.5; ER = |close_last - close_20| / sum of the 20 absolute 5-minute close changes.
- S2 range2R = 0.083333: two completed 1-minute bars before the entry minute, high 25354.75, low 25349.75, / R 60.
- S3 sess_min = 415.983 (minutes from 18:00 ET session open to E). S4 stops_so_far = 2 (counted full stops of the night, all Asia books, closed before E). S5 book code = 1.
- S6/S7/S8 flow30/60/300 = 0.813333 / 0.702128 / 0.194030: side x (buy - sell)/(buy + sell) contracts: 30 s buy 68.0 sell 7.0; 60 s buy 80.0 sell 14.0; 300 s buy 240.0 sell 162.0; side 1.
- S9 volrate = 1.105449: contracts per second (E-60,E) 1.566667 / (E-1800,E) 1.417222, clipped at 10.
- Entry inputs: T_over_R 1.0000, R 60, side 1, hr 0.9167, tosess_end 65.00.
- Members (z, p, rank c): LightGBM -4.316360 / 0.013173 / 0.018632; logistic -3.393566 / 0.032497 / 0.034070; extra trees 0.030127 / 0.030127 / 0.031142. Ensemble (mean of the three ranks c) = 0.027948. Flags LOW / MEDIUM / HIGH = 0 / 0 / 0.

## Case 9: AS-RSI, night label 2026-06-17, trade 29, entry 2026-06-17 00:40:23 UTC, side 1, R 60 pts
- S1 er20 = 0.666833: last completed 5-minute bar label 2026-06-17T00:35:00.000000000 (bars labelled by open), close_last 30393.25, close 20 bars earlier 30060.0; ER = |close_last - close_20| / sum of the 20 absolute 5-minute close changes.
- S2 range2R = 0.145833: two completed 1-minute bars before the entry minute, high 30400.0, low 30391.25, / R 60.
- S3 sess_min = 160.383 (minutes from 18:00 ET session open to E). S4 stops_so_far = 0 (counted full stops of the night, all Asia books, closed before E). S5 book code = 3.
- S6/S7/S8 flow30/60/300 = 0.090909 / 0.000000 / 0.162651: side x (buy - sell)/(buy + sell) contracts: 30 s buy 12.0 sell 10.0; 60 s buy 22.0 sell 22.0; 300 s buy 193.0 sell 139.0; side 1.
- S9 volrate = 0.436364: contracts per second (E-60,E) 0.733333 / (E-1800,E) 1.680556, clipped at 10.
- Entry inputs: T_over_R 1.0000, R 60, side 1, hr 20.6667, tosess_end 320.00.
- Members (z, p, rank c): LightGBM -3.954968 / 0.018799 / 0.060687; logistic -3.471020 / 0.030148 / 0.016503; extra trees 0.042887 / 0.042887 / 0.093159. Ensemble (mean of the three ranks c) = 0.056783. Flags LOW / MEDIUM / HIGH = 0 / 0 / 0.

## Case 10: KO-V3B16, night label 2026-07-10, trade 89, entry 2026-07-10 04:00:02 UTC, side 1, R 60 pts
- S1 er20 = 0.367576: last completed 5-minute bar label 2026-07-10T03:55:00.000000000 (bars labelled by open), close_last 29932.25, close 20 bars earlier 29875.0; ER = |close_last - close_20| / sum of the 20 absolute 5-minute close changes.
- S2 range2R = 0.212500: two completed 1-minute bars before the entry minute, high 29933.75, low 29921.0, / R 60.
- S3 sess_min = 360.033 (minutes from 18:00 ET session open to E). S4 stops_so_far = 1 (counted full stops of the night, all Asia books, closed before E). S5 book code = 6.
- S6/S7/S8 flow30/60/300 = 0.500000 / -0.115646 / 0.171875: side x (buy - sell)/(buy + sell) contracts: 30 s buy 33.0 sell 11.0; 60 s buy 65.0 sell 82.0; 300 s buy 225.0 sell 159.0; side 1.
- S9 volrate = 2.880470: contracts per second (E-60,E) 2.450000 / (E-1800,E) 0.850556, clipped at 10.
- Entry inputs: T_over_R 1.0000, R 60, side 1, hr 0.0000, tosess_end 120.00.
- Members (z, p, rank c): LightGBM -2.703843 / 0.062747 / 0.379558; logistic -2.998809 / 0.047480 / 0.188981; extra trees 0.073757 / 0.073757 / 0.313814. Ensemble (mean of the three ranks c) = 0.294118. Flags LOW / MEDIUM / HIGH = 0 / 0 / 0.

## Case 11: AS-PNF, night label 2026-01-30, trade 53, entry 2026-01-30 00:06:33 UTC, side 1, R 45 pts
- S1 er20 = 0.044540: last completed 5-minute bar label 2026-01-30T00:00:00.000000000 (bars labelled by open), close_last 25989.25, close 20 bars earlier 25973.75; ER = |close_last - close_20| / sum of the 20 absolute 5-minute close changes.
- S2 range2R = 0.272222: two completed 1-minute bars before the entry minute, high 25991.25, low 25979.0, / R 45.
- S3 sess_min = 66.550 (minutes from 18:00 ET session open to E). S4 stops_so_far = 2 (counted full stops of the night, all Asia books, closed before E). S5 book code = 2.
- S6/S7/S8 flow30/60/300 = -0.444444 / -0.459459 / 0.109350: side x (buy - sell)/(buy + sell) contracts: 30 s buy 10.0 sell 26.0; 60 s buy 30.0 sell 81.0; 300 s buy 350.0 sell 281.0; side 1.
- S9 volrate = 0.880719: contracts per second (E-60,E) 1.850000 / (E-1800,E) 2.100556, clipped at 10.
- Entry inputs: T_over_R 1.0000, R 45, side 1, hr 19.1000, tosess_end 414.00.
- Members (z, p, rank c): LightGBM -2.408016 / 0.082563 / 0.484163; logistic -2.242229 / 0.096022 / 0.530210; extra trees 0.095170 / 0.095170 / 0.457546. Ensemble (mean of the three ranks c) = 0.490640. Flags LOW / MEDIUM / HIGH = 0 / 0 / 0.

## Case 12: KO-FIB, night label 2026-07-20, trade 2, entry 2026-07-19 22:13:33 UTC, side -1, R 30 pts
- S1 er20 = 0.175549: last completed 5-minute bar label 2026-07-19T22:05:00.000000000 (bars labelled by open), close_last 28739.5, close 20 bars earlier 28795.5; ER = |close_last - close_20| / sum of the 20 absolute 5-minute close changes.
- S2 range2R = 0.516667: two completed 1-minute bars before the entry minute, high 28732.0, low 28716.5, / R 30.
- S3 sess_min = 13.550 (minutes from 18:00 ET session open to E). S4 stops_so_far = 0 (counted full stops of the night, all Asia books, closed before E). S5 book code = 0.
- S6/S7/S8 flow30/60/300 = 0.705882 / 0.333333 / -0.036949: side x (buy - sell)/(buy + sell) contracts: 30 s buy 10.0 sell 58.0; 60 s buy 36.0 sell 72.0; 300 s buy 435.0 sell 404.0; side -1.
- S9 volrate = 0.830769: contracts per second (E-60,E) 1.800000 / (E-1800,E) 2.166667, clipped at 10.
- Entry inputs: T_over_R 4.0000, R 30, side -1, hr 18.2167, tosess_end 467.00.
- Members (z, p, rank c): LightGBM -1.604794 / 0.167313 / 0.827522; logistic -1.555241 / 0.174331 / 0.875433; extra trees 0.151349 / 0.151349 / 0.839233. Ensemble (mean of the three ranks c) = 0.847396. Flags LOW / MEDIUM / HIGH = 0 / 0 / 1.
