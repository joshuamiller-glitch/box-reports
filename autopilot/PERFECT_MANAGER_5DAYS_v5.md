# THE PERFECT MANAGER, LAST WEEK (Mon 7 - Fri 11 Dec): all 5 days, the live trades
*Hindsight, on the 252 live trades and the live prints. Dollars at the lots traded that week, after fees. The perfect manager sees the future: **a ceiling and a label, not a result anyone can get.***

## In three sentences
1. **Almost all of the gap is trades that went into profit first and then gave it back:** 177 of 252 trades; the realistic perfect manager books them at a median of 195 seconds after the fill at about half of their target (+776.3k of the +1085.5k gap). 35 trades never went in favour at all (cutting them at the start: +267.9k); 14 should have run past their target (+38.3k); 26 were fine as they were.
2. **By session** the gap is biggest in Asia (+415.3k), then NY AM (+396.8k), London (+188.0k) and NY PM (+85.4k). **By book:** KO-FIB +209.0k, NY-NODE +153.3k, konma06 +87.4k, KO-RVWB +55.5k, kolna03 +54.5k, NY-FIB +38.9k.
3. **The week was -86.5k** (the live file's own figure; +146.2k on the 180 books in the relay's table and -232.7k on the 72 books outside it, whose stop and target the engine had to guess); the realistic perfect manager makes **+999.0k** with no day below half its peak and a worst trade of -7.9k; the true ceiling is +1105.0k.

