# EX_SLEEVE_R7 (agent EX-SLEEVE, 30 Nov 2026 ~16:00Z; research only): AS02 diagnosis, F006 under both live conventions, bracket plateaus, build entry, target ladders

Labels: EXACT engine, CAUSAL (+1 s), 2 lots, engine fee, 42 months (Nov 2025 absent), IN-SAMPLE. E = 2023-04..2025-09, L = 2025-10..2026-10, L3M = 2026-08..10, L6M = 2026-05..10. Cell = net / weekly max DD / worst week (alone, day cap on) unless stated. Scripts code/ex_sleeve/r7.py, ex_build*.py, th_combo/mf_multi_ex.py.

## 0. Answers the relay asked for (directive 1115Z)
**(1) F006 headline = the STORED-set numbers (live convention = previous-bar close).** F006 25/150 stored events (662): **$123,921 uncapped, $131,820 with the day cap** (weekly DD -$10,848, worst week -$7,219; E $64.3k, L $67.5k; L3M +$6.6k, L6M +$23.7k, 2026 +$60.8k). The $112,310 (uncapped) / $118,786 (cap) 25/150 numbers belong to the OPEN-TIME re-derived event set (726 events) only; both conventions are tabulated in section 2 and the build is safe under either.
**(2) Day cap formula, replayed identically in every table: no new entry for a book once its closed P&L of the trading day <= -(0.5 x panel stop x lots x $20) = -$3,000 at 2 lots for panel stop 150.** Per book: NY09 (swing300, panel stop 150) $3,000; NY06-D (150) $3,000; AS02 (150) $3,000; NP01 (150) $3,000; Y03 (panel stop 120) $2,400; F006 as coded 25/120 $2,400, **F006 25/150 $3,000**. In rounds 3-6 the 25/150 rows used $2,400 by mistake (formula with 120): re-run with $3,000 the result is identical to the dollar ($131,820 / -$10,848 / -$7,219, 481 trades), as the cap never binds between $2,400 and $3,000 on this book; no number in the earlier pages changes. Closed P&L only (trades that exit before the new signal), later entries dropped, not replaced (post-hoc replay on the exact trade files = the engine `dlcap` key).
**(3) NY09 as the build enters it (market order at the first print at or through the trigger = reference mid +/- 1 pt, trigger watched up to 60 s): new engine mode `sfill=mkt` (EX-SLEEVE module mf_multi_ex; the order goes through the engine's normal market path with its latency and book walk).** Result below (section 4): **it is WORSE than both of my earlier models.** T6 swing300: build entry +$61.0k / DD -$16.0k / worst week -$6.7k (E $33.1k, L $27.9k, 582 trades) vs plain market +$73.8k / -$7.5k / -$4.3k and vs the stop-entry model (print +0.5 pt) +$77.2k / -$8.9k / -$5.8k. Slip distribution below. **Build as coded gives up about $12.7k and $8.5k of drawdown against a plain market order at T6; at T8 it ties (+$88.4k vs +$90.4k).**
**(4) Ladder 4/5/6/7/8, NY09 and NY06-D: section 4 and 5. Plateau or spike for 7 and 5? NY09 swing 7/150 is a plateau-peak under plain market entry (T6-T8 all dominate T5) but NOT under the build entry (T7 is a dip in L3M/L6M: +$5.7k / +$13.1k vs T6 +$8.8k / +$15.6k, ALL DD -$15.7k); NY06-D 5/150 sits on a plateau T4-T6 with a cliff at T7 (ALL $29.2k, DD -$10.8k) and T8; 5 is the interior point.**

## 1. AS02 diagnosis (why L3M is flat: +$705, worst week -$5,254)
**One trade.** L3M = 36 trades: 35 positive-or-flat trades net +$6,672 (hit rate 92%) and ONE full stop on Fri 9 Oct 2026 (short entered 20:xx ET, adverse excursion 150 pt, best excursion 2.9 pt): -$5,967. It is the only Stop exit of the 42 months (432 trades; 49 bell exits, 381 targets). Without it L3M is +$6.7k (like L6M ex-stop +$9.9k). **So the flatness is a tail event, not drift:** per entry year hit rate 81% / 85% / 90% / 92%, median adverse excursion 8.1 / 7.8 / 6.9 / 7.6 pt (no worsening), 90th percentile 22 / 36 / 32 / 45 pt (rising tail, same regime as F006), bell-exit mean -16 / -27 / -18 / -32 pt (growing), trades 68 / 94 / 123 / 147 per year (more trades). Only 6 of 432 trades ever had an excursion > 100 pt.
Per weekday (all months, net): Mon +$14.3k, Tue +$10.3k, Wed +$7.9k, Thu +$6.9k, **Fri -$0.7k (79 trades)**; in L3M Fri -$4.2k (the stop), Mon +$2.6k. Per entry hour ET (all months): 18h +$15.8k (99% hit), 19h +$7.6k, 20h +$4.9k, 21h +$2.7k, 22h +$7.4k, 23h -$0.4k, 00h +$4.1k, **01h -$3.5k (49 trades, hit rate 53%)**: the late entries before the 02:00 bell are the loss pocket (not tested as a rule; one observation).
**Bracket neighbours (cap $3,000; L3M / L6M / 2026 / ALL net, ALL DD and worst week; E / L net):**
| bracket | L3M | L6M | 2026 | ALL | E / L |
|---|---|---|---|---|---|
| 5/150 | +625 | +1,736 | +8,028 | +27,361 / -5,374 / -5,374 | 16.6k / 10.8k |
| **6/150 (live)** | +705 / -5,254 | +3,896 | +12,113 | +38,745 / -5,542 / -5,254 | 23.0k / 15.7k |
| 7/150 | +2,025 / -5,134 | +7,296 | +10,650 | +33,982 / -5,134 / -5,134 | 22.9k / 11.0k |
| 8/150 | +3,345 / -5,014 | +10,696 | +8,693 | +26,266 / -9,628 / -5,024 | 16.4k / 9.9k |
| 6/120 | +2,005 / -3,954 | +4,406 | +12,623 | +34,245 / -5,542 / -4,540 | 18.0k / 16.3k |
| 6/180 | -535 / -6,494 | +2,656 | +10,873 | +37,505 / -6,494 / -6,494 | 23.0k / 14.5k |
**Does a recents-first re-pick differ? Mildly: 7/150 and 8/150 gain $1.3-2.6k in L3M and $3.4-6.8k in L6M but cost $4.8-12.5k of ALL net (8/150: DD -$9.6k, 2026 lower); 6/120 gains $1.3k L3M, a tighter stop turns the October loss into -$4.8k but costs $4.5k ALL and E $5.0k.** None passes the test of beating 6/150 on both halves; **keep 6/150, 2 lots**: the L3M flatness is one -$5,967 trade in a book with one full stop in 3.5 years (-$5.3k worst week = the same trade).

## 2. F006 25/150 under BOTH live conventions (alone; stop width and target plateau; day cap per stop 0.5 x stop x 40)
STORED = previous-bar close (662 events, the live convention per the relay); OPEN-TIME = re-derived with today's profile-line files (726 events; 553 of the 662 stored events reproduce).
| bracket | convention | L3M | L6M | 2026 | ALL | E / L |
|---|---|---|---|---|---|---|
| 25/120 | stored | -5,326 / -14,376 / -6,617 | +10,430 | +37,157 | +91,027 / -14,376 / -8,137 | 59.3k / 31.8k |
| 25/120 | open-time | +1,811 / -10,251 / -5,717 | +17,769 | +45,874 | +88,326 / -14,472 / -7,262 | 48.9k / 39.4k |
| **25/150** | **stored** | **+6,614 / -10,848 / -4,940** | +23,712 | +60,763 | **+131,820 / -10,848 / -7,219** | 64.3k / 67.5k |
| **25/150** | **open-time** | **+17,476 / -5,937 / -5,937** | +28,779 / -16,465 | +63,542 | **+118,786 / -16,465 / -9,672** | 49.6k / 69.2k |
| 25/200 | stored | +419 / -17,043 | +11,627 | +48,678 | +114,755 / -17,043 / -7,219 | 59.3k / 55.4k |
| 25/200 | open-time | +15,426 / -7,987 | +27,499 | +62,262 | +112,261 / -13,660 / -8,147 | 44.3k / 67.9k |
| 25/250 | stored | +1,159 / -16,303 | +17,252 | +54,303 | +116,370 / -20,279 / -7,490 | 55.3k / 61.1k |
| 25/250 | open-time | +13,941 / -9,472 | +30,579 | +65,342 | +111,331 / -10,944 / -9,472 | 40.3k / 71.0k |
| 25/300 | stored | +1,114 / -16,348 | +36,865 | +73,915 | +135,937 / -16,348 / -7,490 | 55.3k / 80.7k |
| 25/300 | open-time | +13,941 / -9,472 | +33,004 | +67,767 | +114,041 / -12,869 / -9,472 | 40.6k / 73.4k |
| 20/150 | stored | +14,791 / -4,347 | +30,557 | +56,078 | +114,156 / -7,219 / -7,219 | 54.7k / 59.4k |
| 20/150 | open-time | +19,206 / -6,317 | +36,374 | +58,830 | +95,105 / -10,461 / -8,547 | 31.2k / 63.9k |
| 30/150 | stored | +5,691 / -14,162 | +20,624 | +63,257 | +145,341 / -14,162 / -7,219 | 74.3k / 71.0k |
| 30/150 | open-time | +16,153 / -13,439 | +25,931 | +68,151 | +132,752 / -14,865 / -13,439 | 55.9k / 76.8k |
**Reading: under BOTH conventions 25/150 is $28-41k above 25/120 and positive in L3M (+$6.6k stored, +$17.5k open-time; 25/120 stored was -$5.3k), and widths 150-300 and targets 20-30 are all above 25/120: the finding does not depend on the convention.** Differences: under open-time the earlier half is weaker ($49.6k vs $64.3k), the drawdown of 25/150 is deeper (-$16.5k vs -$10.8k) and 25/150 is the best width on L3M / L6M only vs 25/120; 200-300 are close in net (-$6k to -$7k below 150) with lower DD (-$10.9k at 250). Under the stored convention 150 is the DD knee; under open-time 250 has the lowest DD (-$10.9k) but a worst week of -$9.5k.
**All-day regular + sleeve joint (other five books as coded, NY09 swing300 6/150 market, NY06-D 4/150; income / max DD / worst week / weekly DD, ALL; day cap):**
| F006 | ALL | EARLIER | LATER | L6M | L3M |
|---|---|---|---|---|---|
| stored 25/120 | 5,053,727 / -111,345 / -66,055 / -89,465 | 2,745,511 / -98,547 / -66,055 | 2,308,216 / -111,345 / -64,478 | 1,744,234 / -53,657 / -25,311 | 616,547 / -53,657 / -5,114 |
| **stored 25/150** | **5,094,498 / -111,345 / -66,055 / -89,465** | 2,750,536 / -98,547 / -66,055 | 2,343,962 / -111,345 / -64,478 | 1,757,509 / -54,967 / -25,311 | 628,487 / -54,967 / -5,114 |
| open-time 25/120 | 5,050,946 / -111,165 / -66,165 / -90,280 | 2,735,066 / -97,998 / -66,165 | 2,315,879 / -111,165 / -65,473 | 1,751,617 / -48,077 / -25,311 | 623,706 / -48,077 / -5,288 |
| **open-time 25/150** | **5,081,391 / -111,165 / -66,165 / -90,280** | 2,735,696 / -97,998 / -66,165 | 2,345,695 / -111,165 / -65,473 | 1,762,627 / -48,077 / -25,311 | 639,371 / -48,077 / -5,288 |
| open-time 25/200 | 5,074,866 / -111,165 / -66,165 / -90,280 | | | 1,761,347 / -48,077 | 637,321 / -48,077 |
| open-time 25/300 | 5,076,646 / -111,165 / -66,165 / -90,280 | | | 1,766,852 / -48,077 | 635,836 / -48,077 |
| open-time 20/150 | 5,057,630 / -111,965 / -71,920 / -91,280 | | | 1,770,193 / -48,877 | 641,087 / -48,877 |
| open-time 30/150 | 5,095,466 / -110,715 / -65,965 / -89,630 | | | 1,759,801 / -47,277 | 638,056 / -47,277 |
**In the all-day joint the F006 width changes income (+$30k open-time, +$41k stored) and nothing else: max DD and worst week are those of the 25/120 book under each convention** (open-time 20/150 is the exception: worst week -$71.9k, a $5.8k deeper week; avoid). The sleeve alone (cap): stored 25/150 +$368.2k / -$6.4k / -$5.9k, open-time 25/150 +$355.2k / -$7.9k / -$6.5k (L3M +$34.4k / -$3.2k).

## 3. Bracket plateaus for the new picks (NY09 swing300 7/150; NY06-D 5/150)
**NY09 (swing300 = structure stop, cap 300; panel stop 150; plain market entry; cap $3,000), target ladder, L3M / L6M / 2026 / ALL (DD, worst week); E / L:**
| target | L3M | L6M | 2026 | ALL | E / L |
|---|---|---|---|---|---|
| 5 | +6,196 | +11,902 | +25,980 | +63,339 (-6,395, -4,437) | 37.2k / 26.1k |
| 6 (coded) | +7,756 | +14,622 | +31,540 | +73,754 (-7,533, -4,277) | 45.2k / 28.5k |
| **7** | +9,316 | +16,742 | +33,075 | +80,678 (-6,993, -4,139) | 49.4k / 31.3k |
| 8 | +10,876 | +19,422 | +38,555 | +90,447 (-7,893, -5,597) | 52.4k / 38.0k |
| 9 | +7,866 | +17,532 | +39,465 | +94,944 (-14,553, -6,350) | 54.8k / 40.1k |
| 10 | -2,354 | +8,432 | +21,340 | +84,876 (-16,751, -6,310) | 61.6k / 23.3k |
Fixed-stop NY09 at target 7 (stop neighbours, ALL net / DD / worst week | L3M / L6M): 120 +64,965 / -9,732 / -5,017 | +9.3k / +11.8k; **150 +68,180 / -13,752 / -6,112 | +9.3k / +16.7k**; 180 +66,848 / -12,184 / -7,222 | +9.3k / +16.7k. At target 6: 120 +58,971 / -8,724 | 150 +61,731 / -9,844 | 180 +61,528 / -11,310; target 8: 120 +76,174 / -9,132 | 150 +78,239 / -13,152 | 180 +75,767 / -11,944. **Reading (market entry): 7 is inside a rising plateau T5-T9 (every rung positive on every window and the later half carries more as the target grows); the drawdown-first peak is T7 (ALL DD -$7.0k, worst week -$4.1k), T8 is the recents peak, T9 and T10 break the drawdown (-$14.6k, -$16.8k) and T10 goes negative in L3M. In stop width, 150 is the sweet spot of the fixed-stop ladder (120 lowers L6M by $3-5k, 180 deepens DD by $1.5-2k).**
**NY06-D (stops 150; stops 120 / 180 identical because the stop is never hit; cap $3,000):**
| target | L3M | L6M | 2026 | ALL | E / L |
|---|---|---|---|---|---|
| 3 | +2,578 | +5,004 | +5,634 | +26,791 (-4,046, -3,507) | 19.1k / 7.7k |
| 4 (coded) | +3,458 | +6,724 | +8,077 | +38,541 (-3,766, -3,427) | 27.8k / 10.8k |
| **5** | +4,338 | +8,444 | +9,967 | +48,660 (-3,901, -3,347) | 35.3k / 13.3k |
| 6 | +4,048 | +8,994 | +11,317 | +48,990 (-8,204, -3,875) | 33.6k / 15.4k |
| 7 | +4,888 | +10,674 | +13,797 | +29,247 (-10,797, -8,717) | 22.7k / 6.5k |
| 8 | +2,083 | +8,709 | +12,632 | +21,864 (-10,637, -8,677) | 15.9k / 6.0k |
**Reading: a plateau T4-T6 (5 is the interior; both halves rise from 3 to 5) with a cliff at 7: ALL falls from $49k to $29k, DD to -$10.8k and the all-day worst week to -$68.9k at T8 (-$65.7k at T7). 5 is not a spike; 6 and 7 are on the edge and should not be taken.**

## 4. NY09 as the build enters it: market order at the first print at or through the trigger (reference mid +/- 1 pt, 60 s window), swing300, ladder 4 / 5 / 6 / 7 / 8 (day cap $3,000; compare with plain market)
| target | BUILD L3M | L6M | 2026 | ALL (DD, ww) | E / L | MARKET ALL (DD, ww) |
|---|---|---|---|---|---|---|
| 4 | +5,823 | +10,369 | +21,109 | +60,016 (-8,517, -6,805) | 33.5k / 26.5k | +46,015 (-6,619, -4,597) |
| 5 | +7,303 | +13,009 | +26,469 | +66,555 (-8,397, -6,765) | 41.5k / 25.1k | +63,339 (-6,395, -4,437) |
| **6 (coded)** | +8,783 | +15,649 | +28,339 | +61,001 (-16,038, -6,725) | 33.1k / 27.9k | +73,754 (-7,533, -4,277) |
| 7 | +5,713 | +13,139 | +28,509 | +75,056 (-15,678, -6,685) | 45.8k / 29.2k | +80,678 (-6,993, -4,139) |
| 8 | +7,153 | +15,699 | +30,294 | +88,438 (-15,318, -6,645) | 56.3k / 32.2k | +90,447 (-7,893, -5,597) |
The stop-entry model of rounds 1-6 (print + 0.5 pt, no latency) at T6: +$77,185 / -$8,883 / -$5,827 (E $45.0k, L $32.1k). **Fill quality of the build entry (585 trades, T6): fill versus the trigger price, + = worse, mean +0.38 pt, median +0.25, 10th percentile -0.70, 90th +1.50, 99th +6.35, max +16.0 pt; 15% of fills are more than 1 pt and 7% more than 2 pt worse than the trigger; versus the reference mid the mean is +1.36 pt (median 1.25, 90th 2.50, 99th 5.8). By year the mean slip vs trigger is 0.13 / 0.36 / 0.52 / 0.50 pt (2023-2026), rising with volatility.** The mean is inside the 0.5 pt of my stop-entry model but the tail is not: the heavy tail (fills 3-16 pt through the trigger in fast breaks, in a book with a 6 pt target) is what costs the $12-16k and the drawdown; the engine's latency on the market order is part of it. **So: market-at-first-print is neither the stop-entry model nor a plain market order; against a plain market order it filters out about 50 fading signals (582 vs 634 trades) but pays tail slippage, with a worse ALL drawdown (-$15.3k to -$16.0k at T6-T8 vs -$7.5k to -$7.9k) and about the same recents (L3M / L6M within +/- $1k at T6, lower at T7).** Plateau of 7 under the build entry: NO (T7 L3M +$5.7k / L6M +$13.1k is below T6 and T8; ALL DD -$15.7k; E $45.8k vs T6 $33.1k): T5 has the best DD (-$8.4k) and T6 the best recents; **under the build entry the ladder is noisy (T6 dips on E, T7 dips on recents): do not move to 7 on this evidence; 6/150 stays the coded value, T5 is the drawdown-first alternative (ALL +$66.6k / -$8.4k / -$6.8k).**
Sleeve joint and all-day (others as coded, F006 stored 25/150, NY06-D 4/150; day cap): BUILD T4 sleeve +$354.5k / -$9.9k / -$7.0k, all-day $5,081,031 / -111,505 / -66,380 / -89,710; T5 +$361.0k / -$9.9k / -$7.0k, $5,087,614 / -111,425 / -66,220; T6 +$355.5k / -$14.8k / -$6.9k, $5,082,126 / -111,345 / -66,060 / -89,470; T7 +$369.5k / -$14.4k / -$6.9k, $5,096,210 / -111,265 / -65,900; T8 +$382.9k / -$14.0k / -$6.9k, $5,109,628 / -111,185 / -65,740 / -89,230. MARKET entry: T4 $5,066,686 / -111,505 / -66,375; T5 $5,084,054; T6 $5,094,498 / -111,345 / -66,055 / -89,465; T7 $5,101,452 / -111,265 / -65,895; T8 $5,111,265 / -111,185 / -65,735 / -89,225 (sleeve alone market T6 +$368.2k / -$6.4k / -$5.9k; T8 +$384.9k / -$6.6k / -$5.5k). **All-day, every NY09 rung changes only income (+/- $45k) and moves the worst week by <= $0.65k and the max DD by <= $0.32k; the build entry costs $12-15k of all-day income at T6 against a plain market order.**

## 5. NY06-D ladder in the sleeve joint and all-day (NY09 swing300 6/150 market, F006 stored 25/150; cap)
| NY06-D target | sleeve ALL (DD, ww) | all-day ALL (income / max DD / ww / weekly DD) | all-day L3M |
|---|---|---|---|
| 3 | +356,493 (-6,468, -5,977) | 5,082,734 / -111,385 / -66,215 / -89,505 | 627,607 / -55,047 / -5,234 |
| 4 | +368,242 (-6,428, -5,937) | 5,094,498 / -111,345 / -66,055 / -89,465 | 628,487 / -54,967 / -5,114 |
| **5** | +378,362 (-6,612, -5,897) | **5,104,647 / -111,305 / -65,895 / -89,425** | 629,367 / -54,887 / -4,994 |
| 6 | +378,691 (-6,412, -5,857) | 5,104,991 / -111,265 / -65,735 / -89,385 | 629,077 / -55,977 / -4,874 |
| 7 | +358,948 (-9,708, -5,817) | 5,085,284 / -111,225 / -65,707 / -89,345 | 629,917 / -55,937 / -4,754 |
| 8 | +351,566 (-9,548, -5,777) | 5,077,909 / -111,185 / -68,900 / -89,305 | 627,112 / -55,897 / -4,634 |

## 6. Candidate recommended sleeve, all-day, both F006 conventions and both NY09 entry models
Candidate = NY09 swing300 6/150, NY06-D 5/150, AS02 6/150, NP01 6/150, Y03 k1.0 N750, F006 25/150; day cap with the per-book formula of section 0 (income / max DD / worst week / weekly DD for ALL; income / max DD / worst week for the other windows; regular set alone: ALL $4,745,617 / -112,255 / -72,317 / -94,227; E $2,537,848 / -101,504 / -70,806; L $2,207,769 / -112,255 / -72,317; L6M $1,693,159 / -53,696 / -27,660; L3M $606,549 / -53,696 / -6,602):
| F006 convention | NY09 entry | ALL | EARLIER | LATER | L6M | L3M | sleeve alone ALL (DD, ww) |
|---|---|---|---|---|---|---|---|
| stored | market +1 s | 5,104,647 / -111,305 / -65,895 / -89,425 | 2,758,115 / -98,427 / -65,895 | 2,346,532 / -111,305 / -64,358 | 1,759,229 / -54,887 / -25,311 | 629,367 / -54,887 / -4,994 | +378.4k (-6.6k, -5.9k) |
| stored | build entry (market at first print) | 5,092,275 / -111,305 / -65,900 / -89,430 | 2,746,271 / -98,647 / -65,900 | 2,346,004 / -111,305 / -64,588 | 1,760,278 / -54,887 / -25,321 | 630,416 / -54,887 / -4,994 | +365.6k (-14.4k, -6.9k) |
| open-time | market +1 s | 5,091,540 / -111,125 / -66,005 / -90,240 | 2,743,275 / -97,878 / -66,005 | 2,348,265 / -111,125 / -65,353 | 1,764,347 / -47,997 / -25,311 | 640,251 / -47,997 / -5,168 | +365.3k (-8.7k, -6.4k) |
| open-time | build entry | 5,079,168 / -111,125 / -66,010 / -90,245 | 2,731,431 / -98,098 / -66,010 | 2,347,737 / -111,125 / -65,584 | 1,765,396 / -47,997 / -25,321 | 641,300 / -47,997 / -5,168 | +352.6k (-16.3k, -6.9k) |
**The recommended sleeve beats the regular set alone in every window under every combination (income +$334k to +$359k, worst week $6.3k to $6.4k better, max DD $0.95k to $1.1k better in ALL, L6M DD $1.2k deeper (stored) or $5.7k shallower (open-time) than the regular alone).** The convention changes the sleeve's own drawdown (-$6.6k stored vs -$8.7k open-time) and L6M, not the all-day numbers; the NY09 entry model costs $12-13k of income and, in the sleeve alone, $8k of drawdown for the build entry.
**Flags: (a) the build entry for NY09 (market at first print through the trigger) is the weakest of the three NY09 entries in these tests; (b) AS02 flat in L3M is one trade; (c) the open-time convention has a deeper F006 DD (-$16.5k alone at 25/150) which the sleeve joint absorbs.**
