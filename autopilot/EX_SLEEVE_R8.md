# EX_SLEEVE_R8 (agent EX-SLEEVE, 30 Nov 2026 ~17:30Z; research only): NY09 plain market comparison, the stop-entry tail-rule study (note), FINAL SLEEVE SPEC v47

Labels: EXACT engine, CAUSAL (+1 s), 2 lots, IN-SAMPLE, 2023-04..2026-10 (Nov 2025 absent). Two bases, always named: ENGINE-FEE basis (engine fee $2.36 per 2-lot trade, day cap per trade file; used in all earlier pages) and the v47 REAL BASE of EX_JOINT round 6 (p484 = gross - $4.84 x lots, exit day ET + 7 h, Mon-Sun weeks, day cap per book $3,000 closed P&L by entry day; regular set NY TL3_DX_NY_SBK4_K1T30, Asia LATE_off, NY PM SBK2_F2, London TB0; windows from 2023-09 because London starts then). Cell = net / weekly max DD / worst week (/ weekly DD where stated). Scripts code/ex_sleeve/r8.py (uses code/exj/exj_v47.py loaders), ex_build.py (codes bmx_*).

## 1. NY09 on plain MARKET at the signal second + 1 s (the build's entry now): swing300 vs fixed 150 vs 4/150 ATR x4.5 vs 4/150 plain vs 7/150
Day cap $3,000 (0.5 x 150 x 2 x $20) replayed on every row. Alone, ENGINE-FEE basis, L3M / L6M / 2026 / ALL (E and L net):
| NY09 variant | L3M | L6M | 2026 | ALL | E / L |
|---|---|---|---|---|---|
| **swing300 6/150 (build)** | +7,756 / -804 / -804 | +14,622 / -804 / -804 | +31,540 / -804 / -804 | **+73,754 / -7,533 / -4,277** | 45.2k / 28.5k |
| fixed 6/150 | +7,756 / -804 / -804 | +14,622 / -804 / -804 | +31,540 / -804 / -804 | +61,731 / -9,844 / -6,272 | 36.1k / 25.6k |
| 4/150 plain (Z10) | +4,636 / -1,044 / -1,044 | +9,182 / -1,044 / -1,044 | +20,420 / -1,044 / -1,044 | +34,637 / -9,265 / -6,452 | 14.8k / 19.9k |
| 4/150 + ATR x4.5 (Z10A) | +4,636 / -1,044 / -1,044 | +9,182 / -1,044 / -1,044 | +20,420 / -1,044 / -1,044 | +42,258 / -6,792 / -5,167 | 20.2k / 22.0k |
| swing c200 6/150 | +7,756 / -804 / -804 | +14,622 / -804 / -804 | +31,540 / -804 / -804 | +69,799 / -8,585 / -6,562 | 45.2k / 24.5k |
| swing c150 6/150 | +7,756 / -804 / -804 | +14,622 / -804 / -804 | +31,540 / -804 / -804 | +59,926 / -9,439 / -5,942 | 33.4k / 26.5k |
| swing300 7/150 (not the build) | +9,316 / -684 / -684 | +16,742 / -684 / -684 | +33,075 / -2,870 / -2,870 | +80,678 / -6,993 / -4,139 | 49.4k / 31.3k |
Day cap and worst-trade table (all months, engine-fee basis; no cap -> cap $3,000):
| variant | net no cap -> cap | trades dropped | weekly DD / worst week (cap) | worst day (cap) | worst single trade / second worst | trades below -$3,000 | Stop exits |
|---|---|---|---|---|---|---|---|
| **swing300 (cap 300)** | +74,467 -> +73,754 | 3 | -7,533 / -4,277 | -5,232 | **-5,857 / -5,232** | 7 | 13 |
| swing c200 | +70,512 -> +69,799 | 3 | -8,585 / -6,562 | -7,997 | -7,997 / -5,857 | 7 | 14 |
| swing c150 | +60,877 -> +59,926 | 4 | -9,439 / -5,942 | -6,002 | -6,002 / -5,942 | 9 | 16 |
| swing uncapped (600) | identical to cap 300 | | | | -5,857 | 7 | 13 |
| fixed 6/150 | +62,206 -> +61,731 | 2 | -9,844 / -6,272 | -6,002 | -6,002 / -5,997 | 10 | 7 |
| 4/150 plain | +34,953 -> +34,637 | 2 | -9,265 / -6,452 | -5,942 | -5,997 / -5,972 | 8 | 6 |
| 4/150 ATR x4.5 | +42,573 -> +42,258 | 2 | -6,792 / -5,167 | -5,292 | -5,602 / -4,572 | 7 | 11 |
**Worst-single-trade risk of the swing300 stop: the realised worst loss is -$5,857 (21 Nov 2024; second -$5,232, 4 Jun 2025), i.e. about 1 R of the panel stop; the stop distance can be up to 300 pt, so the theoretical single-trade loss is -$12,000 plus slippage, but no trade in 42 months went beyond -$5.9k; with the 600 pt cap (uncapped) the result is identical, cap 200 / 150 only cost net ($4-14k) and DD.** The 3 trades the cap removes are worth +$713 in total. **Drawdown-first default under plain market entry: swing300 6/150 on every recents window ties the fixed 150 stop (identical L3M / L6M / 2026: no stop is hit), and over all months beats it by $12.0k with a shallower DD (-$7.5k vs -$9.8k) and worst week (-$4.3k vs -$6.3k); the 4/150 books have the lowest L6M / L3M DD (-$1.0k) but a third of the net and a deeper ALL DD (-$9.3k plain, -$6.8k with ATR x4.5). Default: swing300 6/150 market (7/150 is slightly better on all columns under market entry; it is not adopted).**
Sleeve joint and all-day, v47 REAL BASE (the other four books = v47: NY06-D 5/150, AS02 6/150, NP01 6/150, F006 25/150 stored; windows from 2023-09; cell = net / max DD / worst week / weekly DD):
| NY09 variant | SLEEVE ALL | all-day ALL | all-day EARLIER | LATER | L6M | L3M |
|---|---|---|---|---|---|---|
| **swing300 6/150** | +298,636 / -11,123 / -6,786 / -9,026 | **4,888,139 / -96,894 / -57,141 / -57,141** | 2,351,861 / -83,414 / -56,413 | 2,536,278 / -96,894 / -57,141 | 1,784,912 / -52,297 / -30,305 | 586,757 / -52,297 / -30,305 |
| fixed 6/150 | +292,490 / -11,123 / -7,091 / -9,273 | 4,881,993 / -96,894 / -57,141 / -57,141 | 2,348,630 / -83,414 / -56,413 | 2,533,363 / -96,894 / -57,141 | same L6M / L3M | |
| 4/150 plain | +266,398 / -12,003 / -7,271 / -10,066 | 4,855,900 / -97,054 / -57,621 / -57,621 | 2,328,267 / -83,414 / -56,493 | 2,527,633 / -97,054 / -57,621 | 1,779,472 / -52,457 / -30,465 | 583,637 / -52,457 / -30,465 |
| 4/150 + ATR x4.5 | +271,644 / -12,003 / -8,921 / -10,066 | 4,861,146 / -97,054 / -57,621 / -57,621 | 2,331,333 / -83,414 / -56,493 | 2,529,813 / -97,054 / -57,621 | 1,779,472 / -52,457 / -30,465 | 583,637 / -52,457 / -30,465 |
| swing300 7/150 | +303,246 / -10,683 / -6,546 / -8,506 | 4,892,748 / -96,814 / -56,901 / -56,901 | 2,353,695 / -83,414 / -56,373 | 2,539,053 / -96,814 / -56,901 | 1,787,032 / -52,217 / -30,225 | 588,317 / -52,217 / -30,225 |
Regular set alone on the v47 base: ALL (2023-09..) $4,589,502 / -98,342 / -56,445 / -65,438; EARLIER $2,182,116 / -83,821 / -54,934 / -76,658; LATER $2,407,386 / -98,342 / -56,445 / -65,438; L6M $1,731,194 / -53,509 / -31,517 / -31,517; L3M $565,387 / -53,509 / -31,517 / -31,517. **With the v47 sleeve: +$298.6k income (+6.5%), max DD -$98.3k -> -$96.9k (+$1.4k), weekly DD -$65.4k -> -$57.1k (+$8.3k); the worst week is $0.7k DEEPER ALL months (-$57,141 vs -$56,445; same week, the sleeve adds a small loss) and $1.2k shallower in L6M / L3M (-$30.3k vs -$31.5k). Weekly drawdown and the recents worst weeks improve; the all-months worst week does not.** The NY09 choice moves the all-day numbers by at most $0.8k of worst week and $0.1k of max DD (4/150 variants are $0.5k deeper in the worst week).

