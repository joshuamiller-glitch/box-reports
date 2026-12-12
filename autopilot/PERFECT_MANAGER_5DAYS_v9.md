# THE PERFECT MANAGER, LAST WEEK (Mon 7 - Fri 11 Dec): all 5 days, the live trades
*Hindsight, on the 252 live trades and the live prints. Dollars at the lots traded that week, after fees. The perfect manager sees the future: **a ceiling and a label, not a result anyone can get.***

## In three sentences
1. **Almost all of the gap is trades that went into profit first and then gave it back:** 171 of 252 trades; the realistic perfect manager books them at a median of 220 seconds after the fill at about half of their target (+756.8k of the +1067.6k gap). 38 trades never went in favour at all (cutting them at the start: +274.1k); 10 should have run past their target (+32.9k); 33 were fine as they were.
2. **By session** the gap is biggest in Asia (+413.6k), then NY AM (+377.4k), London (+188.6k) and NY PM (+87.9k). **By book:** KO-FIB +211.0k, NY-NODE +142.2k, konma06 +86.0k, KO-RVWB +55.1k, kolna03 +54.5k, NY-FIB +39.1k.
3. **The week was -86.5k** (the live file's own figure; +146.2k on the 180 books in the relay's table and -232.7k on the 72 books outside it, whose stop and target the engine had to guess); the realistic perfect manager makes **+981.1k** with no day below half its peak and a worst trade of -11.1k; the true ceiling is +1169.9k.

