# NY_PROTECT_EVIDENCE_EXNYPM_v3 (EX-NYPM, 14 Dec 2026): NYPM_protect / NYAM_protect packs (stop to entry after the half sale), out-of-fold labels, tape (EX-GATE EXGATE_PROTECT_LABELS_v1; NOT engine-calibrated for stop_to_entry: sign and order, not dollars)
Bundles: /mnt/l2/l2vast/_bundles/bundle_every_second_NP_protect_v0c (NY PM; manifest session NYPM, action protect) and bundle_every_second_NY_protect_v0c (NY AM; session NYAM, action protect). 34 inputs (the NY 33 + t_since_half counted from the ENGINE half sale). Heads: trees_gb and anchor_gb = y1000 (own value > 1,000 USD), trees_rev300 = value > 0, trees_rev120 = value > 3,000; Mahalanobis and kNN on y1000. Plain vote 3 of 5, K 5, dial x target act rate per trade: target 7.3% (NY PM) / 2.2% (NY AM) x 0.5 / 1.0 / 1.5, LOW default. roll_day rows excluded. Rows: only seconds with print-tape inputs (about 42% of the label rows for NY PM, 84% for NY AM).
## Rows that lead: 2026, last 8 weeks, the signed value (regret included)
| session | dial | window | post-half trades | fired | sum of own value | mean per fire | share of fires with NEGATIVE value (regret) | sum of the negative fires | share of fires > 1,000 USD |
|---|---|---|---|---|---|---|---|---|---|
| NYPM | LOW | 2026 | 709 | 27 | +6700 | +248 | 0.222 | -13495 | 0.444 |
| NYPM | LOW | last 8 weeks | 96 | 1 | +1725 | +1725 | 0.0 | +0 | 1.0 |
| NYPM | LOW | all | 1672 | 59 | -14045 | -238 | 0.373 | -52760 | 0.356 |
| NYPM | MEDIUM | 2026 | 709 | 58 | +25740 | +444 | 0.207 | -28145 | 0.466 |
| NYPM | MEDIUM | last 8 weeks | 96 | 3 | +3210 | +1070 | 0.0 | +0 | 0.667 |
| NYPM | MEDIUM | all | 1672 | 123 | -6125 | -50 | 0.325 | -98030 | 0.35 |
| NYPM | HIGH | 2026 | 709 | 78 | +31780 | +407 | 0.231 | -44590 | 0.462 |
| NYPM | HIGH | last 8 weeks | 96 | 6 | +1500 | +250 | 0.167 | -3660 | 0.5 |
| NYPM | HIGH | all | 1672 | 184 | -5355 | -29 | 0.31 | -136050 | 0.337 |
| NYAM | LOW | 2026 | 1785 | 20 | +3435 | +172 | 0.25 | -13015 | 0.4 |
| NYAM | LOW | last 8 weeks | 167 | 1 | +1410 | +1410 | 0.0 | +0 | 1.0 |
| NYAM | LOW | all | 3745 | 42 | -10205 | -243 | 0.357 | -33655 | 0.262 |
| NYAM | MEDIUM | 2026 | 1785 | 38 | +10270 | +270 | 0.263 | -20770 | 0.368 |
| NYAM | MEDIUM | last 8 weeks | 167 | 4 | +4160 | +1040 | 0.0 | +0 | 0.5 |
| NYAM | MEDIUM | all | 3745 | 82 | -7540 | -92 | 0.28 | -47065 | 0.207 |
| NYAM | HIGH | 2026 | 1785 | 64 | +5665 | +89 | 0.297 | -37845 | 0.312 |
| NYAM | HIGH | last 8 weeks | 167 | 4 | +3785 | +946 | 0.0 | +0 | 0.5 |
| NYAM | HIGH | all | 3745 | 124 | -19720 | -159 | 0.306 | -73135 | 0.185 |
## Causal AUC at fixed seconds after the half sale (one row per trade, out of fold)
| session | seconds after half | trades | y1000 rate | AUC y1000 | AUC value>0 |
|---|---|---|---|---|---|
| NYPM | 30 | 1452 | 0.075 | 0.796 | 0.784 |
| NYPM | 60 | 1316 | 0.081 | 0.819 | 0.808 |
| NYPM | 300 | 717 | 0.114 | 0.876 | 0.873 |
| NYPM | 600 | 423 | 0.135 | 0.886 | 0.892 |
| NYPM | 1200 | 203 | 0.163 | 0.91 | 0.928 |
| NYAM | 30 | 2473 | 0.029 | 0.804 | 0.72 |
| NYAM | 60 | 1884 | 0.036 | 0.842 | 0.769 |
| NYAM | 300 | 616 | 0.057 | 0.867 | 0.818 |
| NYAM | 600 | 257 | 0.066 | 0.851 | 0.807 |
| NYAM | 1200 | 85 | 0.047 | 0.898 | 0.774 |
## Reading
The committee ranks protect-pays rows well at fixed seconds (AUC 0.80-0.91), but part of that is separating green from not-green rows: the first-fire values are the test. Over the whole history the signed sum is NEGATIVE at every dial (regret larger than the gains); in 2026 it is positive (NY PM +6.7k LOW, +25.7k MEDIUM, +31.8k HIGH; NY AM +3.4k, +10.3k, +5.7k), with 21-30% of fires being regret. Last 8 weeks: 1-6 fires only, too few to read. Opposite-risk share = the share of negative fires (about a third over the full history, 21-30% in 2026). Labels, not tests; engine calibration of stop_to_entry still to run by EX-GATE.

## Worst day with and without protect (tape proxy: base = the K10 base P&L of all trades of the ET day, protect = signed own value of the first fires added; no fees)
| session | window | base | LOW | MEDIUM | HIGH |
|---|---|---|---|---|---|
| NYPM | 2026 | base worst day -16468 (2026-07-02) | LOW: -16468 (2026-07-02) | MEDIUM: -16468 (2026-07-02) | HIGH: -16468 (2026-07-02) |
| NYPM | last 8 weeks | base worst day -7769 (2026-10-26) | LOW: -7769 (2026-10-26) | MEDIUM: -7769 (2026-10-26) | HIGH: -7769 (2026-10-26) |
| NYAM | 2026 | base worst day -28618 (2026-03-24) | LOW: -28618 (2026-03-24) | MEDIUM: -28618 (2026-03-24) | HIGH: -28618 (2026-03-24) |
| NYAM | last 8 weeks | base worst day -16252 (2026-10-27) | LOW: -16252 (2026-10-27) | MEDIUM: -16252 (2026-10-27) | HIGH: -16252 (2026-10-27) |
Strict '>' rule and a t-gap reset in the bundle and the flag files (v0c). The engine row comes from EX-GATE (flag files in autopilot/).
