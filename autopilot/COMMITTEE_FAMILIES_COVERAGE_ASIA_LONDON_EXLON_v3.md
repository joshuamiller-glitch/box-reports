# COMMITTEE_FAMILIES_COVERAGE_ASIA_LONDON_EXLON_v1 (EX-LON; orders 1740Z / 1748Z / 1753Z; walk-forward, matched act rate, shrunk k = 25; research only)
Status 2026-12-15 (v3): early-cut (cut3) baselines run (first-second, random-second, state-only, same act rate 0.158, both walk-forward splits). The Asia early-cut cell now names the stop-300 member (the shipped AS_cut3_h300s) as a WINNER; the family table below does not contain it as a row because the shipped pack was built before the table. The new-input (momentum / first-passage) give-back families are on GIVEBACK_STATE_TABLE_ASIA_LONDON_EXLON_v1.md.

**Early cut, Asia: WINNER: stop-300 (the shipped AS_cut3_h300s), vs state-only +0.21 / +0.38, vs the live set +0.11 / +0.105; 17 families tried; best-of-N caveat: the number of variants tried is 17 + the stop-300 head (and the retrains with momentum / first-passage inputs, 8 variants, did not beat it on both splits).** Named row (s1 / s2, matched act rate 0.158, about 12 fires per 100 on s1 and 11 on s2, floor met): stop-300 member right 0.876 / 0.920 (shrunk 0.859 / 0.880; EARLY_CUT_ASIA_LONDON_EXLON_v1.md); live set 0.766 / 0.815; state-only 0.579-0.664 / 0.531-0.538 (best row 0.664 on s1); random-second 0.522 / 0.593. First-second never fires at this rate with K = 5 (0 fires). s2 is 465 trades, about 50 fires, so the s2 margin is small-sample; s1 (1,817 trades, about 220 fires) is the main evidence.


## cut3 / ASIA: families tried 17 of 17 listed (first, rand, state, logit, spline, et, rf, mlp, lgbm, knn, haz300, haz900, quant, iforest, lgbm_fp, logit_fp, lgbm_book); not yet run: none
Reference: live set (oof) s1 right 0.766 / s2 0.815 at the matched rate 0.158 (EARLY_CUT page); stop-300 member 0.876 / 0.920
| family | label / weighting | s1 fires per 100 | s1 right | s1 shrunk | s2 fires | s2 right | s1 median fire s |
|---|---|---|---|---|---|---|---|
| first | y / fixed | 0.0 | - | - | 0 | - | - |
| first | y / halflife | 0.0 | - | - | 0 | - | - |
| first | y / last6m | 0.0 | - | - | 0 | - | - |
| rand | y / fixed | 12.3 | 0.522 | - | 54 | 0.593 | 279.0 |
| rand | y / halflife | 12.3 | 0.522 | - | 54 | 0.593 | 279.0 |
| rand | y / last6m | 12.3 | 0.522 | - | 54 | 0.593 | 279.0 |
| state | y / fixed | 11.8 | 0.579 | - | 49 | 0.531 | 395.0 |
| state | y / halflife | 11.6 | 0.630 | - | 52 | 0.538 | 371.0 |
| state | y / last6m | 11.6 | 0.664 | - | 39 | 0.436 | 304.0 |
| logit | stop300 / fixed | 11.9 | 0.899 | - | 45 | 0.911 | 312.0 |
| logit | stop300 / halflife | 12.0 | 0.894 | - | 46 | 0.935 | 315.0 |
| logit | stop300 / last6m | 12.0 | 0.899 | - | 43 | 0.907 | 314.0 |
| logit | y / fixed | 12.7 | 0.704 | - | 53 | 0.811 | 1022.0 |
| logit | y / halflife | 12.8 | 0.733 | - | 50 | 0.840 | 1152.0 |
| logit | y / last6m | 12.4 | 0.748 | - | 50 | 0.860 | 1147.5 |
| spline | stop300 / fixed | 11.7 | 0.901 | - | 47 | 0.979 | 290.0 |
| spline | stop300 / halflife | 11.7 | 0.892 | - | 47 | 0.936 | 292.0 |
| spline | stop300 / last6m | 11.8 | 0.902 | - | 45 | 0.933 | 282.0 |
| spline | y / fixed | 13.2 | 0.757 | - | 59 | 0.915 | 633.0 |
| spline | y / halflife | 13.3 | 0.690 | - | 60 | 0.900 | 936.0 |
| spline | y / last6m | 12.7 | 0.749 | - | 55 | 0.909 | 730.0 |
| et | stop300 / fixed | 12.1 | 0.886 | - | 54 | 0.926 | 442.0 |
| et | stop300 / halflife | 12.5 | 0.882 | - | 52 | 0.942 | 337.5 |
| et | stop300 / last6m | 12.4 | 0.889 | - | 54 | 0.944 | 351.5 |
| et | y / fixed | 12.7 | 0.771 | - | 53 | 0.887 | 646.0 |
| et | y / halflife | 13.0 | 0.801 | - | 55 | 0.891 | 734.0 |
| et | y / last6m | 12.8 | 0.836 | - | 54 | 0.926 | 712.0 |
| rf | stop300 / fixed | 12.2 | 0.905 | - | 51 | 0.941 | 456.0 |
| rf | stop300 / halflife | 12.3 | 0.888 | - | 52 | 0.904 | 305.0 |
| rf | stop300 / last6m | 11.7 | 0.877 | - | 51 | 0.922 | 301.5 |
| rf | y / fixed | 9.3 | 0.686 | - | 54 | 0.944 | 1185.0 |
| rf | y / halflife | 10.8 | 0.777 | - | 55 | 0.927 | 664.0 |
| rf | y / last6m | 12.1 | 0.840 | - | 50 | 0.920 | 721.0 |
| mlp | stop300 / fixed | 11.8 | 0.851 | - | 46 | 0.891 | 324.0 |
| mlp | stop300 / halflife | 11.6 | 0.843 | - | 46 | 0.848 | 359.5 |
| mlp | stop300 / last6m | 12.8 | 0.780 | - | 49 | 0.816 | 455.5 |
| mlp | y / fixed | 12.8 | 0.682 | - | 48 | 0.896 | 1008.0 |
| mlp | y / halflife | 13.4 | 0.643 | - | 50 | 0.800 | 1333.5 |
| mlp | y / last6m | 11.8 | 0.716 | - | 40 | 0.800 | 914.0 |
| lgbm | stop300 / fixed | 11.9 | 0.829 | - | 47 | 0.894 | 326.0 |
| lgbm | stop300 / halflife | 12.4 | 0.863 | - | 44 | 0.886 | 319.5 |
| lgbm | stop300 / last6m | 12.4 | 0.827 | - | 45 | 0.889 | 299.0 |
| lgbm | y / fixed | 11.7 | 0.653 | - | 48 | 0.875 | 982.0 |
| lgbm | y / halflife | 11.9 | 0.576 | - | 52 | 0.788 | 1053.0 |
| lgbm | y / last6m | 12.0 | 0.656 | - | 48 | 0.812 | 961.0 |
| knn | y / fixed | 8.3 | 0.567 | - | 31 | 0.871 | 989.5 |
| knn | y / halflife | 16.2 | 0.701 | - | 43 | 0.721 | 848.0 |
| knn | y / last6m | 14.7 | 0.637 | - | 42 | 0.762 | 970.0 |
| haz300 | stop300 / fixed | 12.2 | 0.851 | - | 48 | 0.917 | 329.5 |
| haz300 | stop300 / halflife | 12.4 | 0.831 | - | 47 | 0.851 | 302.0 |
| haz300 | stop300 / last6m | 12.1 | 0.804 | - | 48 | 0.896 | 297.0 |
| haz900 | stop900 / fixed | 11.7 | 0.873 | - | 46 | 0.848 | 280.0 |
| haz900 | stop900 / halflife | 11.8 | 0.808 | - | 47 | 0.830 | 258.0 |
| haz900 | stop900 / last6m | 11.7 | 0.840 | - | 43 | 0.837 | 258.0 |
| quant | yv / fixed | 13.0 | 0.572 | - | 57 | 0.737 | 1188.0 |
| quant | yv / halflife | 13.2 | 0.611 | - | 50 | 0.680 | 1042.0 |
| quant | yv / last6m | 12.7 | 0.609 | - | 50 | 0.760 | 1165.5 |
| iforest | y / fixed | 10.9 | 0.808 | - | 38 | 0.711 | 192.0 |
| iforest | y / halflife | 10.7 | 0.758 | - | 41 | 0.780 | 96.5 |
| iforest | y / last6m | 10.8 | 0.777 | - | 42 | 0.714 | 186.0 |
| lgbm_fp | y / fixed | 13.1 | 0.693 | - | 53 | 0.906 | 1002.5 |
| lgbm_fp | y / halflife | 12.9 | 0.647 | - | 53 | 0.830 | 1043.0 |
| lgbm_fp | y / last6m | 13.9 | 0.679 | - | 54 | 0.889 | 1042.0 |
| logit_fp | y / fixed | 11.1 | 0.713 | - | 49 | 0.857 | 930.0 |
| logit_fp | y / halflife | 11.8 | 0.706 | - | 45 | 0.778 | 957.5 |
| logit_fp | y / last6m | 11.4 | 0.739 | - | 45 | 0.822 | 790.0 |
| lgbm_book | y / fixed | 11.9 | 0.593 | - | 43 | 0.721 | 1131.0 |
| lgbm_book | y / halflife | 11.8 | 0.579 | - | 46 | 0.609 | 971.0 |
| lgbm_book | y / last6m | 12.5 | 0.643 | - | 46 | 0.609 | 966.0 |
Best baseline right: s1 0.664, s2 0.593. WINNERS (families tried 17 + the stop-300 head): stop-300 member (shipped AS_cut3_h300s) 0.876 / 0.920, see the named row above; none among the 17 table families

