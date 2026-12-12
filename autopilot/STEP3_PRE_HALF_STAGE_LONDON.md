# EX-LON PRE-HALF STAGE (LONDON: books LO-BOND,kolnb09,LO-CRUDE; 32 weeks; chain; engine = weeks replay at the live capped lots; target T = the engine target points; "never" = the best print stays below 0.5 T before the live exit)

## LO-BOND: 373 trades, 158 never reach 0.5 T (42%): engine dollars of the never group -509662, of the rest +542017; exits of the never group: ExAlgoAll_neverworked 29 (-149234), ExAlgoAll_noprog 14 (-14179), ExAlgoAll_uwclock 56 (-172113), Stop 27 (-143573), UWTime 32 (-30563)

## kolnb09: 179 trades, 69 never reach 0.5 T (39%): engine dollars of the never group -294585, of the rest +252335; exits of the never group: ExAlgoAll_neverworked 14 (-57866), ExAlgoAll_noprog 1 (-150), ExAlgoAll_uwclock 9 (-24719), Stop 37 (-197723), UWTime 8 (-14127)

## LO-CRUDE: 228 trades, 64 never reach 0.5 T (28%): engine dollars of the never group -205072, of the rest +242499; exits of the never group: ExAlgoAll_neverworked 7 (-36244), ExAlgoAll_uwclock 23 (-62693), Stop 18 (-85222), Target 1 (+2976), UWTime 15 (-23888)

## DECISION TABLE: at second t, score = P(never reaches 0.5 T) (LightGBM, leave-one-week-out over the 32 weeks, 4 books pooled with a book code; knowable inputs only: excursion over stop, best so far, pullback, 30 / 60 s price change, book, entry hour, side)
t=60 s: trades still open 773; P(never) base 0.38; AUC 0.563; separation: median exc_over_stop never -0.02 vs reach 0.00; median run_max never 0.03 vs reach 0.04; median pullback never 0.04 vs reach 0.04; median 30-s change never -0.2 vs reach +0.5
  cut half of the lots if the score is in the top 5% (this t, leave-one-week-out; thresholds are the top-x% of the same-t scores of ALL other weeks run together = a training-data-only quantile only approximately): flagged 39, never share among flagged 0.54, gain -11831
  cut half of the lots if the score is in the top 10% (this t, leave-one-week-out; thresholds are the top-x% of the same-t scores of ALL other weeks run together = a training-data-only quantile only approximately): flagged 78, never share among flagged 0.47, gain -24590
  cut half of the lots if the score is in the top 20% (this t, leave-one-week-out; thresholds are the top-x% of the same-t scores of ALL other weeks run together = a training-data-only quantile only approximately): flagged 155, never share among flagged 0.46, gain -19481
t=120 s: trades still open 754; P(never) base 0.38; AUC 0.673; separation: median exc_over_stop never -0.03 vs reach 0.02; median run_max never 0.04 vs reach 0.07; median pullback never 0.07 vs reach 0.05; median 30-s change never -0.4 vs reach +0.8
  cut half of the lots if the score is in the top 5% (this t, leave-one-week-out; thresholds are the top-x% of the same-t scores of ALL other weeks run together = a training-data-only quantile only approximately): flagged 38, never share among flagged 0.76, gain +18294
  cut half of the lots if the score is in the top 10% (this t, leave-one-week-out; thresholds are the top-x% of the same-t scores of ALL other weeks run together = a training-data-only quantile only approximately): flagged 76, never share among flagged 0.66, gain +26271
  cut half of the lots if the score is in the top 20% (this t, leave-one-week-out; thresholds are the top-x% of the same-t scores of ALL other weeks run together = a training-data-only quantile only approximately): flagged 151, never share among flagged 0.57, gain +23709
