# EX-LON PRE-HALF STAGE (Asia books KO-FIB, KO-RVWB, AS-PNF, AS-FADE; 32 weeks; chain; engine = weeks replay at the live capped lots; target T = the engine target points; "never" = the best print stays below 0.5 T before the live exit)

## KO-FIB: 365 trades, 291 never reach 0.5 T (80%): engine dollars of the never group -1453573, of the rest +1442774; exits of the never group: ExAlgoAll_cutat 26 (-177149), ExAlgoAll_neverworked 41 (-229124), ExAlgoAll_noprog 15 (+7547), ExAlgoAll_uwclock 2 (-6636), Stop 188 (-1088731), UWTime 19 (+40519)

## KO-RVWB: 390 trades, 156 never reach 0.5 T (40%): engine dollars of the never group -867277, of the rest +1065799; exits of the never group: ExAlgoAll_cutat 11 (-69708), ExAlgoAll_neverworked 30 (-169568), ExAlgoAll_noprog 7 (-7752), ExAlgoAll_uwclock 34 (-125326), Stop 22 (-163736), UWTime 52 (-331187)

## AS-PNF: 299 trades, 134 never reach 0.5 T (45%): engine dollars of the never group -706808, of the rest +892910; exits of the never group: ExAlgoAll_cutat 4 (-34314), ExAlgoAll_neverworked 22 (-128728), ExAlgoAll_noprog 4 (-6704), ExAlgoAll_uwclock 19 (-47769), Stop 71 (-436628), UWTime 14 (-52664)

## AS-FADE: 615 trades, 282 never reach 0.5 T (46%): engine dollars of the never group -469522, of the rest +453535; exits of the never group: ExAlgoAll_neverworked 43 (-68445), ExAlgoAll_noprog 6 (-3945), ExAlgoAll_uwclock 25 (-25005), Stop 169 (-331492), Target 2 (+5370), UWTime 37 (-46005)

## DECISION TABLE: at second t, score = P(never reaches 0.5 T) (LightGBM, leave-one-week-out over the 32 weeks, 4 books pooled with a book code; knowable inputs only: excursion over stop, best so far, pullback, 30 / 60 s price change, book, entry hour, side)
t=60 s: trades still open 1596; P(never) base 0.51; AUC 0.699; separation: median exc_over_stop never -0.05 vs reach 0.04; median run_max never 0.07 vs reach 0.12; median pullback never 0.12 vs reach 0.08; median 30-s change never -0.8 vs reach +0.8
  cut half of the lots if the score is in the top 5% (this t, leave-one-week-out; thresholds are the top-x% of the same-t scores of ALL other weeks run together = a training-data-only quantile only approximately): flagged 80, never share among flagged 0.91, gain +22085
  cut half of the lots if the score is in the top 10% (this t, leave-one-week-out; thresholds are the top-x% of the same-t scores of ALL other weeks run together = a training-data-only quantile only approximately): flagged 160, never share among flagged 0.85, gain -17257
  cut half of the lots if the score is in the top 20% (this t, leave-one-week-out; thresholds are the top-x% of the same-t scores of ALL other weeks run together = a training-data-only quantile only approximately): flagged 320, never share among flagged 0.82, gain +29056
t=120 s: trades still open 1542; P(never) base 0.51; AUC 0.742; separation: median exc_over_stop never -0.07 vs reach 0.06; median run_max never 0.09 vs reach 0.19; median pullback never 0.17 vs reach 0.11; median 30-s change never -0.2 vs reach +0.2
  cut half of the lots if the score is in the top 5% (this t, leave-one-week-out; thresholds are the top-x% of the same-t scores of ALL other weeks run together = a training-data-only quantile only approximately): flagged 78, never share among flagged 0.92, gain +27936
  cut half of the lots if the score is in the top 10% (this t, leave-one-week-out; thresholds are the top-x% of the same-t scores of ALL other weeks run together = a training-data-only quantile only approximately): flagged 155, never share among flagged 0.90, gain +25853
  cut half of the lots if the score is in the top 20% (this t, leave-one-week-out; thresholds are the top-x% of the same-t scores of ALL other weeks run together = a training-data-only quantile only approximately): flagged 309, never share among flagged 0.82, gain -4954
t=300 s: trades still open 1364; P(never) base 0.50; AUC 0.785; separation: median exc_over_stop never -0.11 vs reach 0.11; median run_max never 0.12 vs reach 0.28; median pullback never 0.24 vs reach 0.17; median 30-s change never -0.5 vs reach +0.2
  cut half of the lots if the score is in the top 5% (this t, leave-one-week-out; thresholds are the top-x% of the same-t scores of ALL other weeks run together = a training-data-only quantile only approximately): flagged 69, never share among flagged 0.91, gain -17089
  cut half of the lots if the score is in the top 10% (this t, leave-one-week-out; thresholds are the top-x% of the same-t scores of ALL other weeks run together = a training-data-only quantile only approximately): flagged 137, never share among flagged 0.89, gain +3819
  cut half of the lots if the score is in the top 20% (this t, leave-one-week-out; thresholds are the top-x% of the same-t scores of ALL other weeks run together = a training-data-only quantile only approximately): flagged 273, never share among flagged 0.79, gain -59389
