# EARLY_CUT_H300S_NY_EXNYPM_v1: NY AM and NY PM early cut in the h300s (stop within 300 s) form, retrained with the multi-horizon and momentum inputs (EX-NYPM, 15 Dec 2026; relay order 2220Z JOB 2 (e); counts only)

Question: EX-GATE's EARLY_CUT_STOP300_NY_LONDON_EXGATE_v1b read 'NY AM no, NY PM a little'. Here the same label (stop within 300 s, hazard label h300 of the live cut tables) with (1) the stop-within-N heads N = 120 / 300 / 600 / 900 (trees + logistic, 5 seeds, walk-forward cuts 2026-02-19 and 2026-06-15; EARLY_CUT_MULTI_HORIZON_NY_EXNYPM_v1.md), and (2) the committee families with the momentum G1-G6 and first-passage / regime inputs added (LightGBM +G, +F, all, XGBoost, CatBoost, extra trees, random forest; 3 seeds, month folds; JOB2_NY_COMMITTEE_SEEDS / FAMILIES_RECHECK pages), at the live set's own rate (NY AM 10.1, NY PM 15.3 per 100 trades, K = 5, once per trade; both above the 5-per-100 floor), shrink k = 25 toward the RANDOM-SECOND base, last six months first.

## Walk-forward heads vs the live set (test period after the cut; right = cut_right at the fire; shrunk toward the random-second row)