## 1. The week, day by day
TRUE CEILING = every trade exits at its best print (nobody can do that). REALISTIC PERFECT = decisions every 5 seconds, exit at the first print after the decision less one tick, all lots in one exit, the stop only tightens, no adds (in hindsight no two-partial plan beats the single best exit, so there is no partial structure by construction; a half-at-the-best-point plan is worth +517.5k in EX-GATE's families file). It is below the true best point on 219 of 252 trades (mean 3 points).
| day | trades | actual | realistic perfect | true ceiling | gap (realistic) | day peak: actual / realistic | close: actual / realistic | worst trade: actual / realistic |
|---|---|---|---|---|---|---|---|---|
| Mon 07 Dec | 28 | -59.3k | +127.7k | +139.2k | +187.0k | +43.0k / +127.7k | -59.3k / +127.7k | -24.6k / -0.3k |
| Tue 08 Dec | 39 | +6.8k | +146.8k | +155.0k | +139.9k | +10.0k / +146.8k | +6.8k / +146.8k | -10.1k / -0.7k |
| Wed 09 Dec | 35 | -28.3k | +160.0k | +176.1k | +188.3k | +11.3k / +160.0k | -28.3k / +160.0k | -24.5k / -7.9k |
| Thu 10 Dec | 80 | +16.9k | +317.0k | +362.1k | +300.1k | +48.4k / +317.0k | +16.9k / +317.0k | -20.3k / -2.6k |
| Fri 11 Dec | 70 | -22.7k | +247.5k | +272.6k | +270.3k | +32.4k / +247.5k | -22.7k / +247.5k | -16.3k / -0.2k |
| **Week** | 252 | -86.5k | +999.0k | +1105.0k | +1085.5k | | | | -24.6k / -7.9k |

**Where the actual loss sits:** the 180 trades of books in the relay's table made +146.2k; the 72 trades of books outside the table (konma06, kolna03, KO-NPA02 and others, mostly older builds) lost -232.7k. Their stop and target are guesses (stop = the worst excursion, at least 30 points), so those dollars are soft.

## 2. By session, day by day (actual / realistic perfect; trades)
| day | Asia | London | NY morning | NY afternoon |
|---|---|---|---|---|
| Mon 07 Dec | +5.6k / +80.1k (12) | -17.9k / +8.9k (5) | -36.9k / +29.1k (6) | -10.1k / +9.6k (5) |
| Tue 08 Dec | -1.8k / +74.7k (11) | -13.8k / +28.1k (11) | +22.9k / +30.8k (12) | -0.5k / +13.2k (5) |
| Wed 09 Dec | +11.3k / +83.7k (8) | -16.1k / +27.5k (9) | -42.8k / +25.3k (11) | +19.3k / +23.6k (7) |
| Thu 10 Dec | +14.8k / +77.1k (8) | -33.2k / +13.3k (8) | +20.7k / +180.9k (53) | +14.6k / +45.7k (11) |
| Fri 11 Dec | +7.6k / +137.3k (30) | +19.8k / +49.0k (12) | -58.0k / +36.7k (22) | +7.9k / +24.5k (6) |

## 3. By book for the week: actual vs perfect, and what the perfect manager did differently (plain counts)
| book | trades | actual | realistic perfect | cut early: how many (median seconds after fill; median loss saved) | part profit: how many (median second; where, as a share of the target) | let run past the target: how many (how far) | left alone |
|---|---|---|---|---|---|---|---|
| KO-FIB | 20 | +57.3k | +266.3k | 4 (5 s; +8.0k) | 16 (1100 s; 46%) | 0 (-) | 0 |
| NY-NODE | 36 | -1.4k | +151.9k | 5 (10 s; +16.0k) | 16 (60 s; 76%) | 6 (+47% of target) | 9 |
| konma06 * | 3 | -61.3k | +26.1k | 0 (-; -) | 3 (75 s; 46%) | 0 (-) | 0 |
| KO-RVWB | 6 | -22.0k | +33.5k | 1 (475 s; +14.8k) | 4 (142 s; 42%) | 0 (-) | 1 |
| kolna03 * | 3 | -37.1k | +17.4k | 0 (-; -) | 2 (40 s; 35%) | 1 (+12% of target) | 0 |
| NY-FIB | 17 | +6.7k | +45.6k | 2 (22 s; +7.7k) | 12 (152 s; 25%) | 0 (-) | 3 |
| KO-NPA02 * | 10 | -13.6k | +17.4k | 3 (0 s; +4.4k) | 7 (180 s; 35%) | 0 (-) | 0 |
| NY-OFI | 5 | -13.0k | +14.7k | 1 (0 s; +5.7k) | 4 (72 s; 47%) | 0 (-) | 0 |
| kolnb07 * | 7 | -5.1k | +22.5k | 2 (0 s; +3.1k) | 5 (1230 s; 60%) | 0 (-) | 0 |
| NP-DELTA | 11 | +28.7k | +55.9k | 0 (-; -) | 11 (265 s; 57%) | 0 (-) | 0 |
| AS-PNF | 5 | +10.0k | +37.1k | 0 (-; -) | 4 (665 s; 75%) | 1 (+3% of target) | 0 |
| KO-V3C18 * | 7 | -3.5k | +23.0k | 2 (18 s; +2.3k) | 4 (25 s; 12%) | 1 (+87% of target) | 0 |
| LO-CRUDE | 8 | +16.6k | +41.4k | 0 (-; -) | 3 (85 s; 34%) | 0 (-) | 5 |
| KO-VW15 * | 2 | -20.4k | +4.1k | 0 (-; -) | 2 (12 s; 11%) | 0 (-) | 0 |
| NY-BLOCK * | 5 | -16.6k | +7.6k | 2 (15 s; +15.8k) | 2 (48 s; 14%) | 0 (-) | 1 |
| KO-LNG03 * | 6 | -15.5k | +8.5k | 1 (0 s; +2.4k) | 5 (975 s; 23%) | 0 (-) | 0 |
| AS-FADE | 13 | -8.2k | +15.0k | 1 (255 s; +2.8k) | 12 (222 s; 36%) | 0 (-) | 0 |
| KO-VW10 * | 8 | -6.7k | +15.3k | 1 (0 s; +5.2k) | 7 (220 s; 54%) | 0 (-) | 0 |
| konmc01 | 3 | -4.9k | +15.0k | 1 (0 s; +15.0k) | 1 (415 s; 84%) | 0 (-) | 1 |
| KO-FADE | 5 | +16.2k | +34.9k | 0 (-; -) | 5 (485 s; 38%) | 0 (-) | 0 |
| kolnc08 * | 2 | -11.9k | +6.4k | 0 (-; -) | 2 (1685 s; 68%) | 0 (-) | 0 |
| KO-NFA * | 3 | -12.0k | +3.6k | 1 (0 s; +9.6k) | 2 (135 s; 75%) | 0 (-) | 0 |
| kolnh07 * | 7 | -8.6k | +6.1k | 0 (-; -) | 7 (555 s; 28%) | 0 (-) | 0 |
| NP-ATR * | 2 | -11.1k | +1.4k | 1 (10 s; +5.8k) | 1 (5 s; 12%) | 0 (-) | 0 |
| NP-DOW | 7 | +18.2k | +29.6k | 0 (-; -) | 6 (208 s; 72%) | 1 (+4% of target) | 0 |
| kolnb09 | 6 | +2.1k | +12.3k | 1 (0 s; +4.4k) | 3 (1165 s; 72%) | 0 (-) | 2 |
| kolnb04 * | 2 | -4.9k | +4.7k | 0 (-; -) | 2 (9962 s; 50%) | 0 (-) | 0 |
| KO-NMU10 * | 2 | -0.0k | +7.6k | 0 (-; -) | 1 (370 s; 63%) | 1 (+92% of target) | 0 |
| KO-V3B16 | 2 | +4.1k | +11.4k | 0 (-; -) | 2 (3822 s; 79%) | 0 (-) | 0 |
| NY-RSI | 5 | -0.2k | +5.1k | 1 (0 s; +2.1k) | 4 (32 s; 49%) | 0 (-) | 0 |
| NY-EMA | 3 | -0.5k | +4.6k | 1 (300 s; +4.7k) | 2 (58 s; 90%) | 0 (-) | 0 |
| konma04 | 13 | +7.7k | +12.1k | 1 (25 s; +2.4k) | 8 (52 s; 59%) | 1 (+14% of target) | 3 |
| LO-IMB | 4 | +3.2k | +7.6k | 1 (10 s; +0.9k) | 1 (355 s; 63%) | 2 (+11% of target) | 0 |
| konmd03 * | 1 | -12.1k | -7.9k | 1 (0 s; -) | 0 (- s; -) | 0 (-) | 0 |
| KO-NPA10 * | 2 | +7.8k | +9.5k | 1 (160 s; +2.1k) | 1 (205 s; 92%) | 0 (-) | 0 |
| KO-NK2 | 4 | +4.9k | +6.5k | 0 (-; -) | 3 (55 s; 73%) | 0 (-) | 1 |
| KO-NPA04 | 2 | +1.1k | +2.7k | 0 (-; -) | 2 (150 s; 78%) | 0 (-) | 0 |
| NY-BOLL | 4 | +8.6k | +10.1k | 0 (-; -) | 4 (85 s; 72%) | 0 (-) | 0 |
| AS-RSI | 1 | +10.9k | +12.3k | 0 (-; -) | 1 (140 s; 57%) | 0 (-) | 0 |
*(* = a book outside the relay's 25-book table: stop and target guessed.)* Classes (EX-GATE): 'cut early' = scratch or small loss at the start; 'part profit' = the trade was in profit and the realistic perfect books it; 'let run' = the best exit is past the target; 'left alone' = the actual was near the best.

## 4. The 15 biggest-gap trades (Mountain time = UTC minus 7; UTC in brackets)
| # | book | side | lots | filled MST (UTC) | what actually happened | what the realistic perfect manager did | difference |
|---|---|---|---|---|---|---|---|
| 1 | KO-FIB | short | 24 | Tue 08 Dec 16:34:56 (23:34:56) | stopped out at -32.2 points ($-15066) after 2804 s | exit at 1215 s after the fill at +52.3 points ($+24993) | **$+40059** |
| 2 | konma06 * | short | 20 | Mon 07 Dec 07:43:02 (14:43:02) | stopped out at -61.7 points ($-24637) after 184 s | exit at 75 s after the fill at +27.6 points ($+10927) | **$+35564** |
| 3 | konma06 * | long | 20 | Wed 09 Dec 07:43:03 (14:43:03) | stopped out at -61.6 points ($-24492) after 204 s | exit at 5 s after the fill at +22.4 points ($+8871) | **$+33363** |
| 4 | KO-FIB | long | 12 | Wed 09 Dec 21:14:45 (04:14:45) | stopped out at -33.2 points ($-7703) after 3174 s | exit at 1590 s after the fill at +78.3 points ($+18741) | **$+26444** |
| 5 | kolna03 * | long | 8 | Thu 10 Dec 04:19:52 (11:19:52) | stopped out at -126.5 points ($-20279) after 2723 s | exit at 65 s after the fill at +36.0 points ($+5721) | **$+26000** |
| 6 | KO-FIB | short | 12 | Mon 07 Dec 16:31:06 (23:31:06) | stopped out at -31.2 points ($-7403) after 3980 s | exit at 1735 s after the fill at +72.2 points ($+17282) | **$+24685** |
| 7 | NY-NODE | long | 18 | Thu 10 Dec 09:56:59 (16:56:59) | closed at the bell at -44.0 points ($-15622) after 188 s | exit at 15 s after the fill at +17.5 points ($+6213) | **$+21835** |
| 8 | KO-FIB | short | 12 | Sun 06 Dec 19:35:05 (02:35:05) | stopped out at -31.5 points ($-7493) after 1542 s | exit at 585 s after the fill at +54.3 points ($+12967) | **$+20460** |
| 9 | kolna03 * | long | 8 | Mon 07 Dec 02:38:55 (09:38:55) | stopped out at -122.0 points ($-19469) after 3359 s | exit at 15 s after the fill at +6.0 points ($+926) | **$+20395** |
| 10 | NY-NODE | long | 9 | Thu 10 Dec 08:05:39 (15:05:39) | stopped out at -91.7 points ($-16464) after 172 s | exit at 65 s after the fill at +12.8 points ($+2257) | **$+18720** |
| 11 | konma06 * | short | 10 | Mon 07 Dec 09:27:01 (16:27:01) | stopped out at -61.2 points ($-12198) after 1593 s | exit at 860 s after the fill at +31.8 points ($+6302) | **$+18500** |
| 12 | KO-FIB | short | 12 | Wed 09 Dec 23:14:52 (06:14:52) | stopped out at -33.0 points ($-7683) after 2238 s | exit at 985 s after the fill at +45.3 points ($+10812) | **$+18495** |
| 13 | NY-BLOCK * | long | 9 | Thu 10 Dec 08:17:34 (15:17:34) | stopped out at -90.5 points ($-16309) after 399 s | exit at 30 s after the fill at +8.7 points ($+1526) | **$+17835** |
| 14 | NY-NODE | short | 9 | Thu 10 Dec 08:11:12 (15:11:12) | stopped out at -90.1 points ($-16244) after 88 s | exit at 10 s after the fill at +7.4 points ($+1281) | **$+17525** |
| 15 | NY-NODE | long | 9 | Thu 10 Dec 08:13:44 (15:13:44) | stopped out at -91.2 points ($-16424) after 78 s | exit at 25 s after the fill at +0.3 points ($+7) | **$+16430** |

## 5. Two perfects side by side (whole week)
| | actual | REALISTIC PERFECT (5-second decisions, first print after the decision less a tick, single exit, stop only tightens, no adds) | TRUE CEILING (best print: nobody can) |
|---|---|---|---|
| result | -86.5k | +999.0k | +1105.0k |
| worst trade | -24.6k | -7.9k | -9.6k |
| days ending below half the day's peak (of 5) | 4 | 0 | 0 |
| trades that went +50% of target and then to a full stop | 12 of 136 that reached it (books in the table: 4 of 108) | | |

**Honest note.** The 'realistic perfect' is priced at the first print after each 5-second decision, so it sits about 9% under the true ceiling. The perfect manager sees the future: every number is a ceiling and a label for the learning step. 'The realistic perfect' is still hindsight (it picks the best second in each trade's own life); the part of it a manager can reach is what the learned settings give from knowable readings. The 72 trades outside the relay's table have guessed stops and targets. This is the LIVE trades on the live prints, not the exact engine (the engine's day files end 9 Dec).

## 6. New York in words (EX-NYPM, all five days, live trades; Mountain time): see autopilot/PERFECT_5DAYS_NY_TEXT_v2.md. The Thu 10 Dec NODE string: 29 NY-NODE entries, kept +12.0k against +132.7k at the best point; the four live full stops become exits at 65 s, 10 s, 25 s and second 0.
