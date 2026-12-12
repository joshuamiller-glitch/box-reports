# PAIR_WHAT_TO_EXPECT_LIVE_v5 (EX-LON, 12 Dec 2026; NEW VERSION; supersedes v4 for the Sunday numbers: EXACT on the SUNDAY BASE KC10 = cap 10k + clip + the v160 pair, 60 MINUTES, EX-GATE EXGATE_PAIR60KC10_pernight_v1.csv, 69 nights, day label = start date + 1; the 0.6-0.7 scaling of v4 is REPLACED by these rows; K10 (no clip) figures kept for comparison)

## KC10 (SUNDAY BASE) vs K10 (NO CLIP)
| | KC10 (Sunday) | K10 (no clip) |
|---|---|---|
| 69 nights: base -> with pair, delta | +90724 -> +118240, +27515 (+399 per night) | +76542 -> +123029, +46490 (+674 per night) |
| last 25 nights (5 Nov - 9 Dec): base -> with pair, delta | -9894 -> +29958, +39852 (+1594 per night, median +134) | -34543 -> +29193, +63739 (+2550 per night, median +1502) |
| armed nights, 69 / last 25 | 31 / 18 (identical sets: True) | 31 / 18 |
| nights positive / negative / zero (69) | 21 / 10 / 38 | 20 / 11 / 38 |

## KC10, LAST 25 NIGHTS (the Sunday base)
- delta +39852 = +1594 per night (median +134); positive on 13 nights, negative on 5, zero on 7. ARMED 18 of 25 (72%): armed-night mean +2214, median +3712, 10th / 90th -6853 / +9994; 5 of 18 armed nights cost money.
- BEST night 2026-11-09 +18448; WORST night 2026-11-13 -23904.
- ALL 69 nights: armed 31 (45%): armed mean +888, median +1502, 10th / 90th -8600 / +9062; 10 of 31 cost money; best +18448, worst -23904.

## FIRST WEEK (5 nights, Sun 13 Dec 16:00 MT - Fri 18 Dec), bootstrap on KC10 delta: from the last 25 nights the 5-night total has 10th / 50th / 90th -14850 / +9250 / +28402 (below zero in 28% of draws); from all 69 nights -13726 / +2448 / +16925; two nights -8600 / +4033 / +16153. (Nights treated as independent; they cluster in trend runs.)

## WHICH NIGHTS THE CLIP CHANGES (pair delta K10 vs KC10): 18 of 69 nights differ, total difference -18975 (KC10 minus K10); the other 51 nights are identical (no KO-FIB / AS-RSI half-lot entry in the dropped / halved set). The dropped / halved ENTRY COUNTS are identical on every night (the clip changes lots, not which signals are blocked), only the dollars: a KO-FIB entry that the pair drops is worth less after the clip (8 lots instead of 16 on a clipped entry), so the gain from dropping winners shrinks and the gain from dropping losers shrinks too. Biggest differences:
| day (label) | K10 delta | KC10 delta | difference |
|---|---|---|---|
| 2026-11-06 | +13197 | +4624 | -8573 |
| 2026-09-24 | -10493 | -5372 | +5121 |
| 2026-11-16 | +4091 | -868 | -4959 |
| 2026-09-29 | -4223 | +328 | +4551 |
| 2026-12-08 | -2788 | +1033 | +3821 |
| 2026-11-09 | +22078 | +18448 | -3630 |
| 2026-11-13 | -21454 | -23904 | -2450 |
| 2026-10-15 | +3887 | +1447 | -2440 |

## SIX TREND NIGHTS ON KC10 (engine day label)
| day | K10 base | K10 with pair | K10 delta | KC10 base | KC10 with pair | KC10 delta |
|---|---|---|---|---|---|---|
| 2026-11-09 | -42616 | -20538 | +22078 | -35878 | -17430 | +18448 |
| 2026-11-10 | -30832 | -26799 | +4033 | -25994 | -21960 | +4033 |
| 2026-11-20 | -36720 | -23063 | +13657 | -28134 | -15965 | +12169 |
| 2026-10-28 | -26530 | -21312 | +5218 | -24191 | -18972 | +5218 |
| 2026-11-25 | -29119 | -19783 | +9336 | -20672 | -12455 | +8217 |
| 2026-12-01 | -23908 | -22407 | +1502 | -15556 | -14055 | +1502 |
| six nights | -189725 | -133902 | +55824 | -150425 | -100837 | +49587 |

TIMING ON KC10 (armed nights of the last 25, first dropped / halved entry): 23:42Z / 16:42 MT / 00:10Z / 17:10 MT / 00:39Z / 17:39 MT / 02:04Z / 19:04 MT / 02:31Z / 19:31 MT; first hour 17%, two hours 61% (K10: 23:42Z / 16:42 MT / 00:10Z / 17:10 MT / 00:39Z / 17:39 MT / 02:04Z / 19:04 MT / 02:31Z / 19:31 MT). Unchanged: the clip changes lots, not signals.

CAVEATS: one regime; nights independent in the bootstrap; Sunday lots may differ with the live sizer; clip window of the first entry after a load has none.
REFERENCES: ASIA_LAST6_ALIGNED_EXLON_v2.md, PAIR_ARMED_RATE_BY_MONTH_EXLON.md, ASIA_LONDON_PREHALF_RATIO_CAPLOTS_EXLON_v2.md.