## cut3 / LONDON: families tried 10 of 17 listed (first, rand, state, logit, haz300, haz900, quant, iforest, logit_fp, lgbm_book); not yet run: spline, et, rf, mlp, lgbm, knn, lgbm_fp
**London early cut: no clear gain.** Right about 0.55 for the best London members against state-only 0.25-0.27 on s1 but 0.44-0.56 on s2 (random-second 0.39 / 0.38); the s2 sample is 8-9 fires, so the read is inconclusive in words: more than the baselines on s1, not separable on s2. The London families still to run (spline, rf, knn, mlp, lgbm_fp and others) were queued on box 1 on cores 0-3 and are not in this version.
Reference: live cut3 right 0.553 pooled (V1 read-out)
| family | label / weighting | s1 fires per 100 | s1 right | s1 shrunk | s2 fires | s2 right | s1 median fire s |
|---|---|---|---|---|---|---|---|
| first | y / fixed | 0.0 | - | - | 0 | - | - |
| first | y / halflife | 0.0 | - | - | 0 | - | - |
| first | y / last6m | 0.0 | - | - | 0 | - | - |
| rand | y / fixed | 16.0 | 0.392 | - | 8 | 0.375 | 340.0 |
| rand | y / halflife | 16.0 | 0.392 | - | 8 | 0.375 | 340.0 |
| rand | y / last6m | 16.0 | 0.392 | - | 8 | 0.375 | 340.0 |
| state | y / fixed | 14.8 | 0.267 | - | 9 | 0.444 | 401.0 |
| state | y / halflife | 16.6 | 0.248 | - | 9 | 0.556 | 399.0 |
| state | y / last6m | 14.8 | 0.267 | - | 10 | 0.600 | 931.5 |
| logit | stop300 / fixed | 14.8 | 0.556 | - | 8 | 0.875 | 556.5 |
| logit | stop300 / halflife | 14.3 | 0.575 | - | 9 | 0.889 | 574.0 |
| logit | stop300 / last6m | 14.3 | 0.552 | - | 8 | 0.875 | 585.0 |
| logit | y / fixed | 15.3 | 0.548 | - | 9 | 0.556 | 1759.0 |
| logit | y / halflife | 15.5 | 0.511 | - | 8 | 0.625 | 1972.0 |
| logit | y / last6m | 15.3 | 0.484 | - | 7 | 0.429 | 1975.0 |
| haz300 | stop300 / fixed | 15.0 | 0.538 | - | 9 | 0.778 | 416.0 |
| haz300 | stop300 / halflife | 14.6 | 0.573 | - | 8 | 0.875 | 463.0 |
| haz300 | stop300 / last6m | 15.0 | 0.560 | - | 8 | 0.875 | 419.0 |
| haz900 | stop900 / fixed | 15.0 | 0.571 | - | 9 | 0.778 | 278.0 |
| haz900 | stop900 / halflife | 14.6 | 0.551 | - | 7 | 0.571 | 400.0 |
| haz900 | stop900 / last6m | 15.1 | 0.511 | - | 9 | 0.667 | 463.5 |
| quant | yv / fixed | 14.8 | 0.544 | - | 7 | 0.571 | 1646.0 |
| quant | yv / halflife | 15.3 | 0.570 | - | 9 | 0.556 | 1463.0 |
| quant | yv / last6m | 15.0 | 0.505 | - | 8 | 0.500 | 1443.0 |
| iforest | y / fixed | 14.3 | 0.540 | - | 10 | 0.800 | 426.0 |
| iforest | y / halflife | 14.3 | 0.517 | - | 9 | 0.778 | 521.0 |
| iforest | y / last6m | 14.1 | 0.605 | - | 9 | 0.667 | 721.0 |
| logit_fp | y / fixed | 14.8 | 0.456 | - | 9 | 0.444 | 1908.0 |
| logit_fp | y / halflife | 15.1 | 0.435 | - | 7 | 0.571 | 1946.0 |
| logit_fp | y / last6m | 15.1 | 0.478 | - | 8 | 0.250 | 1847.5 |
| lgbm_book | y / fixed | 15.3 | 0.484 | - | 8 | 0.750 | 2277.0 |
| lgbm_book | y / halflife | 14.6 | 0.404 | - | 7 | 0.429 | 1831.0 |
| lgbm_book | y / last6m | 15.5 | 0.479 | - | 8 | 0.250 | 1746.0 |
Best baseline right: s1 0.392, s2 0.600. WINNERS (families tried 10): none

