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
| NPA02 x2 | +4639k | 32.6k | -26.1k | 142.5 | +1140k | +505k | 8 / 8 | 55% | 135.1 | +2.2 |
| NPA02 x3 | +4696k | 33.2k | -27.7k | 141.5 | +1161k | +513k | 8 / 8 | 54% | 138.8 | +4.6 |
| NPC04 x3 | +4682k | 37.2k | -26.8k | 125.9 | +1181k | +495k | 3 / 0 | 40% | 119.3 | -18.1 |
| NPA04 x5 | +4721k | 33.1k | -27.3k | 142.6 | +1173k | +511k | 7 / 5 | 66% | 135.1 | +0.3 |
| NPD23 x5 | +4665k | 34.8k | -25.6k | 133.9 | +1152k | +498k | 4 / 4 | 54% | 126.7 | -9.4 |
| NPB05 x2 | +4695k | 33.0k | -25.0k | 142.1 | +1157k | +508k | 9 / 8 | 73% | 134.7 | +2.5 |
| NPB03 x3 | +4679k | 34.0k | -27.7k | 137.7 | +1146k | +510k | 4 / 3 | 66% | 130.8 | -1.2 |
| NPC02 x3 | +4678k | 31.7k | -21.9k | 147.4 | +1165k | +505k | 8 / 8 | 64% | 140.3 | +5.3 |
| NPD12 x2 | +4634k | 34.6k | -25.8k | 133.7 | +1152k | +497k | 4 / 4 | 49% | 126.9 | -7.8 |
| NPD15 x2 | +4646k | 32.7k | -25.1k | 142.0 | +1149k | +509k | 8 / 5 | 76% | 134.6 | +4.9 |
| NPC02 x5 | +4734k | 32.3k | -23.2k | 146.7 | +1177k | +509k | 8 / 5 | 64% | 139.7 | +2.3 |
| NPA04 x4 | +4682k | 33.1k | -25.9k | 141.6 | +1162k | +506k | 10 / 10 | 70% | 134.1 | -1.0 |
| NPC04 x2 | +4627k | 34.4k | -24.8k | 134.4 | +1147k | +494k | 5 / 3 | 51% | 127.4 | -7.8 |
| NPA06 x2 | +4764k | 34.0k | -25.8k | 140.1 | +1155k | +506k | 8 / 7 | 57% | 143.0 | -1.8 |
| NPB05 x1 | +4596k | 33.0k | -25.0k | 139.1 | +1125k | +501k | 7 / 8 | 54% | 132.2 | -1.9 |
| NPD10 x1 | +4596k | 32.3k | -26.3k | 142.1 | +1122k | +503k | 10 / 10 | 64% | 136.4 | +1.3 |
## READS 0722Z (exact, size-neutral unless stated)

### A. Alternative brackets, exact bare 1-lot MF1 (TL3_HF_<cell>bN vs the original gate bracket; P0 = last period)

| cell | bracket | exact income | max DD | net / DD | worst week | P0 | P1 | P2 | P3 | P4 | periods positive |
|---|---|---|---|---|---|---|---|---|---|---|---|
| NPA06 | e_t120_s30_T60 (gate) | +77959 | 25422 | 3.07 | -7272 | -1557 | +20366 | +13951 | +35035 | +22295 | 4 |
| NPA06 | e_t120_s60_T60 | +45765 | 31286 | 1.46 | -9488 | -9929 | -8737 | +17186 | +24304 | +14772 | 3 |
| NPA06 | e_t60_s60_T0 | running | | | | | | | | | |
| NPD10 | e_t60_s120_T60 (gate) | +66461 | 7091 | 9.37 | -3610 | +12639 | +13908 | +11143 | +13449 | +6552 | 5 |
| NPD10 | e_t120_s60_T60 | running | | | | | | | | | |
| NPA04 | d_x25_T35 (gate) | +30837 | 8330 | 3.70 | -2444 | +7151 | +8147 | +4830 | +5486 | +7730 | 5 |
| NPA04 | d_x20_T20 | +31372 | 4381 | 7.16 | -1823 | +7561 | +4492 | +685 | +3792 | +6031 | 5 |
| NPA04 | e_t120_s60_T60 | running | | | | | | | | | |
| NPC02 | e_t40_s60_T60 (gate) | +37131 | 10794 | 3.44 | -2959 | +9136 | +3124 | +7619 | +8923 | +8714 | 5 |
| NPC02 | e_t20_s60_T0 | running | | | | | | | | | |
| NPC02 | e_t40_s120_T0 | running | | | | | | | | | |
| NPA02 | d_x25_T35 (gate) | +35794 | 6385 | 5.61 | -1978 | +6556 | +8779 | +10681 | +4942 | +5669 | 5 |
| NPA02 | e_t20_s30_T0 | running | | | | | | | | | |
| NPA02 | e_t40_s120_T0 | running | | | | | | | | | |

