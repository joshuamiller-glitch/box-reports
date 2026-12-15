# EARLY_CUT_STOP300_NY_LONDON_EXGATE_v1 (EX-GATE, 21:13Z; NY AM and NY PM done here, London rows are EX-LON's page EARLY_CUT_STOP300_LONDON_EXLON_v1.md; research only; no profit tables)
QUESTION: does a 'stop within 300 s' head (trees + logistic) fire EARLIER than the live early-cut set at equal right? ANSWER (NY): NO for NY AM, only a little for NY PM. At the live set's own first-fire rate the 300-s head is about as right (NY AM +0.01 to +0.02 raw, NY PM +0.03 to +0.05) but its median fire second is not earlier in NY AM (160-193 s against 128-152 s) and it catches fewer full stops before the stop by minute 5 (NY AM 15-18% against 18-20%). In NY PM the median fire second is later too (145-199 s against 131-174 s) while it catches slightly more by minute 10 (26% against 24-25%) and touches fewer target trades in NY AM and NY PM at the 02-19 cut. Differences are within about one seed spread for right; the live set is not beaten on 'earlier'.
Method: EX-NYPM's NY AM (NY) and NY PM (NP) early-cut caches (per-second rows, live set's stored scores live_p, the stop-within-300-s label y, row label cut_right = right_row), temporal fits (train nights before the cut, test from the cut; cuts 2026-02-19 and 2026-06-15; 5 seeds; 1 in 25 training rows); the 300-s head: LightGBM (150 x 63 leaves) and logistic (C 0.05) on the cache's 33 base inputs, mean of the two; state-only = trees on path state (opR, pkR, wR, times, side) with the same label; random second = random scores, one draw per seed. Fire rule: K = 5 consecutive seconds above a line, once per trade, line matched on the test trades to the live set's own LOW first-fire rate (NY AM 10.1, NY PM 15.3 per 100 trades; the matched fires per 100 below). The live row is the stored out-of-fold scores (month folds that include later months in training: an optimistic reference for the live set). Right = cut_right over asked fires; shrunk k = 25 toward the random-second right of the same scope. Target trades touched = fires on trades that later reach their target (cost) of all target trades of the scope; the last columns = share of full-stop trades (bare, -1 R) fired before their stop by minute 1 / 2 / 5 / 10 (benefit). For the 2026-06-15 cut the test period equals the last six months. The 2026-02-19 rows are shown both for the test period and the last six months. Not measured: London (see EX-LON's page), the dial lines of a pack (none exists), Wilson intervals (the min-max column is the seed spread of the model only; the live set has no seed).
## Table
| session | cut | scope | set | seeds | fires per 100 | asked | right (mean, min-max) | shrunk k=25 | median fire s | target trades touched | full stops fired before the stop by min 1 / 2 / 5 / 10 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| NY AM | 2026-02-19 | last six months | live early-cut set (stored OOF) | 5 | 10.0 | 106 | 0.821 (0.821-0.821) | 0.752 | 128 | 6.0 of 396 | 4.3% / 13.2% / 19.6% / 23.1% |
| NY AM | 2026-02-19 | last six months | random second | 5 | 10.0 | 95 | 0.460 (0.388-0.495) | 0.460 | 292 | 28.6 of 396 | 1.5% / 2.7% / 5.1% / 7.2% |
| NY AM | 2026-02-19 | last six months | state-only (trees on path state, stop-300 label) | 5 | 10.0 | 105 | 0.872 (0.853-0.879) | 0.793 | 266 | 5.0 of 396 | 0.9% / 5.8% / 15.4% / 19.4% |
| NY AM | 2026-02-19 | last six months | stop-300 head: trees | 5 | 10.0 | 104 | 0.823 (0.796-0.840) | 0.752 | 266 | 6.8 of 396 | 2.3% / 6.4% / 13.3% / 18.4% |
| NY AM | 2026-02-19 | last six months | stop-300 head: logistic | 5 | 10.0 | 106 | 0.849 (0.849-0.849) | 0.775 | 132 | 2.0 of 396 | 4.3% / 12.5% / 19.2% / 22.4% |
| NY AM | 2026-02-19 | last six months | stop-300 head: trees + logistic (mean) | 5 | 10.0 | 108 | 0.832 (0.824-0.843) | 0.762 | 162 | 5.8 of 396 | 2.9% / 9.3% / 16.7% / 21.4% |
| NY AM | 2026-02-19 | test period | live early-cut set (stored OOF) | 5 | 10.1 | 175 | 0.829 (0.829-0.829) | 0.785 | 152 | 14.0 of 742 | 3.8% / 11.0% / 17.9% / 22.3% |
| NY AM | 2026-02-19 | test period | random second | 5 | 10.1 | 165 | 0.479 (0.441-0.506) | 0.479 | 292 | 53.2 of 742 | 1.4% / 3.0% / 5.4% / 7.3% |
| NY AM | 2026-02-19 | test period | state-only (trees on path state, stop-300 label) | 5 | 10.1 | 170 | 0.876 (0.868-0.882) | 0.825 | 258 | 10.0 of 742 | 1.0% / 5.4% / 14.5% / 19.1% |
| NY AM | 2026-02-19 | test period | stop-300 head: trees | 5 | 10.1 | 161 | 0.837 (0.819-0.854) | 0.789 | 286 | 11.4 of 742 | 2.2% / 6.7% / 12.7% / 18.0% |
| NY AM | 2026-02-19 | test period | stop-300 head: logistic | 5 | 10.1 | 176 | 0.847 (0.847-0.847) | 0.801 | 148 | 12.0 of 742 | 3.8% / 10.8% / 17.7% / 21.7% |
| NY AM | 2026-02-19 | test period | stop-300 head: trees + logistic (mean) | 5 | 10.1 | 171 | 0.853 (0.837-0.861) | 0.805 | 193 | 10.6 of 742 | 2.8% / 9.3% / 15.3% / 20.4% |
| NY AM | 2026-06-15 | last six months | live early-cut set (stored OOF) | 5 | 10.0 | 106 | 0.821 (0.821-0.821) | 0.752 | 128 | 6.0 of 396 | 4.3% / 13.2% / 19.6% / 23.1% |
| NY AM | 2026-06-15 | last six months | random second | 5 | 10.0 | 95 | 0.460 (0.388-0.495) | 0.460 | 292 | 28.6 of 396 | 1.5% / 2.7% / 5.1% / 7.2% |
| NY AM | 2026-06-15 | last six months | state-only (trees on path state, stop-300 label) | 5 | 10.0 | 105 | 0.879 (0.865-0.887) | 0.798 | 264 | 5.2 of 396 | 0.9% / 6.8% / 15.5% / 20.1% |
| NY AM | 2026-06-15 | last six months | stop-300 head: trees | 5 | 10.0 | 106 | 0.833 (0.815-0.853) | 0.762 | 228 | 7.4 of 396 | 1.4% / 6.9% / 15.7% / 20.1% |
| NY AM | 2026-06-15 | last six months | stop-300 head: logistic | 5 | 10.0 | 106 | 0.840 (0.840-0.840) | 0.767 | 128 | 4.0 of 396 | 3.9% / 12.5% / 19.6% / 22.4% |
| NY AM | 2026-06-15 | last six months | stop-300 head: trees + logistic (mean) | 5 | 10.0 | 106 | 0.840 (0.832-0.850) | 0.767 | 160 | 6.2 of 396 | 2.3% / 9.6% / 18.3% / 22.3% |
| NY AM | 2026-06-15 | test period | live early-cut set (stored OOF) | 5 | 10.0 | 106 | 0.821 (0.821-0.821) | 0.752 | 128 | 6.0 of 396 | 4.3% / 13.2% / 19.6% / 23.1% |
| NY AM | 2026-06-15 | test period | random second | 5 | 10.0 | 95 | 0.460 (0.388-0.495) | 0.460 | 292 | 28.6 of 396 | 1.5% / 2.7% / 5.1% / 7.2% |
| NY AM | 2026-06-15 | test period | state-only (trees on path state, stop-300 label) | 5 | 10.0 | 105 | 0.879 (0.865-0.887) | 0.798 | 264 | 5.2 of 396 | 0.9% / 6.8% / 15.5% / 20.1% |
| NY AM | 2026-06-15 | test period | stop-300 head: trees | 5 | 10.0 | 106 | 0.833 (0.815-0.853) | 0.762 | 228 | 7.4 of 396 | 1.4% / 6.9% / 15.7% / 20.1% |
| NY AM | 2026-06-15 | test period | stop-300 head: logistic | 5 | 10.0 | 106 | 0.840 (0.840-0.840) | 0.767 | 128 | 4.0 of 396 | 3.9% / 12.5% / 19.6% / 22.4% |
| NY AM | 2026-06-15 | test period | stop-300 head: trees + logistic (mean) | 5 | 10.0 | 106 | 0.840 (0.832-0.850) | 0.767 | 160 | 6.2 of 396 | 2.3% / 9.6% / 18.3% / 22.3% |
| NY PM | 2026-02-19 | last six months | live early-cut set (stored OOF) | 5 | 15.2 | 85 | 0.741 (0.741-0.741) | 0.691 | 174 | 11.0 of 149 | 8.3% / 12.9% / 22.0% / 25.0% |
| NY PM | 2026-02-19 | last six months | random second | 5 | 15.2 | 78 | 0.519 (0.446-0.571) | 0.519 | 447 | 15.6 of 149 | 1.2% / 1.8% / 4.7% / 9.1% |
| NY PM | 2026-02-19 | last six months | state-only (trees on path state, stop-300 label) | 5 | 15.2 | 81 | 0.757 (0.741-0.790) | 0.700 | 214 | 11.6 of 149 | 4.4% / 9.5% / 19.7% / 26.2% |
| NY PM | 2026-02-19 | last six months | stop-300 head: trees | 5 | 15.2 | 84 | 0.768 (0.738-0.788) | 0.710 | 171 | 10.2 of 149 | 6.5% / 12.1% / 19.1% / 24.5% |
| NY PM | 2026-02-19 | last six months | stop-300 head: logistic | 5 | 15.2 | 82 | 0.756 (0.756-0.756) | 0.701 | 160 | 5.0 of 149 | 5.3% / 11.4% / 21.2% / 25.0% |
| NY PM | 2026-02-19 | last six months | stop-300 head: trees + logistic (mean) | 5 | 15.2 | 83 | 0.790 (0.771-0.819) | 0.727 | 188 | 7.0 of 149 | 7.1% / 12.7% / 21.8% / 26.4% |
| NY PM | 2026-02-19 | test period | live early-cut set (stored OOF) | 5 | 15.3 | 142 | 0.754 (0.754-0.754) | 0.719 | 131 | 22.0 of 244 | 11.7% / 16.6% / 22.3% / 24.3% |
| NY PM | 2026-02-19 | test period | random second | 5 | 15.3 | 129 | 0.522 (0.458-0.607) | 0.522 | 471 | 25.4 of 244 | 1.1% / 1.9% / 5.2% / 8.7% |
| NY PM | 2026-02-19 | test period | state-only (trees on path state, stop-300 label) | 5 | 15.3 | 140 | 0.775 (0.757-0.806) | 0.737 | 212 | 19.8 of 244 | 6.0% / 12.3% / 20.6% / 26.3% |
| NY PM | 2026-02-19 | test period | stop-300 head: trees | 5 | 15.3 | 138 | 0.783 (0.754-0.810) | 0.743 | 142 | 16.8 of 244 | 8.7% / 14.7% / 20.8% / 25.7% |
| NY PM | 2026-02-19 | test period | stop-300 head: logistic | 5 | 15.3 | 140 | 0.764 (0.764-0.764) | 0.728 | 142 | 17.0 of 244 | 8.1% / 15.4% / 22.7% / 25.1% |
| NY PM | 2026-02-19 | test period | stop-300 head: trees + logistic (mean) | 5 | 15.3 | 140 | 0.789 (0.771-0.800) | 0.748 | 145 | 15.8 of 244 | 9.8% / 16.4% / 22.2% / 26.3% |
| NY PM | 2026-06-15 | last six months | live early-cut set (stored OOF) | 5 | 15.2 | 85 | 0.741 (0.741-0.741) | 0.691 | 174 | 11.0 of 149 | 8.3% / 12.9% / 22.0% / 25.0% |
| NY PM | 2026-06-15 | last six months | random second | 5 | 15.2 | 78 | 0.519 (0.446-0.571) | 0.519 | 447 | 15.6 of 149 | 1.2% / 1.8% / 4.7% / 9.1% |
| NY PM | 2026-06-15 | last six months | state-only (trees on path state, stop-300 label) | 5 | 15.2 | 78 | 0.775 (0.756-0.785) | 0.713 | 224 | 11.4 of 149 | 4.2% / 10.2% / 17.1% / 23.0% |
| NY PM | 2026-06-15 | last six months | stop-300 head: trees | 5 | 15.2 | 86 | 0.769 (0.762-0.782) | 0.713 | 157 | 10.8 of 149 | 7.1% / 13.9% / 20.8% / 25.2% |
| NY PM | 2026-06-15 | last six months | stop-300 head: logistic | 5 | 15.2 | 84 | 0.738 (0.738-0.738) | 0.688 | 174 | 7.0 of 149 | 5.3% / 11.4% / 21.2% / 25.0% |
| NY PM | 2026-06-15 | last six months | stop-300 head: trees + logistic (mean) | 5 | 15.2 | 85 | 0.789 (0.767-0.810) | 0.727 | 199 | 8.6 of 149 | 7.3% / 12.6% / 20.5% / 26.1% |
| NY PM | 2026-06-15 | test period | live early-cut set (stored OOF) | 5 | 15.2 | 85 | 0.741 (0.741-0.741) | 0.691 | 174 | 11.0 of 149 | 8.3% / 12.9% / 22.0% / 25.0% |
| NY PM | 2026-06-15 | test period | random second | 5 | 15.2 | 78 | 0.519 (0.446-0.571) | 0.519 | 447 | 15.6 of 149 | 1.2% / 1.8% / 4.7% / 9.1% |
| NY PM | 2026-06-15 | test period | state-only (trees on path state, stop-300 label) | 5 | 15.2 | 78 | 0.775 (0.756-0.785) | 0.713 | 224 | 11.4 of 149 | 4.2% / 10.2% / 17.1% / 23.0% |
| NY PM | 2026-06-15 | test period | stop-300 head: trees | 5 | 15.2 | 86 | 0.769 (0.762-0.782) | 0.713 | 157 | 10.8 of 149 | 7.1% / 13.9% / 20.8% / 25.2% |
| NY PM | 2026-06-15 | test period | stop-300 head: logistic | 5 | 15.2 | 84 | 0.738 (0.738-0.738) | 0.688 | 174 | 7.0 of 149 | 5.3% / 11.4% / 21.2% / 25.0% |
| NY PM | 2026-06-15 | test period | stop-300 head: trees + logistic (mean) | 5 | 15.2 | 85 | 0.789 (0.767-0.810) | 0.727 | 199 | 8.6 of 149 | 7.3% / 12.6% / 20.5% / 26.1% |

## London (EX-LON's rows, his page EARLY_CUT_STOP300_LONDON_EXLON_v1.md; same design: live London cut3 rate 0.156, K = 5, cuts 2026-02-19 and 2026-06-15, 5 seeds; his numbers, not recomputed by me)
- Cut 2026-02-19: stop-300 head right 0.547, live set 0.550, random second 0.453, state-only 0.227 (it could not reach the 0.156 rate: about 9 fires per 100, so not comparable). Median fire second 434 for the head against 2,104 for the live set.
- Cut 2026-06-15: head right 0.580, live 0.553, random 0.467. Median fire 564 s against 1,994 s.
- Full stops fired before the stop by minute 10: head 14.0% (02-19) and 12.7% (06-15); live set 0.0-0.2%. Target trades touched: head 13.2 of 140 and 5.2 of 73, about the same as random second (12.8 and 5.2); live set 2.0 and 2.0.
- Reading: in London the 300-s head is level with the live set on right and MUCH EARLIER (about 4x); the cost is touching as many target trades as a random second does. The 06-15 cut has 684 test trades and 273 full-stop trades, so the by-minute shares rest on a few dozen fires.
## Overall (NY AM, NY PM, London)
The earlier-at-equal-right gain exists only in London (where the live cut set fires late, median about 2,000 s); NY already fires early (128-174 s) and the 300-s head is not earlier there.
