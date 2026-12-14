# EVERY_SECOND_SKILL_TABLE_ASIA_MANAGE_EXLON_v1 (summary first)
READ: (1) rank skill is tiny: Spearman of the calibrated score with the action's own value 0.04-0.07 for close / sells, 0.08-0.22 for stop_entry / tighten (the stop moves rank better because their value is a switch), the logistic anchor ranks better than the trees on every action; (2) top decile: for close and the sells the top 10 % of scores average $5-73 above the all-row mean (close: top decile +$18 vs -$55 for all rows), but for stop_entry and tighten the top decile is WORSE than average (-$2 to -$13); (3) THE FIRST FIRES OF THE COMMITTEE (section d) ARE WORSE THAN THE AVERAGE ROW OF THE SAME TRADE in every action and dial (fire minus within-trade -$2 to -$88; at LOW for close -$74, stop_entry -$88): the first second at which K = 5 consecutive seconds are above the line is an EARLY row of a trade whose later rows are worth more: the lines isolate rows that look good by score but the ONCE-PER-TRADE FIRST FIRE rule picks the earliest of them; the share of fires with positive value is 58-74 % (value > 0 on most rows because the bare trade's exit is usually worse than the price at the decision second; the base rate is in the all-rows column). (4) Nothing here is a result in dollars: tape values, hindsight labels, out of fold, not engine-calibrated.

## Tables (EX-LON; Asia manage pack 1, bundle_every_second_AS_manage_pack1_v1)
Labelled: OUT-OF-FOLD scores (5 month-block folds), TAPE values in dollars per INITIAL LOT (EX-GATE V2 bare labels _v2, aligned; value of the action at the decision second against holding to the bare exit), NOT engine-calibrated, hindsight labels, 15754202 decision rows of 7,119 bare Asia trades. Not a pack gate: a statement of what the lines isolate.

## (a) rank correlation and (b) top-decile lift, per member and action (score = calibrated usd per initial lot; top decile = the 10 % of rows with the highest score)
| action | member | Spearman | mean value, top decile ($) | mean value, all rows ($) | lift ($) |
|---|---|---|---|---|---|
| close | trees_value | 0.046 | 18 | -55 | 73 |
| close | anchor_best | 0.066 | -30 | -55 | 25 |
| sell_two_thirds | trees_value | 0.041 | -0 | -36 | 35 |
| sell_two_thirds | anchor_best | 0.066 | -21 | -36 | 15 |
| sell_half | trees_value | 0.040 | -4 | -25 | 21 |
| sell_half | anchor_best | 0.072 | -14 | -25 | 11 |
| sell_third | trees_value | 0.045 | -0 | -18 | 18 |
| sell_third | anchor_best | 0.067 | -13 | -18 | 5 |
| stop_entry | trees_value | 0.083 | -23 | -20 | -3 |
| stop_entry | anchor_best | 0.136 | -32 | -20 | -13 |
| tighten_2 | trees_value | 0.117 | -23 | -13 | -10 |
| tighten_2 | anchor_best | 0.180 | -25 | -13 | -12 |
| tighten_1 | trees_value | 0.157 | -20 | -7 | -13 |
| tighten_1 | anchor_best | 0.222 | -9 | -7 | -2 |

