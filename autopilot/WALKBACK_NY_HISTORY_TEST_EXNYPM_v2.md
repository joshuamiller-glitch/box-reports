# HISTORY TEST v2 FOR THE NY RUNNER TIGHTEN MODEL, WITH THE 2024-07 HISTORY LABELS (EX-NYPM, 12 Dec 2026; supersedes v1; labels EXGATE v7H (2024-07-01..2025-11-24, 74 Mondays) + v7 (2025-12-01..2026-12-07): NY AM 7,895 trades, NY PM 3,421; path simulation at Sunday cap lots, NOT exact)
Same method as v1 (one LightGBM value regression per training set, 30 inputs, dial thresholds from the training scores, first step whose score clears the dial); now 16 rolling unseen months Jul 2025 - Nov 2026 and the last 8 weeks held out, and the sets can be told apart: L12 = the last 12 months, L24 = the last 24 months, ALL_EQ = everything before the test month since Jul 2024 (13-29 months), HL3 / HL6 / HL12 = everything with recency weights (half-life 3 / 6 / 12 months), L3 / L6.

## NY AM
| training set | MEDIUM: total over 16 months | acts | positive months | worst month | HIGH: total | acts | positive months | worst month | last 8 weeks held out MEDIUM | HIGH |
|---|---|---|---|---|---|---|---|---|---|---|
| L3 | +49,712 | 156 | 13 of 16 | -6,206 | +86,573 | 947 | 11 of 16 | -7,975 | +3,460 | +17,054 |
| L6 | +107,433 | 193 | 15 of 16 | -170 | +111,823 | 955 | 12 of 16 | -6,774 | +11,085 | +15,869 |
| L12 | +145,482 | 242 | 15 of 16 | -595 | +104,582 | 1004 | 11 of 16 | -5,014 | +13,870 | +15,763 |
| L24 | +141,856 | 272 | 13 of 16 | -2,040 | +102,662 | 907 | 12 of 16 | -6,315 | +14,979 | +7,445 |
| ALL_EQ (everything, since Jul 2024) | +143,372 | 268 | 13 of 16 | -2,040 | +107,402 | 902 | 12 of 16 | -6,315 | +17,939 | +11,913 |
| HL3 | +154,941 | 309 | 15 of 16 | -15 | +111,868 | 947 | 12 of 16 | -6,265 | +16,844 | +18,843 |
| HL6 | +155,417 | 273 | 16 of 16 | +710 | +103,105 | 911 | 11 of 16 | -5,071 | +20,664 | +11,324 |
| HL12 | +159,752 | 260 | 15 of 16 | -2,760 | +104,910 | 928 | 12 of 16 | -6,455 | +15,785 | +11,365 |
Share of months each set is best at MEDIUM: L12 5 of 16, L6 3 of 16, HL12 3 of 16, HL3 3 of 16, ALL_EQ 2 of 16
Share of months each set is best at HIGH: HL3 4 of 16, L12 3 of 16, L6 3 of 16, ALL_EQ 2 of 16, HL12 2 of 16, HL6 1 of 16, L3 1 of 16

## NY PM
| training set | MEDIUM: total over 16 months | acts | positive months | worst month | HIGH: total | acts | positive months | worst month | last 8 weeks held out MEDIUM | HIGH |
|---|---|---|---|---|---|---|---|---|---|---|
| L3 | +14,137 | 41 | 12 of 16 | -5,199 | +15,743 | 501 | 10 of 16 | -10,638 | +0 | +1,765 |
| L6 | +25,535 | 42 | 12 of 16 | -815 | +30,315 | 513 | 11 of 16 | -7,998 | +2,166 | +4,546 |
| L12 | +31,891 | 66 | 13 of 16 | -5,784 | +20,695 | 450 | 11 of 16 | -9,599 | +3,490 | +7,237 |
| L24 | +40,526 | 93 | 13 of 16 | -1,902 | +24,887 | 474 | 11 of 16 | -5,634 | +4,650 | +7,297 |
| ALL_EQ (everything, since Jul 2024) | +42,746 | 95 | 13 of 16 | -1,902 | +24,942 | 485 | 11 of 16 | -5,634 | +7,041 | +5,456 |
| HL3 | +41,518 | 109 | 13 of 16 | -8,454 | +27,486 | 432 | 11 of 16 | -8,113 | +5,881 | +4,286 |
| HL6 | +38,101 | 94 | 13 of 16 | -4,989 | +31,721 | 449 | 11 of 16 | -7,229 | +3,460 | +7,776 |
| HL12 | +43,461 | 93 | 13 of 16 | -3,484 | +28,921 | 465 | 11 of 16 | -7,059 | +7,041 | +7,776 |
Share of months each set is best at MEDIUM: HL3 4 of 16, L12 3 of 16, ALL_EQ 3 of 16, L6 3 of 16, L3 1 of 16, HL12 1 of 16, L24 1 of 16
Share of months each set is best at HIGH: HL12 3 of 16, L3 3 of 16, HL3 3 of 16, ALL_EQ 2 of 16, L6 2 of 16, HL6 2 of 16, L12 1 of 16

READ: (1) The older data HELPS: with 2024-07 labels the NY AM MEDIUM gain over 16 months is +143k to +160k for everything / recency-tilted sets against +50k to +107k for the 3- and 6-month windows (L3 is again the worst); L12 +145k and L24 +142k. (2) The recency-weighted sets are at or near the top on both sessions: NY AM MEDIUM HL12 +159.8k, HL6 +155.4k, HL3 +154.9k vs ALL +143.4k; HL6 is the only set positive in all 16 months at MEDIUM (worst month +0.7k) and has the best last-8-weeks result at MEDIUM (+20.7k vs +17.9k for ALL). NY PM MEDIUM HL12 +43.5k, ALL +42.7k, HL3 +41.5k, HL6 +38.1k; HIGH HL6 +31.7k, L6 +30.3k, HL12 +28.9k, ALL +24.9k. (3) All close except the short windows, so SHIP (e) WITH THE 6-MONTH HALF-LIFE (HL6) for both sessions, as the relay rule says; HL12 is within 3 percent on NY AM and 14 percent better on NY PM MEDIUM: if a later check on the last 8 weeks favours HL12 for NY PM, switch that session. (4) HOW FAR BACK: NY AM and NY PM labels exist from 2024-07-01 (74 + 53 = 127 Mondays, the exact K10 trade lists reach 2024-07-01; 2023-09 is not available for NY).