## take / ASIA: families tried 17 of 17 listed (first, rand, state, logit, spline, et, rf, mlp, lgbm, knn, haz300, haz900, quant, iforest, lgbm_fp, logit_fp, lgbm_book); not yet run: none
Reference: live take_v1h committee right 0.532 pooled (V1 read-out), fires 22 per 100
| family | label / weighting | s1 fires per 100 | s1 right | s1 shrunk | s2 fires | s2 right | s1 median fire s |
|---|---|---|---|---|---|---|---|
| first | y / fixed | 22.4 | 0.356 | 0.356 | 10 | 0.100 | 648.5 |
| first | y / halflife | 22.4 | 0.356 | 0.356 | 10 | 0.100 | 648.5 |
| first | y / last6m | 22.4 | 0.356 | 0.356 | 10 | 0.100 | 648.5 |
| rand | y / fixed | 21.3 | 0.404 | 0.394 | 10 | 0.300 | 1421.0 |
| rand | y / halflife | 21.3 | 0.404 | 0.394 | 10 | 0.300 | 1421.0 |
| rand | y / last6m | 21.3 | 0.404 | 0.394 | 10 | 0.300 | 1421.0 |
| state | y / fixed | 21.3 | 0.485 | 0.459 | 15 | 0.733 | 2716.0 |
| state | y / halflife | 21.3 | 0.465 | 0.443 | 18 | 0.556 | 2716.0 |
| state | y / last6m | 21.3 | 0.485 | 0.459 | 14 | 0.714 | 2716.0 |
| logit | y / fixed | 21.8 | 0.554 | 0.515 | 15 | 0.733 | 1353.0 |
| logit | y / halflife | 22.0 | 0.588 | 0.542 | 14 | 0.714 | 1391.0 |
| logit | y / last6m | 22.0 | 0.588 | 0.542 | 14 | 0.643 | 1372.0 |
| spline | y / fixed | 22.0 | 0.559 | 0.519 | 14 | 0.643 | 2033.0 |
| spline | y / halflife | 22.2 | 0.505 | 0.476 | 14 | 0.643 | 2792.0 |
| spline | y / last6m | 22.0 | 0.480 | 0.456 | 14 | 0.714 | 1995.0 |
| et | y / fixed | 22.2 | 0.534 | 0.499 | 14 | 0.500 | 2842.0 |
| et | y / halflife | 22.2 | 0.466 | 0.444 | 15 | 0.667 | 3077.0 |
| et | y / last6m | 22.0 | 0.431 | 0.416 | 14 | 0.571 | 3110.5 |
| rf | y / fixed | 22.2 | 0.485 | 0.460 | 15 | 0.600 | 2982.0 |
| rf | y / halflife | 22.2 | 0.437 | 0.421 | 14 | 0.500 | 3158.0 |
| rf | y / last6m | 22.2 | 0.379 | 0.374 | 15 | 0.733 | 2614.0 |
| mlp | y / fixed | 21.8 | 0.426 | 0.412 | 15 | 0.533 | 2491.0 |
| mlp | y / halflife | 22.0 | 0.451 | 0.432 | 14 | 0.571 | 2240.0 |
| mlp | y / last6m | 41.2 | 0.414 | 0.407 | 22 | 0.545 | 1763.0 |
| lgbm | y / fixed | 22.2 | 0.485 | 0.460 | 14 | 0.714 | 2669.0 |
| lgbm | y / halflife | 22.2 | 0.437 | 0.421 | 15 | 0.600 | 2565.0 |
| lgbm | y / last6m | 22.2 | 0.417 | 0.405 | 15 | 0.533 | 2646.0 |
| knn | y / fixed | 23.1 | 0.533 | 0.499 | 19 | 0.684 | 2184.0 |
| knn | y / halflife | 25.4 | 0.492 | 0.468 | 14 | 0.643 | 2193.0 |
| knn | y / last6m | 25.4 | 0.373 | 0.370 | 15 | 0.533 | 2621.0 |
| haz300 | stop300 / fixed | 22.0 | 0.333 | 0.338 | 15 | 0.467 | 1526.0 |
| haz300 | stop300 / halflife | 22.0 | 0.363 | 0.361 | 15 | 0.467 | 2239.0 |
| haz300 | stop300 / last6m | 62.1 | 0.378 | 0.377 | 14 | 0.571 | 1165.5 |
| haz900 | stop900 / fixed | 22.2 | 0.369 | 0.366 | 14 | 0.429 | 545.0 |
| haz900 | stop900 / halflife | 22.0 | 0.382 | 0.377 | 15 | 0.400 | 585.0 |
| haz900 | stop900 / last6m | 22.0 | 0.333 | 0.338 | 14 | 0.571 | 538.5 |
| quant | yv / fixed | 21.8 | 0.317 | 0.325 | 14 | 0.214 | 2848.0 |
| quant | yv / halflife | 21.8 | 0.347 | 0.348 | 14 | 0.500 | 3688.0 |
| quant | yv / last6m | 22.0 | 0.294 | 0.306 | 15 | 0.200 | 3473.5 |
| iforest | y / fixed | 21.8 | 0.465 | 0.444 | 14 | 0.500 | 1025.0 |
| iforest | y / halflife | 21.8 | 0.465 | 0.444 | 14 | 0.429 | 1109.0 |
| iforest | y / last6m | 22.0 | 0.480 | 0.456 | 14 | 0.429 | 1134.0 |
| lgbm_fp | y / fixed | 22.0 | 0.520 | 0.487 | 15 | 0.667 | 2581.5 |
| lgbm_fp | y / halflife | 22.0 | 0.431 | 0.416 | 14 | 0.500 | 2494.0 |
| lgbm_fp | y / last6m | 22.0 | 0.461 | 0.440 | 14 | 0.500 | 2607.5 |
| logit_fp | y / fixed | 22.0 | 0.510 | 0.479 | 15 | 0.667 | 1265.0 |
| logit_fp | y / halflife | 22.0 | 0.588 | 0.542 | 14 | 0.643 | 1422.5 |
| logit_fp | y / last6m | 22.0 | 0.588 | 0.542 | 15 | 0.600 | 1621.0 |
| lgbm_book | y / fixed | 21.8 | 0.475 | 0.452 | 14 | 0.500 | 2741.0 |
| lgbm_book | y / halflife | 22.0 | 0.402 | 0.393 | 15 | 0.600 | 2479.0 |
| lgbm_book | y / last6m | 22.2 | 0.388 | 0.382 | 14 | 0.500 | 2583.0 |
Best baseline right: s1 0.485, s2 0.733. WINNERS (families tried 17): none