### B. Ladder x1 / x2 / x3 / x5 of the NY PM picks on the v87 ladder (AS84 + London d1 + R22 NY joint + the NY PM set with the add; every lots x k, every cap x k), size-neutral exact

| pick | k | income | max DD | worst week | score | income at DD 33.9k (v87 base DD) | v87 base ladder score at k |
|---|---|---|---|---|---|---|---|
| NPA04 x4 | 1 | +4682k | 33.1k | -25.9k | 141.6 | +4793k | 135.5 |
| NPA04 x4 | 2 | +8936k | 70.1k | -54.5k | 127.4 | +4314k | 125.7 |
| NPA04 x4 | 3 | +13516k | 103.2k | -80.3k | 130.9 | +4434k | 126.4 |
| NPA04 x4 | 5 | +22171k | 173.4k | -134.8k | 127.9 | +4330k | 123.6 |
| NPC02 x3 | 1 | +4678k | 31.7k | -21.9k | 147.4 | +4992k | 135.5 |
| NPC02 x3 | 2 | +8871k | 67.6k | -48.4k | 131.3 | +4444k | 125.7 |
| NPC02 x3 | 3 | +13478k | 100.9k | -71.3k | 133.6 | +4522k | 126.4 |
| NPC02 x3 | 5 | +22050k | 166.9k | -119.7k | 132.1 | +4474k | 123.6 |
| NPA02 x2 | 1 | +4639k | 32.6k | -26.1k | 142.5 | +4824k | 135.5 |
| NPA02 x2 | 2 | +8853k | 69.1k | -54.7k | 128.1 | +4337k | 125.7 |
| NPA02 x2 | 3 | +13425k | 101.7k | -80.4k | 132.1 | +4471k | 126.4 |
| NPA02 x2 | 5 | +22028k | 170.8k | -135.1k | 129.0 | +4367k | 123.6 |

### C. V3C18 60 perturbation (EX-FIT request) against v87 (Asia swapped into v87; v87 = +4587k / 33.9k / score 135.5)

| Asia set | income | max DD | worst week | score | L26 | L13 | held-out score / DD | WF |
|---|---|---|---|---|---|---|---|---|
| V3C18 60 (as in set) | +4739k | 32.9k | -24.6k | 144.1 | +1167k | +497k | 7 / 5 | 64% |
| delay 45 | +4754k | 32.9k | -24.6k | 144.6 | +1166k | +497k | 7 / 5 | 64% |
| delay 75 | +4744k | 32.9k | -24.0k | 144.3 | +1167k | +497k | 7 / 5 | 63% |
| lots 3 | +4719k | 32.3k | -24.9k | 146.1 | +1161k | +494k | 9 / 5 | 69% |
| lots 5 | +4795k | 34.2k | -25.1k | 140.3 | +1178k | +496k | 6 / 4 | 66% |
| V3C18 15 | +4763k | 33.5k | -24.6k | 142.3 | +1164k | +495k | 7 / 5 | 64% |
## EXIT KEYS AND BRACKET FORMS for NPA04 x4 and NPC02 x3 (exact whole-book, size-neutral, layers re-run, lots-scaled caps; managed exits only; keys G keep = 75% arm = 50% is gb [0.5, 0.75] etc.)

### On v84: base +3925k / DD 38.2k / worst week -24.1k / score 102.8 (episode-removed 104.3)

