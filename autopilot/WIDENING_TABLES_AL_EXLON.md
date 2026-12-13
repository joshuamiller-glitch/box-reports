# WIDENING PASS, ASIA AND LONDON IN-TRADE SETS (EX-LON, 13 Dec 2026; research only; exact K10 per-step tables v3H + v3, three-year training, 6-month half-life, rolling 2026 months, one act per trade at the earliest flagged step)

Eight single-model variants per action and session, each used as a score with the top-5 percent (LOW) and top-10 percent (MEDIUM) thresholds from its own training scores: ET_all (extra trees, 30 inputs), GBM_all (LightGBM, 30 inputs), GBM_mono_small (monotone LightGBM on 12 inputs: gbT, N1_pbR up; N4_chg30R, N5_chg60R down), GBM_shallow_all (4 leaves), GBM_deep_all (63 leaves), LOGIT_small (regularised logistic on the 12-input subset, target gain > 0), GBM3seed_path (3-seed average, 19 path / state inputs, no flow / futures), GBM3seed_all (3-seed average, 30 inputs). al_v3 = the shipped three-family vote team with 13 months of training. Asia: 12 test months; London: al_v3 could only be scored on 2026-04..12, so London variants are compared on those 9 months (ex0412 / pos0412).
CANDIDATE RULE (relay 0330Z): not worse than al_v3 at LOW AND more months positive at LOW AND MEDIUM positive or flat. EXACT dollars (K10 lots); small sample; none has an exact flag replay unless stated.

## ASIA_tighten_post (al_v3 at LOW +465, 6 months positive, 24 acts; at MEDIUM -205, 6 months positive; months 2026-01 onward)
| variant | LOW exact | LOW months pos | LOW acts | MEDIUM exact | MEDIUM months pos | candidate |
|---|---|---|---|---|---|---|
| ET_all | +445 | 7 of 12 | 82 | +6405 | 9 of 12 | no |
| GBM3seed_all | -22390 | 4 of 12 | 82 | -24840 | 4 of 12 | no |
| GBM3seed_path | +3810 | 8 of 12 | 72 | -20965 | 4 of 12 | no |
| GBM_all | +2725 | 7 of 12 | 80 | -31275 | 4 of 12 | no |
| GBM_deep_all | -27315 | 4 of 12 | 91 | -27140 | 4 of 12 | no |
| GBM_mono_small | +2155 | 8 of 12 | 64 | -13690 | 8 of 12 | no |
| GBM_shallow_all | -4195 | 7 of 12 | 64 | -13055 | 5 of 12 | no |
| LOGIT_small | -11905 | 5 of 12 | 70 | -5055 | 6 of 12 | no |

## ASIA_take (al_v3 at LOW -1500, 3 months positive, 13 acts; at MEDIUM -5020, 5 months positive; months 2026-01 onward)
| variant | LOW exact | LOW months pos | LOW acts | MEDIUM exact | MEDIUM months pos | candidate |
|---|---|---|---|---|---|---|
| ET_all | -26110 | 2 of 12 | 72 | -44955 | 3 of 12 | no |
| GBM3seed_all | -1900 | 6 of 12 | 50 | -5490 | 7 of 12 | no |
| GBM3seed_path | +4285 | 7 of 12 | 53 | -22970 | 5 of 12 | no |
| GBM_all | +11235 | 4 of 12 | 70 | +13760 | 6 of 12 | YES |
| GBM_deep_all | +11525 | 8 of 12 | 77 | +4565 | 8 of 12 | YES |
| GBM_mono_small | +9980 | 7 of 12 | 56 | +2845 | 7 of 12 | YES |
| GBM_shallow_all | +1265 | 6 of 12 | 46 | -14245 | 5 of 12 | no |
| LOGIT_small | -5765 | 7 of 12 | 34 | -10300 | 6 of 12 | no |