## take / LONDON: families tried 17 of 17 listed (first, rand, state, logit, spline, et, rf, mlp, lgbm, knn, haz300, haz900, quant, iforest, lgbm_fp, logit_fp, lgbm_book); not yet run: none
Reference: live take_v1h committee right 0.490 pooled, 21 per 100
| family | label / weighting | s1 fires per 100 | s1 right | s1 shrunk | s2 fires | s2 right | s1 median fire s |
|---|---|---|---|---|---|---|---|
| first | y / fixed | 22.0 | 0.286 | 0.286 | 4 | 0.750 | 735.0 |
| first | y / halflife | 22.0 | 0.286 | 0.286 | 4 | 0.750 | 735.0 |
| first | y / last6m | 22.0 | 0.286 | 0.286 | 4 | 0.750 | 735.0 |
| rand | y / fixed | 20.5 | 0.365 | 0.340 | 4 | 0.500 | 1400.5 |
| rand | y / halflife | 20.5 | 0.365 | 0.340 | 4 | 0.500 | 1400.5 |
| rand | y / last6m | 20.5 | 0.365 | 0.340 | 4 | 0.500 | 1400.5 |
| state | y / fixed | 19.3 | 0.429 | 0.380 | 2 | 0.000 | 1811.0 |
| state | y / halflife | 20.1 | 0.392 | 0.357 | 3 | 1.000 | 1655.0 |
| state | y / last6m | 20.5 | 0.404 | 0.365 | 3 | 0.333 | 1601.5 |
| logit | y / fixed | 20.9 | 0.509 | 0.438 | 3 | 1.000 | 1451.0 |
| logit | y / halflife | 20.9 | 0.509 | 0.438 | 3 | 1.000 | 1319.0 |
| logit | y / last6m | 21.3 | 0.463 | 0.407 | 2 | 1.000 | 1084.0 |
| spline | y / fixed | 21.3 | 0.537 | 0.458 | 2 | 1.000 | 2054.5 |
| spline | y / halflife | 21.3 | 0.481 | 0.420 | 2 | 1.000 | 1058.0 |
| spline | y / last6m | 20.9 | 0.472 | 0.412 | 2 | 1.000 | 1132.0 |
| et | y / fixed | 21.7 | 0.455 | 0.402 | 2 | 1.000 | 1882.0 |
| et | y / halflife | 21.7 | 0.509 | 0.439 | 3 | 0.667 | 1627.0 |
| et | y / last6m | 21.7 | 0.455 | 0.402 | 2 | 1.000 | 1587.0 |
| rf | y / fixed | 21.3 | 0.519 | 0.445 | 3 | 0.667 | 2496.0 |
| rf | y / halflife | 21.3 | 0.500 | 0.432 | 2 | 1.000 | 1752.5 |
| rf | y / last6m | 21.7 | 0.436 | 0.389 | 3 | 1.000 | 1715.0 |
| mlp | y / fixed | 20.1 | 0.529 | 0.449 | 2 | 0.500 | 2040.0 |
| mlp | y / halflife | 22.8 | 0.448 | 0.399 | 2 | 0.500 | 2189.5 |
| mlp | y / last6m | 42.9 | 0.394 | 0.374 | 5 | 0.800 | 1566.0 |
| lgbm | y / fixed | 21.7 | 0.473 | 0.414 | 3 | 0.667 | 2111.0 |
| lgbm | y / halflife | 21.7 | 0.418 | 0.377 | 3 | 1.000 | 1962.0 |
| lgbm | y / last6m | 21.7 | 0.473 | 0.414 | 3 | 1.000 | 1724.0 |
| knn | y / fixed | 23.6 | 0.483 | 0.425 | 3 | 0.667 | 1944.0 |
| knn | y / halflife | 22.0 | 0.518 | 0.446 | 3 | 0.667 | 1859.5 |
| knn | y / last6m | 31.1 | 0.443 | 0.405 | 3 | 0.667 | 1582.0 |
| haz300 | stop300 / fixed | 22.0 | 0.482 | 0.422 | 2 | 0.500 | 1466.0 |
| haz300 | stop300 / halflife | 20.9 | 0.396 | 0.361 | 1 | 1.000 | 1634.0 |
| haz300 | stop300 / last6m | 22.4 | 0.246 | 0.258 | 3 | 1.000 | 1784.0 |
| haz900 | stop900 / fixed | 21.3 | 0.333 | 0.318 | 3 | 1.000 | 842.5 |
| haz900 | stop900 / halflife | 21.7 | 0.309 | 0.302 | 3 | 0.667 | 739.0 |
| haz900 | stop900 / last6m | 22.0 | 0.339 | 0.323 | 2 | 1.000 | 795.0 |
| quant | yv / fixed | 21.3 | 0.389 | 0.356 | 2 | 0.000 | 2516.0 |
| quant | yv / halflife | 21.3 | 0.426 | 0.382 | 3 | 0.333 | 1951.5 |
| quant | yv / last6m | 21.7 | 0.436 | 0.389 | 2 | 1.000 | 1921.0 |
| iforest | y / fixed | 21.7 | 0.345 | 0.327 | 3 | 0.333 | 1112.0 |
| iforest | y / halflife | 22.0 | 0.393 | 0.360 | 2 | 0.500 | 1058.0 |
| iforest | y / last6m | 22.4 | 0.404 | 0.368 | 3 | 0.333 | 1707.0 |
| lgbm_fp | y / fixed | 22.0 | 0.464 | 0.409 | 2 | 0.000 | 2097.5 |
| lgbm_fp | y / halflife | 21.7 | 0.473 | 0.414 | 3 | 0.667 | 1978.0 |
| lgbm_fp | y / last6m | 21.3 | 0.444 | 0.394 | 2 | 1.000 | 1852.5 |
| logit_fp | y / fixed | 20.9 | 0.491 | 0.425 | 3 | 1.000 | 1544.0 |
| logit_fp | y / halflife | 20.9 | 0.491 | 0.425 | 2 | 1.000 | 1444.0 |
| logit_fp | y / last6m | 21.3 | 0.444 | 0.394 | 2 | 1.000 | 1373.5 |
| lgbm_book | y / fixed | 21.3 | 0.426 | 0.382 | 2 | 0.500 | 1333.5 |
| lgbm_book | y / halflife | 21.3 | 0.426 | 0.382 | 3 | 0.667 | 1551.5 |
| lgbm_book | y / last6m | 21.3 | 0.426 | 0.382 | 2 | 0.500 | 1393.5 |
Best baseline right: s1 0.429, s2 1.000. WINNERS (families tried 17): none

