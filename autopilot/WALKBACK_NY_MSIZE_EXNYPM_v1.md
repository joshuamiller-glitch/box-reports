# M-SIZE FOR NY: HALF SIZE ON THE RISKIEST ENTRIES (EX-NYPM, 12 Dec 2026; exact K10 trade lists EXGATE_NYAM_K10_item2_ON_trades.csv and EXGATE_NYPM_K10_trades_v1.csv, 11,317 trades Jul 2024 - 9 Dec 2026; entry inputs on W-OPS section C definitions: S1 er20, S2 range2R, S3 sess_min (via et_min), S4 counted full stops, S5 book, S6-S8 flow30/60/300 strictly before the entry second, S9 volrate, plus the 7 entry inputs; row = one ENTRY)
TARGET: the trade ends at a full stop (stop order at 0.9 stop or worse, averaged over its lots) WITHOUT EVER reaching 0.25 stop in favour: 10.5% of NY AM entries, 8.3% of NY PM entries. ACTION: halve the lots (round half up, min 1; after the cap) on the entries scoring in the top 10 / 20 percent of the TRAINING scores; the halved trade earns half its net dollars (fees scale with lots). Evaluation: rolling unseen months, each month scored by a model fitted on all earlier months (needs 6 months of history): NY AM 23 unseen months (Jan 2025 - Dec 2026, the last one partial), NY PM 22; income = sum of the K10 list net dollars with the halving applied; day = ET date. KNN dropped (distance-weighted probabilities tie: it flagged 2,567-6,468 entries).
Engine over the unseen months: see the columns. READ AUC: weak. NY AM 0.60-0.62, NY PM 0.65-0.68 (a model that reads the straight stops at entry from entry-time inputs barely beats chance).

## NY AM: engine income over the unseen months 1,095,169; worst day -28,615; largest loss -9,759; sum of the 15 worst days -287,531
| family | share halved | entries halved | share of halved that were straight stops (base rate 0.160 at the mean) | AUC | income change | worst day | largest loss | 15 worst days sum | gain on the 15 worst days |
|---|---|---|---|---|---|---|---|---|---|
| LGBM | 10pct | 652 | 0.169 | 0.599 | -38,933 | -20,346 | -9,759 | -252,543 | +34,988 |
| LGBM | 20pct | 1483 | 0.152 | 0.599 | -132,136 | -20,285 | -9,759 | -246,162 | +41,369 |
| XGB | 10pct | 757 | 0.165 | 0.601 | -30,015 | -22,287 | -9,759 | -256,019 | +31,511 |
| XGB | 20pct | 1530 | 0.156 | 0.601 | -67,452 | -19,810 | -9,759 | -247,696 | +39,834 |
| CAT | 10pct | 640 | 0.177 | 0.606 | +2,459 | -20,792 | -9,759 | -264,624 | +22,907 |
| CAT | 20pct | 1624 | 0.153 | 0.606 | -119,983 | -20,285 | -9,759 | -241,111 | +46,419 |
| RF | 10pct | 734 | 0.159 | 0.613 | -76,672 | -21,785 | -9,759 | -257,843 | +29,688 |
| RF | 20pct | 1501 | 0.155 | 0.613 | -140,703 | -20,531 | -9,759 | -246,755 | +40,776 |
| ET | 10pct | 687 | 0.167 | 0.623 | -61,443 | -22,868 | -9,759 | -268,198 | +19,333 |
| ET | 20pct | 1370 | 0.165 | 0.623 | -129,412 | -23,490 | -9,759 | -240,041 | +47,490 |
| LOGIT | 10pct | 799 | 0.190 | 0.622 | +30,321 | -24,337 | -9,639 | -263,193 | +24,338 |
| LOGIT | 20pct | 1477 | 0.162 | 0.622 | -86,402 | -23,490 | -9,639 | -252,059 | +35,472 |
| MLP | 10pct | 571 | 0.128 | 0.517 | -4,398 | -29,085 | -9,759 | -277,662 | +9,869 |
| MLP | 20pct | 1204 | 0.120 | 0.517 | -71,368 | -31,546 | -9,759 | -281,279 | +6,251 |
| TEAM3 | 10pct | 770 | 0.173 | 0.620 | -44,492 | -21,785 | -9,759 | -255,058 | +32,473 |
| TEAM3 | 20pct | 1507 | 0.164 | 0.620 | -74,781 | -23,490 | -9,639 | -242,531 | +44,999 |