## 1. The week, day by day  *(table built from: EX-GATE EXGATE_LIVEWEEK_PERFECT_MANAGER_v3.csv)*
TRUE CEILING = every trade exits at its best print (nobody can do that). REALISTIC PERFECT = the best exit on the 5-second grid in hindsight, one tick of spread, all lots in one exit, the stop only tightens, no adds: a best-case bound, not a runnable rule (in hindsight no two-partial plan beats the single best exit, so there is no partial structure by construction; a half-at-the-best-point plan is worth +517.5k in EX-GATE's families file). It is a best-case bound on the 5-second grid, not a runnable rule; it is below the true best point on 248 of 252 trades (mean 5.2 points).
| day | trades | actual | realistic perfect | true ceiling | gap (realistic) | day peak: actual / realistic | close: actual / realistic | worst trade: actual / realistic |
|---|---|---|---|---|---|---|---|---|
| Mon 07 Dec | 28 | -59.3k | +127.9k | +144.6k | +187.2k | +43.0k / +127.9k | -59.3k / +127.9k | -24.6k / -0.3k |
| Tue 08 Dec | 39 | +6.8k | +147.3k | +161.3k | +140.5k | +10.0k / +147.3k | +6.8k / +147.3k | -10.1k / -1.2k |
| Wed 09 Dec | 35 | -28.3k | +159.5k | +186.0k | +187.8k | +11.3k / +159.5k | -28.3k / +159.5k | -24.5k / -11.1k |
| Thu 10 Dec | 80 | +16.9k | +301.8k | +389.1k | +284.9k | +48.4k / +301.8k | +16.9k / +301.8k | -20.3k / -2.4k |
| Fri 11 Dec | 70 | -22.7k | +244.5k | +288.9k | +267.2k | +32.4k / +244.5k | -22.7k / +244.5k | -16.3k / -0.3k |
| **Week** | 252 | -86.5k | +981.1k | +1169.9k | +1067.6k | | | | -24.6k / -11.1k |

**Where the actual loss sits:** the 180 trades of books in the relay's table made +146.2k; the 72 trades of books outside the table (konma06, kolna03, KO-NPA02 and others, mostly older builds) lost -232.7k. Their stop and target are guesses (stop = the worst excursion, at least 30 points), so those dollars are soft.

## 2. By session, day by day (actual / realistic perfect; trades)
| day | Asia | London | NY morning | NY afternoon |
|---|---|---|---|---|
| Mon 07 Dec | +5.6k / +80.6k (12) | -17.9k / +9.2k (5) | -36.9k / +27.7k (6) | -10.1k / +10.5k (5) |
| Tue 08 Dec | -1.8k / +73.3k (11) | -13.8k / +28.9k (11) | +22.9k / +32.5k (12) | -0.5k / +12.6k (5) |
| Wed 09 Dec | +11.3k / +84.2k (8) | -16.1k / +27.5k (9) | -42.8k / +21.1k (11) | +19.3k / +26.8k (7) |
| Thu 10 Dec | +14.8k / +77.7k (8) | -33.2k / +12.8k (8) | +20.7k / +167.3k (53) | +14.6k / +44.0k (11) |
| Fri 11 Dec | +7.6k / +135.5k (30) | +19.8k / +49.0k (12) | -58.0k / +34.9k (22) | +7.9k / +25.0k (6) |

## 3. By book for the week: actual vs perfect, and what the perfect manager did differently (plain counts)  *(from: EX-GATE EXGATE_LIVEWEEK_PERFECT_MANAGER_v3.csv)*
| book | trades | actual | realistic perfect | cut early: how many (median seconds after fill; median loss saved) | part profit: how many (median second; where, as a share of the target) | let run past the target: how many (how far) | left alone |
|---|---|---|---|---|---|---|---|
| KO-FIB | 20 | +57.3k | +268.3k | 4 (5 s; +8.0k) | 16 (1095 s; 46%) | 0 (-) | 0 |
| NY-NODE | 36 | -1.4k | +140.8k | 5 (5 s; +16.0k) | 16 (60 s; 70%) | 4 (+64% of target) | 11 |
| konma06 * | 3 | -61.3k | +24.6k | 0 (-; -) | 3 (75 s; 39%) | 0 (-) | 0 |
| KO-RVWB | 6 | -22.0k | +33.0k | 1 (475 s; +14.8k) | 4 (140 s; 40%) | 0 (-) | 1 |
| kolna03 * | 3 | -37.1k | +17.4k | 0 (-; -) | 2 (52 s; 37%) | 1 (+9% of target) | 0 |
| NY-FIB | 17 | +6.7k | +45.8k | 3 (15 s; +7.7k) | 12 (120 s; 26%) | 0 (-) | 2 |
| KO-NPA02 * | 10 | -13.6k | +20.2k | 3 (0 s; +4.4k) | 7 (245 s; 34%) | 0 (-) | 0 |
| kolnb07 * | 7 | -5.1k | +22.8k | 2 (0 s; +3.1k) | 5 (1230 s; 65%) | 0 (-) | 0 |
| NP-DELTA | 11 | +28.7k | +55.6k | 0 (-; -) | 11 (265 s; 58%) | 0 (-) | 0 |
| NY-OFI | 5 | -13.0k | +13.7k | 1 (0 s; +5.7k) | 4 (78 s; 43%) | 0 (-) | 0 |
| AS-PNF | 5 | +10.0k | +36.6k | 0 (-; -) | 4 (675 s; 74%) | 1 (+3% of target) | 0 |
| KO-V3C18 * | 7 | -3.5k | +22.9k | 2 (0 s; +2.3k) | 4 (30 s; 11%) | 1 (+87% of target) | 0 |
| LO-CRUDE | 8 | +16.6k | +41.2k | 1 (80 s; -) | 2 (182 s; 33%) | 0 (-) | 5 |
| KO-LNG03 * | 6 | -15.5k | +8.6k | 1 (0 s; +2.4k) | 5 (300 s; 23%) | 0 (-) | 0 |
| NY-BLOCK * | 5 | -16.6k | +6.6k | 2 (0 s; +15.8k) | 3 (75 s; 18%) | 0 (-) | 0 |
| AS-FADE | 13 | -8.2k | +14.6k | 1 (255 s; +2.8k) | 12 (222 s; 34%) | 0 (-) | 0 |
| KO-VW10 * | 8 | -6.7k | +15.7k | 0 (-; -) | 7 (170 s; 50%) | 0 (-) | 1 |
| KO-VW15 * | 2 | -20.4k | +1.9k | 1 (0 s; +10.8k) | 1 (25 s; 16%) | 0 (-) | 0 |
| konmc01 | 3 | -4.9k | +14.6k | 1 (0 s; +15.0k) | 2 (228 s; 86%) | 0 (-) | 0 |
| KO-FADE | 5 | +16.2k | +34.6k | 0 (-; -) | 5 (480 s; 38%) | 0 (-) | 0 |
| kolnc08 * | 2 | -11.9k | +6.3k | 0 (-; -) | 2 (1685 s; 66%) | 0 (-) | 0 |
| KO-NFA * | 3 | -12.0k | +3.1k | 1 (0 s; +9.6k) | 2 (148 s; 69%) | 0 (-) | 0 |
| kolnh07 * | 7 | -8.6k | +6.2k | 0 (-; -) | 7 (550 s; 29%) | 0 (-) | 0 |
| NP-ATR * | 2 | -11.1k | +2.2k | 1 (10 s; +5.8k) | 1 (5 s; 16%) | 0 (-) | 0 |
| NP-DOW | 7 | +18.2k | +28.7k | 1 (470 s; +2.8k) | 5 (120 s; 69%) | 1 (+3% of target) | 0 |
| kolnb04 * | 2 | -4.9k | +5.1k | 0 (-; -) | 2 (9962 s; 53%) | 0 (-) | 0 |
| kolnb09 | 6 | +2.1k | +12.1k | 1 (0 s; +4.4k) | 4 (1198 s; 85%) | 0 (-) | 1 |
| KO-NMU10 * | 2 | -0.0k | +7.8k | 0 (-; -) | 1 (370 s; 65%) | 0 (-) | 1 |
| KO-V3B16 | 2 | +4.1k | +11.6k | 0 (-; -) | 2 (3748 s; 81%) | 0 (-) | 0 |
| NY-EMA | 3 | -0.5k | +4.8k | 1 (245 s; +4.7k) | 1 (10 s; 89%) | 0 (-) | 1 |
| LO-IMB | 4 | +3.2k | +7.9k | 1 (5 s; +0.9k) | 1 (350 s; 67%) | 2 (+13% of target) | 0 |
| NY-RSI | 5 | -0.2k | +4.5k | 1 (50 s; +2.1k) | 4 (32 s; 45%) | 0 (-) | 0 |
| konma04 | 13 | +7.7k | +11.1k | 1 (25 s; +2.4k) | 5 (35 s; 48%) | 0 (-) | 7 |
| KO-NPA10 * | 2 | +7.8k | +10.0k | 1 (155 s; +2.1k) | 0 (- s; -) | 0 (-) | 1 |
| KO-NK2 | 4 | +4.9k | +6.8k | 0 (-; -) | 3 (65 s; 82%) | 0 (-) | 1 |
| NY-BOLL | 4 | +8.6k | +10.1k | 0 (-; -) | 3 (45 s; 65%) | 0 (-) | 1 |
| KO-NPA04 | 2 | +1.1k | +2.4k | 0 (-; -) | 2 (145 s; 66%) | 0 (-) | 0 |
| AS-RSI | 1 | +10.9k | +12.1k | 0 (-; -) | 1 (140 s; 56%) | 0 (-) | 0 |
| konmd03 * | 1 | -12.1k | -11.1k | 1 (0 s; -) | 0 (- s; -) | 0 (-) | 0 |
*(* = a book outside the relay's 25-book table: stop and target guessed.)* Classes (EX-GATE): 'cut early' = scratch or small loss at the start; 'part profit' = the trade was in profit and the realistic perfect books it; 'let run' = the best exit is past the target; 'left alone' = the actual was near the best.

## 4. The 15 biggest-gap trades (Mountain time = UTC minus 7; UTC in brackets)  *(from: EX-GATE EXGATE_LIVEWEEK_PERFECT_MANAGER_v3.csv)*
| # | book | side | lots | filled MST (UTC) | what actually happened | what the realistic perfect manager did | difference |
|---|---|---|---|---|---|---|---|
| 1 | KO-FIB | short | 24 | Tue 08 Dec 16:34:56 (23:34:56) | stopped out at -32.2 points ($-15066) after 2804 s | exit at 1215 s after the fill at +51.6 points ($+24633) | **$+39699** |
| 2 | konma06 * | long | 20 | Wed 09 Dec 07:43:03 (14:43:03) | stopped out at -61.6 points ($-24492) after 204 s | exit at 5 s after the fill at +23.2 points ($+9171) | **$+33663** |
| 3 | konma06 * | short | 20 | Mon 07 Dec 07:43:02 (14:43:02) | stopped out at -61.7 points ($-24637) after 184 s | exit at 75 s after the fill at +21.1 points ($+8327) | **$+32964** |
| 4 | KO-FIB | long | 12 | Wed 09 Dec 21:14:45 (04:14:45) | stopped out at -33.2 points ($-7703) after 3174 s | exit at 1625 s after the fill at +78.3 points ($+18741) | **$+26444** |
| 5 | kolna03 * | long | 8 | Thu 10 Dec 04:19:52 (11:19:52) | stopped out at -126.5 points ($-20279) after 2723 s | exit at 75 s after the fill at +37.8 points ($+6001) | **$+26280** |
| 6 | KO-FIB | short | 12 | Mon 07 Dec 16:31:06 (23:31:06) | stopped out at -31.2 points ($-7403) after 3980 s | exit at 1735 s after the fill at +77.0 points ($+18422) | **$+25825** |
| 7 | NY-NODE | long | 18 | Thu 10 Dec 09:56:59 (16:56:59) | closed at the bell at -44.0 points ($-15622) after 188 s | exit at 15 s after the fill at +14.2 points ($+5043) | **$+20665** |
| 8 | kolna03 * | long | 8 | Mon 07 Dec 02:38:55 (09:38:55) | stopped out at -122.0 points ($-19469) after 3359 s | exit at 30 s after the fill at +6.3 points ($+966) | **$+20435** |
| 9 | KO-FIB | short | 12 | Sun 06 Dec 19:35:05 (02:35:05) | stopped out at -31.5 points ($-7493) after 1542 s | exit at 625 s after the fill at +54.0 points ($+12907) | **$+20400** |
| 10 | konma06 * | short | 10 | Mon 07 Dec 09:27:01 (16:27:01) | stopped out at -61.2 points ($-12198) after 1593 s | exit at 860 s after the fill at +36.0 points ($+7152) | **$+19350** |
| 11 | NY-NODE | long | 9 | Thu 10 Dec 08:05:39 (15:05:39) | stopped out at -91.7 points ($-16464) after 172 s | exit at 60 s after the fill at +13.8 points ($+2437) | **$+18900** |
| 12 | KO-FIB | short | 12 | Wed 09 Dec 23:14:52 (06:14:52) | stopped out at -33.0 points ($-7683) after 2238 s | exit at 975 s after the fill at +46.0 points ($+10992) | **$+18675** |
| 13 | NY-BLOCK * | long | 9 | Thu 10 Dec 08:17:34 (15:17:34) | stopped out at -90.5 points ($-16309) after 399 s | exit at 0 s after the fill at +7.7 points ($+1346) | **$+17655** |
| 14 | NY-NODE | short | 9 | Thu 10 Dec 08:11:12 (15:11:12) | stopped out at -90.1 points ($-16244) after 88 s | exit at 5 s after the fill at +5.6 points ($+966) | **$+17210** |
| 15 | NY-NODE | long | 9 | Thu 10 Dec 08:13:44 (15:13:44) | stopped out at -91.2 points ($-16424) after 78 s | exit at 20 s after the fill at -0.5 points ($-128) | **$+16295** |

## 5. Two perfects side by side (whole week)  *(from: EX-GATE EXGATE_LIVEWEEK_PERFECT_MANAGER_v3.csv)*
| | actual | REALISTIC PERFECT (best exit on the 5-second grid in hindsight, one tick of spread; a best-case bound, not a runnable rule) | TRUE CEILING (best print: nobody can) |
|---|---|---|---|
| result | -86.5k | +981.1k | +1169.9k |
| worst trade | -24.6k | -11.1k | -6.9k |
| days ending below half the day's peak (of 5) | 4 | 0 | 0 |
| trades that went +50% of target and then to a full stop | 12 of 136 that reached it (books in the table: 4 of 108) | | |

**Honest note.** The 'realistic perfect' is the best exit on the 5-second grid in hindsight, so it sits 16% under the true ceiling (a best-case bound, not a runnable rule). The perfect manager sees the future: every number is a ceiling and a label for the learning step. 'The realistic perfect' is still hindsight (it picks the best second in each trade's own life); the part of it a manager can reach is what the learned settings give from knowable readings. The 72 trades outside the relay's table have guessed stops and targets. This is the LIVE trades on the live prints, not the exact engine (the engine's day files end 9 Dec).

## 6. The sessions in words, by the other writers (live trades; Mountain time)
- **New York (EX-NYPM):** autopilot/PERFECT_5DAYS_NY_TEXT_v4.md (built on the v3 csv: 138 NY trades kept -62.9k, realistic +402.4k, ceiling +524.6k; NY AM -94.1k / +283.4k / +381.2k; NY PM +31.2k / +119.0k / +143.4k). The Thu 10 Dec NODE string: 29 NY-NODE entries kept +12.0k against +132.7k at the best point; the four live full stops become exits at 65 s, 10 s, 25 s and second 0.
- **Asia and London (EX-LON):** autopilot/PERFECT_5DAYS_ASIA_LONDON_TEXT_v3.md (built on the v3 csv: Asia and London, 114 trades: actual -23.6k, realistic +578.7k, ceiling +645.4k).