## (c) rows above / below each member line (vote lines, dials LOW / MEDIUM / HIGH): share of rows above the line; mean own value above, below, all
| action | member | dial | share of rows above | mean value above ($) | mean value below ($) | mean value all ($) |
|---|---|---|---|---|---|---|
| close | trees_value | LOW | 25.0% | -43 | -59 | -55 |
| close | trees_value | MEDIUM | 36.2% | -54 | -56 | -55 |
| close | trees_value | HIGH | 74.2% | -54 | -59 | -55 |
| close | anchor_best | LOW | 12.5% | -33 | -58 | -55 |
| close | anchor_best | MEDIUM | 31.3% | -44 | -60 | -55 |
| close | anchor_best | HIGH | 75.5% | -51 | -67 | -55 |
| sell_two_thirds | trees_value | LOW | 24.8% | -30 | -37 | -36 |
| sell_two_thirds | trees_value | MEDIUM | 34.2% | -39 | -33 | -36 |
| sell_two_thirds | trees_value | HIGH | 63.4% | -37 | -33 | -36 |
| sell_two_thirds | anchor_best | LOW | 10.7% | -21 | -37 | -36 |
| sell_two_thirds | anchor_best | MEDIUM | 28.8% | -28 | -39 | -36 |
| sell_two_thirds | anchor_best | HIGH | 69.2% | -34 | -40 | -36 |
| sell_half | trees_value | LOW | 22.5% | -28 | -24 | -25 |
| sell_half | trees_value | MEDIUM | 31.7% | -34 | -20 | -25 |
| sell_half | trees_value | HIGH | 42.9% | -34 | -18 | -25 |
| sell_half | anchor_best | LOW | 9.7% | -14 | -26 | -25 |
| sell_half | anchor_best | MEDIUM | 24.7% | -17 | -27 | -25 |
| sell_half | anchor_best | HIGH | 46.7% | -22 | -27 | -25 |
| sell_third | trees_value | LOW | 16.1% | -12 | -19 | -18 |
| sell_third | trees_value | MEDIUM | 27.4% | -18 | -18 | -18 |
| sell_third | trees_value | HIGH | 35.9% | -19 | -17 | -18 |
| sell_third | anchor_best | LOW | 8.1% | -12 | -18 | -18 |
| sell_third | anchor_best | MEDIUM | 21.3% | -13 | -19 | -18 |
| sell_third | anchor_best | HIGH | 35.0% | -15 | -19 | -18 |
| stop_entry | trees_value | LOW | 18.2% | -12 | -21 | -20 |
| stop_entry | trees_value | MEDIUM | 30.6% | -14 | -22 | -20 |
| stop_entry | trees_value | HIGH | 44.2% | -18 | -21 | -20 |
| stop_entry | anchor_best | LOW | 6.6% | -30 | -19 | -20 |
| stop_entry | anchor_best | MEDIUM | 19.4% | -35 | -16 | -20 |
| stop_entry | anchor_best | HIGH | 37.3% | -39 | -8 | -20 |
| tighten_2 | trees_value | LOW | 11.3% | -21 | -12 | -13 |
| tighten_2 | trees_value | MEDIUM | 21.9% | -15 | -12 | -13 |
| tighten_2 | trees_value | HIGH | 29.1% | -16 | -11 | -13 |
| tighten_2 | anchor_best | LOW | 4.8% | -24 | -12 | -13 |
| tighten_2 | anchor_best | MEDIUM | 14.8% | -28 | -10 | -13 |
| tighten_2 | anchor_best | HIGH | 22.7% | -29 | -8 | -13 |
| tighten_1 | trees_value | LOW | 4.7% | -16 | -6 | -7 |
| tighten_1 | trees_value | MEDIUM | 11.2% | -17 | -6 | -7 |
| tighten_1 | trees_value | HIGH | 18.3% | -14 | -5 | -7 |
| tighten_1 | anchor_best | LOW | 3.0% | -3 | -7 | -7 |
| tighten_1 | anchor_best | MEDIUM | 7.0% | -8 | -7 | -7 |
| tighten_1 | anchor_best | HIGH | 15.1% | -7 | -7 | -7 |

## (d) the committee (vote 2 of 2, K = 5) first fires per dial, out of fold: trades that fired; mean value AT the fire row; mean value over ALL rows of the same trades (within-trade baseline); mean over all rows of all trades; difference fire minus within-trade baseline; share of fires with value > 0
| action | dial | fired trades | mean value at fire ($) | mean value all rows of those trades ($) | mean all rows ($) | fire minus within-trade ($) | fires with value > 0 |
|---|---|---|---|---|---|---|---|
| close | LOW | 2304 | -77 | -4 | -55 | -74 | 69% |
| close | MEDIUM | 4716 | -90 | -21 | -55 | -69 | 63% |
| close | HIGH | 6764 | -84 | -52 | -55 | -31 | 58% |
| sell_two_thirds | LOW | 2111 | -52 | 4 | -36 | -56 | 70% |
| sell_two_thirds | MEDIUM | 4364 | -56 | -18 | -36 | -38 | 64% |
| sell_two_thirds | HIGH | 6546 | -55 | -31 | -36 | -24 | 59% |
| sell_half | LOW | 1846 | -34 | 7 | -25 | -40 | 70% |
| sell_half | MEDIUM | 3630 | -38 | -14 | -25 | -24 | 65% |
| sell_half | HIGH | 5447 | -35 | -15 | -25 | -19 | 62% |
| sell_third | LOW | 1551 | -24 | -7 | -18 | -17 | 70% |
| sell_third | MEDIUM | 3157 | -27 | -11 | -18 | -16 | 66% |
| sell_third | HIGH | 4600 | -26 | -7 | -18 | -18 | 64% |
| stop_entry | LOW | 1752 | -53 | 35 | -20 | -88 | 72% |
| stop_entry | MEDIUM | 3640 | -76 | 6 | -20 | -82 | 65% |
| stop_entry | HIGH | 5372 | -76 | -9 | -20 | -67 | 61% |
| tighten_2 | LOW | 1463 | -31 | -9 | -13 | -22 | 72% |
| tighten_2 | MEDIUM | 3021 | -42 | 0 | -13 | -42 | 65% |
| tighten_2 | HIGH | 4179 | -44 | -8 | -13 | -36 | 61% |
| tighten_1 | LOW | 1136 | 13 | 23 | -7 | -10 | 74% |
| tighten_1 | MEDIUM | 2165 | -6 | -4 | -7 | -2 | 68% |
| tighten_1 | HIGH | 3407 | -24 | -7 | -7 | -17 | 60% |
