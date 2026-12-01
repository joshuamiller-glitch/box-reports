# EX_RM: Asia pool and lineups on RUN-MERGED bars, and the fix that makes research bars = NinjaTrader bars (EX-RM, 2026-12-01; research only; tables first, caveats last)

LABELS (every number): tape estimator (code path of ko_eval / ko_sf: base signal -> filter mask -> tape walk -> trade accounting), 1 lot, fee $4.84/trade in, corrected scale tables (EX-SCALEFIX fix2), NQ, Asia session. Periods as KNOCKOUT: P0 2026-05-13..11-13, P1 2025-11-13..2026-05-12, P2 2025-05-13..11-12, P3 2024-11-13..2025-05-12, P4 2024-05-13..11-12; Q Aug-Oct 2023 and Jan-Mar 2025 are the two worst NQ quarters. The lineup tables (section 6) use the EX_LINEUP2 code, so their P0 runs to 2026-11-08, Nov 2025 is zeroed, and the live rows are the exact-engine rows of EX_BARE. ALL NUMBERS ARE IN-SAMPLE (cells were picked on this data). EXACT ENGINE: NOT RUN in this page (see caveat 1): the cell tables are tape-estimator 1-lot rows; the real-6-lot twins were not rebuilt on run-merged bars. Conventions: "T0" = the stored rule on MBO T records (closing record stays in its bar), "xT" = exact-split bars on T records, "xR" = exact-split bars on D8 run-merged prints (same price + same side, no time condition, never across session or contract; known time = _CANC stamp), "tmRa/tmRb" = epoch time bars from the merged stream placed at the first record's time (a) / at the run's known time (b). Code: code/ex_rm/ (split_build.py, price_build.py, tm_build.py, rm_eval.py, rm_lineup.py); rows and trade lists on server C under _exrm (not copied to box 1).

## 1. Answer first
* WHICH FIX WORKS: (A) exact-split bars. T-record build and run-merged build give the same bars bar for bar (0 of 1.13M vol_500, 220k vol_2600, 183k vsess_30, 304k vsess_50, 640k dlt_100, 1.50M dol_350 bars differ on all 44 months; section 2a); (B) NT8 raw ticks, T records and run-merged prints give identical open and close on 100% of 935 N=500 and 179 N=2600 bars in the 9-10 Nov export, while the old rule puts the three feeds' boundaries 56-138 contracts apart (median, N=500) and agrees on the close price for only 4-12% of bars (section 2b). Only the KNOWN time differs (merged stream: 20% of bars known later, median 0 s, p99 1-2 s). Tick-count rows have no such fix (RDO30 tick_300 out; NT8 raw records are 1.18x ours). Time rows are convention-light, not free (NT8 raw vs ours: 2% of bar opens/closes differ, 4% of volumes; merged-stream first-record bucketing: 5% of opens, 11% of volumes; section 2c).
* PER CELL (tape, 1 lot, T-record stored rule -> run-merged; P0..P4 net; section 3): CONVENTION-PROOF by the stated rule (signs unchanged, sum within 0.85-1.15, DD within 0.75-1.25, no period moved over 35%): RDO2 tm240, RDO4 tm30 (only if merged prints are bucketed at their FIRST record's time, or raw ticks are used; stamped at completion RDO4 P0 +38,440 -> +14,926), RDO6 wrenko_10 (P0 +40,262 -> +40,595; P4 +14,198 -> +14,213; Q Jan-Mar25 +10,250 -> +8,322), RDO18 vol_2600 (+14,080/+16,621/+13,041/+7,963/+12,992 -> +16,344/+15,134/+12,118/+7,884/+11,837; Q +209 / +2,014; DD P0 5,466 -> 4,096). NOT convention-proof: RDO5 tm15 (P4 +10,019 -> +6,420, Q Aug-Oct23 +4,565 -> +872), RDO9 renko_10 (P3 +217 -> -309), RDO12 dlt_100 (P0 +24,011 -> +16,910, P4 +3,475 -> +315, DD x2), RDO15 vol_500 (P0 +29,024 -> +3,297, DD 10.8k -> 21.8k), RDO16 time_s_5 and RDO21 time_m_7 (P3 +6,055 -> +1,890; Q25 +5,731 -> +2,106), RDO17 dol_350 (P3, P4, both quarters negative), RDO22 vsess_50 (P1 +24,640 -> +10,419), RDO25 vsess_30 (P0 +13,665 -> +9,297), RDO30 tick_300 (P2 +21,191 -> -5,925; out).
* RDO25 does not die on exact-split bars: 5 of 5 periods (+9,297 / +8,721 / +8,224 / +7,395 / +15,343), Q Aug-Oct23 +1,650, Q Jan-Mar25 -205 (also -55 on T records), identical on T records and merged prints. One line: under the old rule each crossing print's overshoot over the threshold is thrown away and differs by convention, so bar phase drifts by tens of contracts within a session (not a session-boundary effect), and the EX-PACKS -319 was also another vsess_30 row (407 trades, not the eval row's 315); the exact split restores it without refitting. Session boundary: checked, the pre-break run does not become the first Asia print in the D8 stored rows (17 of 17 sessions) or in the EX-RM builders.
* BUT THE EDGES ARE BOUNDARY-PHASE FRAGILE (section 4): moving the volume bar size 2% costs a period in every volume cell (RDO18 4/5 and 4/5, RDO22 3/5, RDO25 4/5 with P0 negative at both, RDO15 4/5), the epoch of a time row by 1 s costs one in RDO2 and RDO5 (RDO4 holds 5/5), brick +-3% leaves RDO6 at 5/5 with both quarters positive (RDO9 4/5 and 5/5). Only RDO6 wrenko_10 and RDO4 tm30 held every period under every perturbation tried. By your rule (a result that flips with a small boundary move should not sit in a lineup, whatever the builder) RDO15, RDO18, RDO22, RDO25, RDO12 and RDO5 are FRAGILE: they are in the lineups below because the order asks for them and RDO5 is the only fade left (RDO17 failed); treat them as unproven until the exact engine and a boundary-jitter check on the exact rows agree.
* LINEUPS on run-merged tape, 18 lots, both live rows (section 6; tape x lots, in-sample): best all-new = N=4 inverse-DD weights RDO2 tm240 x3, RDO5 tm15 x6, RDO22 vsess_50 x4, RDO25 vsess_30 x5: P0..P4 +427.7k / +328.4k / +164.7k / +164.9k / +235.1k, worst period +164.7k, worst week -38.3k, max DD 92.1k, ALL +1,478k. Real-size re-pick (pool = EX_LINEUP2 exact real-6 list, 8 cells left here): N=5 RDO4 tm30 x2, RDO5 tm15 x4, RDO18 vol_2600 x5, RDO22 vsess_50 x3, RDO25 vsess_30 x4: +355.4k / +303.4k / +175.0k / +157.0k / +291.1k, worst period +157.0k, worst week -39.5k, max DD 85.4k, ALL +1,423k. Live rows (exact): BARE worst period +181.0k, worst week -76.0k, max DD 116.1k, ALL +1,918k; AS BUILT +77.1k, -36.5k, 51.1k, +1,070k. So on run-merged bars the new lineups keep the lower DD and smaller worst week than BARE (92.1k / 85.4k vs 116.1k; -38.3k / -39.5k vs -76.0k), have a lower worst period (+164.7k / +157.0k vs +181.0k) and less income, and still carry more DD than AS BUILT (51.1k). The frozen real-size lineup (RDO4 x2, 5 x4, 6 x2, 18 x6, 25 x4) re-scored on the same tape: worst period +180.0k -> +153.9k, ALL +1,568k -> +1,475k, max DD 99.6k -> 92.0k. RDO18 x6 + RDO25 x4 (10 of its 18 lots) lose less than feared on the exact split (RDO18 P0..P4 sum 0.98 of old, RDO25 0.84) but are the fragile cells. A robust-core alternative (RDO4, RDO6 + fade RDO5; mixed 3 cells) is in section 6: concentrated, max DD 156k-187k at 18 lots, i.e. not a lineup.
* NOT DONE: EXACT ENGINE (finalists on exact-split rows; needs set builds, queued nothing), real 6-lot twins on run-merged bars, a walk-forward. No sets queued (task 3), Asia fit rows keep priority. Rebuild cost to make exact-split THE definition: rows ~25-60 min per session set, population re-run hours per session, approval requested before any re-run (section 7).

## 2. The fix: exact-split bars, T records = run-merged = NT8 raw ticks
### 2a. Identity T-record build vs run-merged build, exact-split rule, all 44 months 2023-04..2026-11 (fix2 scale; bar closes at exactly ceil(thr) contracts; crossing print split, remainder opens the next bar at the same price)
| row | bars xT | bars xR | bars differing in session / bar index / O / H / L / C / volume / delta | bars known later in xR | known-time lag xR - xT (median / p99 / max) |
|---|---|---|---|---|---|
| vol_500 | 1,130,044 | 1,130,044 | 0 | 20.9% | 0 / 0.98 s / 58.7 s |
| vol_2600 | 219,753 | 219,753 | 0 | 20.5% | 0 / 0.98 s / 49.5 s |
| vsess_30 | 183,474 | 183,474 | 0 | 19.5% | 0 / 2.38 s / 128 s |
| vsess_50 | 303,749 | 303,749 | 0 | 19.8% | 0 / 2.32 s / 59.7 s |
| dlt_100 (|cum delta|) | 639,558 | 639,558 | 0 | 24.0% | 0 / 0.44 s / 83.4 s |
| dol_350 (first contract reaching the dollar threshold) | 1,502,520 | 1,502,520 | 0 | 20.9% | 0 / 0.97 s / 48.2 s |
The only difference is WHEN the closing bar is known: the merged stream knows the closing run when the next run starts. A feed that delivers raw ticks closes the bar at the record that carries the Nth contract (xT timing).