## protect / ASIA: families tried 17 of 17 listed (first, rand, state, logit, spline, et, rf, mlp, lgbm, knn, haz300, haz900, quant, iforest, lgbm_fp, logit_fp, lgbm_book); not yet run: none
Reference: live protect_v1 right 0.383 on 60 fires (2 per 100: below the firing floor)
| family | label / weighting | s1 fires per 100 | s1 right | s1 shrunk | s2 fires | s2 right | s1 median fire s |
|---|---|---|---|---|---|---|---|
| first | y / fixed | 5.5 | 0.302 | 0.302 | 5 | 0.200 | 458.0 |
| first | y / halflife | 5.5 | 0.302 | 0.302 | 5 | 0.200 | 458.0 |
| first | y / last6m | 5.5 | 0.302 | 0.302 | 5 | 0.200 | 458.0 |
| rand | y / fixed | 4.3 | 0.353 | 0.331 | 6 | 0.167 | 1517.5 |
| rand | y / halflife | 4.3 | 0.353 | 0.331 | 6 | 0.167 | 1517.5 |
| rand | y / last6m | 4.3 | 0.353 | 0.331 | 6 | 0.167 | 1517.5 |
| state | y / fixed | 4.1 | 0.438 | 0.378 | 8 | 0.250 | 1379.5 |
| state | y / halflife | 7.0 | 0.473 | 0.419 | 5 | 0.400 | 2975.0 |
| state | y / last6m | 7.0 | 0.527 | 0.457 | 13 | 0.231 | 1823.0 |
| logit | y / fixed | 5.7 | 0.422 | 0.379 | 10 | 0.400 | 1729.0 |
| logit | y / halflife | 5.9 | 0.413 | 0.374 | 10 | 0.500 | 1743.5 |
| logit | y / last6m | 5.9 | 0.413 | 0.374 | 8 | 0.500 | 1655.0 |
| spline | y / fixed | 5.6 | 0.386 | 0.356 | 10 | 0.200 | 2098.0 |
| spline | y / halflife | 5.7 | 0.467 | 0.408 | 10 | 0.300 | 2166.0 |
| spline | y / last6m | 5.3 | 0.357 | 0.337 | 10 | 0.200 | 1726.0 |
| et | y / fixed | 5.5 | 0.419 | 0.376 | 9 | 0.222 | 2114.0 |
| et | y / halflife | 5.6 | 0.364 | 0.341 | 8 | 0.125 | 2395.5 |
| et | y / last6m | 5.7 | 0.422 | 0.379 | 8 | 0.375 | 1786.0 |
| rf | y / fixed | 5.7 | 0.356 | 0.337 | 9 | 0.333 | 1822.0 |
| rf | y / halflife | 5.6 | 0.432 | 0.385 | 8 | 0.250 | 2262.5 |
| rf | y / last6m | 5.9 | 0.391 | 0.360 | 10 | 0.500 | 1751.5 |
| mlp | y / fixed | 6.0 | 0.277 | 0.286 | 8 | 0.250 | 1077.0 |
| mlp | y / halflife | 5.9 | 0.326 | 0.318 | 9 | 0.111 | 1518.0 |
| mlp | y / last6m | 6.0 | 0.234 | 0.258 | 9 | 0.333 | 1474.0 |
| lgbm | y / fixed | 5.9 | 0.370 | 0.346 | 9 | 0.333 | 1459.0 |
| lgbm | y / halflife | 5.9 | 0.348 | 0.332 | 10 | 0.500 | 1609.0 |
| lgbm | y / last6m | 5.6 | 0.295 | 0.298 | 9 | 0.556 | 1539.5 |
| knn | y / fixed | 5.6 | 0.432 | 0.385 | 8 | 0.375 | 2339.0 |
| knn | y / halflife | 6.4 | 0.440 | 0.394 | 9 | 0.333 | 2065.0 |
| knn | y / last6m | 5.6 | 0.386 | 0.356 | 9 | 0.333 | 2524.0 |
| haz300 | stop300 / fixed | 6.0 | 0.447 | 0.397 | 9 | 0.444 | 445.0 |
| haz300 | stop300 / halflife | 6.0 | 0.362 | 0.341 | 9 | 0.444 | 559.0 |
| haz300 | stop300 / last6m | 6.1 | 0.354 | 0.336 | 9 | 0.333 | 230.5 |
| haz900 | stop900 / fixed | 6.0 | 0.362 | 0.341 | 10 | 0.400 | 566.0 |
| haz900 | stop900 / halflife | 6.1 | 0.375 | 0.350 | 10 | 0.400 | 610.0 |
| haz900 | stop900 / last6m | 6.1 | 0.250 | 0.268 | 10 | 0.500 | 534.5 |
| quant | yv / fixed | 6.0 | 0.447 | 0.397 | 9 | 0.333 | 1372.0 |
| quant | yv / halflife | 6.0 | 0.362 | 0.341 | 10 | 0.300 | 2388.0 |
| quant | yv / last6m | 6.1 | 0.375 | 0.350 | 9 | 0.444 | 2121.5 |
| iforest | y / fixed | 5.9 | 0.283 | 0.290 | 9 | 0.222 | 698.0 |
| iforest | y / halflife | 5.9 | 0.239 | 0.261 | 10 | 0.200 | 947.5 |
| iforest | y / last6m | 5.9 | 0.196 | 0.233 | 10 | 0.200 | 982.0 |
| lgbm_fp | y / fixed | 5.9 | 0.413 | 0.374 | 10 | 0.600 | 2035.0 |
| lgbm_fp | y / halflife | 6.0 | 0.404 | 0.369 | 10 | 0.300 | 1919.0 |
| lgbm_fp | y / last6m | 6.0 | 0.340 | 0.327 | 8 | 0.375 | 1468.0 |
| logit_fp | y / fixed | 5.5 | 0.349 | 0.332 | 9 | 0.444 | 1743.0 |
| logit_fp | y / halflife | 5.5 | 0.349 | 0.332 | 9 | 0.556 | 2271.0 |
| logit_fp | y / last6m | 5.9 | 0.370 | 0.346 | 9 | 0.333 | 1738.0 |
| lgbm_book | y / fixed | 6.0 | 0.340 | 0.327 | 9 | 0.444 | 1426.0 |
| lgbm_book | y / halflife | 5.9 | 0.239 | 0.261 | 9 | 0.556 | 1436.5 |
| lgbm_book | y / last6m | 6.0 | 0.319 | 0.313 | 9 | 0.444 | 1638.0 |
Best baseline right: s1 0.527, s2 0.400. WINNERS (families tried 17): none

