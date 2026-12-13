# Mixed-family team table (W-OPS, from WALKBACK_FAMILY_TABLE_WOPS_HEAD_4.md; team chosen on first half of months, frozen; AUC on the rest)
Exact-checked status: NONE of these teams has an exact row yet except where noted. Read alone / adds = AUC; final team = frozen members. London table not built yet (members not posted).

| decision | read alone (best family AUC) | adds to team | final team (different families) | exact-checked |
|---|---|---|---|---|
| Asia cut60 | BOOST 0.876, FOREST 0.872, HAZARD 0.870, LINEAR 0.870, MLP 0.854, KNN 0.818 | +0.000 to +0.004 AUC (team 0.876) | HAZARD + RF + ENET; LOW 1.4 acts/wk prec 0.34, MED 6.2 / 0.45, HIGH 21.9 / 0.31 | no (KO-RVWB late cut lead has an exact row for single models: RF +51.9k history, 8 weeks -480) |
| Asia run60 | BOOST 0.790, FOREST 0.787, HAZARD 0.783, LINEAR 0.778 | +0.004 (team 0.792) | ET + LOGIT + XGB; LOW 1.1 / 0.45, MED 2.8 / 0.49, HIGH 7.4 / 0.51 | no |
| London | not built | | | London cut-all MLP +30.8k, ET +13.4k exact flag-list rows (single models) |
| NY AM run60 | LOGIT 0.791, ET 0.789, LGBM 0.783, SURV 0.761 | +0.003 (team 0.792) | LOGIT + ET + SURV + LGBM; LOW 3.3 / 1.00, MED 6.3 / 1.00, HIGH 15.5 / 0.98 | no (path-trained NY runner v002 failed its exact cell: not recommended) |
| NY PM run60 | LOGIT 0.755, ENET 0.749, ET 0.740 | LOGIT +0.017 (team 0.757) | LOGIT + ET; LOW 2.5 / 0.93, MED 5.0 / 0.90, HIGH 7.2 / 0.93 | no |

Notes: GRU and KNN get no seat; AUC adds of 0.003 or less mean the team is about equal to the best single model. All rows leak_check PENDING until training code is audited. A model is not a ship candidate until its flags have an exact row.