### 2b. NT8 raw ticks (CQG export 2026-11-09 23:01Z .. 11-10 17:00Z; 436k raw records, 467,882 contracts; our T records same window 467,881 contracts) vs T records vs run-merged prints
| rule | N | bars | pair | boundary (cumulative volume at close) differs by, median / p90 contracts | bars with equal close price | bars with equal open price |
|---|---|---|---|---|---|---|
| EXACT SPLIT | 500 | 935 | T vs NT8 raw / T vs run-merged / NT8 raw vs run-merged | 0 / 0 (identical by construction) | 100% / 100% / 100% | 100% / 100% / 100% |
| EXACT SPLIT | 2600 | 179 | same three pairs | 0 / 0 | 100% / 100% / 100% | 100% / 100% / 100% |
| OLD RULE (closing print stays in the bar) | 500 | 933-934 | T vs NT8 raw | 56 / 135 | 8.4% | n/a |
| OLD RULE | 500 | 933 | T vs run-merged | 76 / 177 | 12.1% | n/a |
| OLD RULE | 500 | 934 | NT8 raw vs run-merged | 138 / 325 | 4.1% | n/a |
| OLD RULE | 2600 | 179 | T vs NT8 raw / T vs run-merged / NT8 raw vs run-merged | 1 / 21; 19 / 30; 23 / 51 | 50.8% / 22.9% / 22.3% | n/a |
Reading: under the old rule the overshoot of the crossing print is dropped, so the bar phase drifts by a convention-dependent amount at every bar (tens of contracts at N=500) and the bars of the three feeds are different bars after the first few; under the exact split the bars are the same bars. NT8 raw records carry the same contracts as our T records (467,882 vs 467,881) and the same prices, which is why raw ticks reproduce T-record split bars exactly (no tolerance needed). One caveat: the first minute of the file holds 29 more NT8 contracts than our store (23:00:00-23:01:00 Sunday open); the comparison starts at 23:01:00.

### 2c. Time bars are NOT bit-identical between feeds (epoch time rows from NT8 raw vs our T records, same window)
| bar | bars | O equal | H equal | L equal | C equal | volume equal |
|---|---|---|---|---|---|---|
| 15 s, NT8 raw vs T records | 4,311 | 97.8% | 99.6% | 99.7% | 97.9% | 95.7% |
| 15 s, run-merged (first-record time) vs T records | 4,310 | 94.7% | 99.4% | 99.4% | 100% | 89.3% |
| 30 s, NT8 raw vs T records | 2,158 | 98.0% | 99.7% | 99.7% | 98.2% | 96.0% |
| 30 s, run-merged vs T records | 2,158 | 94.6% | 99.4% | 99.5% | 100% | 89.3% |
| 240 s, NT8 raw vs T records | 270 | 98.5% | 100% | 100% | 98.5% | 96.7% |
| 240 s, run-merged vs T records | 270 | 94.1% | 99.6% | 100% | 100% | 86.7% |
Time rows differ because the feeds' timestamps differ by milliseconds around a bucket edge (2% of bars) and because a merged run that straddles an edge is booked whole in one bucket (5-13% of volumes). Time rows are convention-light, not convention-free.

## 3. Per-cell result, 14 cells (the exact-positive Asia pool of EX_RDO2 / EX_LINEUP2 is 14 cells: RDO 2, 4, 5, 6, 9, 12, 15, 16, 17, 18, 21, 22, 25, 30; the order text says 15, I find 14), tape, 1 lot
Net $ per period; Q = the two worst NQ quarters; DD = max drawdown, P0 window / P0..P4 window; trades = P0 / P0..P4. T-record control = stored rule. RUN-MERGED primary = exact-split xR for volume / session-volume / delta / dollar rows, merged-stream rows for price (xR = D8 merge, brick as stored), tmRa for the epoch time rows, tR (BM time bars on merged prints) for time_s_5 and time_m_7. Control for time_s_5 is the rebuilt T row (tT), because the stored time_s_5 row was built by another code version (P0 +35,761 vs +29,639) and that gap is not a convention effect.
| cell | convention | P0 | P1 | P2 | P3 | P4 | Q Aug-Oct23 | Q Jan-Mar25 | max DD P0 / P0..P4 window | trades P0 / P0..P4 |
|---|---|---|---|---|---|---|---|---|---|---|
| RDO2 tm240 | T-record control (T0) | +39203 | +27359 | +25774 | +4393 | +3137 | -2860 | -5785 | 9867 / 22760 | 253 | 952 |
| RDO2 tm240 | RUN-MERGED tmRa (primary) | +41003 | +28899 | +25824 | +4373 | +3172 | -2678 | -5810 | 9867 / 22785 | 251 | 950 |
| RDO2 tm240 | RUN-MERGED tmRb (alt) | +46879 | +28578 | +21439 | +3991 | +3942 | -2878 | -6097 | 6471 / 24172 | 256 | 950 |
| RDO4 tm30 | T-record control (T0) | +38440 | +35715 | +30299 | +4232 | +31240 | -3214 | +8579 | 11646 / 18818 | 280 | 1010 |
| RDO4 tm30 | RUN-MERGED tmRa (primary) | +38420 | +36877 | +30209 | +4257 | +31050 | -3174 | +8644 | 11651 / 18803 | 280 | 1009 |
| RDO4 tm30 | RUN-MERGED tmRb (alt) | +14926 | +41837 | +24921 | +20669 | +28128 | -2369 | +16773 | 24384 / 24384 | 284 | 1015 |
| RDO5 tm15 | T-record control (T0) | +29813 | +19148 | +17899 | +14117 | +10019 | +4565 | +9423 | 9639 / 10129 | 172 | 968 |
| RDO5 tm15 | RUN-MERGED tmRa (primary) | +28045 | +24837 | +13650 | +13262 | +6420 | +872 | +7293 | 9629 / 9629 | 168 | 975 |
| RDO5 tm15 | RUN-MERGED tmRb (alt) | +18375 | +21536 | +10042 | +6286 | +8862 | +2717 | +3175 | 15458 / 15458 | 169 | 998 |
| RDO6 wrenko_10 | T-record control (T0) | +40262 | +26792 | +24416 | +9643 | +14198 | +7710 | +10250 | 13166 / 19181 | 481 | 1442 |
| RDO6 wrenko_10 | RUN-MERGED xR (primary) | +40595 | +26358 | +22923 | +7745 | +14213 | +7665 | +8322 | 11163 / 19191 | 481 | 1443 |
| RDO9 renko_10 | T-record control (T0) | +14144 | +11614 | +9563 | +217 | +3062 | -2731 | +2027 | 4856 / 4856 | 323 | 1054 |
| RDO9 renko_10 | RUN-MERGED xR (primary) | +10149 | +11184 | +9170 | -309 | +2539 | -2736 | +2002 | 5638 / 5638 | 320 | 1051 |
| RDO12 dlt_100 | T-record control (T0) | +24011 | +36947 | +14419 | +2145 | +3475 | -955 | +9804 | 8709 / 9239 | 369 | 1249 |
| RDO12 dlt_100 | RUN-MERGED xR (primary) | +16910 | +19653 | +11394 | +1075 | +315 | -1554 | +8438 | 15953 / 18313 | 389 | 1328 |
| RDO15 vol_500 | T-record control (T0) | +29024 | +20641 | +27774 | +17925 | +2521 | +845 | +5622 | 10791 / 10791 | 246 | 868 |
| RDO15 vol_500 | RUN-MERGED xR (primary) | +3297 | +34414 | +17346 | +18000 | +3780 | +1587 | +6281 | 21832 / 21832 | 264 | 880 |
| RDO16 time_s_5 | T-record control (tT) | +29639 | +31344 | +25934 | +6485 | +22384 | -6813 | +6003 | 17829 / 17829 | 386 | 1363 |
| RDO16 time_s_5 | stored row (builder differs) | +35761 | +29099 | +23964 | +4130 | +19989 | -6813 | +3608 | 13301 / 17562 | 385 | 1362 |
| RDO16 time_s_5 | RUN-MERGED tR (primary) | +26955 | +31485 | +23147 | +11360 | +29510 | -5137 | +9151 | 18101 / 18101 | 391 | 1388 |
| RDO17 dol_350 | T-record control (T0) | +13587 | +11386 | +9634 | -544 | +490 | +211 | +419 | 5138 / 5852 | 243 | 933 |
| RDO17 dol_350 | RUN-MERGED xR (primary) | +2590 | +14755 | +5361 | -1208 | -4104 | -1294 | -2898 | 10017 / 10990 | 262 | 958 |
| RDO18 vol_2600 | T-record control (T0) | +14080 | +16621 | +13041 | +7963 | +12992 | +428 | +2361 | 5466 / 5466 | 320 | 1130 |
| RDO18 vol_2600 | RUN-MERGED xR (primary) | +16344 | +15134 | +12118 | +7884 | +11837 | +209 | +2014 | 4096 / 5082 | 323 | 1139 |
| RDO21 time_m_7 | T-record control (T0) | +28347 | +28542 | +26298 | +6055 | +7532 | -2273 | +5731 | 11303 / 11303 | 209 | 889 |
| RDO21 time_m_7 | RUN-MERGED tR (primary) | +28347 | +28847 | +26346 | +1890 | +5160 | -2916 | +2106 | 11303 / 11303 | 209 | 891 |
| RDO22 vsess_50 | T-record control (T0) | +29973 | +24640 | +18789 | +7709 | +27402 | -795 | +938 | 12054 / 12054 | 366 | 1372 |
| RDO22 vsess_50 | RUN-MERGED xR (primary) | +26583 | +10419 | +11418 | +8808 | +27577 | +1073 | +1013 | 8872 / 12652 | 358 | 1346 |
| RDO25 vsess_30 | T-record control (T0) | +13665 | +9440 | +10114 | +12000 | +13221 | +3131 | -55 | 5669 / 9969 | 315 | 1422 |
| RDO25 vsess_30 | RUN-MERGED xR (primary) | +9297 | +8721 | +8224 | +7395 | +15343 | +1650 | -205 | 8605 / 10118 | 318 | 1422 |
| RDO30 tick_300 | T-record control (T0) | +31317 | +29137 | +21191 | +12378 | +18347 | +4967 | -1904 | 13836 / 21196 | 686 | 1998 |
| RDO30 tick_300 | RUN-MERGED xR (primary) | +57731 | +14783 | -5925 | +4422 | +2791 | +6575 | +1490 | 8033 / 27335 | 609 | 1842 |