## NY PM: engine income over the unseen months 320,503; worst day -25,716; largest loss -9,689; sum of the 15 worst days -225,972
| family | share halved | entries halved | share of halved that were straight stops (base rate 0.135 at the mean) | AUC | income change | worst day | largest loss | 15 worst days sum | gain on the 15 worst days |
|---|---|---|---|---|---|---|---|---|---|
| LGBM | 10pct | 308 | 0.140 | 0.657 | +6,334 | -23,495 | -9,689 | -216,084 | +9,888 |
| LGBM | 20pct | 665 | 0.140 | 0.657 | -20,569 | -23,495 | -9,689 | -206,524 | +19,448 |
| XGB | 10pct | 468 | 0.137 | 0.649 | -16,988 | -23,495 | -9,689 | -204,007 | +21,964 |
| XGB | 20pct | 762 | 0.139 | 0.649 | -36,673 | -22,236 | -9,689 | -194,409 | +31,563 |
| CAT | 10pct | 393 | 0.132 | 0.652 | -14,089 | -23,495 | -9,689 | -213,969 | +12,003 |
| CAT | 20pct | 822 | 0.131 | 0.652 | -15,530 | -23,495 | -9,639 | -196,869 | +29,103 |
| RF | 10pct | 329 | 0.146 | 0.671 | -773 | -23,357 | -9,639 | -213,262 | +12,710 |
| RF | 20pct | 653 | 0.145 | 0.671 | -5,032 | -23,495 | -9,639 | -204,010 | +21,962 |
| ET | 10pct | 316 | 0.136 | 0.668 | -13,189 | -23,495 | -9,689 | -220,127 | +5,845 |
| ET | 20pct | 632 | 0.150 | 0.668 | -18,245 | -23,495 | -9,689 | -209,272 | +16,700 |
| LOGIT | 10pct | 339 | 0.150 | 0.667 | -18,073 | -22,236 | -9,689 | -215,236 | +10,736 |
| LOGIT | 20pct | 629 | 0.151 | 0.667 | -37,053 | -21,876 | -9,689 | -203,059 | +22,913 |
| MLP | 10pct | 285 | 0.081 | 0.485 | +12,405 | -25,716 | -9,689 | -220,085 | +5,887 |
| MLP | 20pct | 557 | 0.081 | 0.485 | -10,617 | -24,607 | -9,689 | -217,069 | +8,903 |
| TEAM3 | 10pct | 360 | 0.150 | 0.677 | -14,576 | -23,495 | -9,689 | -219,454 | +6,517 |
| TEAM3 | 20pct | 664 | 0.151 | 0.677 | -27,074 | -22,236 | -9,689 | -200,591 | +25,381 |

READ (best manager found per session, whatever it captures): NY AM: the LOGIT member halving the riskiest 10 percent is the only family that gains income AND cuts the bad days: +30.3k income over 23 months, worst day -24.3k against -28.6k, the 15 worst days -263.2k against -287.5k (+24.3k saved), largest loss -9.64k against -9.76k; 799 entries halved of which 19 percent were straight stops (base 10.5 percent). CatBoost 10 percent is about flat on income (+2.5k) with +23k on the 15 worst days. The tree and neural members and the team average LOSE income (-30k to -141k) because most flagged entries are NOT straight stops (14-19 percent); halving 20 percent loses -67k to -141k everywhere. NY PM: LightGBM 10 percent +6.3k (worst day -23.5k against -25.7k, 15 worst days +9.9k), MLP 10 percent +12.4k (15 worst days +5.9k); the other families and the team lose 1k to 37k. The average team (LGBM + RF + LOGIT) is worse than its best member: the members make the SAME mistakes here (high-vol, trend-day entries look risky and are also the big winners). So: a half-size rule on 10 percent of NY AM entries has a thin positive case with the linear model (+30k income, -24k on the worst day) and no case with the tree team; it reduces the worst-day numbers by 15 percent at the cost of income in every other cell. NOT a ship candidate; a lead for NY AM LOGIT 10 percent, to be repeated on label sets beyond the K10 lists. Parity cases and inputs: MODEL_TEAM_PARITY_MSIZE_EXNYPM.csv (pending).
