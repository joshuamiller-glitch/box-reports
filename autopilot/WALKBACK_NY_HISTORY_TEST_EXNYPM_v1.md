# HISTORY TEST FOR THE NY RUNNER TIGHTEN MODEL (EX-NYPM, 12 Dec 2026; relay 2005Z; path / label simulation on EXGATE v7 labels, Sunday cap lots, NOT exact)
Model: ONE LightGBM value regression per training set (the stop-to-entry gain of each post-half step, stops per lot), same 30 inputs (TEAM_NYPM_V1 + prints), dial thresholds from the training scores of that set; acts at the first step whose score clears the dial; scored on the same 9 rolling unseen months (Mar-Nov 2026) and on the last 8 weeks held out (fit ends before 19 Oct). Training sets: L3 / L6 = the last 3 / 6 months before the test start, ALL = everything before it, W3 / W6 / W12 = everything with recency weights (half-life 3 / 6 / 12 months). ONLY 12 MONTHS OF LABELS EXIST (1 Dec 2025 on): for test months before Dec 2026 + 12 the set "last 12 months" equals "everything", so L12 = ALL here; the 2024-07 to 2025-11 history labels (EX-GATE v7H, building) are needed to separate them. Team (3 families) not used here: one boosted learner per set, to isolate the effect of the training set.
Dollars = gain vs the engine of the stop-to-entry action (what the model adds), summed over the unseen months; pos = months with a gain.

## NY AM
| training set | MEDIUM: total over 9 months | acts | positive months | worst month | HIGH: total | acts | positive months | worst month | last 8 weeks held out MEDIUM | HIGH |
|---|---|---|---|---|---|---|---|---|---|---|
| L3 | +49,754 | 53 | 9 of 9 | +669 | +78,807 | 469 | 7 of 9 | -7,975 | +3,460 | +17,054 |
| L6 | +78,555 | 95 | 8 of 9 | -170 | +86,285 | 556 | 7 of 9 | -7,120 | +11,085 | +15,869 |
| L12 (= ALL_EQ: only 12 months of labels exist) | +97,287 | 108 | 9 of 9 | +4,065 | +85,674 | 647 | 7 of 9 | -7,120 | +17,394 | +15,689 |
| ALL_EQ | +97,287 | 108 | 9 of 9 | +4,065 | +85,674 | 647 | 7 of 9 | -7,120 | +17,394 | +15,689 |
| HL3 | +103,370 | 114 | 9 of 9 | +24 | +87,718 | 633 | 7 of 9 | -5,840 | +15,639 | +12,424 |
| HL6 | +97,687 | 117 | 9 of 9 | +4,424 | +88,864 | 638 | 7 of 9 | -5,735 | +13,870 | +16,744 |
| HL12 | +98,041 | 113 | 9 of 9 | +4,580 | +88,447 | 643 | 8 of 9 | -6,825 | +13,880 | +18,698 |
Share of months each set is best at MEDIUM: HL3 4 of 9, ALL_EQ 2 of 9, L3 1 of 9, HL12 1 of 9, L6 1 of 9
Share of months each set is best at HIGH: HL6 4 of 9, L6 2 of 9, HL12 1 of 9, L3 1 of 9, ALL_EQ 1 of 9

## NY PM
| training set | MEDIUM: total over 9 months | acts | positive months | worst month | HIGH: total | acts | positive months | worst month | last 8 weeks held out MEDIUM | HIGH |
|---|---|---|---|---|---|---|---|---|---|---|
| L3 | +3,137 | 26 | 6 of 9 | -5,199 | +18,560 | 289 | 7 of 9 | -10,638 | +0 | +1,765 |
| L6 | +18,411 | 26 | 7 of 9 | -134 | +28,254 | 293 | 7 of 9 | -7,998 | +2,166 | +4,546 |
| L12 (= ALL_EQ: only 12 months of labels exist) | +12,281 | 31 | 7 of 9 | -4,739 | +24,645 | 294 | 7 of 9 | -9,149 | +2,300 | +4,697 |
| ALL_EQ | +12,281 | 31 | 7 of 9 | -4,739 | +24,645 | 294 | 7 of 9 | -9,149 | +2,300 | +4,697 |
| HL3 | +12,981 | 34 | 6 of 9 | -5,199 | +23,803 | 287 | 7 of 9 | -8,118 | +1,080 | +4,536 |
| HL6 | +11,880 | 29 | 6 of 9 | -5,199 | +24,468 | 289 | 7 of 9 | -8,089 | +1,080 | +7,007 |
| HL12 | +14,116 | 30 | 7 of 9 | -7,409 | +26,067 | 298 | 7 of 9 | -8,038 | +3,570 | +4,897 |
Share of months each set is best at MEDIUM: ALL_EQ 3 of 9, HL3 2 of 9, L6 2 of 9, L3 1 of 9, HL12 1 of 9
Share of months each set is best at HIGH: L6 4 of 9, L3 2 of 9, HL12 2 of 9, ALL_EQ 1 of 9

READ: (1) A 3-month window is the worst set at the MEDIUM dial on both sessions (NY AM +49.8k vs +97-103k for everything or tilted; NY PM +3.1k vs +12-18k): too little data for this model. (2) Everything, equal weight, and the recency-tilted sets are within about 5 percent of each other on NY AM (MEDIUM +97.3k ALL, +97.7k HL6, +98.0k HL12, +103.4k HL3; HIGH +85.7k, +88.9k, +88.4k, +87.7k); on NY PM L6 and HL12 lead at some dials and ALL / HL6 at others (MEDIUM +18.4k L6, +14.1k HL12, +12.3k ALL, +11.9k HL6; HIGH +28.3k L6, +26.1k HL12, +24.6k ALL, +24.5k HL6). The held-out 8 weeks are small (NY AM +12k to +19k, NY PM +0 to +7k per set) and do not separate them. (3) They are CLOSE, so by the relay rule the shipped fit is (e) with the 6-month half-life (HL6): all the data, tilted to now; HL6 is never the worst set at any dial on either session and has the best worst-month at HIGH on NY AM (-5.7k vs -7.1k for ALL). (4) The choice is only tested on 12 months of labels (L12 = ALL): rerun when the 2024-07 history labels land (EX-GATE v7H) to see whether older data helps or hurts, in particular for HL12 vs HL6.

WEEKLY RETRAIN PLAN (NY AM and NY PM): every Sunday after the close add the new week to the label set (the realistic perfect-manager labels for the week from the exact trade list), refit the three-family team on everything with weights 0.5 ^ (age in months / 6) (HL6), recompute the three dial thresholds from the new training scores, run the held-out check on the last 8 weeks of the previous fit (the same fit minus the newest 8 weeks) and refuse the new bundle if the stop-to-entry gain of the last 8 weeks at the MEDIUM dial turns negative on either session or if the number of acts per week changes by more than a factor 2; keep the previous bundle live otherwise. CHANGE THE HALF-LIFE when two consecutive Sundays show the 3-month half-life beating the 6-month one on the last 8 weeks held out by more than 20 percent of the gain (the market has moved: shorten to 3), or the 12-month beating 6-month by the same margin over four Sundays (the market is stable: lengthen); change the training window altogether if the 2024-07 history test (pending) shows older data hurting.
