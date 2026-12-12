# ASIA / LONDON BOOK TABLE, FINAL RECIPE COLUMNS (EX-LON, Sat 12 Dec; tape / chain-level, not exact engine)

Ten books run TOGETHER at the relay table plan lots (so S3 reads the loss of any table book), 12 months Dec 2025 - Nov 2026; each row is that book's trades inside the ten-book run. Cells: largest loss / full-stop$ / worst day / max drawdown / income (all in k, tape). Cap 10k; clip = R/2 at 0.5 (my 2-minute-bar definition); S3 = 0.5x after a same-side loss >= 8k within 1 h; T1 = sell half at open <= -R/3 or -R/2 (runner books KO-FIB and KO-FADE exempt). Max drawdown and worst day are the book's own share of the ten-book run (they do not add up to the book total).

| book | bare | cap | cap+clip | cap+clip+S3 | cap+clip+S3+T1(-R/3) | cap+clip+S3+T1(-R/2) | cap+S3+T1(-R/3), no clip |
|---|---|---|---|---|---|---|---|
| AS-RSI | -21.7 / -1930 / -65.2 / 168 / +1102 | -9.6 / -858 / -29.0 / 75 / +490 | -9.6 / -694 / -19.3 / 63 / +493 | -9.6 / -629 / -19.3 / 68 / +437 | -6.5 / -447 / -13.0 / 46 / +288 | -7.3 / -502 / -14.5 / 51 / +389 | -6.5 / -510 / -21.1 / 52 / +307 |
| LO-CRUDE | -43.3 / -2599 / -101.4 / 248 / +1163 | -9.0 / -541 / -21.1 / 52 / +242 | -9.0 / -516 / -21.1 / 49 / +231 | -9.0 / -505 / -17.5 / 48 / +223 | -6.7 / -381 / -13.9 / 40 / +202 | -7.3 / -415 / -15.7 / 41 / +197 | -6.7 / -398 / -13.9 / 43 / +214 |
| AS-PNF | -16.3 / -6271 / -122.9 / 348 / +825 | -10.0 / -3832 / -75.1 / 212 / +504 | -10.0 / -3194 / -57.0 / 200 / +474 | -10.0 / -2947 / -47.3 / 198 / +348 | -10.0 / -2155 / -40.0 / 132 / +393 | -10.0 / -2394 / -44.7 / 147 / +399 | -10.0 / -2486 / -41.2 / 150 / +429 |
| AS-FADE | -2.7 / -1770 / -19.4 / 33 / +330 | -2.7 / -1770 / -19.4 / 33 / +330 | -2.7 / -1490 / -16.4 / 26 / +306 | -2.7 / -1402 / -17.4 / 28 / +270 | -2.7 / -1089 / -13.4 / 27 / +208 | -2.7 / -1183 / -13.7 / 26 / +246 | -2.7 / -1285 / -14.3 / 26 / +234 |
| LO-BOND | -14.4 / -1948 / -37.6 / 113 / +303 | -9.6 / -1299 / -25.1 / 76 / +202 | -9.6 / -1265 / -25.1 / 90 / +187 | -9.6 / -1231 / -22.2 / 84 / +142 | -6.5 / -845 / -15.5 / 54 / +176 | -7.3 / -950 / -17.9 / 53 / +211 | -6.5 / -867 / -16.5 / 54 / +188 |
| KO-RVWB | -21.7 / -7287 / -109.1 / 398 / +1490 | -9.6 / -3239 / -48.5 / 177 / +662 | -9.6 / -2887 / -36.1 / 138 / +680 | -9.6 / -2658 / -29.8 / 146 / +614 | -6.7 / -1894 / -23.8 / 102 / +532 | -8.1 / -2126 / -27.8 / 87 / +482 | -7.2 / -2011 / -29.5 / 124 / +489 |
| KO-FIB | -10.9 / -6347 / -169.2 / 609 / +505 | -9.7 / -5642 / -150.4 / 541 / +449 | -9.7 / -3973 / -75.2 / 362 / +535 | -9.7 / -3682 / -75.2 / 325 / +543 | -9.7 / -3842 / -75.2 / 337 / +543 | -9.7 / -3840 / -75.2 / 337 / +536 | -9.7 / -5056 / -109.1 / 483 / +541 |
| KO-FADE | -7.2 / -535 / -42.2 / 44 / +371 | -7.2 / -535 / -42.2 / 44 / +371 | -7.2 / -513 / -42.2 / 44 / +372 | -7.2 / -492 / -34.9 / 45 / +358 | -7.2 / -510 / -42.2 / 45 / +364 | -7.2 / -510 / -42.2 / 45 / +362 | -7.2 / -484 / -34.9 / 45 / +363 |
| kolnb09 | -7.2 / -680 / -34.7 / 59 / +286 | -7.2 / -680 / -34.7 / 59 / +286 | -7.2 / -640 / -31.8 / 58 / +264 | -7.2 / -635 / -30.9 / 57 / +264 | -4.9 / -433 / -21.7 / 40 / +170 | -5.5 / -484 / -24.3 / 45 / +210 | -5.0 / -455 / -23.4 / 42 / +184 |
| KO-V3B16 | -10.8 / -423 / -13.2 / 38 / +238 | -9.6 / -376 / -11.8 / 33 / +212 | -9.6 / -361 / -11.8 / 30 / +216 | -9.6 / -349 / -11.8 / 29 / +225 | -6.5 / -239 / -9.1 / 24 / +154 | -7.3 / -268 / -10.4 / 27 / +163 | -6.5 / -236 / -9.1 / 32 / +146 |
| ALL TEN | -43.3 / -29789 / -282.0 / 1018 / +6613 | -10.0 / -18771 / -158.8 / 694 / +3748 | -10.0 / -15533 / -110.7 / 400 / +3756 | -10.0 / -14530 / -115.4 / 379 / +3425 | -10.0 / -11833 / -96.2 / 309 / +3031 | -10.0 / -12672 / -102.5 / 334 / +3194 | -10.0 / -13789 / -125.4 / 466 / +3095 |

