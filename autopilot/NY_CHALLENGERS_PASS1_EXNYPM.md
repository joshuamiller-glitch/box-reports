# NY challengers pass 1, before the half (EX-NYPM, 13 Dec 2026). Exact K10 step tables v3H+v3, rolling 2026 months + last 8 weeks, single-member score, dial = top 5% (LOW) / 10% (MEDIUM) of training scores, first step above threshold per trade, HL6. gain = exact $ over rolling 2026; months+ = months > 0 / months with an act; last8 acts/$.
Kinds: stopclf = boosted classifier, question "will this trade end in a full stop" (score P(stop), cut when high); stoplogit = regularised logistic, same question, 17 inputs; knn = 60 look-alikes, mean exact gain; mlp = 32-16 net, 17 inputs.

## NYAM tighten_pre_m50
| kind | LOW gain | months+ | last8 | MEDIUM gain | months+ | last8 |
|---|---|---|---|---|---|---|
| stopclf | -80040 | 3/11 | 44/5975 | -137670 | 2/11 | 81/20890 |
| stoplogit | -125445 | 4/11 | 41/11060 | -133565 | 3/11 | 67/19675 |
| knn | 11420 | 6/11 | 28/-5260 | -59890 | 5/11 | 56/-3095 |
| mlp | -7870 | 3/11 | 35/-19515 | -9810 | 4/11 | 62/-19065 |

## NYAM tighten_pre_m25
| kind | LOW gain | months+ | last8 | MEDIUM gain | months+ | last8 |
|---|---|---|---|---|---|---|
| stopclf | -102810 | 3/11 | 45/13450 | -141125 | 3/11 | 73/21380 |
| stoplogit | -134920 | 3/11 | 41/13175 | -179190 | 2/11 | 65/15270 |
| knn | -67995 | 3/11 | 23/17725 | -61390 | 3/11 | 41/10520 |
| mlp | -22910 | 4/11 | 21/-18155 | -82430 | 3/11 | 31/-11685 |

## NYAM cut_half
| kind | LOW gain | months+ | last8 | MEDIUM gain | months+ | last8 |
|---|---|---|---|---|---|---|
| stopclf | -55580 | 4/11 | 39/-1275 | -88830 | 3/11 | 64/13410 |
| stoplogit | -75315 | 3/11 | 39/5700 | -85205 | 2/11 | 64/4580 |
| knn | -29475 | 4/11 | 26/2760 | -73340 | 1/11 | 46/-2320 |
| mlp | -79535 | 3/11 | 35/-5880 | -120340 | 2/11 | 54/-11875 |

## NYPM tighten_pre_m50
| kind | LOW gain | months+ | last8 | MEDIUM gain | months+ | last8 |
|---|---|---|---|---|---|---|
| stopclf | -8233 | 5/11 | 25/-18853 | 31449 | 7/11 | 45/-24538 |
| stoplogit | -21005 | 3/11 | 32/-11268 | -14672 | 5/11 | 51/-21628 |
| knn | 14783 | 7/11 | 23/-6153 | 27185 | 7/11 | 36/-4793 |
| mlp | -10476 | 5/11 | 12/6772 | -2967 | 7/11 | 22/-5158 |

## NYPM tighten_pre_m25
| kind | LOW gain | months+ | last8 | MEDIUM gain | months+ | last8 |
|---|---|---|---|---|---|---|
| stopclf | 20197 | 7/11 | 25/337 | 32154 | 7/11 | 44/-29113 |
| stoplogit | -35665 | 2/11 | 30/-19018 | -2342 | 5/11 | 50/-36103 |
| knn | 7098 | 6/11 | 22/-26150 | 13253 | 7/11 | 36/-28165 |
| mlp | -6131 | 7/11 | 26/-9100 | 11909 | 6/11 | 37/-5565 |

## NYPM cut_half
| kind | LOW gain | months+ | last8 | MEDIUM gain | months+ | last8 |
|---|---|---|---|---|---|---|
| stopclf | 12333 | 8/11 | 24/-7717 | 18421 | 7/11 | 45/-18317 |
| stoplogit | -21539 | 1/11 | 31/-8507 | -17826 | 5/11 | 51/-19572 |
| knn | 31728 | 8/11 | 31/-15350 | 4679 | 6/11 | 48/-22300 |
| mlp | -14246 | 4/11 | 21/-8000 | -28956 | 4/11 | 46/-13430 |

Verdict: NY AM before the half: every kind loses on rolling 2026 (except knn LOW on tighten_pre -0.5R +11k, last8 -5k): NO READ, the pre-half sets stay LOW / OFF. NY PM: some rolling-positive cells (stopclf tighten_pre -0.25R MEDIUM +32.2k, stopclf -0.5R MEDIUM +31.4k, knn cut_half LOW +31.7k, knn -0.5R MEDIUM +27.2k) but every one is negative on the last 8 weeks: LEAD only, no seat, nothing replaces v4/v5. Next (after the 06:00Z freeze): survival/hazard, per-book/per-regime, HMM regime models, change-point, sequence model, bandit; CatBoost/XGBoost only in a new isolated venv.