## 2. NY09 tail rules for the watched stop-entry (panel option, default OFF): a note
The stop-entry as the build codes it (trigger = reference +/- 1 pt, market order at the first print through it, 60 s window) loses to plain market (T6 swing300 +$61.0k / DD -$16.0k vs +$73.8k / -$7.5k; fill vs trigger mean +0.38 pt, median +0.25, p99 +6.4, max 16). Rules tested on that mode (exact engine, swing300 T6, cap $3,000; L3M / L6M unchanged in every row: +$8.8k / +$15.6k):
| rule | key the relay can set / needs code | ALL net / DD / worst week | E / L | trades skipped or changed and what they were worth |
|---|---|---|---|---|
| (base) build entry | | +61,001 / -16,038 / -6,725 | 33.1k / 27.9k | |
| (1) skip if the first print is > 1.0 pt through the trigger | needs code (gap filter on the trigger print) | +59,328 / -16,038 / -6,725 | 31.7k / 27.7k | 7 skipped, WORTH +$1,673 (skipping loses money) |
| > 1.5 pt | needs code | +60,051 / same | 32.1k / 27.9k | 4 skipped, worth +$950 |
| > 2.0 pt | needs code | +60,051 | same | 4 skipped, worth +$950 |
| > 3.0 pt | needs code | +60,521 | 32.6k / 27.9k | 2 skipped, worth +$480 |
| (2) stop anchored at the actual FILL instead of the reference | needs code (stop price = fill -/+ distance; the build may already do this) | +61,531 / -15,938 / -6,725 | 33.5k / 28.0k | 0 skipped; +$530 |
| (3) hard stop from the fill, 150 / 200 / 250 pt (min with the swing distance) | needs code | +54,624 / -14,840 / -5,892 ; +57,681 / -15,938 / -6,725 ; +55,661 / -15,938 / -8,542 | 28.5k / 26.1k ; 33.5k / 24.1k ; 33.5k / 22.1k | costs $3.3k-$6.4k and the later half |
| (4) 1 lot if the first print is > 1.0 / 1.5 / 2.0 pt through | needs code (lot scaling by gap) | +60,160 ; +60,526 ; +60,526 / -16,038 / -6,725 | 32.4k / 27.8k ; 32.6k / 27.9k | few trades affected (gap at the first print is small in almost every trade); -$0.5k to -$0.9k |
**Reading: none of the four rules repairs the tail, because the tail is not in the first-print gap: the costly fills (3-16 pt through) come from latency and book walk AFTER the trigger print, which the code cannot see before sending a market order; the trades a gap filter would skip are net winners (+$0.5k to +$1.7k), and a hard stop from the fill or a lot cut costs net without changing the all-months DD (-$16.0k is one 2024-25 run in the earlier half, E).** Under the build entry the other NY09 stops also lose to market: fixed 6/150 +$49.2k / -$13.5k, 4/150 plain +$55.8k / -$6.1k, 4/150 ATR x4.5 +$56.9k / -$5.2k / -$5.2k (the 4/150 ATR variant has the lowest drawdown under the build entry, but swing300 under plain market is +$73.8k / -$7.5k). **Since NY09 now enters at market (relay 1212Z), these rules matter only if the panel option is switched on: if so, use no rule; a limit price protected by a maximum slippage (cancel instead of chase) is the only remaining tail control and needs code and a new test.** All-day v47 base with the build entry: $4,875,811 / -96,889 / -59,408 / -59,408 (the worst week is $2.3k deeper than market).