## T1 per book: -R/3 vs -R/2 vs none, and the equal-income delta vs the book's own lots ladder (worst day k / max DD k / full-stop M; + = better than a plain lots cut at the same income; "above/below" = outside the ladder)

- AS-RSI: noT1: income +437k, EQ +6.6 / -1.1 / +0.14 | T1(-R/3): income +288k, EQ +4.0 / -2.1 / +0.06 | T1(-R/2): income +389k, EQ +8.5 / +8.2 / +0.18
- LO-CRUDE: noT1: income +223k, EQ +2.0 / -0.2 / -0.01 | T1(-R/3): income +202k, EQ +3.7 / +2.6 / +0.07 | T1(-R/2): income +197k, EQ +1.5 / +0.7 / +0.03
- AS-PNF: noT1: income +348k, EQ +4.6 / -51.7 / -0.30 | T1(-R/3): income +393k, EQ +18.6 / +33.9 / +0.83 | T1(-R/2): income +399k, EQ +14.7 / +21.1 / +0.64
- AS-FADE: noT1: income +270k, EQ -1.6 / -1.3 / +0.05 | T1(-R/3): income +208k, EQ -1.2 / -6.5 / +0.03 | T1(-R/2): income +246k, EQ +0.8 / -2.1 / +0.14
- LO-BOND: noT1: income +142k, EQ -4.5 / -30.5 / -0.32 | T1(-R/3): income +176k, EQ +6.4 / +12.4 / +0.29 | T1(-R/2): income +211k, EQ +8.3 / +26.3 / +0.41
- KO-RVWB: noT1: income +614k, EQ +15.2 / +18.4 / +0.34 | T1(-R/3): income +532k, EQ +15.2 / +40.7 / +0.71 | T1(-R/2): income +482k, EQ +7.5 / +42.2 / +0.23
- KO-FIB (RUNNER BOOK: T1 exempt, the three columns are the same except via the other books' S3 timing): p+clip+S3: income +543k, above the ladder | +T1(-R/3): income +543k, above the ladder | +T1(-R/2): income +536k, above the ladder
- KO-FADE (RUNNER BOOK: T1 exempt, the three columns are the same except via the other books' S3 timing): noT1: income +358k, EQ +5.7 / -2.3 / +0.02 | T1(-R/3): income +364k, EQ -0.8 / -1.6 / +0.01 | T1(-R/2): income +362k, EQ -1.1 / -1.9 / +0.01
- kolnb09: noT1: income +264k, EQ +1.2 / -2.1 / -0.01 | T1(-R/3): income +170k, EQ -1.0 / -4.8 / -0.03 | T1(-R/2): income +210k, EQ +1.2 / -2.3 / +0.01
- KO-V3B16: noT1: income +225k, EQ +0.7 / +6.1 / +0.05 | T1(-R/3): income +154k, EQ -0.6 / -0.2 / +0.03 | T1(-R/2): income +163k, EQ -1.3 / -1.3 / +0.02