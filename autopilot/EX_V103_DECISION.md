# EX_V103_DECISION (EX-NYPM, 4 Dec 2026): one decision sheet for Josh, exact whole-book rows

Base: the NY PM set family with the other sessions exactly as in v102 (Asia R182 EXG, London SN1_LO, NY AM R300 chop cap 3). Row b uses EX-GATE's TL3_EXF_R390_LOO_NP_noBONDskip_TG; c to f are my grafts on it (TL3_EXN_V103_*_TG, ladders _L2/_L3/_L5; code code/nypm/build_v103.py, reader code/nypm/rm_table5.py). Gates are vs row a (v102 as built): held-out = choose on 3 of 5 half-year periods, read on 2 (10 splits), luck = exact delta series date-shift +-3..31 (30 shifts), WF = equal-DD 14-day windows (all / last 26 / last 13). Second-half = 2025-04-30..2026-10-31 (the first-half-fit forward check). Ladder = every session at x2 / x3 / x5 (Asia R190 K_L, London SN<k>_LO, NY AM R262 opp1 L<k>, NY PM set ladder). Nov 2025 zeroed everywhere.

| row | income | % a | DD | ww | wd | L13 / L26 DD | score | held-out score / DD | luck | WF all / L26 / L13 | 2nd-half DD / ww | ladder DD x2 / x3 / x5 | ladder ww x2 / x3 / x5 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| a v102 as built | +4357k | 100.0% | 24.4k | -15.9k | -23.6k | 20.7k / 20.7k | 178.4 | 0/10, 10/10 | 0/30 | - | 23.6k / -11.2k | 45.9k / 70.8k / 116.7k | -29.0k / -44.8k / -73.7k |
| b v102 minus BOND skip | +4364k | 100.1% | 24.4k | -15.5k | -24.0k | 20.7k / 24.0k | 178.7 | 4/10, 5/10 | 17/30 | 40 / 15 / 0% | 24.0k / -12.2k | 47.0k / 70.8k / 117.7k | -31.0k / -47.1k / -78.1k |
| c b + NPA04 x2 key pair | +4417k | 101.4% | 24.0k | -16.2k | -24.0k | 20.1k / 24.0k | 184.3 | 6/10, 6/10 | 26/30 | 60 / 42 / 8% | 24.0k / -11.3k | 47.0k / 70.7k / 117.7k | -32.5k / -48.9k / -81.4k |
| d b + NPA02 lots 2 (key G75_90C30) | +4311k | 98.9% | 23.8k | -13.8k | -23.8k | 20.0k / 23.8k | 181.4 | 4/10, 6/10 | 30/30 | 40 / 42 / 38% | 23.8k / -13.8k | 46.6k / 70.1k / 116.7k | -34.2k / -51.9k / -86.1k |
| e b + NPA04 pair + NPA02 lots 2 | +4370k | 100.3% | 23.9k | -15.0k | -23.8k | 19.6k / 23.8k | 183.1 | 6/10, 6/10 | 30/30 | 54 / 54 / 46% | 23.8k / -12.9k | 46.7k / 70.3k / 116.7k | -32.5k / -49.2k / -81.7k |
| f minimal (no BOND skip, no NPA10) | +4310k | 98.9% | 24.5k | -16.2k | -24.0k | 19.8k / 24.0k | 176.3 | 1/10, 3/10 | 30/30 | 25 / 23 / 0% | 24.5k / -10.0k | 49.9k / 75.0k / 124.1k | -32.4k / -48.9k / -81.3k |

FIRST-HALF FIT (2023-09..2025-04-29): pick among b..f (income >= 97% of a on the first half, lowest DD): d b + NPA02 lots 2 (key G75_90C30)

First-half fit (lowest DD with income >= 97% of a on 2023-09..2025-04-29) picks d. Nested among b..f vs a: picked in 8 of 10 splits (picks c, d, e); test DD <= a in 4 of 8; income >= 97% in 8; mean test DD +0.8%.