t=300 s: trades still open 696; P(never) base 0.39; AUC 0.731; separation: median exc_over_stop never -0.07 vs reach 0.04; median run_max never 0.05 vs reach 0.12; median pullback never 0.12 vs reach 0.08; median 30-s change never -0.8 vs reach +0.2
  cut half of the lots if the score is in the top 5% (this t, leave-one-week-out; thresholds are the top-x% of the same-t scores of ALL other weeks run together = a training-data-only quantile only approximately): flagged 35, never share among flagged 0.57, gain -9549
  cut half of the lots if the score is in the top 10% (this t, leave-one-week-out; thresholds are the top-x% of the same-t scores of ALL other weeks run together = a training-data-only quantile only approximately): flagged 70, never share among flagged 0.63, gain -11237
  cut half of the lots if the score is in the top 20% (this t, leave-one-week-out; thresholds are the top-x% of the same-t scores of ALL other weeks run together = a training-data-only quantile only approximately): flagged 140, never share among flagged 0.61, gain -12001
t=900 s: trades still open 549; P(never) base 0.43; AUC 0.804; separation: median exc_over_stop never -0.15 vs reach 0.05; median run_max never 0.06 vs reach 0.18; median pullback never 0.23 vs reach 0.11; median 30-s change never -0.2 vs reach +0.5
  cut half of the lots if the score is in the top 5% (this t, leave-one-week-out; thresholds are the top-x% of the same-t scores of ALL other weeks run together = a training-data-only quantile only approximately): flagged 28, never share among flagged 0.75, gain -6658
  cut half of the lots if the score is in the top 10% (this t, leave-one-week-out; thresholds are the top-x% of the same-t scores of ALL other weeks run together = a training-data-only quantile only approximately): flagged 55, never share among flagged 0.80, gain -11399
  cut half of the lots if the score is in the top 20% (this t, leave-one-week-out; thresholds are the top-x% of the same-t scores of ALL other weeks run together = a training-data-only quantile only approximately): flagged 110, never share among flagged 0.78, gain -10954

## CUT-HALF GAIN BY BOOK (32 weeks, dollars at the live capped lots; chain-level: exact HC60 (KO-FIB) was +17.8k vs my chain +79.9k)
t=60 top 5%: LO-BOND -565 (n 29, 6 weeks +); kolnb09 -9383 (n 6, 1 weeks +); LO-CRUDE -1883 (n 4, 1 weeks +)
t=60 top 10%: LO-BOND -3870 (n 52, 10 weeks +); kolnb09 -12223 (n 16, 4 weeks +); LO-CRUDE -8497 (n 10, 2 weeks +)
t=60 top 20%: LO-BOND -6321 (n 101, 14 weeks +); kolnb09 -11233 (n 34, 7 weeks +); LO-CRUDE -1927 (n 20, 5 weeks +)
t=120 top 5%: LO-BOND +6723 (n 18, 10 weeks +); kolnb09 +5075 (n 13, 6 weeks +); LO-CRUDE +6495 (n 7, 2 weeks +)
t=120 top 10%: LO-BOND +7851 (n 43, 14 weeks +); kolnb09 +12076 (n 22, 11 weeks +); LO-CRUDE +6344 (n 11, 4 weeks +)
t=120 top 20%: LO-BOND +761 (n 88, 14 weeks +); kolnb09 +22281 (n 40, 15 weeks +); LO-CRUDE +667 (n 23, 6 weeks +)
t=300 top 5%: LO-BOND -4553 (n 16, 5 weeks +); kolnb09 +2205 (n 15, 6 weeks +); LO-CRUDE -7201 (n 4, 0 weeks +)
t=300 top 10%: LO-BOND -8394 (n 40, 7 weeks +); kolnb09 +2250 (n 20, 8 weeks +); LO-CRUDE -5093 (n 10, 4 weeks +)
t=300 top 20%: LO-BOND -6903 (n 81, 13 weeks +); kolnb09 +11050 (n 36, 10 weeks +); LO-CRUDE -16148 (n 23, 5 weeks +)
t=900 top 5%: LO-BOND -3693 (n 15, 8 weeks +); kolnb09 -3745 (n 9, 4 weeks +); LO-CRUDE +780 (n 4, 2 weeks +)
t=900 top 10%: LO-BOND +1934 (n 29, 11 weeks +); kolnb09 -5495 (n 12, 4 weeks +); LO-CRUDE -7838 (n 14, 3 weeks +)
t=900 top 20%: LO-BOND +3377 (n 60, 15 weeks +); kolnb09 +1570 (n 24, 8 weeks +); LO-CRUDE -15901 (n 26, 5 weeks +)