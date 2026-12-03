# EX_NYPM_NEW_BOOKS (base v87): NY PM new-book search for whole-book DD (orders 3 Dec 04:20Z and 05:52Z; size-neutral; research only)

Base v87 = v87 row TL3_EXS_SN1_AS84 + TL3_EXS_SN1_LO + TL3_EXF_R22_NY_joint_cap_SN + TL3_EXS_SN1_NP (no BOTH14, no London add) = +4587k / DD 33.9k / worst week -24.3k / score 135.5 (episode-removed score 128.5). Exact engine, size-neutral, 37 months, in-sample.

## Population and screen

Candidates = every exact 1-lot TL3_HF_* set (954 with 36+ months) whose event file enters 12:00-16:00 ET for at least 50% of signals: 56 cells (NPA 10, NPB 10, NPC 8, NPD 28). The registry holds no other exact NY PM cells; other-session cells (fades, diversifiers) do not trade in the NY PM window. Linear screen (exact 1-lot MF1 daily series x 1..5 lots added to the base; layers not re-run): 280 rows, 42% of them beat the base score; the full table is in session_proc/NPNEW_screen.csv.

## Linear-screen picks that pass held-out (score above base >= 9 / 10 and DD <= base >= 7 / 10), equal-DD walk-forward >= 58%, with the date-shift luck test and the episode-removed score

| cell x lots | score | income | max DD | worst week | L26 | L13 | held-out score / DD | WF | episode-removed score | date-shift (beats / 30) | 1-lot cell income / DD |
|---|---|---|---|---|---|---|---|---|---|---|---|
| NPA02 x2 | 140.3 | +4658k | 33.2k | -27.7k | +1148k | +506k | 10 / 10 | 67% | 133.6 | 28 / 30 | +36k / 6.4k |
| NPA02 x3 | 136.9 | +4694k | 34.3k | -29.6k | +1155k | +512k | 10 / 7 | 60% | 134.6 | 25 / 30 | +36k / 6.4k |
| NPC04 x3 | 144.0 | +4759k | 33.0k | -26.9k | +1184k | +499k | 8 / 8 | 57% | 136.7 | 29 / 30 | +57k / 8.0k |
| NPA04 x5 | 142.3 | +4741k | 33.3k | -27.4k | +1170k | +518k | 10 / 8 | 66% | 136.2 | 29 / 30 | +31k / 8.3k |
| NPD23 x5 | 143.3 | +4736k | 33.0k | -26.8k | +1150k | +499k | 8 / 8 | 66% | 135.5 | 23 / 30 | +30k / 3.6k |
| NPB05 x2 | 139.6 | +4734k | 33.9k | -25.7k | +1162k | +514k | 7 / 4 | 63% | 132.5 | 23 / 30 | +74k / 12.4k |
| NPB03 x3 | 138.9 | +4704k | 33.9k | -29.4k | +1146k | +504k | 8 / 8 | 73% | 131.9 | 13 / 30 | +39k / 4.8k |
| NPC02 x3 | 142.2 | +4698k | 33.0k | -22.3k | +1159k | +501k | 10 / 10 | 66% | 135.0 | 28 / 30 | +37k / 10.8k |
| NPD12 x2 | 141.6 | +4679k | 33.0k | -27.3k | +1167k | +500k | 10 / 10 | 73% | 134.3 | 23 / 30 | +46k / 14.1k |
| NPD15 x2 | 137.1 | +4655k | 34.0k | -25.8k | +1165k | +514k | 4 / 1 | 69% | 130.1 | 26 / 30 | +34k / 18.2k |
| NPC02 x5 | 144.4 | +4772k | 33.0k | -23.5k | +1176k | +505k | 10 / 7 | 61% | 137.2 | 27 / 30 | +37k / 10.8k |
| NPA04 x4 | 142.5 | +4710k | 33.0k | -26.6k | +1163k | +513k | 10 / 10 | 70% | 135.3 | 28 / 30 | +31k / 8.3k |
| NPC04 x2 | 142.3 | +4701k | 33.0k | -25.3k | +1168k | +498k | 10 / 8 | 69% | 135.0 | 25 / 30 | +57k / 8.0k |
| NPA06 x2 | 141.8 | +4742k | 33.4k | -24.5k | +1128k | +513k | 10 / 8 | 58% | 136.4 | 29 / 30 | +78k / 25.4k |
| NPB05 x1 | 141.0 | +4660k | 33.0k | -25.0k | +1148k | +504k | 10 / 10 | 66% | 133.8 | 28 / 30 | +74k / 12.4k |
| NPD10 x1 | 140.8 | +4653k | 33.0k | -26.3k | +1145k | +507k | 10 / 7 | 67% | 133.6 | 30 / 30 | +66k / 7.1k |

## Nested held-out over ALL 56 cells x 5 lots (the pick is made inside the 3 training periods only, then read on the 2 other periods)

| training periods | pick | train score pick vs base | TEST score pick | TEST score base | test score above base | test DD <= base |
|---|---|---|---|---|---|---|
| P012 | NPB04x3 | 89.0 vs 80.8 | 39.7 | 46.2 | no | no |
| P013 | NPB04x3 | 90.4 vs 81.4 | 38.5 | 45.8 | no | no |
| P014 | NPC06x3 | 84.1 vs 76.0 | 42.9 | 52.0 | no | no |
| P023 | NPA02x5 | 87.1 vs 79.3 | 45.4 | 44.8 | YES | no |
| P024 | NPA09x4 | 83.7 vs 73.6 | 35.8 | 50.2 | no | no |
| P034 | NPA09x3 | 79.6 vs 74.2 | 42.1 | 49.6 | no | no |
| P123 | NPB04x3 | 79.8 vs 71.3 | 48.3 | 50.9 | no | no |
| P124 | NPB05x5 | 73.6 vs 66.0 | 45.7 | 56.6 | no | no |
| P134 | NPC06x3 | 73.8 vs 66.6 | 51.4 | 56.0 | no | no |
| P234 | NPD12x1 | 78.7 vs 71.8 | 62.0 | 59.6 | YES | YES |

Nested: test score above base in 2 / 10 splits, test DD <= base in 1 / 10.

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
| NPC02 x5 | running | | | | | | | | | |
| NPA04 x4 | running | | | | | | | | | |
| NPC04 x2 | running | | | | | | | | | |
| NPA06 x2 | running | | | | | | | | | |
| NPB05 x1 | running | | | | | | | | | |
| NPD10 x1 | running | | | | | | | | | |