## ASIA_cut_half (al_v3 at LOW -4615, 6 months positive, 177 acts; at MEDIUM +12490, 7 months positive; months 2026-01 onward)
| variant | LOW exact | LOW months pos | LOW acts | MEDIUM exact | MEDIUM months pos | candidate |
|---|---|---|---|---|---|---|
| ET_all | -34345 | 4 of 12 | 367 | -80000 | 2 of 12 | no |
| GBM3seed_all | -16050 | 7 of 12 | 367 | -5665 | 6 of 12 | no |
| GBM3seed_path | -19840 | 3 of 12 | 197 | -76885 | 3 of 12 | no |
| GBM_all | +20080 | 7 of 12 | 355 | -4485 | 8 of 12 | no |
| GBM_deep_all | -8530 | 6 of 12 | 377 | -80140 | 4 of 12 | no |
| GBM_mono_small | -10370 | 7 of 12 | 160 | -14150 | 6 of 12 | no |
| GBM_shallow_all | -72015 | 2 of 12 | 374 | -37860 | 7 of 12 | no |
| LOGIT_small | -13360 | 7 of 12 | 219 | -76175 | 5 of 12 | no |

## LONDON_tighten_post (al_v3 at LOW +0, 0 months positive, 0 acts; at MEDIUM +0, 0 months positive; months 2026-04 onward)
| variant | LOW exact | LOW months pos | LOW acts | MEDIUM exact | MEDIUM months pos | candidate |
|---|---|---|---|---|---|---|
| ET_all | -3445 | 4 of 9 | 28 | -2535 | 3 of 9 | no |
| GBM3seed_all | +3545 | 5 of 9 | 32 | +3795 | 4 of 9 | YES |
| GBM3seed_path | +1530 | 3 of 9 | 36 | +5605 | 5 of 9 | YES |
| GBM_all | +5415 | 3 of 9 | 25 | +915 | 5 of 9 | YES |
| GBM_deep_all | -3630 | 5 of 9 | 32 | +2615 | 4 of 9 | no |
| GBM_mono_small | -4930 | 4 of 9 | 36 | -4540 | 3 of 9 | no |
| GBM_shallow_all | +2315 | 4 of 9 | 30 | +4995 | 5 of 9 | YES |
| LOGIT_small | +5020 | 4 of 9 | 22 | +7920 | 6 of 9 | YES |

## LONDON_take (al_v3 at LOW +1710, 1 months positive, 1 acts; at MEDIUM +1710, 1 months positive; months 2026-04 onward)
| variant | LOW exact | LOW months pos | LOW acts | MEDIUM exact | MEDIUM months pos | candidate |
|---|---|---|---|---|---|---|
| ET_all | -2165 | 4 of 9 | 30 | -14860 | 4 of 9 | no |
| GBM3seed_all | -5990 | 4 of 9 | 31 | -2845 | 5 of 9 | no |
| GBM3seed_path | -900 | 5 of 9 | 37 | -635 | 4 of 9 | no |
| GBM_all | +3170 | 5 of 9 | 30 | +8690 | 6 of 9 | YES |
| GBM_deep_all | -1260 | 4 of 9 | 35 | +6565 | 5 of 9 | no |
| GBM_mono_small | -4100 | 4 of 9 | 38 | +2050 | 6 of 9 | no |
| GBM_shallow_all | +4935 | 4 of 9 | 41 | +2240 | 5 of 9 | YES |
| LOGIT_small | -830 | 2 of 9 | 12 | +4215 | 5 of 9 | no |

## LONDON_cut_half (al_v3 at LOW -9420, 4 months positive, 39 acts; at MEDIUM -19465, 1 months positive; months 2026-04 onward)
| variant | LOW exact | LOW months pos | LOW acts | MEDIUM exact | MEDIUM months pos | candidate |
|---|---|---|---|---|---|---|
| ET_all | -17470 | 0 of 9 | 103 | -17030 | 2 of 9 | no |
| GBM3seed_all | -24165 | 2 of 9 | 153 | -53940 | 1 of 9 | no |
| GBM3seed_path | -20815 | 3 of 9 | 118 | -47195 | 0 of 9 | no |
| GBM_all | -29600 | 1 of 9 | 144 | -37070 | 1 of 9 | no |
| GBM_deep_all | -9745 | 4 of 9 | 154 | -19035 | 3 of 9 | no |
| GBM_mono_small | -11695 | 2 of 9 | 92 | -35635 | 0 of 9 | no |
| GBM_shallow_all | -25670 | 2 of 9 | 141 | -26775 | 2 of 9 | no |
| LOGIT_small | +0 | 0 of 9 | 0 | +0 | 0 of 9 | no |

