# NULL PACKAGE PAGE FOR JOSH: ASIA, WHAT EACH PIECE OF THE SUNDAY BASE ADDS (EX-LON, 12 Dec 2026; exact, EX-GATE per-night files: K10 = cap 10k (no clip), KC10 = cap 10k + clip on KO-FIB and AS-RSI = the SUNDAY base, with and without the v160 pair (60-minute pause + half after the third counted stop); 25 trading nights 5 Nov - 9 Dec and 69 nights 1 Sep - 9 Dec; dollars at the exact cell lots (see EXACT_vs_TAPE_LOTS_RATIO_EXLON_v3.md: live plan lots may be up to 1.4x); night label = start date + 1)

## LAST 25 NIGHTS
| package (exact Asia, per night) | sum | mean per night | median | p10 | p90 | worst night | best night | negative nights | max drawdown (nightly) |
|---|---|---|---|---|---|---|---|---|---|
| A. cap only (K10 base) | -34543 | -1382 | -4879 | -30147 | +26963 | -42616 | +41856 | 16 of 25 | 113368 |
| B. cap + pair (K10 + pair) | +29193 | +1168 | -1196 | -21659 | +26963 | -26799 | +41856 | 13 of 25 | 50096 |
| C. cap + clip (KC10 base) | -9894 | -396 | -2440 | -23865 | +23658 | -35878 | +27899 | 13 of 25 | 83128 |
| D. cap + clip + pair (KC10 + pair) = THE SUNDAY BUILD | +29958 | +1198 | -2440 | -15201 | +24492 | -21960 | +27899 | 14 of 25 | 48498 |

## ALL 69 NIGHTS
| package (exact Asia, per night) | sum | mean per night | median | p10 | p90 | worst night | best night | negative nights | max drawdown (nightly) |
|---|---|---|---|---|---|---|---|---|---|
| A. cap only (K10 base) | +76542 | +1109 | -2234 | -28628 | +30910 | -42616 | +56054 | 37 of 69 | 123901 |
| B. cap + pair (K10 + pair) | +123029 | +1783 | -706 | -22562 | +31432 | -34411 | +56054 | 36 of 69 | 115405 |
| C. cap + clip (KC10 base) | +90724 | +1315 | +1873 | -24552 | +28436 | -35878 | +56054 | 34 of 69 | 104494 |
| D. cap + clip + pair (KC10 + pair) = THE SUNDAY BUILD | +118240 | +1714 | -2195 | -19720 | +28436 | -34573 | +56054 | 36 of 69 | 108029 |

WHAT EACH PIECE ADDS (last 25 nights / 69 nights, exact sums): CLIP (C - A) +24649 / +14182; PAIR on the cap-only base (B - A) +63736 / +46487; PAIR on the Sunday base (D - C) +39852 / +27516; the whole package vs cap only (D - A) +64501 / +41698.

"NOTHING" (no cap, no clip, no pair): there is no exact uncapped nightly file; references on disk: (i) the exact ladder at cap 15k, the loosest cap, last 6 weeks: income -37.5k, worst day -54.0k (K10 at 10k: -34.5k, -42.6k); (ii) my engine tape on the 22 of the 25 nights it contains: UNCAPPED replay lots -46.7k, at the cap lots -24.4k, exact K10 -23.1k (ASIA_LAST6_ALIGNED_EXLON_v2.md); (iii) the 15 worst Asia + London days at replay lots -764.8k vs -571.1k at cap lots (cap removes 25 percent, ASIA_LONDON_WORST_DAYS_EXLON.md). So cap + clip + pair is a smaller-risk package than nothing in every exact window, and the pair is the piece that changes the recent sign (cap + clip alone -9.9k, with the pair +30.0k over the last 25 nights).
DAYS BELOW HALF (EX-GATE ladder definition, K10 cap 10k, no pair): 11 of 25 (44 percent) over the last 6 weeks, 20 of 60 (33 percent) over 13 weeks, 156 of 610 (26 percent) over the history; the ladder has no days-below-half for KC10 or the pair cells and I do not recompute a different definition; the nightly series shows 16 / 13 / 14 negative nights of 25 for A / C / D.

CORRECTION (appended): the sentence 'a smaller-risk package than nothing in every exact window' is too broad for one number: over all 69 nights the Sunday package (D) has max nightly drawdown 108.0k vs 104.5k for cap + clip alone (C) (the pair does not cut the 69-night drawdown, EX-NYPM / PAIR_LOSING_RUNS_EXLON.md) but 108.0k vs 123.9k for cap only (A), and the worst night -34.6k vs -42.6k (A) and -35.9k (C); over the last 25 nights D is 48.5k vs 83.1k (C) and 113.4k (A). Read: the package (D) beats cap only (A) on income, worst night and drawdown in both windows; the PAIR alone (D vs C) cuts the drawdown only in the recent 25 nights.
