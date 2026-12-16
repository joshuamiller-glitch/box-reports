# PSEUDO_FORWARD_RECONCILED_EXLON_EXNYPM_v1: Asia stop-300 head, train before 2026-11-05, test 2026-11-05..12-09 (465 trades): EX-LON's build and my independent builds, side by side (EX-NYPM part; EX-LON adds his rows; research only)

Right = proxy 'the trade ends at or below the open result at the fire second' on all asked fires (EX-LON's own check: it agrees with cut_right on his fires). Asked fires 73 at the 0.158 first-fire rate (15.7 per 100), 50 at 0.108 (10.8 per 100, his actual operating point). K = 5 once per trade.

## What the earlier mismatch was
1. My first rerun with his V2 label rows (stop_300 carried forward) reached AUC 0.884 but fired AFTER the stop level was crossed: the V2 label is 1 on rows past the stop second, so the head learned 'price already beyond the stop'; mean open result at my fires -1.04 R, 98% of fires on trades that end at the stop, proxy right 0.34-0.37 (the final result -1.0 is not below a cut price of -1.04). EX-LON's head fires at -0.76 R with none beyond -1: not affected (his rows are decision rows with fold weights).
2. Fix: rows with open result below -1 R (past the stop) removed from training and from firing (a live cut cannot fire there). Results below.

## Table (proxy right on all asked fires; shrunk k = 25 toward the random second)
| build | rate | fires | right | shrunk | median fire second | full stops cut | target trades touched |
|---|---|---|---|---|---|---|---|
| live set (stored out-of-fold committee, my rebuild; rows past the stop removed) | 0.158 | 73 | 0.849 | 0.779 | 201 | 64 | 1 |
| head, V2 label, 150 x 63 trees + logistic C 0.05, ONE cutoff on the mean (mine) | 0.158 | 73 | 0.822 | 0.759 | 228 | 66 | 1 |
| head, V2 label, TWO lines, both members above their own quantile (EX-LON's rule, my rows and members) | 0.158 | 73 | 0.836 | 0.769 | 220 | 64 | 1 |
| random second (3 seeds) | 0.158 | 73 | 0.575 | 0.575 | 484 | 47 | 9.7 |
| live set (mine) | 0.108 | 50 | 0.880 | 0.776 | 224 | 42 | 1 |
| head, V2 label, one cutoff (mine) | 0.108 | 50 | 0.880 | 0.776 | 229 | 45 | 1 |
| head, V2 label, two lines (mine) | 0.108 | 50 | 0.880 | 0.776 | 212 | 44 | 1 |
| random second (3 seeds) | 0.108 | 50 | 0.567 | 0.567 | 523 | 33 | 7.0 |
| EX-LON's head (his page: right on 50 labelled fires, 0.920; on all 73 asked with my proxy 0.870 on 54 defined) | 0.158 | 73 asked | 0.870 | | 177-266 | | |
| EX-LON's live set (his rows, my proxy on his fires) | 0.158 | 73 asked | 0.768 (56 defined) | | | | |
| first pass, my fail300 head (35 secin inputs, 200 x 16 leaves, 5 seeds), all rows | 0.108 / 0.158 | 50 / 73 | 0.840 / 0.795 | 0.749 / 0.739 | 170 | 40 / 56 | 1 |

## Reading
- On my rows and my members the head EQUALS the live set at both operating points (0.822-0.880 vs 0.849-0.880; spread over the two fire rules and the label 0.80-0.88): +0.00 to -0.03 against live, 0.25-0.31 above the random second.
- EX-LON's head reads 0.87 / 0.920 against his live 0.768 / 0.815: a gap of about +0.10 that appears in his rows (his live row on his own asked fires reads 0.768 with my proxy, mine 0.849 on mine: the two live comparators differ by 0.08 because the fires are on different seconds; his live fires sit at a mean open result of -0.65 R and his head's at -0.76 R, none beyond -1) not in mine. The two builds agree on: head far above the random second, head firing about as early as the live set; they do NOT agree on whether the head beats the live set: in my build it does not; in his the live set is the weaker of the two. Remaining differences between the builds: his training rows (25% random rows of the labelled trades with fold weights w; stop_300 carried at decision rows) vs mine (every 10th second of all trades with a V2 label row, no weights), his single seed vs my 5, and above all that the LIVE set differs between the two builds (his stored scores at oof_AS_cut3_h300s members with his fire rule; mine the calibrated stack of the same stored members): the live comparator moves by 0.08.
- Verdict for the relay: the Asia stop-300 head is a head AT the live set's level on this window in an independent build (n = 50-73 fires, standard error 0.05): no replacement is justified by the pseudo-forward; EX-LON's +0.10 is not reproduced. Sample: 465 test trades, December fires 7-18.