## Knock-out status of each added piece (half-year deltas H0..H4, $k; H0 = 2026-05-01..10-30; rule: H0, H1, H2 > 0 and H1, H2 >= 60% of H0)
| piece | H0..H4 | H1/H0, H2/H0 | KO |
|---|---|---|---|
| BOND skip (a - b: value of the skip) | +9.6 / -5.7 / +5.2 / -9.8 / -7.0 | -59% / 54% | FAIL |
| NPA10 x2 (b - f) | +7.5 / +9.2 / +9.4 / +8.9 / +15.4 | 122% / 126% | PASS |
| NPA04 x2 key pair (c - b) | +13.3 / +17.6 / +8.5 / +8.7 / +4.1 | 132% / 64% | PASS |
| NPA02 lots 4 -> 2 (d - b) | +3.9 / -13.6 / -14.9 / -8.7 / -3.8 | -353% / -385% | FAIL |
| NPA04 pair on top of lots 2 (e - d) | +15.7 / +16.1 / +11.6 / +8.7 / +4.1 | 102% / 74% | PASS |

## Plain notes
- BOND skip (in a, off in b..f): its own value fails the knock-out (H1 -5.7k); removing it is neutral to better in income (+7k) and worst week (-15.9k -> -15.5k) with DD unchanged; row b alone is not separable from a by luck (17 of 30) and L26 DD is worse (24.0k vs 20.7k).
- NPA10 x2: passes on the noBONDskip base (+7.5 / +9.2 / +9.4k); dropping it (f) costs 1.1% income, ww -16.2k, ladder DD x2 49.9k (+2.9k), held-out 1/10 and 3/10: keep.
- NPA04 x2 key pair (target 37.5 / stop 25, trail 1.0 R armed at 50%, cut 15 min R 0.38, 35-min exit): passes (H2 64% of H0, thin), +1.3% income, DD -0.4k, luck 26/30, WF 60 / 42 / 8%; worst week gets worse than b (-16.2k vs -15.5k) and the x5 ladder ww -81.4k.
- NPA02 lots 2 with key G75_90C30: a stake reduction (the delta KO is not a book test); lowers ww to -13.8k and DD to 23.8k in-sample at -1.0% income, luck 30/30, but second-half ww -13.8k is worse than a / b (-11.2k / -12.2k) and its worst-week ladder is worse (x2 -34.2k vs -29.0k): the in-sample ww gain does not carry forward.
- e = b + NPA04 pair + NPA02 lots 2 is the balanced row: income +0.3% over a, DD 23.9k (-0.5k), ww -15.0k (+0.9k), luck 30/30, WF 54 / 54 / 46%, held-out 6/10 and 6/10; second-half DD 23.8k (a 23.6k) and second-half ww -12.9k (a -11.2k): no second-half improvement on either number; ladder DD x2 / x3 / x5 46.7k / 70.3k / 116.7k (equal to a within 2%), ladder ww worse than a (-32.5k vs -29.0k at x2).
- Honest reading: no row (b..f) beats a on the second-half DD / ww forward check; the in-sample gains (DD -0.5k, ww +0.9k to +2.1k) are small. e and c are the rows with income >= a; d is the lowest-DD / lowest-ww row (at -1.1% income).

## What the relay would have to code
- b: revert the BOND skip (use the unskipped BOND events: TL3_EXF_R390 noBONDskip set = EX-GATE's file R2_NPBOND4 + DOW75 TG MF3).
- c / e: NPA04 x2 key pair (coded OFF in v103; switch ON).
- d / e: NPA02 lots 4 -> 2 (a lots edit) plus the key gb [0.75, 0.9], cut-at [30 min, 0.5 R] on its manager (NPA02 keeps rr 1.5; the tr key of the as-built NPA02 is replaced by the gb key in these rows).
- f: remove NPA10 x2 and the BOND skip (not recommended: fails held-out).

## RECONCILIATION with EX-GATE leave-one-out numbers (4 Dec)
The sheet's luck / held-out columns are ROW vs a (the row as the candidate, v102 as built as the base). EX-GATE's leave-one-out reads the other direction (WITH piece vs WITHOUT piece as the base = value of keeping the piece). Same code, same exact series, same splits; reversed direction: BOND skip ON vs off: held-out score 6/10, DD 9/10, luck 26/30 (my row b vs a: 4/10, 5/10, 17/30); v102 vs minimal: held-out 9/10 (EX-GATE 10), DD 9/10, luck 30 (my row f vs a: 1/10, 3/10, 30). Relay reading: use WITH vs WITHOUT for 'keep this piece?': BOND skip keeps on DD held-out (9/10) and luck (26/30) but fails its half-year knock-out (H1 -5.7k): mixed; NPA10 + BOND skip together: keep (9-10/10, luck 30).