t=900 s: trades still open 1008; P(never) base 0.50; AUC 0.839; separation: median exc_over_stop never -0.16 vs reach 0.21; median run_max never 0.17 vs reach 0.44; median pullback never 0.34 vs reach 0.19; median 30-s change never +0.0 vs reach +0.2
  cut half of the lots if the score is in the top 5% (this t, leave-one-week-out; thresholds are the top-x% of the same-t scores of ALL other weeks run together = a training-data-only quantile only approximately): flagged 51, never share among flagged 0.96, gain +563
  cut half of the lots if the score is in the top 10% (this t, leave-one-week-out; thresholds are the top-x% of the same-t scores of ALL other weeks run together = a training-data-only quantile only approximately): flagged 101, never share among flagged 0.93, gain -223
  cut half of the lots if the score is in the top 20% (this t, leave-one-week-out; thresholds are the top-x% of the same-t scores of ALL other weeks run together = a training-data-only quantile only approximately): flagged 202, never share among flagged 0.88, gain +24318

## CUT-HALF GAIN BY BOOK (32 weeks, dollars at the live capped lots; chain-level: exact HC60 (KO-FIB) was +17.8k vs my chain +79.9k)
t=60 top 5%: KO-FIB +23990 (n 78, 16 weeks +); KO-RVWB +0 (n 0, 0 weeks +); AS-PNF +0 (n 0, 0 weeks +); AS-FADE -1905 (n 2, 1 weeks +)
t=60 top 10%: KO-FIB +1614 (n 154, 16 weeks +); KO-RVWB +0 (n 0, 0 weeks +); AS-PNF -14380 (n 1, 0 weeks +); AS-FADE -4492 (n 5, 2 weeks +)
t=60 top 20%: KO-FIB +42818 (n 259, 17 weeks +); KO-RVWB -5266 (n 6, 1 weeks +); AS-PNF -12533 (n 10, 4 weeks +); AS-FADE +4036 (n 45, 13 weeks +)
t=120 top 5%: KO-FIB +30902 (n 69, 20 weeks +); KO-RVWB +3100 (n 2, 2 weeks +); AS-PNF -8186 (n 2, 0 weeks +); AS-FADE +2120 (n 5, 4 weeks +)
t=120 top 10%: KO-FIB +26810 (n 138, 22 weeks +); KO-RVWB +4320 (n 3, 3 weeks +); AS-PNF -9476 (n 3, 0 weeks +); AS-FADE +4200 (n 11, 7 weeks +)
t=120 top 20%: KO-FIB +18834 (n 237, 18 weeks +); KO-RVWB +6110 (n 12, 6 weeks +); AS-PNF -27223 (n 12, 2 weeks +); AS-FADE -2674 (n 48, 18 weeks +)
t=300 top 5%: KO-FIB -11019 (n 68, 16 weeks +); KO-RVWB -6070 (n 1, 0 weeks +); AS-PNF +0 (n 0, 0 weeks +); AS-FADE +0 (n 0, 0 weeks +)
t=300 top 10%: KO-FIB +23566 (n 116, 16 weeks +); KO-RVWB -14240 (n 4, 1 weeks +); AS-PNF -5767 (n 5, 3 weeks +); AS-FADE +260 (n 12, 7 weeks +)
t=300 top 20%: KO-FIB -15315 (n 174, 16 weeks +); KO-RVWB +1455 (n 23, 9 weeks +); AS-PNF -25537 (n 22, 6 weeks +); AS-FADE -19992 (n 54, 10 weeks +)
t=900 top 5%: KO-FIB -7187 (n 25, 13 weeks +); KO-RVWB +5320 (n 7, 5 weeks +); AS-PNF +3990 (n 7, 4 weeks +); AS-FADE -1560 (n 12, 5 weeks +)
t=900 top 10%: KO-FIB -9952 (n 59, 17 weeks +); KO-RVWB +7394 (n 12, 8 weeks +); AS-PNF +4110 (n 9, 4 weeks +); AS-FADE -1775 (n 21, 9 weeks +)
t=900 top 20%: KO-FIB +33290 (n 102, 20 weeks +); KO-RVWB +4818 (n 30, 11 weeks +); AS-PNF -9842 (n 21, 7 weeks +); AS-FADE -3948 (n 49, 11 weeks +)