| set | form | income | max DD | worst week | score | L26 | L13 | held-out score / DD | WF | episode-removed |
|---|---|---|---|---|---|---|---|---|---|---|
| NPA04x4 | gate d_x25_T35 | +4021k | 37.7k | -26.0k | 106.5 | +887k | +403k | 10 / 10 | 78% | 107.1 |
| NPA04e0 | d_x20_T20 | +3995k | 38.2k | -23.1k | 104.6 | +881k | +398k | 7 / 6 | 63% | 99.0 |
| NPA04e1 | d_x15_T20 | +3969k | 39.1k | -23.5k | 101.6 | +874k | +395k | 5 / 5 | 57% | 105.7 |
| NPA04e2 | d_x25_T20 | running | | | | | | | | |
| NPA04e3 | d_x20_T10 | +3981k | 37.7k | -24.3k | 105.5 | +875k | +392k | 5 / 4 | 63% | 99.8 |
| NPA04e4 | d_x20_T35 | +4000k | 36.8k | -23.1k | 108.8 | +881k | +397k | 10 / 7 | 73% | 104.3 |
| NPA04b1k_G75_50 | d_x20_T20 + key G75_50 | +3972k | 36.1k | -24.1k | 109.9 | +871k | +398k | 10 / 5 | 66% | 105.2 |
| NPA04b1k_G75_30 | d_x20_T20 + key G75_30 | +3929k | 36.4k | -23.9k | 107.8 | +864k | +396k | 10 / 7 | 63% | 103.9 |
| NPA04b1k_G67_50 | d_x20_T20 + key G67_50 | +3977k | 36.1k | -24.1k | 110.2 | +873k | +399k | 9 / 5 | 66% | 104.8 |
| NPA04b1k_TR50_1 | d_x20_T20 + key TR50_1 | +3978k | 35.9k | -22.7k | 110.8 | +870k | +395k | 10 / 9 | 72% | 106.3 |
| NPA04b1k_G75_30_TR50 | d_x20_T20 + key G75_30_TR50 | +3929k | 36.4k | -23.9k | 107.8 | +864k | +396k | 10 / 7 | 63% | 103.9 |
| NPA04b1k_CUT15_50 | d_x20_T20 + key CUT15_50 | +3998k | 38.2k | -23.0k | 104.7 | +882k | +399k | 7 / 6 | 66% | 99.0 |
| NPA04b1k_CUT30_50 | d_x20_T20 + key CUT30_50 | +3995k | 38.2k | -23.1k | 104.6 | +881k | +398k | 7 / 6 | 63% | 99.0 |
| nested pick inside the training periods among the 12 forms of this cell | | | | | | | | 10 / 10 | | |
| NPC02x3 | gate e_t40_s60_T60 | +4016k | 39.1k | -21.9k | 102.7 | +890k | +401k | 6 / 5 | 66% | 123.7 |
| NPC02e1 | e_t20_s60_T0 | running | | | | | | | | |
| NPC02e2 | e_t40_s120_T0 | running | | | | | | | | |
| NPC02k_G75_50 | gate bracket + key G75_50 | +4010k | 36.1k | -21.8k | 111.2 | +887k | +402k | 10 / 10 | 82% | 113.2 |
| NPC02k_G75_30 | gate bracket + key G75_30 | +3973k | 35.5k | -22.3k | 111.8 | +870k | +404k | 10 / 10 | 81% | 112.4 |
| NPC02k_G67_50 | gate bracket + key G67_50 | +4009k | 36.3k | -21.8k | 110.5 | +884k | +401k | 10 / 10 | 82% | 112.6 |
| NPC02k_TR50_1 | gate bracket + key TR50_1 | +4021k | 39.1k | -21.9k | 102.8 | +889k | +403k | 6 / 5 | 67% | 123.8 |
| NPC02k_G75_30_TR50 | gate bracket + key G75_30_TR50 | +3973k | 35.5k | -22.3k | 111.8 | +870k | +404k | 10 / 10 | 81% | 112.4 |
| NPC02k_CUT15_50 | gate bracket + key CUT15_50 | +4014k | 39.1k | -21.9k | 102.6 | +890k | +401k | 6 / 5 | 66% | 117.6 |
| NPC02k_CUT30_50 | gate bracket + key CUT30_50 | +4001k | 39.6k | -21.9k | 101.0 | +882k | +398k | 6 / 5 | 64% | 123.3 |
| nested pick inside the training periods among the 8 forms of this cell | | | | | | | | 7 / 7 | | |

### On v87: base +4587k / DD 33.9k / worst week -24.3k / score 135.5 (episode-removed 128.5)

