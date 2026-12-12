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