| session | cut | scope | row | fires per 100 | n right | right | shrunk (random base) | median second | target trades touched | full stops cut | caught by minute 2 (% of full stops) |
|---|---|---|---|---|---|---|---|---|---|---|---|
| NY AM | 2026-06-15 | last six months (from 2026-06-14) | live early-cut set (stored out-of-fold) | 10.0 | 106 | 0.821 | 0.753 | 128 | 6 | 71 | 13.5 |
| NY AM | 2026-06-15 | last six months (from 2026-06-14) | random second | 10.0 | 96 | 0.464 | 0.464 | 285 | 29 | 27 | 2.7 |
| NY AM | 2026-06-15 | last six months (from 2026-06-14) | stop-120 head (trees + logistic mean) | 10.0 | 105 | 0.869 | 0.791 | 174 | 5 | 75 | 9.3 |
| NY AM | 2026-06-15 | last six months (from 2026-06-14) | stop-300 head (trees + logistic mean) | 10.0 | 106 | 0.845 | 0.772 | 159 | 6 | 73 | 9.9 |
| NY AM | 2026-06-15 | last six months (from 2026-06-14) | stop-600 head (trees + logistic mean) | 10.0 | 108 | 0.852 | 0.779 | 143 | 6 | 77 | 11.8 |
| NY AM | 2026-06-15 | last six months (from 2026-06-14) | stop-900 head (trees + logistic mean) | 10.0 | 106 | 0.825 | 0.756 | 142 | 7 | 74 | 11.7 |
| NY AM | 2026-06-15 | test period | live early-cut set (stored out-of-fold) | 10.0 | 106 | 0.821 | 0.753 | 128 | 6 | 71 | 13.5 |
| NY AM | 2026-06-15 | test period | random second | 10.0 | 96 | 0.464 | 0.464 | 285 | 29 | 27 | 2.7 |
| NY AM | 2026-06-15 | test period | stop-120 head (trees + logistic mean) | 10.0 | 105 | 0.869 | 0.791 | 174 | 5 | 75 | 9.3 |
| NY AM | 2026-06-15 | test period | stop-300 head (trees + logistic mean) | 10.0 | 106 | 0.845 | 0.772 | 159 | 6 | 73 | 9.9 |
| NY AM | 2026-06-15 | test period | stop-600 head (trees + logistic mean) | 10.0 | 108 | 0.852 | 0.779 | 143 | 6 | 77 | 11.8 |
| NY AM | 2026-06-15 | test period | stop-900 head (trees + logistic mean) | 10.0 | 106 | 0.825 | 0.756 | 142 | 7 | 74 | 11.7 |
| NY AM | 2026-02-19 | last six months (from 2026-06-14) | live early-cut set (stored out-of-fold) | 10.4 | 109 | 0.817 | 0.752 | 126 | 7 | 73 | 13.5 |
| NY AM | 2026-02-19 | last six months (from 2026-06-14) | random second | 10.4 | 94 | 0.469 | 0.469 | 279 | 28 | 27 | 2.6 |
| NY AM | 2026-02-19 | last six months (from 2026-06-14) | stop-120 head (trees + logistic mean) | 10.7 | 113 | 0.865 | 0.793 | 180 | 5 | 82 | 10.7 |
| NY AM | 2026-02-19 | last six months (from 2026-06-14) | stop-300 head (trees + logistic mean) | 10.8 | 115 | 0.818 | 0.756 | 161 | 6 | 79 | 11.0 |
| NY AM | 2026-02-19 | last six months (from 2026-06-14) | stop-600 head (trees + logistic mean) | 10.6 | 113 | 0.828 | 0.763 | 152 | 6 | 78 | 10.9 |
| NY AM | 2026-02-19 | last six months (from 2026-06-14) | stop-900 head (trees + logistic mean) | 10.4 | 108 | 0.797 | 0.735 | 148 | 7 | 75 | 11.3 |
| NY AM | 2026-02-19 | test period | live early-cut set (stored out-of-fold) | 10.1 | 175 | 0.829 | 0.785 | 152 | 14 | 129 | 11.4 |
| NY AM | 2026-02-19 | test period | random second | 10.1 | 167 | 0.476 | 0.476 | 296 | 55 | 49 | 3.1 |
| NY AM | 2026-02-19 | test period | stop-120 head (trees + logistic mean) | 10.1 | 174 | 0.876 | 0.825 | 203 | 11 | 137 | 9.2 |
| NY AM | 2026-02-19 | test period | stop-300 head (trees + logistic mean) | 10.1 | 169 | 0.847 | 0.799 | 194 | 10 | 127 | 9.6 |
| NY AM | 2026-02-19 | test period | stop-600 head (trees + logistic mean) | 10.1 | 169 | 0.846 | 0.799 | 180 | 11 | 127 | 9.1 |
| NY AM | 2026-02-19 | test period | stop-900 head (trees + logistic mean) | 10.1 | 162 | 0.826 | 0.779 | 174 | 12 | 122 | 9.3 |
| NY PM | 2026-06-15 | last six months (from 2026-06-14) | live early-cut set (stored out-of-fold) | 15.2 | 85 | 0.741 | 0.692 | 174 | 11 | 47 | 13.6 |
| NY PM | 2026-06-15 | last six months (from 2026-06-14) | random second | 15.2 | 79 | 0.527 | 0.527 | 424 | 16 | 19 | 2.0 |
| NY PM | 2026-06-15 | last six months (from 2026-06-14) | stop-120 head (trees + logistic mean) | 15.2 | 80 | 0.842 | 0.767 | 225 | 6 | 50 | 13.6 |
| NY PM | 2026-06-15 | last six months (from 2026-06-14) | stop-300 head (trees + logistic mean) | 15.2 | 85 | 0.769 | 0.714 | 179 | 8 | 47 | 12.3 |
| NY PM | 2026-06-15 | last six months (from 2026-06-14) | stop-600 head (trees + logistic mean) | 15.2 | 85 | 0.775 | 0.718 | 176 | 9 | 48 | 13.6 |
| NY PM | 2026-06-15 | last six months (from 2026-06-14) | stop-900 head (trees + logistic mean) | 15.2 | 84 | 0.762 | 0.708 | 218 | 9 | 46 | 10.3 |
| NY PM | 2026-06-15 | test period | live early-cut set (stored out-of-fold) | 15.2 | 85 | 0.741 | 0.692 | 174 | 11 | 47 | 13.6 |
| NY PM | 2026-06-15 | test period | random second | 15.2 | 79 | 0.527 | 0.527 | 424 | 16 | 19 | 2.0 |
| NY PM | 2026-06-15 | test period | stop-120 head (trees + logistic mean) | 15.2 | 80 | 0.842 | 0.767 | 225 | 6 | 50 | 13.6 |
| NY PM | 2026-06-15 | test period | stop-300 head (trees + logistic mean) | 15.2 | 85 | 0.769 | 0.714 | 179 | 8 | 47 | 12.3 |
| NY PM | 2026-06-15 | test period | stop-600 head (trees + logistic mean) | 15.2 | 85 | 0.775 | 0.718 | 176 | 9 | 48 | 13.6 |
| NY PM | 2026-06-15 | test period | stop-900 head (trees + logistic mean) | 15.2 | 84 | 0.762 | 0.708 | 218 | 9 | 46 | 10.3 |
| NY PM | 2026-02-19 | last six months (from 2026-06-14) | live early-cut set (stored out-of-fold) | 16.7 | 91 | 0.725 | 0.682 | 174 | 13 | 47 | 15.2 |
| NY PM | 2026-02-19 | last six months (from 2026-06-14) | random second | 15.2 | 79 | 0.524 | 0.524 | 414 | 16 | 20 | 2.1 |
| NY PM | 2026-02-19 | last six months (from 2026-06-14) | stop-120 head (trees + logistic mean) | 15.6 | 82 | 0.832 | 0.760 | 231 | 6 | 50 | 12.7 |
| NY PM | 2026-02-19 | last six months (from 2026-06-14) | stop-300 head (trees + logistic mean) | 16.5 | 91 | 0.733 | 0.688 | 143 | 11 | 48 | 14.2 |
| NY PM | 2026-02-19 | last six months (from 2026-06-14) | stop-600 head (trees + logistic mean) | 16.4 | 95 | 0.731 | 0.688 | 131 | 16 | 51 | 16.2 |
| NY PM | 2026-02-19 | last six months (from 2026-06-14) | stop-900 head (trees + logistic mean) | 17.0 | 91 | 0.729 | 0.684 | 184 | 13 | 47 | 12.7 |
| NY PM | 2026-02-19 | test period | live early-cut set (stored out-of-fold) | 15.3 | 142 | 0.754 | 0.721 | 131 | 22 | 88 | 17.4 |
| NY PM | 2026-02-19 | test period | random second | 15.3 | 132 | 0.536 | 0.536 | 474 | 26 | 33 | 1.7 |
| NY PM | 2026-02-19 | test period | stop-120 head (trees + logistic mean) | 15.3 | 137 | 0.841 | 0.794 | 225 | 12 | 97 | 14.6 |
| NY PM | 2026-02-19 | test period | stop-300 head (trees + logistic mean) | 15.3 | 141 | 0.762 | 0.728 | 135 | 18 | 89 | 16.6 |
| NY PM | 2026-02-19 | test period | stop-600 head (trees + logistic mean) | 15.3 | 144 | 0.767 | 0.733 | 111 | 22 | 93 | 18.7 |
| NY PM | 2026-02-19 | test period | stop-900 head (trees + logistic mean) | 15.3 | 142 | 0.771 | 0.736 | 155 | 19 | 92 | 16.0 |

## Verdict

NY AM: NO change. The stop-within-300 s head and its siblings fire at about the live second (median 143-203 s vs live 128-152 s) with a right share +0.02 to +0.05 above live (0.845-0.869 vs 0.821-0.829), but the gain is inside the seed / cut spread on 71-77 full stops per cell, and the minute-2 catch is lower (9-12% vs 11-14%): not a faster cut, not a clearly better one. The momentum / first-passage inputs add nothing over the live inputs (the families table: right 0.845-0.854 on 426-437 asked fires vs 0.812, shrunk to the random base 0.826-0.835, below live + 0.03). NY PM: a little, as EX-GATE found: right 0.76-0.84 vs live 0.74-0.75 on the heads, minute-2 catch about equal, median second 111-225 s vs 131-174 s (stop-600 at about the live second with 18.7% vs 17.4% caught by minute 2 in one cut, equal in the other), target trades touched 6-22 vs 11-22: the stop-600 head is the one cell that is not worse on any column in one of the two cuts; not repeated in the other. Nothing here meets the one gate (better on right AND caught AND no more target trades, in both cuts). Same sizes as the live sets (no extra runtime): a retrained head would be the same V1 cut layout with a different label column.
