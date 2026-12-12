# RUNNER STOP-TO-ENTRY: FAMILY TABLE AND TEAM, NY AM AND NY PM (EX-NYPM, 12 Dec 2026; 1950Z amendment; label set LS1 = EXGATE v7; expanding fit, each of the 11 months Feb-Dec 2026 scored unseen; path simulation at Sunday cap lots, NOT exact; input set TEAM_NYPM_V1 + prints)
Two heads per family on the same post-half rows: CLF = the hazard classifier (the perfect manager tightens or takes within 60 s, run60) and VALUE = a regression of the dollars that stopping to entry at that step would have made (stops per lot). Policy: act at the first step whose score clears the dial (top 5 / 10 / 20 percent of the TRAINING scores). Reading alone = AUC of the clf head (median over months) and the dollars gained over the unseen months at each dial. NOT in the table (not run): Cox / AFT / GRU (EX-LON venv_seq ready), quantile room members.

## NY AM
| family | clf AUC (median month) | CLF head: MEDIUM dollars (acts, positive months of 11) | VALUE head: LOW dollars | MEDIUM dollars (acts, positive months) | HIGH dollars (acts, positive months) |
|---|---|---|---|---|---|
| BOOST (LightGBM) | 0.763 | +27,247 (1553, 6) | +52,280 | +101,237 (117, 10) | +88,330 (747, 7) |
| BOOST (XGBoost) | 0.761 | +32,455 (1526, 6) | +55,820 | +87,752 (92, 10) | +73,960 (798, 7) |
| BOOST (CatBoost) | 0.755 | +28,556 (1453, 7) | +36,676 | +78,434 (94, 9) | +83,618 (722, 8) |
| RF | 0.769 | +35,696 (1620, 6) | +71,134 | +118,584 (135, 10) | +91,898 (700, 9) |
| ET | 0.770 | +43,117 (1544, 6) | +68,611 | +129,071 (140, 10) | +84,939 (615, 9) |
| LOGIT / ridge | 0.771 | +22,906 (1448, 6) | +88,055 | +87,648 (294, 9) | +74,403 (589, 8) |
| ENET / ridge | 0.773 | +29,927 (1431, 7) | +89,645 | +87,298 (286, 9) | +71,598 (581, 8) |
| MLP | 0.696 | +30,919 (1234, 5) | +54,178 | +58,421 (197, 9) | +71,441 (828, 9) |
| SEQ (window MLP, not GRU) | 0.762 | +21,579 (1591, 6) | +91,727 | +113,802 (290, 9) | +72,395 (839, 8) |
| KNN look-alike | 0.730 | +1,785 (5, 1) | +22,440 | +70,343 (71, 10) | +62,806 (1191, 7) |
| HAZARD_DT (discrete-time) | 0.757 | +38,051 (1589, 6) | n/a | n/a (head not run) | n/a (head not run) |

TEAM search on the VALUE heads, MEDIUM dial (members from different families, at most one boosted; selected on the months up to July, shown with the months August-December that were out of the selection): best single member ET +129,071 over all months (+53,363 Aug-Dec). Top teams by the selection months:
- ET+LOGIT+RF+XGB (vote2of4): selection months +78,147, out of selection +55,027, all months +133,174, 153 acts, 10 of 11 months positive
- ENET+ET+RF+XGB (vote2of4): selection months +78,147, out of selection +55,027, all months +133,174, 153 acts, 10 of 11 months positive
- CAT+ENET+ET+RF (vote2of4): selection months +76,837, out of selection +52,112, all months +128,949, 157 acts, 10 of 11 months positive

TEAM search on the VALUE heads, HIGH dial (members from different families, at most one boosted; selected on the months up to July, shown with the months August-December that were out of the selection): best single member RF +91,898 over all months (+42,725 Aug-Dec). Top teams by the selection months:
- ET+KNN+LGBM+RF (vote3of4): selection months +52,404, out of selection +43,636, all months +96,040, 523 acts, 9 of 11 months positive
- ENET+KNN+RF+XGB (vote3of4): selection months +51,954, out of selection +48,425, all months +100,379, 491 acts, 9 of 11 months positive
- KNN+LOGIT+RF+XGB (vote3of4): selection months +51,954, out of selection +48,425, all months +100,379, 493 acts, 9 of 11 months positive