### 3b. Which cells are convention-proof (tape; rule: all seven period/quarter signs unchanged, sum P0..P4 within 0.85-1.15, DD(P0..P4) within 0.75-1.25, no single period moved by more than 35%)
| cell | row type | convention-proof (tape, rule below)? | evidence |
|---|---|---|---|
| RDO2 tm240 | time (epoch, NT8 close-on-next-print) | YES | signs same; sum P0-P4 RM/T 1.03; worst single-period change 6%; DD(P0-P4) RM/T 1.00 |
| RDO4 tm30 | time | YES | signs same; sum P0-P4 RM/T 1.01; worst single-period change 3%; DD(P0-P4) RM/T 1.00 |
| RDO5 tm15 | time | NO | signs same; sum P0-P4 RM/T 0.95; worst single-period change 36%; DD(P0-P4) RM/T 0.95 |
| RDO6 wrenko_10 | price (wicked Renko) | YES | signs same; sum P0-P4 RM/T 0.97; worst single-period change 20%; DD(P0-P4) RM/T 1.00 |
| RDO9 renko_10 | price (Renko) | NO | signs CHANGED; sum P0-P4 RM/T 0.85; worst single-period change 242%; DD(P0-P4) RM/T 1.16 |
| RDO12 dlt_100 | delta-clock | NO | signs same; sum P0-P4 RM/T 0.61; worst single-period change 91%; DD(P0-P4) RM/T 1.98 |
| RDO15 vol_500 | volume-clock | NO | signs same; sum P0-P4 RM/T 0.78; worst single-period change 89%; DD(P0-P4) RM/T 2.02 |
| RDO16 time_s_5 | time (5 s) | NO | signs same; sum P0-P4 RM/T 1.06; worst single-period change 75%; DD(P0-P4) RM/T 1.02 |
| RDO17 dol_350 | dollar-clock | NO | signs CHANGED; sum P0-P4 RM/T 0.50; worst single-period change 938%; DD(P0-P4) RM/T 1.88 |
| RDO18 vol_2600 | volume-clock | YES | signs same; sum P0-P4 RM/T 0.98; worst single-period change 16%; DD(P0-P4) RM/T 0.93 |
| RDO21 time_m_7 | time (7 m) | NO | signs same; sum P0-P4 RM/T 0.94; worst single-period change 69%; DD(P0-P4) RM/T 1.00 |
| RDO22 vsess_50 | session-volume-clock | NO | signs CHANGED; sum P0-P4 RM/T 0.78; worst single-period change 58%; DD(P0-P4) RM/T 1.05 |
| RDO25 vsess_30 | session-volume-clock | NO | signs same; sum P0-P4 RM/T 0.84; worst single-period change 38%; DD(P0-P4) RM/T 1.01 |
| RDO30 tick_300 | tick-count | NO | signs CHANGED; sum P0-P4 RM/T 0.66; worst single-period change 128%; DD(P0-P4) RM/T 1.29 |

The test above compares the new run-merged row with the OLD stored rule. For the exact-split rows the convention question is answered by section 2 (xT = xR bar for bar, tape results within 0.1-0.5% except where a period net is near zero: RDO12 P3 -1,637 xT / +1,075 xR). What that test shows is that the OLD rule's P0 numbers (RDO15 +29,024, RDO12 +24,011) were boundary phase, not edge.

## 4. Fragility: does the edge survive a small move of the bar boundary (1 lot, tape, run-merged rows)
A bar-size move of 2% (volume rows) moves most boundaries by many prints; +-1 s moves the epoch of a time row (a feed-clock offset); +-3% on the brick moves renko closes. This is the practical test of "boundary moves by one print": a cell whose result changes sign or loses most of its net under it is FRAGILE.
Volume rows: the perturbed rows are exact-split on T records (xT, N x 0.98 / 1.02, same code), the 'as built' row is xR (xT and xR agree to within 0.5%). Time rows: T records with the epoch shifted by +-1 s (the as-built row shown is tmRa, merged stream; the T-record epoch-as-built control is in section 3). Price rows: merged prints, brick x 0.97 / 1.03.
| cell | boundary perturbation | P0 | P1 | P2 | P3 | P4 | periods + | Q Aug-Oct23 | Q Jan-Mar25 | max DD P0..P4 window | net P0..P4 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| RDO15 vol_500 | run-merged exact-split, N as built | +3297 | +34414 | +17346 | +18000 | +3780 | 5 / 5 | +1587 | +6281 | 21832 | +76837 |
| RDO15 vol_500 | N x 0.98 | +12419 | +13466 | +28359 | +4478 | -4859 | 4 / 5 | -164 | -1962 | 18130 | +53862 |
| RDO15 vol_500 | N x 1.02 | +25686 | +22734 | +10421 | +15074 | +4445 | 5 / 5 | +2668 | +6883 | 11906 | +78361 |
| RDO18 vol_2600 | run-merged exact-split, N as built | +16344 | +15134 | +12118 | +7884 | +11837 | 5 / 5 | +209 | +2014 | 5082 | +63316 |
| RDO18 vol_2600 | N x 0.98 | +2423 | +3114 | +7410 | -2278 | +7700 | 4 / 5 | -2775 | -3741 | 10660 | +18369 |
| RDO18 vol_2600 | N x 1.02 | +11841 | -1879 | +10988 | +1138 | +5186 | 4 / 5 | +3267 | -369 | 11472 | +27275 |
| RDO22 vsess_50 | run-merged exact-split, N as built | +26583 | +10419 | +11418 | +8808 | +27577 | 5 / 5 | +1073 | +1013 | 12652 | +84805 |
| RDO22 vsess_50 | N x 0.98 | +4402 | -15455 | +3706 | -3202 | +16577 | 3 / 5 | -5312 | -10808 | 32883 | +6027 |
| RDO22 vsess_50 | N x 1.02 | +25033 | +4270 | +6636 | +11391 | +7987 | 5 / 5 | -2788 | -10135 | 16769 | +55317 |
| RDO25 vsess_30 | run-merged exact-split, N as built | +9297 | +8721 | +8224 | +7395 | +15343 | 5 / 5 | +1650 | -205 | 10118 | +48980 |
| RDO25 vsess_30 | N x 0.98 | -2580 | +8596 | +2579 | +2591 | +11050 | 4 / 5 | +10123 | -448 | 16876 | +22236 |
| RDO25 vsess_30 | N x 1.02 | -4428 | +15874 | +3829 | +6937 | +14189 | 4 / 5 | +13764 | +5825 | 14426 | +36400 |
| RDO5 tm15 | run-merged, first-record time | +28045 | +24837 | +13650 | +13262 | +6420 | 5 / 5 | +872 | +7293 | 9629 | +86214 |
| RDO5 tm15 | T records, epoch +1 s | +22002 | +23809 | +19813 | +12688 | +20715 | 5 / 5 | -289 | +11183 | 8486 | +99027 |
| RDO5 tm15 | T records, epoch -1 s | +8486 | +22507 | +11743 | -2985 | +8517 | 4 / 5 | -2587 | -1684 | 17870 | +48270 |
| RDO4 tm30 | run-merged, first-record time | +38420 | +36877 | +30209 | +4257 | +31050 | 5 / 5 | -3174 | +8644 | 18803 | +140812 |
| RDO4 tm30 | T records, epoch +1 s | +26425 | +41897 | +27739 | +6574 | +28714 | 5 / 5 | -2729 | +10569 | 19101 | +131350 |
| RDO4 tm30 | T records, epoch -1 s | +19208 | +31555 | +20224 | +4960 | +23082 | 5 / 5 | -1454 | +5064 | 18876 | +99031 |
| RDO2 tm240 | run-merged, first-record time | +41003 | +28899 | +25824 | +4373 | +3172 | 5 / 5 | -2678 | -5810 | 22785 | +103271 |
| RDO2 tm240 | T records, epoch +1 s | +43839 | +17330 | +24716 | +512 | +1195 | 5 / 5 | -4435 | -2990 | 21436 | +87591 |
| RDO2 tm240 | T records, epoch -1 s | +36712 | +13667 | +5201 | -985 | +10076 | 4 / 5 | -3898 | -2895 | 17480 | +64670 |
| RDO6 wrenko_10 | run-merged, brick as built | +40595 | +26358 | +22923 | +7745 | +14213 | 5 / 5 | +7665 | +8322 | 19191 | +111834 |
| RDO6 wrenko_10 | brick x 0.97 | +36350 | +25929 | +17112 | +8423 | +18619 | 5 / 5 | +5606 | +15388 | 20446 | +106432 |
| RDO6 wrenko_10 | brick x 1.03 | +37774 | +31365 | +20753 | +6743 | +11789 | 5 / 5 | +6403 | +3663 | 20428 | +108424 |
| RDO9 renko_10 | run-merged, brick as built | +10149 | +11184 | +9170 | -309 | +2539 | 4 / 5 | -2736 | +2002 | 5638 | +32734 |
| RDO9 renko_10 | brick x 0.97 | +8044 | +15442 | +10843 | -1525 | +855 | 4 / 5 | -2501 | +846 | 7540 | +33660 |
| RDO9 renko_10 | brick x 1.03 | +8647 | +8101 | +7305 | +659 | +724 | 5 / 5 | -3221 | -608 | 6888 | +25435 |

## 5. The session-boundary rule (relay point) and the one-line RDO25 answer
* Session boundary: the stored D8 rows (_d8spec/bars_c/tick_300, 17 Asia sessions checked 2026-06, 09, 10): the open of Asia bar 0 equals the price of the first record at/after 18:00:00 ET on 17 of 17 dates (the pre-break run has another price in all 17: e.g. 121,980 vs 121,812 ticks), so the last merged run before the 17:00 ET break is NOT the first Asia print there; bar 0's t0 is 8-170 ms after 18:00:00.000 (the first record at 18:00:00.000 has side 0 and merges/skips: flagged, not explained). My builders (ko_conv_build and code/ex_rm) key a print by the session of its first record (key = trading date x 10 + session code) and never merge across keys, so the pre-break run stays in code 5 (16:00-18:00) and cannot enter Asia: the check passes for the D8 stored rows and for the EX-RM builds.
* RDO25 in one line: under the old rule each crossing print overshoots the threshold by a convention-dependent amount and the overshoot is thrown away, so bar phase drifts by tens of contracts per session between T records and merged prints (section 2b), which moves the entries of a 20-pt target / 60-pt stop vote book; the EX-PACKS -319 was also a different vsess_30 row (407 trades) from the eval row (315 trades, +13,665). A rule NT8 can run that restores it honestly (not a refit) is the exact split: RDO25 keeps 5 of 5 periods (P0 +9,297, P1 +8,721, P2 +8,224, P3 +7,395, P4 +15,343; Q Aug-Oct 23 +1,650, Q Jan-Mar 25 -205) on T records and on merged prints alike. It is still boundary-fragile (section 4: bar size +-2% gives P0 -2,580 / -4,428), so being restored does not make it lineup-grade.

