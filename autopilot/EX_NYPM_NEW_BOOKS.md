# EX_NYPM_NEW_BOOKS: NY PM new-book search for whole-book DD (order 3 Dec 04:20Z; size-neutral v84 + final NY AM trio row; research only)

Base = SCORE-FIRST final row: TL3_EXF_V84_BOTH14_15_SN + TL3_EXS_SN1_LO + TL3_EXF_R22_NY_joint_cap_SN + TL3_EXS_SN1_NP = +4635k / DD 33.6k / worst week -24.0k / score 138.1 (episode-removed score 131.3). Exact engine, size-neutral, 37 months, in-sample.

## Population and screen

Candidates = every exact 1-lot TL3_HF_* set (954 with 36+ months) whose event file enters 12:00-16:00 ET for at least 50% of signals: 56 cells (NPA 10, NPB 10, NPC 8, NPD 28). The registry holds no other exact NY PM cells; other-session cells (fades, diversifiers) do not trade in the NY PM window. Linear screen (exact 1-lot MF1 daily series x 1..5 lots added to the base; layers not re-run): 280 rows, 42% of them beat the base score; the full table is in session_proc/NPNEW_screen.csv.

## Linear-screen picks that pass held-out (score above base >= 9 / 10 and DD <= base >= 7 / 10), equal-DD walk-forward >= 58%, with the date-shift luck test and the episode-removed score

| cell x lots | score | income | max DD | worst week | L26 | L13 | held-out score / DD | WF | episode-removed score | date-shift (beats / 30) | 1-lot cell income / DD |
|---|---|---|---|---|---|---|---|---|---|---|---|
| NPA02 x2 | 142.9 | +4707k | 32.9k | -27.1k | +1174k | +519k | 10 / 10 | 66% | 135.8 | 30 / 30 | +36k / 6.4k |
| NPA02 x3 | 145.1 | +4743k | 32.7k | -29.0k | +1181k | +525k | 9 / 9 | 61% | 138.1 | 30 / 30 | +36k / 6.4k |
| NPC04 x3 | 143.2 | +4807k | 33.6k | -26.8k | +1211k | +512k | 9 / 7 | 58% | 136.3 | 27 / 30 | +57k / 8.0k |
| NPA04 x5 | 142.6 | +4789k | 33.6k | -26.7k | +1197k | +530k | 10 / 7 | 66% | 135.8 | 29 / 30 | +31k / 8.3k |
| NPD23 x5 | 142.5 | +4784k | 33.6k | -26.2k | +1176k | +512k | 9 / 8 | 63% | 135.1 | 20 / 30 | +30k / 3.6k |
| NPB05 x2 | 142.4 | +4782k | 33.6k | -25.4k | +1188k | +527k | 10 / 9 | 66% | 135.6 | 17 / 30 | +74k / 12.4k |
| NPB03 x3 | 141.5 | +4752k | 33.6k | -29.1k | +1173k | +516k | 9 / 8 | 75% | 134.8 | 21 / 30 | +39k / 4.8k |
| NPC02 x3 | 141.4 | +4747k | 33.6k | -24.2k | +1186k | +513k | 9 / 8 | 66% | 134.6 | 18 / 30 | +37k / 10.8k |
| NPD12 x2 | 140.8 | +4727k | 33.6k | -27.0k | +1193k | +513k | 10 / 10 | 69% | 134.0 | 27 / 30 | +46k / 14.1k |
| NPD15 x2 | 140.1 | +4704k | 33.6k | -25.5k | +1191k | +526k | 10 / 8 | 69% | 133.3 | 26 / 30 | +34k / 18.2k |

## Nested held-out over ALL 56 cells x 5 lots (the pick is made inside the 3 training periods only, then read on the 2 other periods)

| training periods | pick | train score pick vs base | TEST score pick | TEST score base | test score above base | test DD <= base |
|---|---|---|---|---|---|---|
| P012 | NPA02x5 | 91.0 vs 82.9 | 38.6 | 47.2 | no | no |
| P013 | NPA02x5 | 90.6 vs 83.3 | 38.9 | 40.8 | no | no |
| P014 | NPC06x3 | 84.1 vs 77.9 | 45.3 | 46.5 | no | no |
| P023 | NPA05x5 | 83.5 vs 75.9 | 35.1 | 50.6 | no | no |
| P024 | NPB06x5 | 78.0 vs 70.5 | 35.9 | 56.6 | no | no |
| P034 | NPB06x5 | 79.3 vs 71.0 | 35.0 | 53.9 | no | no |
| P123 | NPB03x5 | 84.9 vs 77.4 | 50.0 | 48.8 | YES | YES |
| P124 | NPB05x3 | 78.5 vs 71.7 | 55.6 | 54.2 | YES | no |
| P134 | NPA06x2 | 80.2 vs 75.0 | 54.5 | 53.8 | YES | YES |
| P234 | NPC04x2 | 74.2 vs 64.3 | 62.8 | 61.2 | YES | YES |

Nested: test score above base in 4 / 10 splits, test DD <= base in 3 / 10.

## EXACT rows (TL3_EXS_SN1_NP_<cell>x<k> = size-neutral d1 NY PM + the add; layers re-run; lots-scaled caps: stream caps [84000, 25200] x k / 6, stack profit cap 11,200 x (10 + k) / 10)

| row | exact income | max DD | worst week | score | L26 | L13 | held-out score / DD | WF | episode-removed score | vs linear score |
|---|---|---|---|---|---|---|---|---|---|---|
| NPA02 x2 | running | | | | | | | | | |
| NPA02 x3 | running | | | | | | | | | |
| NPC04 x3 | running | | | | | | | | | |
| NPA04 x5 | running | | | | | | | | | |
| NPD23 x5 | running | | | | | | | | | |
| NPB05 x2 | running | | | | | | | | | |
| NPB03 x3 | running | | | | | | | | | |
| NPC02 x3 | running | | | | | | | | | |
| NPD12 x2 | running | | | | | | | | | |
| NPD15 x2 | running | | | | | | | | | |