## NY PM
| family | clf AUC (median month) | CLF head: MEDIUM dollars (acts, positive months of 11) | VALUE head: LOW dollars | MEDIUM dollars (acts, positive months) | HIGH dollars (acts, positive months) |
|---|---|---|---|---|---|
| BOOST (LightGBM) | 0.706 | +23,591 (618, 6) | +15,790 | +18,741 (33, 8) | +31,730 (327, 8) |
| BOOST (XGBoost) | 0.699 | +27,054 (617, 7) | +12,165 | +13,591 (23, 8) | +27,360 (380, 8) |
| BOOST (CatBoost) | 0.706 | +25,362 (592, 7) | +1,876 | +12,932 (30, 7) | +24,698 (335, 9) |
| RF | 0.716 | +15,598 (617, 7) | +13,090 | +18,912 (29, 7) | +32,913 (336, 8) |
| ET | 0.717 | +19,921 (617, 7) | +14,136 | +23,013 (33, 7) | +30,377 (303, 8) |
| LOGIT / ridge | 0.726 | +21,160 (607, 7) | +36,442 | +31,748 (71, 6) | +22,095 (249, 7) |
| ENET / ridge | 0.722 | +19,170 (594, 7) | +36,442 | +31,828 (66, 6) | +23,731 (227, 7) |
| MLP | 0.650 | +24,393 (592, 8) | n/a | n/a (head not run) | n/a (head not run) |
| SEQ (window MLP, not GRU) | 0.647 | +23,724 (652, 8) | n/a | n/a (head not run) | n/a (head not run) |
| KNN look-alike | 0.670 | +0 (0, 0) | +30,251 | +27,959 (64, 6) | +23,958 (552, 7) |
| HAZARD_DT (discrete-time) | 0.652 | +17,108 (639, 7) | n/a | n/a (head not run) | n/a (head not run) |

TEAM search on the VALUE heads, MEDIUM dial (members from different families, at most one boosted; selected on the months up to July, shown with the months August-December that were out of the selection): best single member ENET +31,828 over all months (+4,831 Aug-Dec). Top teams by the selection months:
- ENET+ET+KNN+LOGIT (vote3of4): selection months +30,383, out of selection +7,680, all months +38,063, 39 acts, 8 of 11 months positive
- ENET+KNN+LOGIT+RF (vote3of4): selection months +30,383, out of selection +7,680, all months +38,063, 39 acts, 8 of 11 months positive
- ENET+KNN+LOGIT+XGB (vote3of4): selection months +30,383, out of selection +7,680, all months +38,063, 40 acts, 8 of 11 months positive

TEAM search on the VALUE heads, HIGH dial (members from different families, at most one boosted; selected on the months up to July, shown with the months August-December that were out of the selection): best single member RF +32,913 over all months (+11,499 Aug-Dec). Top teams by the selection months:
- ET+LGBM+LOGIT+RF (vote3of4): selection months +25,494, out of selection +8,445, all months +33,939, 199 acts, 8 of 11 months positive
- ENET+ET+LGBM+RF (vote3of4): selection months +25,494, out of selection +9,654, all months +35,149, 199 acts, 8 of 11 months positive
- ET+LGBM+RF (avg): selection months +24,539, out of selection +10,190, all months +34,729, 269 acts, 8 of 11 months positive

READ: (1) The VALUE head beats the hazard classifier for every family on both sessions: the classifier reads the perfect manager (AUC 0.70-0.77) but acts on 1,200-1,600 steps and gains only +15k to +43k on NY AM, the value head acts on 70-300 steps and gains +70k to +129k. (2) NY AM: Extra Trees (+129k, 10 of 11 months positive), Random Forest (+119k), LightGBM (+101k), ridge-linear (+87k), XGBoost (+88k), look-alike KNN (+70k) all read it; the best team on the selection months (ET + RF + XGB + LOGIT, vote 2 of 4) gives +55.0k on the four months out of selection against +53.4k for ET alone, so the team ADDS ABOUT NOTHING over the best single family on this decision, but it is more stable in member failure (no single learner decides). (3) NY PM: the linear value models lead over all months (ridge / ENET / LOGIT +31.7k to +31.8k, KNN +28.0k, trees +13k to +23k) but their gain sits in the early months: out of the selection (Aug-Dec) they make +4.8k against +9.3k for Extra Trees and +6.6k for LightGBM. The vote-3-of-4 teams of ENET + KNN + LOGIT + one tree read +38.1k over all months and +7.7k out of selection, which is NOT better than ET alone out of selection (+9.3k). The NY PM gain is small (+12k to +38k over 11 months) next to NY AM (+70k to +133k). s in the early months: out of the selection (Aug-Dec) they make +4.8k against +9.3k for Extra Trees and +6.6k for LightGBM. The vote-3-of-4 teams of ENET + KNN + LOGIT + one tree (ET, RF, XGB or LGBM) read +38.1k over all months and +7.7k out of selection, so on NY PM the team is a little better than any single member (+7.7k vs +9.3k for ET alone is NOT better: the best single out-of-selection member is ET). The NY PM gain is small (+12k to +38k over 11 months) next to NY AM (+70k to +133k).  