## 6. Re-picked lineups on run-merged bars (consistency rule of EX_LINEUP2: all five periods positive, then mean rank of worst period / worst week / max DD, income second; whole contracts, 18 lots, equal or inverse-DD weights; a fade cell required; every lineup carries both live rows, BARE and AS BUILT, exact engine, EX_BARE)
BASIS: tape estimator 1-lot x lots on the run-merged rows of section 3 (EXACT ENGINE NOT RUN; real 6-lot twins not rebuilt on run-merged bars: the 'real-size' pool below is the EX_LINEUP2 exact real-6 list on T-record bars, intersected with the cells that stay 5/5 here, scored 1-lot scaled). Fade cell: RDO5 tm15 (INV); RDO17 dol_350 (the other fade) fails on run-merged rows (P3 -1,208, P4 -4,104, Q23 -1,294, Q25 -2,898) and is out.
POOL on run-merged tape series (positive in all five periods at 1 lot, floor >= 1 trade per session as EX_LINEUP2): [2, 4, 5, 6, 12, 16, 18, 21, 22, 25] (dropped from the 14: [9, 15, 17, 30]). Pool on the T-record tape control for the same code: [2, 4, 5, 6, 9, 12, 15, 16, 18, 21, 22, 25, 30]. Real-size pool (EX_LINEUP2 real-6 exact list 4,5,6,15,16,18,21,22,25,30, intersected): [4, 5, 6, 16, 18, 21, 22, 25].

#### Best lineup per set, 18 lots, basis: RUN-MERGED tape x lots (1-lot scaled), pool = all RM-positive cells
| lineup (lots) | P0 | P1 | P2 | P3 | P4 | worst period | periods + | worst week | ALL net | ALL max DD | Q Aug-Oct 23 | R/DD | Q Jan-Mar 25 | L3M net | L6M net / DD |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| N=3 eq: RDO5 tm15 x6; RDO22 vsess_50 x6; RDO25 vsess_30 x6 [best of 36 passing / 36] | +366.8k | +266.2k | +150.2k | +176.8k | +296.0k | +150.2k | 5 | -43.0k | +1401.6k | 106.2k | +21.6k | 13.2 | +48.6k | +137.1k | +385.3k / 77.8k |
| N=3 invdd: RDO4 tm30 x3; RDO5 tm15 x7; RDO18 vol_2600 x8 [best of 36 passing / 36] | +405.9k | +382.6k | +185.7k | +168.7k | +232.8k | +168.7k | 5 | -53.9k | +1536.6k | 96.0k | -1.8k | 16.0 | +93.1k | +118.1k | +400.3k / 68.3k |
| N=4 eq: RDO2 tm240 x5; RDO5 tm15 x5; RDO22 vsess_50 x4; RDO25 vsess_30 x4 [best of 84 passing / 84] | +465.5k | +354.6k | +181.4k | +153.0k | +219.6k | +153.0k | 5 | -41.7k | +1525.6k | 92.7k | +1.9k | 16.5 | +10.6k | +183.5k | +469.8k / 70.0k |
| N=4 invdd: RDO2 tm240 x3; RDO5 tm15 x6; RDO22 vsess_50 x4; RDO25 vsess_30 x5 [best of 84 passing / 84] | +427.7k | +328.4k | +164.7k | +164.9k | +235.1k | +164.7k | 5 | -38.3k | +1478.1k | 92.1k | +9.7k | 16.1 | +29.4k | +173.6k | +433.4k / 72.9k |
| N=5 eq: RDO2 tm240 x4; RDO5 tm15 x4; RDO18 vol_2600 x4; RDO22 vsess_50 x3; RDO25 vsess_30 x3 [best of 126 passing / 126] | +417.9k | +330.8k | +167.3k | +150.7k | +214.5k | +150.7k | 5 | -35.4k | +1392.2k | 92.1k | +1.8k | 15.1 | +16.4k | +153.0k | +419.4k / 56.1k |
| N=5 invdd: RDO4 tm30 x2; RDO5 tm15 x4; RDO18 vol_2600 x5; RDO22 vsess_50 x3; RDO25 vsess_30 x4 [best of 126 passing / 126] | +355.4k | +303.4k | +175.0k | +157.0k | +291.1k | +157.0k | 5 | -39.5k | +1422.9k | 85.4k | +8.0k | 16.7 | +58.7k | +126.1k | +370.6k / 54.4k |
| N=6 eq: RDO2 tm240 x3; RDO5 tm15 x3; RDO6 wrenko_10 x3; RDO18 vol_2600 x3; RDO22 vsess_50 x3; RDO25 vsess_30 x3 [best of 126 passing / 126] | +461.3k | +337.6k | +190.4k | +148.4k | +235.7k | +148.4k | 5 | -52.0k | +1521.9k | 101.0k | +26.4k | 15.1 | +37.9k | +177.2k | +456.3k / 52.5k |
| N=6 invdd: RDO2 tm240 x1; RDO5 tm15 x4; RDO6 wrenko_10 x2; RDO18 vol_2600 x5; RDO22 vsess_50 x3; RDO25 vsess_30 x3 [best of 126 passing / 126] | +397.8k | +302.0k | +163.9k | +160.9k | +245.2k | +160.9k | 5 | -44.1k | +1392.1k | 84.3k | +25.3k | 16.5 | +52.5k | +140.5k | +395.8k / 40.4k |
| LIVE TRIO BARE (6+6+6 lots, exact, EX_BARE) | +837.4k | +293.4k | +181.0k | +184.7k | +194.9k | +181.0k | 5 | -76.0k | +1918.3k | 116.1k | +27.2k | 16.5 | -59.9k | +201.3k | +858.5k / 108.0k |
| LIVE TRIO AS BUILT (exact, EX_BARE) | +455.0k | +166.4k | +131.1k | +79.0k | +77.1k | +77.1k | 5 | -36.5k | +1070.3k | 51.1k | +41.7k | 20.9 | -8.5k | +82.4k | +443.4k / 31.3k |