## protect / LONDON: families tried 17 of 17 listed (first, rand, state, logit, spline, et, rf, mlp, lgbm, knn, haz300, haz900, quant, iforest, lgbm_fp, logit_fp, lgbm_book); not yet run: none
Reference: live protect_v1 right 0.479 on 71 fires (4 per 100)
| family | label / weighting | s1 fires per 100 | s1 right | s1 shrunk | s2 fires | s2 right | s1 median fire s |
|---|---|---|---|---|---|---|---|
| first | y / fixed | 5.2 | 0.190 | 0.190 | 2 | 0.500 | 462.0 |
| first | y / halflife | 5.2 | 0.190 | 0.190 | 2 | 0.500 | 462.0 |
| first | y / last6m | 5.2 | 0.190 | 0.190 | 2 | 0.500 | 462.0 |
| rand | y / fixed | 5.9 | 0.042 | 0.118 | 2 | 0.000 | 877.0 |
| rand | y / halflife | 5.9 | 0.042 | 0.118 | 2 | 0.000 | 877.0 |
| rand | y / last6m | 5.9 | 0.042 | 0.118 | 2 | 0.000 | 877.0 |
| state | y / fixed | 7.6 | 0.226 | 0.210 | 2 | 0.000 | 1971.0 |
| state | y / halflife | 5.7 | 0.261 | 0.224 | 2 | 0.000 | 2452.0 |
| state | y / last6m | 5.9 | 0.292 | 0.240 | 3 | 0.000 | 2121.5 |
| logit | y / fixed | 5.4 | 0.227 | 0.208 | 3 | 0.667 | 1847.5 |
| logit | y / halflife | 5.7 | 0.174 | 0.183 | 3 | 0.333 | 1341.0 |
| logit | y / last6m | 5.4 | 0.182 | 0.186 | 2 | 0.500 | 1709.0 |
| spline | y / fixed | 5.2 | 0.238 | 0.212 | 2 | 0.000 | 1370.0 |
| spline | y / halflife | 5.4 | 0.227 | 0.208 | 3 | 0.333 | 1283.0 |
| spline | y / last6m | 5.4 | 0.273 | 0.229 | 3 | 0.333 | 1848.5 |
| et | y / fixed | 5.4 | 0.273 | 0.229 | 3 | 0.333 | 1330.0 |
| et | y / halflife | 5.9 | 0.250 | 0.220 | 2 | 0.500 | 1471.0 |
| et | y / last6m | 5.9 | 0.292 | 0.240 | 3 | 0.333 | 1706.5 |
| rf | y / fixed | 5.7 | 0.304 | 0.245 | 2 | 0.500 | 1690.0 |
| rf | y / halflife | 5.4 | 0.182 | 0.186 | 3 | 0.333 | 2248.0 |
| rf | y / last6m | 5.4 | 0.136 | 0.165 | 2 | 0.500 | 2099.0 |
| mlp | y / fixed | 5.4 | 0.318 | 0.250 | 3 | 0.000 | 1685.0 |
| mlp | y / halflife | 5.2 | 0.381 | 0.277 | 3 | 0.333 | 1378.0 |
| mlp | y / last6m | 5.9 | 0.167 | 0.179 | 3 | 0.000 | 1172.0 |
| lgbm | y / fixed | 5.7 | 0.217 | 0.203 | 2 | 0.000 | 1688.0 |
| lgbm | y / halflife | 5.7 | 0.174 | 0.183 | 3 | 0.667 | 2059.0 |
| lgbm | y / last6m | 5.4 | 0.136 | 0.165 | 2 | 0.000 | 1419.5 |
| knn | y / fixed | 5.4 | 0.364 | 0.272 | 2 | 0.500 | 1594.5 |
| knn | y / halflife | 4.4 | 0.333 | 0.250 | 2 | 0.000 | 1613.5 |
| knn | y / last6m | 6.4 | 0.231 | 0.211 | 1 | 0.000 | 1696.5 |
| haz300 | stop300 / fixed | 5.9 | 0.208 | 0.199 | 2 | 0.500 | 1258.0 |
| haz300 | stop300 / halflife | 6.2 | 0.160 | 0.175 | 2 | 0.000 | 1209.0 |
| haz300 | stop300 / last6m | 5.9 | 0.167 | 0.179 | 2 | 0.500 | 1732.5 |
| haz900 | stop900 / fixed | 6.2 | 0.120 | 0.155 | 3 | 0.333 | 1088.0 |
| haz900 | stop900 / halflife | 5.9 | 0.208 | 0.199 | 2 | 0.000 | 1102.5 |
| haz900 | stop900 / last6m | 6.2 | 0.120 | 0.155 | 3 | 0.000 | 1270.0 |
| quant | yv / fixed | 5.9 | 0.125 | 0.158 | 2 | 0.500 | 1884.5 |
| quant | yv / halflife | 5.7 | 0.174 | 0.183 | 3 | 0.333 | 2106.0 |
| quant | yv / last6m | 6.2 | 0.120 | 0.155 | 3 | 0.333 | 2209.0 |
| iforest | y / fixed | 6.2 | 0.080 | 0.135 | 2 | 0.000 | 94.0 |
| iforest | y / halflife | 5.9 | 0.083 | 0.138 | 3 | 0.000 | 95.0 |
| iforest | y / last6m | 6.2 | 0.080 | 0.135 | 2 | 0.000 | 411.0 |
| lgbm_fp | y / fixed | 5.9 | 0.250 | 0.220 | 2 | 0.000 | 1971.5 |
| lgbm_fp | y / halflife | 5.2 | 0.238 | 0.212 | 2 | 0.000 | 1870.0 |
| lgbm_fp | y / last6m | 6.2 | 0.240 | 0.215 | 3 | 0.333 | 1610.0 |
| logit_fp | y / fixed | 5.2 | 0.238 | 0.212 | 3 | 0.667 | 1600.0 |
| logit_fp | y / halflife | 5.4 | 0.227 | 0.208 | 3 | 0.667 | 1292.5 |
| logit_fp | y / last6m | 5.4 | 0.227 | 0.208 | 2 | 0.500 | 2071.0 |
| lgbm_book | y / fixed | 5.9 | 0.292 | 0.240 | 2 | 0.000 | 1762.0 |
| lgbm_book | y / halflife | 5.7 | 0.174 | 0.183 | 2 | 0.000 | 1275.0 |
| lgbm_book | y / last6m | 5.9 | 0.167 | 0.179 | 3 | 0.000 | 1462.0 |
Best baseline right: s1 0.292, s2 0.500. WINNERS (families tried 17): none