## 3. FINAL SLEEVE SPEC v47 (the sleeve the relay ships next)
The block is also pasted at the top of EX_SLEEVE.md. Book list: NY09 6/150 swing300 stop (cap 300), market +1 s; NY06-D 5/150 market; AS02 6/150 market; NP01 6/150 market; F006 25/150 market (stored 662-event convention, 18:00 ET profile roll); Y03, F005, AS06 OFF. 2 lots each, bell exit, day cap 0.5 x panel stop x 2 lots x $20 = $3,000 per book per day (panel stop 150). 
Recents-first columns per book (engine-fee basis, cap $3,000, net / weekly DD / worst week; 2023-04..2026-10):
| book | L3M | L6M | 2026 | ALL | E / L | worst trade |
|---|---|---|---|---|---|---|
| NY09 6/150 swing300 | +7.8k / -0.8k / -0.8k (40 tr) | +14.6k / -0.8k / -0.8k | +31.5k / -0.8k / -0.8k | +73.8k / -7.5k / -4.3k | 45.2k / 28.5k | -5,857 |
| NY06-D 5/150 | +4.3k / 0 / 0 (22 tr) | +8.4k / 0 / 0 | +10.0k / -2.0k / -2.0k | +48.7k / -3.9k / -3.3k | 35.3k / 13.3k | n/a (no stop exit) |
| AS02 6/150 | +0.7k / -5.3k / -5.3k (36 tr) | +3.9k / -5.3k / -5.3k | +12.1k / -5.3k / -5.3k | +38.7k / -5.5k / -5.3k | 23.0k / 15.7k | -5,967 (one stop) |
| NP01 6/150 | +3.1k / 0 / 0 (13 tr) | +5.5k / 0 / 0 | +6.2k / -1.9k / -1.9k | +31.6k / -2.8k / -2.8k | 23.0k / 8.6k | -2.8k |
| F006 25/150 | +6.6k / -10.8k / -4.9k (45 tr) | +23.7k / -10.8k / -4.9k | +60.8k / -10.8k / -4.9k | +131.8k / -10.8k / -7.2k | 64.3k / 67.5k | -6,037 |
**Sleeve joint (five books, ENGINE-FEE basis, cap, from 2023-04): L3M +$24.4k / -$6.1k / -$5.9k; L6M +$69.5k / -$6.1k / -$5.9k; 2026 +$133.7k / -$6.4k / -$5.9k; ALL +$378.4k / -$6.6k / -$5.9k.** Same sleeve on the v47 REAL BASE (p484, from 2023-09): ALL +$298,636 / -11,123 / -6,786 / -9,026; EARLIER +$169,744 / -7,576 / -5,181; LATER +$128,892 / -11,123 / -6,786; L6M +$53,717 / -11,123 / -6,786; L3M +$21,370 / -11,123 / -6,786. Per book on that base (ALL): NY09 +$68.5k / -8.9k / -4.3k, NY06-D +$43.6k / -4.0k / -3.4k, AS02 +$35.4k / -5.9k / -5.3k, NP01 +$27.6k / -2.8k / -2.8k, F006 +$123.6k / -13.6k / -7.2k.
**ALL-DAY on the v47 real base (regular + sleeve; income / max DD / worst week / weekly DD):**
| window | regular alone | regular + v47 sleeve |
|---|---|---|
| ALL 2023-09.. | 4,589,502 / -98,342 / -56,445 / -65,438 | **4,888,139 / -96,894 / -57,141 / -57,141** |
| EARLIER ..2025-09 | 2,182,116 / -83,821 / -54,934 / -76,658 | 2,351,861 / -83,414 / -56,413 / -71,688 |
| LATER 2025-10.. | 2,407,386 / -98,342 / -56,445 / -65,438 | 2,536,278 / -96,894 / -57,141 / -57,141 |
| L6M 2026-05..10 | 1,731,194 / -53,509 / -31,517 / -31,517 | 1,784,912 / -52,297 / -30,305 / -30,305 |
| L3M 2026-08..10 | 565,387 / -53,509 / -31,517 / -31,517 | 586,757 / -52,297 / -30,305 / -30,305 |
Open items unchanged from the earlier spec (live fills, F006 stop 150 live, Y03 off): the NY09 stop-entry questions apply only if the panel option is switched on; AS02 remains the weakest recent book (one stop in 42 months, L3M flat); F006 25/150 carries the 2025-26 gain (regime effect, round 6).