#### Runners-up, basis: RUN-MERGED tape x lots (1-lot scaled), pool = all RM-positive cells
| lineup (lots) | P0 | P1 | P2 | P3 | P4 | worst period | periods + | worst week | ALL net | ALL max DD | Q Aug-Oct 23 | R/DD | Q Jan-Mar 25 | L3M net | L6M net / DD |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| N=3 eq #2: RDO5 tm15 x6; RDO18 vol_2600 x6; RDO22 vsess_50 x6 | +381.1k | +282.6k | +156.3k | +179.7k | +275.0k | +156.3k | 5 | -51.0k | +1353.9k | 117.4k | +12.9k | 11.5 | +61.9k | +67.2k | +390.7k / 95.6k |
| N=3 eq #3: RDO5 tm15 x6; RDO18 vol_2600 x6; RDO21 time_m_7 x6 | +436.5k | +392.0k | +218.4k | +138.2k | +140.5k | +138.2k | 5 | -44.8k | +1404.9k | 106.8k | -11.0k | 13.2 | +68.5k | +182.6k | +436.3k / 73.2k |
| N=3 invdd #2: RDO2 tm240 x3; RDO5 tm15 x7; RDO18 vol_2600 x8 | +419.6k | +366.5k | +147.8k | +169.0k | +149.2k | +147.8k | 5 | -43.9k | +1353.6k | 100.8k | -0.3k | 13.4 | +49.7k | +132.9k | +398.5k / 63.7k |
| N=3 invdd #3: RDO5 tm15 x6; RDO6 wrenko_10 x4; RDO18 vol_2600 x8 | +440.2k | +350.0k | +164.9k | +173.6k | +190.1k | +164.9k | 5 | -69.5k | +1458.6k | 94.3k | +37.6k | 15.5 | +93.2k | +143.7k | +411.4k / 65.2k |
| N=4 eq #2: RDO4 tm30 x5; RDO5 tm15 x5; RDO18 vol_2600 x4; RDO22 vsess_50 x4 | +452.2k | +392.4k | +248.7k | +154.4k | +345.0k | +154.4k | 5 | -60.3k | +1798.9k | 95.8k | -6.4k | 18.8 | +91.8k | +112.2k | +476.4k / 82.4k |
| N=4 eq #3: RDO5 tm15 x5; RDO18 vol_2600 x5; RDO21 time_m_7 x4; RDO25 vsess_30 x4 | +375.1k | +339.0k | +181.2k | +142.9k | +173.3k | +142.9k | 5 | -39.3k | +1311.6k | 98.6k | +0.3k | 13.3 | +54.1k | +188.8k | +377.5k / 54.2k |
| N=4 invdd #2: RDO4 tm30 x2; RDO5 tm15 x5; RDO18 vol_2600 x6; RDO25 vsess_30 x5 | +341.9k | +322.0k | +157.7k | +159.1k | +241.9k | +157.7k | 5 | -46.1k | +1378.2k | 82.3k | +7.5k | 16.7 | +64.8k | +152.7k | +343.6k / 45.6k |
| N=4 invdd #3: RDO5 tm15 x5; RDO6 wrenko_10 x3; RDO18 vol_2600 x6; RDO22 vsess_50 x4 | +432.1k | +313.4k | +176.1k | +172.1k | +256.1k | +172.1k | 5 | -52.9k | +1469.0k | 99.4k | +32.9k | 14.8 | +77.6k | +111.0k | +425.7k / 56.6k |
| N=5 eq #2: RDO4 tm30 x4; RDO5 tm15 x4; RDO18 vol_2600 x4; RDO22 vsess_50 x3; RDO25 vsess_30 x3 | +399.6k | +352.3k | +217.9k | +150.2k | +326.0k | +150.2k | 5 | -53.8k | +1636.2k | 88.6k | -0.2k | 18.5 | +74.2k | +133.2k | +421.8k / 62.2k |
| N=5 eq #3: RDO5 tm15 x4; RDO6 wrenko_10 x4; RDO18 vol_2600 x4; RDO22 vsess_50 x3; RDO25 vsess_30 x3 | +428.6k | +308.5k | +177.1k | +164.2k | +258.6k | +164.2k | 5 | -64.8k | +1491.3k | 104.0k | +43.1k | 14.3 | +72.9k | +156.6k | +421.2k / 54.3k |
| N=5 invdd #2: RDO5 tm15 x4; RDO6 wrenko_10 x2; RDO18 vol_2600 x5; RDO22 vsess_50 x3; RDO25 vsess_30 x4 | +369.9k | +281.5k | +154.6k | +164.0k | +257.4k | +154.6k | 5 | -45.0k | +1350.5k | 83.7k | +29.7k | 16.1 | +58.1k | +137.8k | +370.3k / 39.3k |
| N=5 invdd #3: RDO2 tm240 x2; RDO5 tm15 x4; RDO18 vol_2600 x5; RDO22 vsess_50 x3; RDO25 vsess_30 x4 | +364.6k | +292.7k | +149.7k | +157.2k | +235.3k | +149.7k | 5 | -33.2k | +1300.9k | 93.0k | +9.0k | 14.0 | +29.8k | +136.0k | +369.4k / 51.4k |
| N=6 eq #2: RDO2 tm240 x3; RDO4 tm30 x3; RDO5 tm15 x3; RDO18 vol_2600 x3; RDO22 vsess_50 x3; RDO25 vsess_30 x3 | +439.6k | +370.4k | +221.0k | +137.9k | +286.2k | +137.9k | 5 | -43.8k | +1630.6k | 95.7k | -6.1k | 17.0 | +38.8k | +159.7k | +456.7k / 57.5k |
| N=6 eq #3: RDO4 tm30 x3; RDO5 tm15 x3; RDO18 vol_2600 x3; RDO21 time_m_7 x3; RDO22 vsess_50 x3; RDO25 vsess_30 x3 | +417.6k | +362.6k | +244.3k | +130.5k | +292.2k | +130.5k | 5 | -47.2k | +1603.8k | 83.6k | -6.9k | 19.2 | +62.6k | +166.6k | +445.5k / 54.8k |
| N=6 invdd #2: RDO2 tm240 x1; RDO4 tm30 x2; RDO5 tm15 x4; RDO18 vol_2600 x5; RDO22 vsess_50 x3; RDO25 vsess_30 x3 | +383.3k | +323.9k | +184.3k | +154.0k | +278.9k | +154.0k | 5 | -38.6k | +1464.6k | 86.5k | +3.7k | 16.9 | +53.1k | +128.8k | +396.0k / 57.4k |
| N=6 invdd #3: RDO5 tm15 x4; RDO6 wrenko_10 x2; RDO12 dlt_100 x2; RDO18 vol_2600 x4; RDO22 vsess_50 x3; RDO25 vsess_30 x3 | +380.8k | +297.8k | +149.8k | +150.8k | +230.8k | +149.8k | 5 | -48.2k | +1337.3k | 83.9k | +24.7k | 15.9 | +73.2k | +140.2k | +379.2k / 47.9k |

#### MIXED keeping AS-PNF (12 lots of cells replace AS-NR7 and AS-RSI), basis: RUN-MERGED tape x lots (1-lot scaled), pool = all RM-positive cells
| lineup (lots) | P0 | P1 | P2 | P3 | P4 | worst period | periods + | worst week | ALL net | ALL max DD | Q Aug-Oct 23 | R/DD | Q Jan-Mar 25 | L3M net | L6M net / DD |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| MIXED PNF AS BUILT + N=2 eq 12 lots: RDO5 tm15 x6; RDO18 vol_2600 x6 [9 pass] | +377.8k | +382.6k | +174.2k | +131.5k | +143.7k | +131.5k | 5 | -41.8k | +1330.2k | 81.2k | +25.3k | 16.4 | +38.5k | +102.6k | +348.6k / 58.8k |
| MIXED PNF AS BUILT + N=2 invdd 12 lots: RDO5 tm15 x5; RDO18 vol_2600 x7 [9 pass] | +362.3k | +370.6k | +173.2k | +126.1k | +149.1k | +126.1k | 5 | -42.3k | +1286.4k | 83.7k | +24.7k | 15.4 | +33.2k | +95.4k | +335.0k / 51.3k |
| MIXED PNF AS BUILT + N=3 eq 12 lots: RDO5 tm15 x4; RDO18 vol_2600 x4; RDO25 vsess_30 x4 [36 pass] | +337.1k | +347.8k | +168.1k | +118.7k | +168.5k | +118.7k | 5 | -36.8k | +1274.4k | 84.0k | +29.8k | 15.2 | +19.1k | +134.9k | +317.9k / 44.0k |
| MIXED PNF AS BUILT + N=3 invdd 12 lots: RDO4 tm30 x2; RDO5 tm15 x4; RDO18 vol_2600 x6 [36 pass] | +388.5k | +404.9k | +214.1k | +113.4k | +192.9k | +113.4k | 5 | -37.3k | +1463.9k | 75.7k | +17.3k | 19.3 | +41.2k | +107.0k | +371.8k / 46.0k |
| MIXED PNF AS BUILT + N=4 eq 12 lots: RDO5 tm15 x3; RDO18 vol_2600 x3; RDO22 vsess_50 x3; RDO25 vsess_30 x3 [84 pass] | +350.7k | +329.2k | +185.4k | +116.6k | +217.7k | +116.6k | 5 | -35.3k | +1319.1k | 82.5k | +30.3k | 16.0 | +13.0k | +108.3k | +344.9k / 42.6k |
| MIXED PNF AS BUILT + N=4 invdd 12 lots: RDO2 tm240 x1; RDO5 tm15 x4; RDO6 wrenko_10 x2; RDO18 vol_2600 x5 [84 pass] | +428.4k | +400.7k | +202.1k | +116.9k | +150.6k | +116.9k | 5 | -35.5k | +1441.0k | 76.6k | +36.0k | 18.8 | +32.8k | +133.1k | +396.1k / 56.0k |
| MIXED PNF BARE + N=2 eq 12 lots: RDO5 tm15 x6; RDO18 vol_2600 x6 [9 pass] | +468.6k | +391.0k | +164.5k | +202.1k | +193.0k | +164.5k | 5 | -43.4k | +1566.7k | 108.8k | +7.8k | 14.4 | +19.8k | +102.6k | +437.2k / 108.8k |
| MIXED PNF BARE + N=2 invdd 12 lots: RDO5 tm15 x5; RDO18 vol_2600 x7 [9 pass] | +453.1k | +379.1k | +163.5k | +196.7k | +198.4k | +163.5k | 5 | -42.3k | +1522.9k | 99.6k | +7.1k | 15.3 | +14.5k | +95.4k | +423.7k / 99.6k |
| MIXED PNF BARE + N=3 eq 12 lots: RDO5 tm15 x4; RDO18 vol_2600 x4; RDO22 vsess_50 x4 [36 pass] | +473.1k | +354.6k | +185.5k | +195.1k | +266.8k | +185.5k | 5 | -45.8k | +1607.7k | 106.9k | +9.9k | 15.0 | +5.2k | +77.9k | +463.0k / 103.4k |
| MIXED PNF BARE + N=3 invdd 12 lots: RDO4 tm30 x2; RDO5 tm15 x4; RDO18 vol_2600 x6 [36 pass] | +479.3k | +413.3k | +204.5k | +184.1k | +242.3k | +184.1k | 5 | -44.9k | +1700.4k | 98.3k | -0.3k | 17.3 | +22.5k | +107.0k | +460.4k / 98.3k |
| MIXED PNF BARE + N=4 eq 12 lots: RDO2 tm240 x3; RDO5 tm15 x3; RDO18 vol_2600 x3; RDO25 vsess_30 x3 [84 pass] | +491.1k | +400.2k | +183.5k | +174.0k | +193.8k | +174.0k | 5 | -48.2k | +1608.0k | 94.1k | +1.4k | 17.1 | -26.2k | +159.1k | +467.5k / 83.8k |
| MIXED PNF BARE + N=4 invdd 12 lots: RDO2 tm240 x1; RDO5 tm15 x4; RDO18 vol_2600 x4; RDO22 vsess_50 x3 [84 pass] | +489.7k | +375.5k | +188.1k | +190.6k | +242.4k | +188.1k | 5 | -47.4k | +1625.2k | 103.2k | +6.1k | 15.7 | -1.6k | +94.8k | +474.3k / 100.8k |
| LIVE TRIO BARE | +837.4k | +293.4k | +181.0k | +184.7k | +194.9k | +181.0k | 5 | -76.0k | +1918.3k | 116.1k | +27.2k | 16.5 | -59.9k | +201.3k | +858.5k / 108.0k |
| LIVE TRIO AS BUILT | +455.0k | +166.4k | +131.1k | +79.0k | +77.1k | +77.1k | 5 | -36.5k | +1070.3k | 51.1k | +41.7k | 20.9 | -8.5k | +82.4k | +443.4k / 31.3k |