## giveback_hi / ASIA: families tried 6 of 17 listed (first, rand, state, logit, et, haz900); not yet run: spline, rf, mlp, lgbm, knn, haz300, quant, iforest, lgbm_fp, logit_fp, lgbm_book
| family | label / weighting | s1 fires per 100 | s1 right | s1 shrunk | s2 fires | s2 right | s1 median fire s |
|---|---|---|---|---|---|---|---|
| first | y / fixed | 29.7 | 0.449 | 0.449 | 84 | 0.405 | 170.5 |
| first | y / halflife | 29.7 | 0.449 | 0.449 | 84 | 0.405 | 170.5 |
| first | y / last6m | 29.7 | 0.449 | 0.449 | 84 | 0.405 | 170.5 |
| rand | y / fixed | 29.4 | 0.444 | 0.444 | 74 | 0.405 | 497.0 |
| rand | y / halflife | 29.4 | 0.444 | 0.444 | 74 | 0.405 | 497.0 |
| rand | y / last6m | 29.4 | 0.444 | 0.444 | 74 | 0.405 | 497.0 |
| state | y / fixed | 30.0 | 0.466 | 0.464 | 75 | 0.467 | 437.0 |
| state | y / halflife | 30.9 | 0.533 | 0.528 | 67 | 0.448 | 345.0 |
| state | y / last6m | 30.1 | 0.515 | 0.510 | 78 | 0.436 | 319.0 |
| logit | y / fixed | 30.1 | 0.475 | 0.473 | 71 | 0.380 | 244.0 |
| logit | y / halflife | 30.1 | 0.436 | 0.437 | 76 | 0.461 | 332.0 |
| logit | y / last6m | 30.1 | 0.445 | 0.445 | 74 | 0.473 | 423.0 |
| et | y / fixed | 30.2 | 0.450 | 0.450 | 75 | 0.480 | 480.0 |
| et | y / halflife | 30.5 | 0.490 | 0.487 | 75 | 0.427 | 484.0 |
| et | y / last6m | 30.6 | 0.471 | 0.469 | 76 | 0.395 | 452.5 |
| haz900 | stop900 / fixed | 30.4 | 0.479 | 0.477 | 74 | 0.446 | 229.5 |
| haz900 | stop900 / halflife | 30.0 | 0.460 | 0.459 | 74 | 0.392 | 215.0 |
| haz900 | stop900 / last6m | 30.2 | 0.470 | 0.469 | 75 | 0.467 | 165.5 |
Best baseline right: s1 0.533, s2 0.467. WINNERS (families tried 6): none

## giveback_hi / LONDON: families tried 7 of 17 listed (first, rand, state, logit, et, lgbm, lgbm_book); not yet run: spline, rf, mlp, knn, haz300, haz900, quant, iforest, lgbm_fp, logit_fp
| family | label / weighting | s1 fires per 100 | s1 right | s1 shrunk | s2 fires | s2 right | s1 median fire s |
|---|---|---|---|---|---|---|---|
| first | y / fixed | 24.6 | 0.361 | 0.361 | 9 | 0.444 | 119.0 |
| first | y / halflife | 24.6 | 0.361 | 0.361 | 9 | 0.444 | 119.0 |
| first | y / last6m | 24.6 | 0.361 | 0.361 | 9 | 0.444 | 119.0 |
| rand | y / fixed | 23.4 | 0.267 | 0.284 | 11 | 0.636 | 359.0 |
| rand | y / halflife | 23.4 | 0.267 | 0.284 | 11 | 0.636 | 359.0 |
| rand | y / last6m | 23.4 | 0.267 | 0.284 | 11 | 0.636 | 359.0 |
| state | y / fixed | 24.8 | 0.382 | 0.378 | 12 | 0.500 | 911.0 |
| state | y / halflife | 24.4 | 0.372 | 0.370 | 13 | 0.538 | 636.0 |
| state | y / last6m | 25.6 | 0.339 | 0.342 | 13 | 0.462 | 908.0 |
| logit | y / fixed | 24.8 | 0.358 | 0.358 | 13 | 0.538 | 232.0 |
| logit | y / halflife | 25.0 | 0.347 | 0.349 | 13 | 0.462 | 250.0 |
| logit | y / last6m | 25.0 | 0.371 | 0.369 | 13 | 0.462 | 381.0 |
| et | y / fixed | 25.0 | 0.371 | 0.369 | 12 | 0.417 | 532.5 |
| et | y / halflife | 24.8 | 0.398 | 0.392 | 12 | 0.583 | 489.0 |
| et | y / last6m | 25.0 | 0.395 | 0.389 | 12 | 0.333 | 375.5 |
| lgbm | y / fixed | 24.6 | 0.385 | 0.381 | 12 | 0.500 | 615.0 |
| lgbm | y / halflife | 24.8 | 0.358 | 0.358 | 13 | 0.538 | 563.0 |
| lgbm | y / last6m | 24.8 | 0.350 | 0.351 | 12 | 0.417 | 332.0 |
| lgbm_book | y / fixed | 24.6 | 0.410 | 0.401 | 12 | 0.500 | 452.5 |
| lgbm_book | y / halflife | 24.8 | 0.358 | 0.358 | 12 | 0.417 | 455.0 |
| lgbm_book | y / last6m | 24.4 | 0.397 | 0.391 | 13 | 0.385 | 304.0 |
Best baseline right: s1 0.382, s2 0.636. WINNERS (families tried 7): none