| set | form | income | max DD | worst week | score | L26 | L13 | held-out score / DD | WF | episode-removed |
|---|---|---|---|---|---|---|---|---|---|---|
| NPA04x4 | gate d_x25_T35 | +4682k | 33.1k | -25.9k | 141.6 | +1162k | +506k | 10 / 10 | 70% | 134.1 |
| NPA04e0 | d_x20_T20 | +4657k | 32.9k | -23.3k | 141.5 | +1156k | +502k | 10 / 10 | 75% | 134.2 |
| NPA04e1 | d_x15_T20 | +4631k | 33.0k | -23.2k | 140.2 | +1149k | +498k | 10 / 10 | 84% | 133.0 |
| NPA04e2 | d_x25_T20 | running | | | | | | | | |
| NPA04e3 | d_x20_T10 | +4642k | 32.9k | -23.2k | 141.1 | +1150k | +496k | 10 / 10 | 84% | 133.8 |
| NPA04e4 | d_x20_T35 | +4662k | 32.9k | -22.8k | 141.7 | +1156k | +501k | 10 / 10 | 84% | 134.4 |
| NPA04b1k_G75_50 | d_x20_T20 + key G75_50 | +4634k | 33.3k | -23.8k | 139.0 | +1146k | +502k | 10 / 10 | 78% | 131.8 |
| NPA04b1k_G75_30 | d_x20_T20 + key G75_30 | +4591k | 34.0k | -24.1k | 135.1 | +1139k | +500k | 10 / 6 | 69% | 128.1 |
| NPA04b1k_G67_50 | d_x20_T20 + key G67_50 | +4639k | 33.5k | -24.0k | 138.6 | +1148k | +503k | 10 / 10 | 76% | 131.4 |
| NPA04b1k_TR50_1 | d_x20_T20 + key TR50_1 | +4640k | 32.9k | -23.6k | 141.0 | +1144k | +499k | 10 / 10 | 75% | 133.8 |
| NPA04b1k_G75_30_TR50 | d_x20_T20 + key G75_30_TR50 | +4591k | 34.0k | -24.1k | 135.1 | +1139k | +500k | 10 / 6 | 69% | 128.1 |
| NPA04b1k_CUT15_50 | d_x20_T20 + key CUT15_50 | +4660k | 32.9k | -22.9k | 141.6 | +1157k | +503k | 10 / 10 | 76% | 134.3 |
| NPA04b1k_CUT30_50 | d_x20_T20 + key CUT30_50 | +4657k | 32.9k | -23.3k | 141.5 | +1156k | +502k | 10 / 10 | 75% | 134.2 |
| nested pick inside the training periods among the 12 forms of this cell | | | | | | | | 10 / 10 | | |
| NPC02x3 | gate e_t40_s60_T60 | +4678k | 31.7k | -21.9k | 147.4 | +1165k | +505k | 8 / 8 | 64% | 140.3 |
| NPC02e1 | e_t20_s60_T0 | running | | | | | | | | |
| NPC02e2 | e_t40_s120_T0 | running | | | | | | | | |
| NPC02k_G75_50 | gate bracket + key G75_50 | +4672k | 31.8k | -22.5k | 146.8 | +1161k | +506k | 8 / 4 | 66% | 139.4 |
| NPC02k_G75_30 | gate bracket + key G75_30 | +4634k | 33.0k | -22.0k | 140.5 | +1144k | +507k | 5 / 4 | 63% | 133.4 |
| NPC02k_G67_50 | gate bracket + key G67_50 | +4670k | 32.0k | -22.7k | 146.1 | +1159k | +505k | 8 / 4 | 64% | 138.8 |
| NPC02k_TR50_1 | gate bracket + key TR50_1 | +4682k | 31.7k | -21.9k | 147.6 | +1163k | +507k | 8 / 8 | 64% | 140.3 |
| NPC02k_G75_30_TR50 | gate bracket + key G75_30_TR50 | +4634k | 33.0k | -22.0k | 140.5 | +1144k | +507k | 5 / 4 | 63% | 133.4 |
| NPC02k_CUT15_50 | gate bracket + key CUT15_50 | +4676k | 31.7k | -21.9k | 147.4 | +1165k | +504k | 8 / 7 | 60% | 140.2 |
| NPC02k_CUT30_50 | gate bracket + key CUT30_50 | +4663k | 31.7k | -21.9k | 147.0 | +1157k | +501k | 8 / 8 | 66% | 139.9 |
| nested pick inside the training periods among the 8 forms of this cell | | | | | | | | 8 / 5 | | |