#### Best lineup per set, 18 lots, basis: RUN-MERGED tape x lots, real-size pool (10 cells), scaled from 1-lot tape
| lineup (lots) | P0 | P1 | P2 | P3 | P4 | worst period | periods + | worst week | ALL net | ALL max DD | Q Aug-Oct 23 | R/DD | Q Jan-Mar 25 | L3M net | L6M net / DD |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| N=3 eq: RDO5 tm15 x6; RDO22 vsess_50 x6; RDO25 vsess_30 x6 [best of 21 passing / 21] | +366.8k | +266.2k | +150.2k | +176.8k | +296.0k | +150.2k | 5 | -43.0k | +1401.6k | 106.2k | +21.6k | 13.2 | +48.6k | +137.1k | +385.3k / 77.8k |
| N=3 invdd: RDO4 tm30 x3; RDO5 tm15 x7; RDO18 vol_2600 x8 [best of 21 passing / 21] | +405.9k | +382.6k | +185.7k | +168.7k | +232.8k | +168.7k | 5 | -53.9k | +1536.6k | 96.0k | -1.8k | 16.0 | +93.1k | +118.1k | +400.3k / 68.3k |
| N=4 eq: RDO4 tm30 x5; RDO5 tm15 x5; RDO18 vol_2600 x4; RDO22 vsess_50 x4 [best of 35 passing / 35] | +452.2k | +392.4k | +248.7k | +154.4k | +345.0k | +154.4k | 5 | -60.3k | +1798.9k | 95.8k | -6.4k | 18.8 | +91.8k | +112.2k | +476.4k / 82.4k |
| N=4 invdd: RDO5 tm15 x5; RDO6 wrenko_10 x3; RDO18 vol_2600 x6; RDO22 vsess_50 x4 [best of 35 passing / 35] | +432.1k | +313.4k | +176.1k | +172.1k | +256.1k | +172.1k | 5 | -52.9k | +1469.0k | 99.4k | +32.9k | 14.8 | +77.6k | +111.0k | +425.7k / 56.6k |
| N=5 eq: RDO5 tm15 x4; RDO6 wrenko_10 x4; RDO18 vol_2600 x4; RDO22 vsess_50 x3; RDO25 vsess_30 x3 [best of 35 passing / 35] | +428.6k | +308.5k | +177.1k | +164.2k | +258.6k | +164.2k | 5 | -64.8k | +1491.3k | 104.0k | +43.1k | 14.3 | +72.9k | +156.6k | +421.2k / 54.3k |
| N=5 invdd: RDO4 tm30 x2; RDO5 tm15 x4; RDO18 vol_2600 x5; RDO22 vsess_50 x3; RDO25 vsess_30 x4 [best of 35 passing / 35] | +355.4k | +303.4k | +175.0k | +157.0k | +291.1k | +157.0k | 5 | -39.5k | +1422.9k | 85.4k | +8.0k | 16.7 | +58.7k | +126.1k | +370.6k / 54.4k |
| N=6 eq: RDO4 tm30 x3; RDO5 tm15 x3; RDO16 time_s_5 x3; RDO18 vol_2600 x3; RDO22 vsess_50 x3; RDO25 vsess_30 x3 [best of 21 passing / 21] | +404.3k | +363.5k | +219.4k | +158.9k | +365.2k | +158.9k | 5 | -63.8k | +1680.8k | 111.7k | -13.5k | 15.0 | +83.7k | +86.7k | +429.3k / 54.7k |
| N=6 invdd: RDO4 tm30 x2; RDO5 tm15 x4; RDO16 time_s_5 x2; RDO18 vol_2600 x4; RDO22 vsess_50 x3; RDO25 vsess_30 x3 [best of 21 passing / 21] | +385.3k | +337.0k | +191.6k | +164.4k | +322.9k | +164.4k | 5 | -50.7k | +1547.6k | 97.1k | -4.1k | 15.9 | +75.2k | +94.4k | +402.3k / 47.5k |
| LIVE TRIO BARE (6+6+6 lots, exact, EX_BARE) | +837.4k | +293.4k | +181.0k | +184.7k | +194.9k | +181.0k | 5 | -76.0k | +1918.3k | 116.1k | +27.2k | 16.5 | -59.9k | +201.3k | +858.5k / 108.0k |
| LIVE TRIO AS BUILT (exact, EX_BARE) | +455.0k | +166.4k | +131.1k | +79.0k | +77.1k | +77.1k | 5 | -36.5k | +1070.3k | 51.1k | +41.7k | 20.9 | -8.5k | +82.4k | +443.4k / 31.3k |

#### Runners-up, basis: RUN-MERGED tape x lots, real-size pool (10 cells), scaled from 1-lot tape
| lineup (lots) | P0 | P1 | P2 | P3 | P4 | worst period | periods + | worst week | ALL net | ALL max DD | Q Aug-Oct 23 | R/DD | Q Jan-Mar 25 | L3M net | L6M net / DD |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| N=3 eq #2: RDO5 tm15 x6; RDO18 vol_2600 x6; RDO22 vsess_50 x6 | +381.1k | +282.6k | +156.3k | +179.7k | +275.0k | +156.3k | 5 | -51.0k | +1353.9k | 117.4k | +12.9k | 11.5 | +61.9k | +67.2k | +390.7k / 95.6k |
| N=3 eq #3: RDO4 tm30 x6; RDO5 tm15 x6; RDO18 vol_2600 x6 | +453.0k | +439.9k | +247.7k | +152.4k | +295.8k | +152.4k | 5 | -74.0k | +1824.7k | 104.0k | -12.6k | 17.5 | +107.7k | +139.1k | +462.2k / 75.8k |
| N=3 invdd #2: RDO5 tm15 x6; RDO6 wrenko_10 x4; RDO18 vol_2600 x8 | +440.2k | +350.0k | +164.9k | +173.6k | +190.1k | +164.9k | 5 | -69.5k | +1458.6k | 94.3k | +37.6k | 15.5 | +93.2k | +143.7k | +411.4k / 65.2k |
| N=3 invdd #3: RDO5 tm15 x8; RDO6 wrenko_10 x4; RDO22 vsess_50 x6 | +524.8k | +355.0k | +201.3k | +189.9k | +273.7k | +189.9k | 5 | -71.8k | +1739.0k | 112.7k | +44.1k | 15.4 | +97.7k | +142.4k | +517.8k / 100.3k |
| N=4 eq #2: RDO5 tm15 x5; RDO6 wrenko_10 x5; RDO18 vol_2600 x4; RDO22 vsess_50 x4 | +488.4k | +337.7k | +197.7k | +171.8k | +260.8k | +171.8k | 5 | -74.0k | +1617.8k | 112.0k | +47.8k | 14.4 | +90.2k | +141.4k | +475.7k / 75.7k |
| N=4 eq #3: RDO5 tm15 x5; RDO18 vol_2600 x5; RDO21 time_m_7 x4; RDO25 vsess_30 x4 | +375.1k | +339.0k | +181.2k | +142.9k | +173.3k | +142.9k | 5 | -39.3k | +1311.6k | 98.6k | +0.3k | 13.3 | +54.1k | +188.8k | +377.5k / 54.2k |
| N=4 invdd #2: RDO4 tm30 x2; RDO5 tm15 x5; RDO18 vol_2600 x6; RDO25 vsess_30 x5 | +341.9k | +322.0k | +157.7k | +159.1k | +241.9k | +157.7k | 5 | -46.1k | +1378.2k | 82.3k | +7.5k | 16.7 | +64.8k | +152.7k | +343.6k / 45.6k |
| N=4 invdd #3: RDO4 tm30 x3; RDO5 tm15 x5; RDO18 vol_2600 x6; RDO22 vsess_50 x4 | +410.4k | +346.2k | +206.7k | +161.6k | +306.6k | +161.6k | 5 | -46.6k | +1577.7k | 97.0k | +0.4k | 16.3 | +78.5k | +93.4k | +426.1k / 75.8k |
| N=5 eq #2: RDO4 tm30 x4; RDO5 tm15 x4; RDO18 vol_2600 x4; RDO22 vsess_50 x3; RDO25 vsess_30 x3 | +399.6k | +352.3k | +217.9k | +150.2k | +326.0k | +150.2k | 5 | -53.8k | +1636.2k | 88.6k | -0.2k | 18.5 | +74.2k | +133.2k | +421.8k / 62.2k |
| N=5 eq #3: RDO5 tm15 x4; RDO16 time_s_5 x4; RDO18 vol_2600 x4; RDO22 vsess_50 x3; RDO25 vsess_30 x3 | +370.9k | +321.6k | +165.3k | +178.6k | +319.8k | +165.3k | 5 | -74.3k | +1459.0k | 115.2k | -8.1k | 12.7 | +76.3k | +55.6k | +382.9k / 77.3k |
| N=5 invdd #2: RDO5 tm15 x4; RDO6 wrenko_10 x2; RDO18 vol_2600 x5; RDO22 vsess_50 x3; RDO25 vsess_30 x4 | +369.9k | +281.5k | +154.6k | +164.0k | +257.4k | +154.6k | 5 | -45.0k | +1350.5k | 83.7k | +29.7k | 16.1 | +58.1k | +137.8k | +370.3k / 39.3k |
| N=5 invdd #3: RDO5 tm15 x4; RDO6 wrenko_10 x3; RDO16 time_s_5 x2; RDO18 vol_2600 x6; RDO22 vsess_50 x3 | +435.0k | +335.4k | +185.0k | +172.7k | +281.1k | +172.7k | 5 | -61.4k | +1525.7k | 96.1k | +20.7k | 15.9 | +87.6k | +86.4k | +429.8k / 70.7k |
| N=6 eq #2: RDO5 tm15 x3; RDO16 time_s_5 x3; RDO18 vol_2600 x3; RDO21 time_m_7 x3; RDO22 vsess_50 x3; RDO25 vsess_30 x3 | +396.0k | +339.6k | +204.8k | +151.8k | +287.5k | +151.8k | 5 | -71.2k | +1470.9k | 109.4k | -12.8k | 13.4 | +64.1k | +108.4k | +416.4k / 47.7k |
| N=6 eq #3: RDO5 tm15 x3; RDO6 wrenko_10 x3; RDO18 vol_2600 x3; RDO21 time_m_7 x3; RDO22 vsess_50 x3; RDO25 vsess_30 x3 | +439.3k | +329.8k | +213.7k | +141.0k | +241.6k | +141.0k | 5 | -55.4k | +1495.1k | 98.1k | +25.7k | 15.2 | +61.6k | +184.1k | +445.1k / 57.8k |
| N=6 invdd #2: RDO5 tm15 x4; RDO6 wrenko_10 x2; RDO16 time_s_5 x2; RDO18 vol_2600 x4; RDO22 vsess_50 x3; RDO25 vsess_30 x3 | +399.7k | +315.1k | +171.2k | +171.4k | +289.2k | +171.2k | 5 | -59.7k | +1475.2k | 94.1k | +17.5k | 15.7 | +74.6k | +106.1k | +402.0k / 60.8k |
| N=6 invdd #3: RDO4 tm30 x2; RDO5 tm15 x4; RDO6 wrenko_10 x2; RDO18 vol_2600 x4; RDO22 vsess_50 x3; RDO25 vsess_30 x3 | +414.1k | +330.4k | +197.5k | +157.2k | +292.3k | +157.2k | 5 | -59.3k | +1563.8k | 93.0k | +21.5k | 16.8 | +73.6k | +144.9k | +421.5k / 48.2k |