## giveback / ASIA: families tried 10 of 17 listed (first, rand, state, logit, spline, et, rf, mlp, lgbm, knn); not yet run: haz300, haz900, quant, iforest, lgbm_fp, logit_fp, lgbm_book
| family | label / weighting | s1 fires per 100 | s1 right | s1 shrunk | s2 fires | s2 right | s1 median fire s |
|---|---|---|---|---|---|---|---|
| first | y / fixed | 13.2 | 0.466 | 0.466 | 35 | 0.371 | 143.0 |
| first | y / halflife | 13.2 | 0.466 | 0.466 | 35 | 0.371 | 143.0 |
| first | y / last6m | 13.2 | 0.466 | 0.466 | 35 | 0.371 | 143.0 |
| rand | y / fixed | 13.5 | 0.351 | 0.367 | 37 | 0.324 | 522.0 |
| rand | y / halflife | 13.5 | 0.351 | 0.367 | 37 | 0.324 | 522.0 |
| rand | y / last6m | 13.5 | 0.351 | 0.367 | 37 | 0.324 | 522.0 |
| state | y / fixed | 14.7 | 0.463 | 0.464 | 37 | 0.486 | 500.5 |
| state | y / halflife | 14.9 | 0.497 | 0.493 | 37 | 0.459 | 304.0 |
| state | y / last6m | 15.4 | 0.506 | 0.501 | 37 | 0.541 | 287.5 |
| logit | y / fixed | 14.7 | 0.482 | 0.480 | 37 | 0.459 | 452.0 |
| logit | y / halflife | 14.5 | 0.395 | 0.405 | 35 | 0.543 | 488.5 |
| logit | y / last6m | 14.6 | 0.368 | 0.381 | 36 | 0.444 | 543.0 |
| spline | y / fixed | 14.3 | 0.469 | 0.468 | 35 | 0.371 | 554.5 |
| spline | y / halflife | 14.6 | 0.423 | 0.429 | 35 | 0.486 | 441.0 |
| spline | y / last6m | 14.4 | 0.398 | 0.407 | 37 | 0.432 | 692.0 |
| et | y / fixed | 14.8 | 0.455 | 0.456 | 37 | 0.486 | 608.0 |
| et | y / halflife | 14.8 | 0.488 | 0.485 | 36 | 0.472 | 633.5 |
| et | y / last6m | 14.9 | 0.461 | 0.462 | 37 | 0.486 | 639.0 |
| rf | y / fixed | 14.8 | 0.442 | 0.446 | 36 | 0.389 | 757.0 |
| rf | y / halflife | 14.8 | 0.485 | 0.482 | 35 | 0.429 | 875.0 |
| rf | y / last6m | 15.0 | 0.429 | 0.433 | 36 | 0.306 | 964.0 |
| mlp | y / fixed | 14.9 | 0.437 | 0.441 | 36 | 0.361 | 887.0 |
| mlp | y / halflife | 14.8 | 0.440 | 0.443 | 36 | 0.306 | 985.5 |
| mlp | y / last6m | 14.8 | 0.394 | 0.403 | 37 | 0.432 | 1003.0 |
| lgbm | y / fixed | 14.8 | 0.370 | 0.382 | 36 | 0.417 | 803.0 |
| lgbm | y / halflife | 14.8 | 0.430 | 0.435 | 36 | 0.389 | 917.0 |
| lgbm | y / last6m | 14.8 | 0.428 | 0.433 | 37 | 0.351 | 908.5 |
| knn | y / fixed | 16.9 | 0.407 | 0.414 | 38 | 0.263 | 948.0 |
| knn | y / halflife | 17.8 | 0.452 | 0.454 | 28 | 0.286 | 959.0 |
| knn | y / last6m | 15.3 | 0.433 | 0.437 | 35 | 0.343 | 1114.0 |
Best baseline right: s1 0.506, s2 0.541. WINNERS (families tried 10): none

## giveback / LONDON: families tried 9 of 17 listed (first, rand, state, logit, spline, et, rf, mlp, knn); not yet run: lgbm, haz300, haz900, quant, iforest, lgbm_fp, logit_fp, lgbm_book
| family | label / weighting | s1 fires per 100 | s1 right | s1 shrunk | s2 fires | s2 right | s1 median fire s |
|---|---|---|---|---|---|---|---|
| first | y / fixed | 14.3 | 0.352 | 0.352 | 5 | 0.400 | 120.0 |
| first | y / halflife | 14.3 | 0.352 | 0.352 | 5 | 0.400 | 120.0 |
| first | y / last6m | 14.3 | 0.352 | 0.352 | 5 | 0.400 | 120.0 |
| rand | y / fixed | 13.7 | 0.279 | 0.299 | 5 | 0.400 | 346.5 |
| rand | y / halflife | 13.7 | 0.279 | 0.299 | 5 | 0.400 | 346.5 |
| rand | y / last6m | 13.7 | 0.279 | 0.299 | 5 | 0.400 | 346.5 |
| state | y / fixed | 13.3 | 0.455 | 0.426 | 4 | 0.500 | 1088.5 |
| state | y / halflife | 12.5 | 0.435 | 0.412 | 8 | 0.625 | 1085.5 |
| state | y / last6m | 13.1 | 0.354 | 0.353 | 7 | 0.429 | 1690.0 |
| logit | y / fixed | 14.5 | 0.444 | 0.421 | 8 | 0.500 | 407.5 |
| logit | y / halflife | 14.9 | 0.378 | 0.372 | 7 | 0.571 | 398.0 |
| logit | y / last6m | 14.9 | 0.446 | 0.422 | 8 | 0.625 | 438.5 |
| spline | y / fixed | 15.1 | 0.413 | 0.398 | 7 | 0.571 | 409.0 |
| spline | y / halflife | 14.5 | 0.403 | 0.390 | 8 | 0.250 | 501.0 |
| spline | y / last6m | 14.9 | 0.378 | 0.372 | 7 | 0.429 | 643.0 |
| et | y / fixed | 14.5 | 0.431 | 0.410 | 7 | 0.571 | 986.0 |
| et | y / halflife | 14.9 | 0.378 | 0.372 | 7 | 0.571 | 849.5 |
| et | y / last6m | 14.9 | 0.405 | 0.392 | 8 | 0.375 | 546.5 |
| rf | y / fixed | 14.7 | 0.411 | 0.396 | 8 | 0.375 | 835.0 |
| rf | y / halflife | 14.7 | 0.384 | 0.376 | 7 | 0.714 | 743.0 |
| rf | y / last6m | 14.9 | 0.338 | 0.341 | 8 | 0.375 | 475.0 |
| mlp | y / fixed | 14.9 | 0.392 | 0.382 | 7 | 0.571 | 1444.0 |
| mlp | y / halflife | 14.7 | 0.452 | 0.427 | 8 | 0.250 | 1084.0 |
| mlp | y / last6m | 14.5 | 0.347 | 0.348 | 7 | 0.286 | 765.5 |
| knn | y / fixed | 14.1 | 0.400 | 0.387 | 8 | 0.625 | 1094.0 |
| knn | y / halflife | 12.9 | 0.422 | 0.402 | 5 | 0.600 | 1030.5 |
| knn | y / last6m | 14.1 | 0.443 | 0.419 | 8 | 0.500 | 1147.0 |
Best baseline right: s1 0.455, s2 0.625. WINNERS (families tried 9): none
