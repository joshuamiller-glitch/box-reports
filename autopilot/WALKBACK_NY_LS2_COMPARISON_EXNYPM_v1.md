# LABEL SET 2 ("spot the loser", EXGATE v8) vs LABEL SET 1 FOR THE NY AM RUNNER HAZARD TEAM (EX-NYPM, 12 Dec 2026; path sim at cap lots, NOT exact; 16 rolling unseen months Jul 2025 - Nov 2026, expanding fit with the 6-month half-life, three classifiers (Extra Trees, LightGBM, logistic), vote 2 of 3 and each alone; dial thresholds from the training scores)
| dial | policy | LS1 gain (acts, positive months of 16) | LS2 gain (acts, positive months of 16) |
|---|---|---|---|
| MEDIUM | vote2of3 | +55,750 (2297, 12) | +87,958 (1516, 10) |
| MEDIUM | ET | +53,400 (2303, 11) | +80,483 (1466, 10) |
| MEDIUM | LGBM | +51,236 (2355, 12) | +84,253 (1676, 10) |
| MEDIUM | LOGIT | +52,450 (2176, 11) | +90,831 (1496, 11) |
| HIGH | vote2of3 | +57,033 (2486, 9) | +80,598 (1988, 10) |
| HIGH | ET | +53,208 (2492, 9) | +80,598 (1939, 10) |
| HIGH | LGBM | +57,018 (2491, 11) | +77,828 (2139, 10) |
| HIGH | LOGIT | +57,392 (2459, 10) | +78,179 (1968, 10) |

READ: Training the hazard classifier on the "spot the loser" labels (the runner that returns to entry) instead of the hindsight-perfect-manager labels raises the NY AM stop-to-entry gain from +55.8k to +88.0k at MEDIUM (vote 2 of 3; AUC 0.80 to 0.88) with fewer acts (1,516 against 2,297 steps) and fewer false alarms: the label matters. The value-regression team of the shipped bundle (+174.6k over the same months, option (b) in NY_WL05_VS_MODEL_OPTIONS_EXNYPM.md) still beats both hazard classifiers: the value head is trained on the dollars of the action itself, which is the quantity LS2 approximates. NY PM and the pre-half cut on LS2 are running (results to follow).

## ADDED: NY PM and the pre-half cut (same method)
### NY PM stop to entry (runner)
| dial | policy | LS1 gain (acts, positive months of 16) | LS2 gain (acts, positive months of 16) |
|---|---|---|---|
| MEDIUM | vote2of3 | +8,566 (988, 9) | +19,485 (769, 9) |
| MEDIUM | ET | +12,571 (996, 9) | +20,815 (763, 9) |
| MEDIUM | LGBM | +11,384 (996, 9) | +19,485 (903, 9) |
| MEDIUM | LOGIT | +5,911 (940, 9) | +25,478 (687, 10) |
| HIGH | vote2of3 | +16,745 (1038, 9) | +20,815 (932, 9) |
| HIGH | ET | +17,925 (1045, 9) | +20,815 (919, 9) |
| HIGH | LGBM | +20,295 (1041, 10) | +20,815 (1018, 9) |
| HIGH | LOGIT | +19,080 (1010, 10) | +19,485 (885, 9) |

### NY AM cut all before the half
| dial | policy | LS1 gain (acts, positive months of 16) | LS2 gain (acts, positive months of 16) |
|---|---|---|---|
| MEDIUM | vote2of3 | -915,641 (4761, 2) | -867,497 (3579, 3) |
| MEDIUM | ET | -971,456 (4799, 1) | -853,153 (3702, 3) |
| MEDIUM | LGBM | -872,451 (4742, 3) | -859,417 (3729, 4) |
| MEDIUM | LOGIT | -911,140 (4693, 3) | -999,593 (3568, 2) |
| HIGH | vote2of3 | -1,040,976 (4861, 2) | -1,004,847 (4318, 3) |
| HIGH | ET | -1,049,276 (4864, 2) | -1,003,151 (4331, 3) |
| HIGH | LGBM | -1,032,876 (4858, 2) | -1,012,256 (4394, 3) |
| HIGH | LOGIT | -1,045,826 (4850, 2) | -1,047,603 (4294, 3) |