#### MIXED keeping AS-PNF (12 lots of cells replace AS-NR7 and AS-RSI), basis: RUN-MERGED tape x lots, real-size pool (10 cells), scaled from 1-lot tape
| lineup (lots) | P0 | P1 | P2 | P3 | P4 | worst period | periods + | worst week | ALL net | ALL max DD | Q Aug-Oct 23 | R/DD | Q Jan-Mar 25 | L3M net | L6M net / DD |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| MIXED PNF AS BUILT + N=2 eq 12 lots: RDO5 tm15 x6; RDO18 vol_2600 x6 [7 pass] | +377.8k | +382.6k | +174.2k | +131.5k | +143.7k | +131.5k | 5 | -41.8k | +1330.2k | 81.2k | +25.3k | 16.4 | +38.5k | +102.6k | +348.6k / 58.8k |
| MIXED PNF AS BUILT + N=2 invdd 12 lots: RDO5 tm15 x7; RDO22 vsess_50 x5 [7 pass] | +438.0k | +378.8k | +203.9k | +141.4k | +217.0k | +141.4k | 5 | -41.2k | +1534.7k | 110.3k | +30.3k | 13.9 | +38.8k | +96.7k | +428.3k / 97.8k |
| MIXED PNF AS BUILT + N=3 eq 12 lots: RDO5 tm15 x4; RDO18 vol_2600 x4; RDO25 vsess_30 x4 [21 pass] | +337.1k | +347.8k | +168.1k | +118.7k | +168.5k | +118.7k | 5 | -36.8k | +1274.4k | 84.0k | +29.8k | 15.2 | +19.1k | +134.9k | +317.9k / 44.0k |
| MIXED PNF AS BUILT + N=3 invdd 12 lots: RDO5 tm15 x4; RDO18 vol_2600 x5; RDO25 vsess_30 x3 [21 pass] | +339.5k | +350.5k | +169.2k | +119.2k | +165.0k | +119.2k | 5 | -36.9k | +1266.5k | 79.4k | +28.3k | 16.0 | +21.3k | +123.2k | +318.8k / 41.3k |
| MIXED PNF AS BUILT + N=4 eq 12 lots: RDO5 tm15 x3; RDO18 vol_2600 x3; RDO22 vsess_50 x3; RDO25 vsess_30 x3 [35 pass] | +350.7k | +329.2k | +185.4k | +116.6k | +217.7k | +116.6k | 5 | -35.3k | +1319.1k | 82.5k | +30.3k | 16.0 | +13.0k | +108.3k | +344.9k / 42.6k |
| MIXED PNF AS BUILT + N=4 invdd 12 lots: RDO5 tm15 x3; RDO18 vol_2600 x4; RDO22 vsess_50 x2; RDO25 vsess_30 x3 [35 pass] | +341.8k | +332.3k | +179.7k | +115.7k | +201.9k | +115.7k | 5 | -33.0k | +1287.0k | 79.7k | +29.4k | 16.2 | +14.0k | +110.9k | +331.7k / 38.8k |
| MIXED PNF BARE + N=2 eq 12 lots: RDO5 tm15 x6; RDO18 vol_2600 x6 [7 pass] | +468.6k | +391.0k | +164.5k | +202.1k | +193.0k | +164.5k | 5 | -43.4k | +1566.7k | 108.8k | +7.8k | 14.4 | +19.8k | +102.6k | +437.2k / 108.8k |
| MIXED PNF BARE + N=2 invdd 12 lots: RDO5 tm15 x5; RDO18 vol_2600 x7 [7 pass] | +453.1k | +379.1k | +163.5k | +196.7k | +198.4k | +163.5k | 5 | -42.3k | +1522.9k | 99.6k | +7.1k | 15.3 | +14.5k | +95.4k | +423.7k / 99.6k |
| MIXED PNF BARE + N=3 eq 12 lots: RDO5 tm15 x4; RDO18 vol_2600 x4; RDO22 vsess_50 x4 [21 pass] | +473.1k | +354.6k | +185.5k | +195.1k | +266.8k | +185.5k | 5 | -45.8k | +1607.7k | 106.9k | +9.9k | 15.0 | +5.2k | +77.9k | +463.0k / 103.4k |
| MIXED PNF BARE + N=3 invdd 12 lots: RDO4 tm30 x2; RDO5 tm15 x4; RDO18 vol_2600 x6 [21 pass] | +479.3k | +413.3k | +204.5k | +184.1k | +242.3k | +184.1k | 5 | -44.9k | +1700.4k | 98.3k | -0.3k | 17.3 | +22.5k | +107.0k | +460.4k / 98.3k |
| MIXED PNF BARE + N=4 eq 12 lots: RDO5 tm15 x3; RDO18 vol_2600 x3; RDO22 vsess_50 x3; RDO25 vsess_30 x3 [35 pass] | +441.5k | +337.6k | +175.7k | +187.3k | +267.0k | +175.7k | 5 | -49.8k | +1555.6k | 98.5k | +12.7k | 15.8 | -5.7k | +108.3k | +433.5k / 89.9k |
| MIXED PNF BARE + N=4 invdd 12 lots: RDO4 tm30 x2; RDO5 tm15 x3; RDO18 vol_2600 x4; RDO25 vsess_30 x3 [35 pass] | +456.5k | +393.2k | +200.4k | +177.3k | +258.2k | +177.3k | 5 | -45.3k | +1680.4k | 98.1k | +3.3k | 17.1 | +10.5k | +134.9k | +444.1k / 85.3k |
| LIVE TRIO BARE | +837.4k | +293.4k | +181.0k | +184.7k | +194.9k | +181.0k | 5 | -76.0k | +1918.3k | 116.1k | +27.2k | 16.5 | -59.9k | +201.3k | +858.5k / 108.0k |
| LIVE TRIO AS BUILT | +455.0k | +166.4k | +131.1k | +79.0k | +77.1k | +77.1k | 5 | -36.5k | +1070.3k | 51.1k | +41.7k | 20.9 | -8.5k | +82.4k | +443.4k / 31.3k |

#### Best lineup per set, 18 lots, basis: RUN-MERGED tape x lots, ROBUST-CORE pool (RDO4, RDO6 held 5/5 periods under every boundary perturbation; RDO5 kept as the only fade cell, it lost a period under a -1 s epoch shift)
| lineup (lots) | P0 | P1 | P2 | P3 | P4 | worst period | periods + | worst week | ALL net | ALL max DD | Q Aug-Oct 23 | R/DD | Q Jan-Mar 25 | L3M net | L6M net / DD |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| N=3 eq: RDO4 tm30 x6; RDO5 tm15 x6; RDO6 wrenko_10 x6 [best of 1 passing / 1] | +621.9k | +512.8k | +312.4k | +151.6k | +310.1k | +151.6k | 5 | -137.2k | +2271.0k | 187.0k | +32.2k | 12.1 | +145.5k | +230.5k | +612.2k / 116.0k |
| N=3 invdd: RDO4 tm30 x4; RDO5 tm15 x9; RDO6 wrenko_10 x5 [best of 1 passing / 1] | +598.7k | +490.3k | +262.6k | +175.1k | +253.0k | +175.1k | 5 | -120.8k | +2106.7k | 156.1k | +33.5k | 13.5 | +141.8k | +217.9k | +577.6k / 110.8k |
| LIVE TRIO BARE (6+6+6 lots, exact, EX_BARE) | +837.4k | +293.4k | +181.0k | +184.7k | +194.9k | +181.0k | 5 | -76.0k | +1918.3k | 116.1k | +27.2k | 16.5 | -59.9k | +201.3k | +858.5k / 108.0k |
| LIVE TRIO AS BUILT (exact, EX_BARE) | +455.0k | +166.4k | +131.1k | +79.0k | +77.1k | +77.1k | 5 | -36.5k | +1070.3k | 51.1k | +41.7k | 20.9 | -8.5k | +82.4k | +443.4k / 31.3k |

#### Runners-up, basis: RUN-MERGED tape x lots, ROBUST-CORE pool (RDO4, RDO6 held 5/5 periods under every boundary perturbation; RDO5 kept as the only fade cell, it lost a period under a -1 s epoch shift)
| lineup (lots) | P0 | P1 | P2 | P3 | P4 | worst period | periods + | worst week | ALL net | ALL max DD | Q Aug-Oct 23 | R/DD | Q Jan-Mar 25 | L3M net | L6M net / DD |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|

