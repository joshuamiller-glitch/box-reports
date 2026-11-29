# IRX_AS06_T20_ADDENDUM (IRX_, order 1708Z, 29 Nov 2026; research only): the AS06 / AS11 trigger (dlt_200 + ADX 10 cross through 25, WITH) at target 20 / stop 120 instead of 4 / 150

**Everything about the bar row, the exact ADX recipe, the continuous-vs-monthly rule, entry timing, vectors, warm-up and feed needs is in IRX_AS06_VECTORS.md and IRX_ASIA_WARMUP_RULE.md: only the bracket changes (target 20 pt, stop 120 pt, hold to the 02:00 ET bell).** Set name for IRJ: **TL3_DX_AS_IRL_A6_20_120_A** (the ladder set built from the CONTINUOUS events IRX_AS11; IRJ ladder IRL_A6). Labels: **EXACT-ENGINE** (2 lots, bare alone, 42 months, engine fee $2.36 per 2-lot trade, weekly DD on entry day; Nov 2025 absent). EARLIER = to 2025-09 for the pick-earlier test, LATER = after.

**Row the relay already has:** dlt_200 four-session row YES (IRX_AS06); only the bracket changes.

## Result (EXACT-ENGINE, 2 lots)
- 770 trades, net $119,213 ($2,908 per month), weekly max DD $13,508, worst week $10,169, worst day $8,567, **36 full stops (4.68 per 100)**, **137 bell-exit losses (-$155,443)**, largest loss -$4,817, 64% positive weeks. Exit mix: 2 RollFlat +0.2k, 36 Stop -170.4k, 541 Target +431.5k, 191 UWTime -142.1k.
- To 2025-06: 408 trades $62,772, weekly DD $9,093, 10 stops; from 2025-07: 362 trades $56,441, weekly DD $13,508, 26 stops. To 2025-09: $62,640 (DD $9,461); from 2025-10: $56,572 (DD $13,508).
- **The 4 pt version of the same trigger (IRX_AS11, 4/150) for comparison (EXACT-ENGINE):** 830 trades, $48.4k, weekly DD $9.5k, 4 stops: the 20 pt version earns 2.5x the money for 1.4x the weekly drawdown.
- **Pick-earlier / read-later:** in the IRJ ladder (targets 10-25 x stops 100-200) the cell 20/100 ranks first and 20/120 second on net/DD using months to 2025-09 only; read on the later months (from 2025-10) 20/120 gives $56,572 with weekly DD $13,508. The plateau (net $ / weekly DD $ by target x stop, whole 42 months):

```
net
S        100       120       150       200
T                                         
10   56485.0   55576.0   57301.0   64900.0
12   74076.0   75833.0   75027.0   84904.0
15   84150.0   91742.0   89316.0   98188.0
20  117736.0  119213.0  110937.0  122958.0
25   81196.0   70790.0   76373.0   93602.0

weekly DD
S       100      120      150      200
T                                     
10  -9609.0 -11716.0 -15709.0 -15612.0
12 -10124.0 -12311.0 -16605.0 -14151.0
15 -15918.0 -13586.0 -16180.0 -16847.0
20 -17978.0 -13508.0 -19457.0 -21400.0
25 -36109.0 -44640.0 -42994.0 -45100.0
```
- Months from 2025-07 (YY-MM net $): 25-07 +6630, 25-08 -2463, 25-09 -4299, 25-10 +8200, 25-12 +3992, 26-01 +6518, 26-02 +7236, 26-03 +6819, 26-04 +4024, 26-05 +3915, 26-06 +2282, 26-07 -165, 26-08 -3015, 26-09 +1489, 26-10 +15278.
- **Joint sleeve (EXACT-ENGINE, 2 lots each):** base = NY09 + NY06-D + AS02 + NP01 + F005 + F006 (AS11 4/150 removed): income $380,480, weekly DD $11,410, worst week $11,410, 75% positive weeks. + this book: income $499,693, weekly DD $8,329, worst week $5,840, 75% positive weeks. (+ AS11 4/150 instead: $428,847 / $11,337 / $9,691 / 77%.) Daily correlation with each sleeve book: {'NY_IRR_NY09': -0.02, 'NY_IRX_N6G2': -0.03, 'AS_IRX_AS02': -0.04, 'NP_IRX_NP01': 0.01, 'AS_IRX_F005': 0.03, 'AS_IRX_F006': 0.01}.
- **Clean pick:** the trigger comes from the wave (TICK-TAPE run-merged) top-100 at both cuts (rank 34 / 12 for the 4 pt market cell, see IRX_AS06_VECTORS.md); the 20/120 bracket was NOT chosen by a cut-restricted search here: it is the second-best cell of the ladder on months to 2025-09 (pick-earlier shown above). No shuffled-replicate chance charge for the wave pool.

## Last 10 exact-engine trades (engine set ends 2026-10-30)

```
sig_ET,entry_ET,side,entry_px,exit_ET,exit_px,exit_name,net_fee
2026-10-25 21:23:56,2026-10-25 21:23:57,-1,29104.125,2026-10-25 21:42:40,29084.25,Target,792.64
2026-10-25 21:56:21,2026-10-25 21:56:22,-1,29175.125,2026-10-25 21:58:38,29155.25,Target,792.64
2026-10-26 20:14:50,2026-10-26 20:14:51,1,29558.375,2026-10-26 20:18:08,29578.5,Target,802.64
2026-10-27 00:56:14,2026-10-27 00:56:15,-1,29411.875,2026-10-27 01:20:52,29392.0,Target,792.64
2026-10-27 18:18:01,2026-10-27 18:18:02,-1,29823.875,2026-10-27 20:32:11,29804.0,Target,792.64
2026-10-28 18:47:17,2026-10-28 18:47:18,-1,29646.625,2026-10-28 18:49:04,29626.75,Target,792.64
2026-10-28 21:42:48,2026-10-28 21:42:49,-1,29631.875,2026-10-28 21:46:09,29612.0,Target,792.64
2026-10-29 01:11:09,2026-10-29 01:11:10,1,29719.875,2026-10-29 01:12:03,29740.0,Target,802.64
2026-10-29 18:14:55,2026-10-29 18:14:56,-1,29129.375,2026-10-29 18:19:16,29109.5,Target,792.64
2026-10-30 00:23:50,2026-10-30 00:23:51,1,28995.625,2026-10-30 00:29:30,29015.75,Target,802.64
```