#### MIXED keeping AS-PNF (12 lots of cells replace AS-NR7 and AS-RSI), basis: RUN-MERGED tape x lots, ROBUST-CORE pool (RDO4, RDO6 held 5/5 periods under every boundary perturbation; RDO5 kept as the only fade cell, it lost a period under a -1 s epoch shift)
| lineup (lots) | P0 | P1 | P2 | P3 | P4 | worst period | periods + | worst week | ALL net | ALL max DD | Q Aug-Oct 23 | R/DD | Q Jan-Mar 25 | L3M net | L6M net / DD |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| MIXED PNF AS BUILT + N=2 eq 12 lots: RDO4 tm30 x6; RDO5 tm15 x6 [2 pass] | +503.3k | +521.1k | +300.1k | +109.7k | +259.0k | +109.7k | 5 | -67.2k | +1993.9k | 98.2k | +5.1k | 20.3 | +78.3k | +158.8k | +499.4k / 80.5k |
| MIXED PNF AS BUILT + N=2 invdd 12 lots: RDO4 tm30 x4; RDO5 tm15 x8 [2 pass] | +492.6k | +498.8k | +260.1k | +127.7k | +209.7k | +127.7k | 5 | -58.2k | +1860.2k | 94.2k | +13.1k | 19.7 | +75.6k | +154.3k | +476.3k / 91.0k |
| MIXED PNF AS BUILT + N=3 eq 12 lots: RDO4 tm30 x4; RDO5 tm15 x4; RDO6 wrenko_10 x4 [1 pass] | +542.9k | +499.6k | +299.2k | +105.6k | +240.9k | +105.6k | 5 | -87.3k | +1982.6k | 118.0k | +40.3k | 16.8 | +79.7k | +186.7k | +522.1k / 89.0k |
| MIXED PNF AS BUILT + N=3 invdd 12 lots: RDO4 tm30 x3; RDO5 tm15 x6; RDO6 wrenko_10 x3 [1 pass] | +525.0k | +488.3k | +269.4k | +120.1k | +208.4k | +120.1k | 5 | -75.5k | +1885.2k | 103.0k | +37.6k | 18.3 | +77.3k | +176.4k | +499.0k / 94.4k |
| MIXED PNF BARE + N=2 eq 12 lots: RDO4 tm30 x6; RDO5 tm15 x6 [2 pass] | +594.1k | +529.5k | +290.4k | +180.4k | +308.3k | +180.4k | 5 | -78.9k | +2230.4k | 132.8k | -12.5k | 16.8 | +59.5k | +158.8k | +588.0k / 132.8k |
| MIXED PNF BARE + N=2 invdd 12 lots: RDO4 tm30 x4; RDO5 tm15 x8 [2 pass] | +583.4k | +507.2k | +250.4k | +198.4k | +259.0k | +198.4k | 5 | -69.9k | +2096.7k | 143.3k | -4.4k | 14.6 | +56.8k | +154.3k | +564.9k / 143.3k |
| MIXED PNF BARE + N=3 eq 12 lots: RDO4 tm30 x4; RDO5 tm15 x4; RDO6 wrenko_10 x4 [1 pass] | +633.7k | +508.1k | +289.5k | +176.3k | +290.2k | +176.3k | 5 | -99.0k | +2219.1k | 140.9k | +22.7k | 15.7 | +61.0k | +186.7k | +610.7k / 140.9k |
| MIXED PNF BARE + N=3 invdd 12 lots: RDO4 tm30 x3; RDO5 tm15 x6; RDO6 wrenko_10 x3 [1 pass] | +615.8k | +496.7k | +259.8k | +190.8k | +257.8k | +190.8k | 5 | -87.2k | +2121.7k | 146.8k | +20.0k | 14.5 | +58.6k | +176.4k | +587.6k / 146.8k |
| LIVE TRIO BARE | +837.4k | +293.4k | +181.0k | +184.7k | +194.9k | +181.0k | 5 | -76.0k | +1918.3k | 116.1k | +27.2k | 16.5 | -59.9k | +201.3k | +858.5k / 108.0k |
| LIVE TRIO AS BUILT | +455.0k | +166.4k | +131.1k | +79.0k | +77.1k | +77.1k | 5 | -36.5k | +1070.3k | 51.1k | +41.7k | 20.9 | -8.5k | +82.4k | +443.4k / 31.3k |

#### The three FROZEN (T-record-picked) lineups re-scored on the same tape code, T-record control beside run-merged
| lineup (lots) | P0 | P1 | P2 | P3 | P4 | worst period | periods + | worst week | ALL net | ALL max DD | Q Aug-Oct 23 | R/DD | Q Jan-Mar 25 | L3M net | L6M net / DD |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| frozen all-new (1-lot scaled), T-record tape control | +454.0k | +347.8k | +221.9k | +137.5k | +214.1k | +137.5k | 5 | -54.8k | +1505.1k | 94.7k | +32.8k | 15.9 | +97.2k | +156.4k | +459.8k / 59.0k |
| frozen all-new (1-lot scaled), RUN-MERGED tape | +386.8k | +290.4k | +161.7k | +113.9k | +199.2k | +113.9k | 5 | -56.5k | +1268.2k | 96.0k | +20.9k | 13.2 | +80.6k | +151.0k | +383.2k / 58.6k |
| frozen real-size re-pick lineup (RDO4 x2, 5 x4, 6 x2, 18 x6, 25 x4), T-record tape control | +396.7k | +320.1k | +210.5k | +180.0k | +261.8k | +180.0k | 5 | -62.7k | +1568.5k | 99.6k | +42.3k | 15.7 | +89.3k | +146.9k | +391.6k / 51.8k |
| frozen real-size re-pick lineup (RDO4 x2, 5 x4, 6 x2, 18 x6, 25 x4), RUN-MERGED tape | +385.0k | +337.1k | +179.3k | +153.9k | +248.6k | +153.9k | 5 | -62.6k | +1475.3k | 92.0k | +20.3k | 16.0 | +74.4k | +164.4k | +380.9k / 49.2k |
| frozen mixed (12 lots + AS-PNF as built), T-record tape control | +416.6k | +358.8k | +227.4k | +100.4k | +154.9k | +100.4k | 5 | -41.3k | +1390.8k | 74.5k | +48.8k | 18.7 | +54.9k | +113.5k | +385.7k / 74.5k |
| frozen mixed (12 lots + AS-PNF as built), RUN-MERGED tape | +404.7k | +368.8k | +208.5k | +90.3k | +139.2k | +90.3k | 5 | -41.3k | +1325.0k | 73.9k | +36.9k | 17.9 | +41.6k | +122.5k | +371.5k / 65.7k |


## 7. D: cost of making the exact-split rule THE definition (estimates, nothing started)
* Row rebuild, measured: vol_500, vol_2600, vsess_30, vsess_50, dlt_100, dol_350 for 44 months, T-record build and run-merged build, one run on server C at nice 19 with C at load ~400: about 25 minutes wall time (8 workers; the cost is loading the trades, the kernel is seconds), 174 MB per convention. All volume-type grid rows (vol 8 + vsess 8 + dlt 8 + dol 8 = 32) of one session set: about 40-60 minutes on C or D and about 1.0 GB per convention (estimate by row count; trade loading is shared).
* The population re-run is the expensive part and is NOT started: volume-type rows are 18% of the Asia cell population (vol 230k + vsess 127k + dlt 59k + dol 63k of 2.70M cells), plus the same families in London / NY AM / NY PM; ladder + pick + bulk + top-30 exact rows per session is hours per session on C+D (estimate: 2-4 h per session for the volume-type subset, from the London ladP pass of 25-45 min per 245M variant-cell combos and the 1,260 exact rows per top-30 set); the exact engine rows of any cell already finished must be redone (42 months each). Approval requested before any of it.
* What the packs must state for the relay: bar closes at exactly N contracts (N = ceil(thr), thr = P x s_vol or session volume / P as stored), the print crossing it is split, the remainder opens the next bar at the same price; reset at every session start; known time = the record that carries the Nth contract when fed raw ticks (xT timing) or the next run's first record on merged prints (xR timing, 20% of bars later by a median 0 s / p99 1-2 s). Time rows: bucket merged prints by the FIRST record's time (tmRa), not by completion (tmRb: RDO4 tm30 P0 +38,440 -> +14,926).

## 8. Caveats
1. EXACT ENGINE NOT RUN. Everything is the tape estimator at 1 lot; the exact event files for rebuilt rows need a set build (hf_final) plus 42 months of exact rows per cell and the lot-correct mfq hook; I did not find a safe shortcut and queued nothing (task 3: no sets queued; Asia fit rows keep priority). Tape / exact ratio on the T-record rows was 0.45-1.46 per cell (EX_RDO2 T3; RDO5 0.45), so the lineups below can move materially in the exact engine; the real-6-lot twins are T-record exact runs, not rebuilt on run-merged bars.
2. The exact-split rows change the cell, not only the convention: the old rule's P0 numbers of RDO15 (+29,024) and RDO12 (+24,011) do not survive it (P0 +3,297 and +16,910), so the cells fitted on T-record bars were partly fitted to bar phase. Cells were not refitted (no new brackets, filters or triggers).
3. Controls: RDO18 and RDO15 T0 reproduce the EX-PACKS T-record P0 to the dollar (+14,080 / +29,024). RDO25 does not (+13,665 here vs +3,208 there) and RDO22 / RDO25 on the eval rows differ from the EX-PACKS rows; I did not find why (the EX-PACKS row has 407 trades vs 315); EX_RDO2 tape P0 for RDO25 was 17,396 (months to 2026-10, 2025-11 and 2026-11 excluded).
4. Rebuilt rows carry their own contract id; the first run used the stored row's id by (session, bar index), which is wrong for rebuilt rows (RDO15's avwap trigger is roll-adjusted); all numbers in this page are with the own-id fix, T0 controls unchanged.
5. time_s_5 (RDO16) stored row is not the output of the current time builder (P0 +35,761 vs +29,639): the T-record control is the rebuilt row; its run-merged row is the same builder on merged prints. Time rows tm15 / tm30 / tm240 come from the epoch builder th_swap/tbars (close on the first print of the next bucket); run-merged variants place merged prints at first-record time (a) or known time (b); which of the two NT8 will have depends on how the relay stamps merged prints and is not known here.
6. tick_300 (RDO30) run-merged = N=300 merged prints x med20 (merged count) / own R0 (the D8 b0 rule on corrected counts); an exact split does not exist for a record count, and NT8 raw records are 1.18x ours. RDO30 is therefore not reproducible in NT8 from our data and is out.
7. 2025-11 zeroed in the lineup series, store hole 2026-11-02..05 untouched (tape rows as in EX-SCALEFIX), P0 to 2026-11-13 in the cell tables, to 2026-11-08 in the lineup tables.
8. The fragility test is 2% on N (volume rows), +-1 s on the epoch (time rows), +-3% on the brick (price rows): small, realistic NT8-side differences (the daily scale NT8 computes will not equal ours to better than that), not an exhaustive robustness study; time_s_5 / time_m_7 / dlt_100 / dol_350 were not jittered.
9. In-sample throughout; no walk-forward on run-merged bars was run for the new lineups.
