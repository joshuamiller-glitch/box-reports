# EX_FIT: step 8 FIT of the Asia lineup (EX-FIT, 1 Dec 2026; research only; first page = the fitted live trio; lineups follow)

LABELS: EXACT engine (mx_algo / mf_multi sets, set JSONs TL3_EXF_*), REAL 6-lot books as live (events x2_ff6), p484 basis (gross - $4.84 x lots), day = ET exit + 7 h, weeks Mon-Sun, 42 months 2023-04..2026-10, Nov 2025 zeroed. ALL numbers IN-SAMPLE (one history) unless marked. Cell = income / max DD / worst week. L6M = 2026-05..10, L3M = 2026-08..10. Code code/ex_fit/ (adapter.py, build_screen.py, joint_build.py, fit_run.py, screen_read.py, analytics.py). Work files autopilot/ex_fit_work/.

## 1. Answer first (fitted live trio, AS-NR7 + AS-RSI + AS-PNF, 6 lots each as live)
| row (exact, real lots, in-sample) | ALL | L6M | L3M | prior-year DD 2023 / 2024 / 2025 |
|---|---|---|---|---|
| TRULY BARE (every layer inert, own brackets + LS exit managers kept) | +1,918k / 116.1k / -76.0k | +858k / 108.0k / -48.4k | +201k / 108.0k / -48.4k | n/a |
| AS BUILT = v47 layers = the UNFITTED reference | +1,070k / 51.1k / -36.5k | +443k / 31.3k / -14.2k | +82k / 31.3k / -14.2k | 51.1k / 48.3k / 50.1k |
| **FITTED LIVE FL1** = as built + TAKE.MF1 SHV3 (target shave 8 ticks) + BL3 (BookLock arm 1.5R give-back 67%) | +1,071k / 51.1k / -36.0k | +468k / 27.0k / -8.9k | +96k / 21.6k / -8.9k | 51.1k / 48.9k / 50.3k |
| FL5 = FL2 + LOSS.MF3 CX2 | +1,049k / 52.6k / -31.1k | +448k / 28.8k / -6.8k | +103k / 20.4k / -6.8k | 47.7k / 52.6k / 52.2k |
| FL3 = FL2 + CG2 (skip after 2 same-side losses) | +1,107k / 45.5k / -34.3k | +468k / 35.4k / -12.7k | +145k / 20.9k / -8.4k | 45.5k / 44.0k / 44.8k |
| FL7 = FL2 + CG2 + CX2 | +1,064k / 53.5k / -29.1k | +464k / 34.4k / -11.0k | +154k / 17.9k / -4.8k | 36.9k / 38.1k / 53.5k |
| FL8 = FL2 + late 50 | +972k / 51.5k / -35.7k | +399k / 34.5k / -9.2k | +99k / 20.1k / -5.5k | 47.0k / 51.5k / 43.2k |
| JOINT of the screen-best per layer (J1, picked on bare) | +981k / 65.1k / -37.9k | +375k / 65.1k / -20.6k | +156k / 29.6k / -11.8k | 2024 band +2% |
(FL2 = FL1 + ZONE.MF2 skip 30: +1,054k / 50.4k / -34.6k; L6M +454k / 29.8k / -7.9k. FL4, FL6 (add TAKE.MF3 NRT1) are RED in 2024: DD +45% / +50% vs as built, rejected.)

**Does the fit reduce drawdown? Partly, and only recently.** The v47 layer stack already does most of the work: bare to as built cuts max DD 116.1k -> 51.1k (-56%) at 44% of the income. The fit on top of as built (FL1) leaves ALL-history max DD unchanged (51.1k) and prior-year DDs unchanged (+0 to +1%, GREEN), lowers L6M max DD 31.3k -> 27.0k (-14%), L3M 31.3k -> 21.6k (-31%), and L6M worst week -14.2k -> -8.9k (-37%), with income +5.7% L6M, +17% L3M, +0.1% ALL. Layers beyond FL1 buy a shallower worst week or ALL-history DD (FL3: ALL DD 45.5k, -11%) by giving back L6M DD (35.4k): no setting wins every window. The picking from bare (J1) is WORSE than as built (ALL DD 65.1k): the as-built stack is a better point than the joint of per-layer bests.

**Gates, said plainly.** Walk-forward share (2-week periods, 2024-04..2026-10, 67 periods; period DD or net better by more than $500): FL1 better 27% / equal 51% / worse 22% = FAILS the >= 58% gate (the shave and BookLock change little in a typical 2-week window; what they do shows in the recent deep weeks). FL8 61% passes the gate but costs 9% of income and has L6M DD 34.5k (worse than as built). Best-of-many null on FL1 (delta vs as built circularly shifted 300 times, key = equal-mean DD cut, min of L6M and L3M): real 0.181, null median -0.026, 90th percentile 0.036, p = 0.00; trials: 174 screen settings, 49 joint sets, 8 combos; the null covers the final pick only, not the whole search. Prior years vs as built: all GREEN for FL1.

## 2. Per-layer screen (single setting added to BARE, 42 months exact, 174 sets; picks rule: recent equal-mean cut key vs bare, no RED prior-year band)
Best setting per layer and its effect, ALL / L6M DD / L3M DD vs bare (116.1k / 108.0k / 108.0k):
| layer | best setting | ALL net / DD | L6M DD | L3M DD | key | as built uses |
|---|---|---|---|---|---|---|
| NTS no-trade-set halving | NTS1 (0.5) | +1,798k / 109.9k | 68.5k | 68.5k | +0.330 | NTS1 |
| SZW choppy sizer | SZW1 (ER<0.20, x0.5) | +1,650k / 82.2k | 56.8k | 56.8k | +0.278 | SZW3 (ER<0.40) |
| BL book lock | BL3 (1.5R, 67%) | +1,766k / 115.7k | 76.9k | 76.9k | +0.218 | none (off) |
| STK stack stop | STK4 (loss -3R) | +1,837k / 110.8k | 82.0k | 82.0k | +0.177 | loss 13.6k |
| CG same-side-loss governor | CGB2 | +2,023k / 123.9k | 102.9k | 102.9k | +0.089 | CGB1 |
| DLA / DLB / DLC day loss halts | DLA13 / DLB4 / DLC4 | ~ bare | -3 to -7k | | +0.04 / +0.03 / +0.01 | DLA4 / DLB14 / DLC4 |
| late-entry | LATE50 | +1,742k / 102.6k | 99.0k | 99.0k | +0.014 | off |
| SC StackCut | SC1 25% (best of 3, still key -0.43: WORSE than bare at equal mean; Josh's rule keeps it ON, say so) | +1,766k / 113.0k | 113.0k | 113.0k | -0.43 | off |
| TAKE.MF1 | SHV3 | +1,948k / 109.4k | 89.9k | 89.9k | +0.232 | none |
| ZONE.MF1 / MF2 / MF3 | ZONE3 / ZONE5 / ZONE4 | | 78.0k / 99.9k / 78.8k | | +0.259 / +0.022 / +0.231 | Half50 / Half20 / Skip20 |
| TAKE.MF3 | NRT1 | +1,798k / 131.3k | 84.8k | 84.8k | +0.161 | none |
| LOSS.MF3 | CX2 | +1,820k / 118.4k | 99.0k | 99.0k | +0.058 | none |
| CAP per-book day profit | CAP1 +5R | ~ bare | 108.0k | | 0.00 | off |
| LOCK.MF1-3, LOSS.MF1-2, TAKE.MF2 | settings identical to bare to the dollar (inert) | | | | 0.00 | LK2 / LK7 / scratch / 95%-30s |
Inert on this base (leave-one-out from J1 and swap from as built give identical series): DLA, DLB, DLC, CAP, NTS, all three LOCK keys, ZONE MF1 and MF3, LOSS MF1 and MF2, TAKE MF2: they never bind at the real lots here (the LS exit managers own the exits). "Least-cost setting" for each of them = the as-built value, kept ON.

## 3. Single swaps from as built (exact; tells which layers still earn)
AS BUILT +1,070k / 51.1k / -36.5k (L6M +443k / 31.3k / -14.2k). Swap one layer: TAKE.MF1 SHV3 +1,084k / 51.1k / -36.8k, L6M +473k / 27.0k / -10.1k (best single); BL3 +1,071k / 51.1k / -35.7k, L6M 30.1k; CG2 +1,127k / 46.3k / -35.3k, L6M 34.8k (worse); ZONE.MF2 ZONE5 +1,053k / 50.4k / -35.2k, L6M 29.1k; LOSS.MF3 CX2 +1,064k / 53.5k / -34.4k, L6M 28.1k; TAKE.MF3 NRT1 +974k / 55.8k / -36.5k, L6M 21.5k (income -9%, ALL DD worse); late50 +1,006k / 48.9k / -32.6k (income -6%); SC 100% -6% income; SZW1 +1,318k but DD 66.5k.

## 4. Fitted key strings (live trio, in the build's own syntax; one change set against the as-built page)
```
TAKE.MF1 = SHV3    # target shave MF1 8 ticks   (NEW)
BL = BL3           # BookLock arm 1.5R give-back 67%   (NEW; as built: off)
# unchanged from as built: LOCK.MF1 = LK2, LOCK.MF2 = LK7, LOSS.MF2 = FR_LOSS9 (scratch -45 -> -5), TAKE.MF2 = FR_TAKE2 (95%/30 s),
# ZONE.MF1 = ZONE3, ZONE.MF2 = Half 20, ZONE.MF3 = ZONE4, DLA4, DLB(14: 8000 per lot, close, pause 60), DLC4, STK loss 13,600, SZW3, NTS1, CGB1, late off
```
Identity: bare + the as-built spec reproduces TL3_DX_AS_LATE_off at JSON level exactly (code/ex_fit/ident.py).

## 5. Caveats
Fit is in-sample on one history; picks on L6M/L3M (recents first), prior years only as the band; only the final pick has a null. Single-layer picks were taken from BARE (as in the JT210-era fits) and the joint of those is worse than as built, so the delivered fit is a coordinate search FROM as built (8 exact combos): a smaller search than a full joint, and the search count is part of the null caveat. Walk-forward share is a fixed-pick persistence, not a refit walk-forward. Layers inert on this base are listed, not hidden. Reboot 14:42Z truncated 101 month rows of my sets; re-run as clone sets TL3_EXF_AL_*_R1 and merged by fitlib.

## 6. Lineups (session layers + per-book Trade Health keys, joint; exact engine at the lineup lots, 1-lot cell events scaled to lots in the engine run with lot-correct lin, p484, 42 months, in-sample). Both live rows and bare-vs-bare AND fitted-vs-fitted shown (Josh rule).
Candidates: C1 = frozen best all-new (RDO5, 6, 9, 12, 22, 25 x3 lots); C2 = frozen mixed (AS-PNF as built 6 lots + RDO5, 6, 9, 18 x3); C3A = real-size re-pick all-new (RDO4 x2, 5 x4, 6 x2, 18 x6, 25 x4); C3B = real-size mixed (AS-PNF + RDO4, 5, 6, 18 x3). 'default layers' = the generic live-page layers (NTS1, SZW3, CG1, DLA4, DLB14, DLC4, stack stop -2R); J1 = best setting per layer picked on bare; JS = session layers only; JT = default session layers + best per-book Trade Health keys from the screen (LOSS / LOCK / TAKE / ZONE). The fitted row for the lineup = the best of J1 / JS / JT by recent DD (JT in all four).

| row (exact engine, engine at lineup lots, in-sample) | ALL net | P0 / P1 / P2 / P3 / P4 net (k) | periods positive | worst period | max DD | worst week | L6M DD / L3M DD | weekly sd |
|---|---|---|---|---|---|---|---|---|
| LIVE trio TRULY BARE | +1918k | +837 / +293 / +181 / +185 / +195 | 5/5 | +181k | 116.1k | -76.0k | 108.0k / 108.0k | 31.1k |
| LIVE trio AS BUILT (unfitted) | +1070k | +455 / +166 / +131 / +79 / +77 | 5/5 | +77k | 51.1k | -36.5k | 31.3k / 31.3k | 17.6k |
| LIVE trio FITTED FL1 | +1071k | +480 / +161 / +123 / +75 / +74 | 5/5 | +74k | 51.1k | -36.0k | 27.0k / 21.6k | 17.2k |
| C1 BARE | +1335k | +401 / +302 / +208 / +138 / +187 | 5/5 | +138k | 84.0k | -47.9k | 60.1k / 60.1k | 20.5k |
| C1 default layers (unfitted) | +708k | +123 / +192 / +153 / +95 / +45 | 5/5 | +45k | 89.3k | -22.6k | 89.3k / 58.6k | 13.0k |
| C1 J1 | +578k | +86 / +154 / +121 / +61 / +98 | 5/5 | +61k | 56.1k | -21.7k | 56.1k / 27.7k | 11.5k |
| C1 JS | +660k | +78 / +197 / +157 / +86 / +63 | 5/5 | +63k | 107.7k | -22.4k | 107.7k / 66.9k | 12.8k |
| C1 JT | +679k | +140 / +173 / +128 / +52 / +109 | 5/5 | +52k | 41.1k | -21.8k | 41.1k / 26.3k | 12.1k |
| C2 BARE | +1511k | +455 / +340 / +203 / +190 / +199 | 5/5 | +190k | 122.2k | -50.9k | 122.2k / 122.2k | 25.2k |
| C2 default layers (unfitted) | +780k | +200 / +200 / +158 / +42 / +103 | 5/5 | +42k | 52.6k | -21.9k | 46.1k / 38.8k | 15.1k |
| C2 J1 | +816k | +208 / +261 / +153 / +34 / +101 | 5/5 | +34k | 77.8k | -34.7k | 77.8k / 53.7k | 16.3k |
| C2 JS | +813k | +257 / +202 / +166 / +61 / +71 | 5/5 | +61k | 67.5k | -28.2k | 67.5k / 42.5k | 17.7k |
| C2 JT | +758k | +226 / +199 / +148 / +6 / +103 | 5/5 | +6k | 61.3k | -27.1k | 57.5k / 36.1k | 14.4k |
| C3A BARE | +1383k | +341 / +285 / +191 / +181 / +235 | 5/5 | +181k | 85.5k | -64.5k | 47.3k / 47.3k | 21.3k |
| C3A default layers (unfitted) | +714k | +131 / +129 / +110 / +91 / +144 | 5/5 | +91k | 50.1k | -29.9k | 42.3k / 37.1k | 12.9k |
| C3A J1 | +527k | +107 / +80 / +108 / +22 / +115 | 5/5 | +22k | 71.3k | -28.6k | 42.0k / 28.5k | 12.6k |
| C3A JS | +685k | +125 / +125 / +109 / +80 / +121 | 5/5 | +80k | 76.1k | -34.2k | 50.5k / 50.5k | 14.1k |
| C3A JT | +592k | +145 / +97 / +91 / +48 / +119 | 5/5 | +48k | 49.4k | -22.3k | 26.0k / 26.0k | 11.6k |
| C3B BARE | +1941k | +529 / +438 / +265 / +197 / +279 | 5/5 | +197k | 121.6k | -75.0k | 121.6k / 121.6k | 29.4k |
| C3B default layers (unfitted) | +1170k | +212 / +286 / +241 / +54 / +202 | 5/5 | +54k | 71.5k | -33.1k | 57.6k / 57.6k | 19.1k |
| C3B J1 | +955k | +126 / +339 / +171 / +36 / +157 | 5/5 | +36k | 104.3k | -57.7k | 104.3k / 70.0k | 18.8k |
| C3B JS | +1150k | +172 / +388 / +193 / +72 / +173 | 5/5 | +72k | 110.8k | -43.9k | 110.8k / 77.2k | 20.3k |
| C3B JT | +983k | +189 / +242 / +165 / +47 / +178 | 5/5 | +47k | 76.3k | -46.4k | 67.5k / 42.9k | 17.4k |

Reading (said plainly): bare vs bare, the lineups carry less max DD than the live trio bare (C1 84.0k, C3A 85.5k vs 116.1k; C2 and C3B, which keep AS-PNF bare, 122.2k / 121.6k = no cut), as EX_BARE found. Fitted vs fitted (JT lineups vs FL1): C1 679k / 41.1k / -21.8k and C3A 592k / 49.4k / -22.3k against FL1 1,071k / 51.1k / -36.0k: lower max DD (-20% / -3%) and a much smaller worst week (-40%), but 37-45% less income and a lower worst period (+52k / +48k vs +74k); L6M DD is WORSE for C1 (41.1k vs 27.0k) and better for C3A (26.0k vs 27.0k, at +138k vs +468k income). C2 (758k / 61.3k / -27.1k) and C3B (983k / 76.3k / -46.4k) do not beat fitted live on max DD. So: the fitted replacement does NOT beat the fitted live trio on income, worst period or recent drawdown; it beats it on worst week and (C1) full-history max DD, at roughly half the income. Fitting lowers DD on every lineup versus its own default layers (C1 89.3k -> 41.1k, C3A 50.1k -> 49.4k, C2 52.6k -> 61.3k WORSE, C3B 71.5k -> 76.3k WORSE), so "the fit reduces drawdown" is true for the all-new lineups only. The default generic layers (sizer, halts) halve the lineup income: the layer values were not fitted for these books at these lots beyond the screen above.
Real size: the lineup runs use the engine at the lineup lots (fills at real size); C1 includes RDO9 and RDO12, which EX_LINEUP2 found break at real 6-lot (P3 negative); C3A / C3B avoid them. Per-lineup real-size holds (the exact _L6 rows) are the EX_LINEUP2 capacity table; not re-run here.

## 7. PROFIT side (give-back ratchet G, trail TR, ES/RTY/YM screen XI, with and without target) and LOSS side (CutAt, stuck STK, one-re-entry RE) per book, through the LS manager params (th_ls/ls_mgr.py), live trio first (exact, real 6-lot, 42 months, in-sample; each setting alone on the BARE live row; 63 sets)

Grid per book: profit G=keep/arm in {75/30 (NY-FIB's own), 67/50, 75/50, 50/30, 75/75}, TR arm/k in {30/1, 50/1 (live MF1, MF3), 50/2, 75/1, 50/0.5}, G75/30 + TR50/1, XI tight / all (ES RTY YM 1.5 sigma against, arm 50%); loss CUTAT {15, 30} min at -0.5R / -0.75R, STK(stuck) {30, 60} min best < 0.25R / 0.5R, RE off (the live one-new-extreme re-entry removed). Targets: MF1 / MF2 have targets (rr 2.0 / 1.0), MF3 is the no-target form (NaN target, as NY-FIB). Pick = recent equal-mean DD cut (min of L6M, L3M) vs BARE, no RED prior-year band; WF = share of 67 two-week periods better / equal / worse than bare (DD or net by > $500), gate 58%.

| book | side | best setting | ALL net / DD / worst wk | BARE ALL | L6M net / DD | BARE L6M | prior-year band vs bare (23/24/25) | WF better / equal / worse | gate 58% | settings tried |
|---|---|---|---|---|---|---|---|---|---|---|
| MF1 | loss | CUT15_50 | +1863k / 113.6k / -78.0k | +1918k / 116.1k / -76.0k | +877k / 102.6k | +858k / 108.0k | 023G 024A 025G | 42% / 34% / 24% | WEAK | 8 |
| MF1 | profit | TR50_2 | +2003k / 115.6k / -88.8k | +1918k / 116.1k / -76.0k | +856k / 79.7k | +858k / 108.0k | 023G 024G 025G | 45% / 7% / 48% | WEAK | 13 |
| MF2 | loss | NOREENTRY | +1993k / 117.1k / -76.0k | +1918k / 116.1k / -76.0k | +881k / 94.7k | +858k / 108.0k | 023G 024G 025G | 31% / 54% / 15% | WEAK | 8 |
| MF2 | profit | TR50_2 | +2049k / 102.5k / -76.1k | +1918k / 116.1k / -76.0k | +957k / 84.8k | +858k / 108.0k | 023G 024G 025G | 48% / 13% / 39% | WEAK | 13 |
| MF3 | loss | NOREENTRY | +2084k / 145.8k / -109.4k | +1918k / 116.1k / -76.0k | +927k / 90.1k | +858k / 108.0k | 023G 024G 025G | 45% / 19% / 36% | WEAK | 8 |
| MF3 | profit | G75_75 | +1535k / 98.7k / -63.2k | +1918k / 116.1k / -76.0k | +712k / 69.6k | +858k / 108.0k | 023G 024A 025G | 45% / 0% / 55% | WEAK | 13 |

HEADLINE, live trio, bare -> profit side only -> profit + loss side (picks combined across the 3 books, exact; ALL net / max DD / worst wk | L6M net / DD / worst wk | L3M net / DD | prior-year band vs bare 23/24/25):
| row | ALL | L6M | L3M | band | WF vs reference (better/equal/worse) |
|---|---|---|---|---|---|
| BARE | +1,918k / 116.1k / -76.0k | +858k / 108.0k / -48.4k | +201k / 108.0k | G G G | |
| profit side only (MF1 TR50/2R, MF2 TR50/2R, MF3 G75/75) | +1,751k / 155.7k / -97.0k | +809k / 48.4k / -33.1k | +293k / 46.5k | G A G | 40 / 0 / 60 % |
| profit + loss side (+ MF1 CUTAT 15 min -0.5R, MF2 RE off, MF3 RE off) | +1,970k / 166.3k / -115.9k | +934k / 52.8k / -27.7k | +342k / 52.8k | G RED G | 39 / 0 / 61 % |
| AS BUILT (v47 layers) | +1,070k / 51.1k / -36.5k | +443k / 31.3k / -14.2k | +82k / 31.3k | G G G | |
| FITTED LIVE FL1 | +1,071k / 51.1k / -36.0k | +468k / 27.0k / -8.9k | +96k / 21.6k | G G G | 27 / 51 / 22 % vs as built |
| FL1 + profit side | +894k / 68.5k / -30.8k | +431k / 39.0k / -17.9k | +88k / 39.0k | G G G | 39 / 0 / 61 % vs as built |
| FL1 + profit + loss side | +957k / 93.7k / -33.3k | +472k / 44.2k / -28.6k | +118k / 43.6k | G RED G | 37 / 1 / 61 % vs as built |

Reading, said plainly. On the bare live row the per-book profit and loss picks cut recent drawdown by half (L6M DD 108.0k -> 48.4k / 52.8k, income -9% / +9%) but RAISE full-history max DD (116.1k -> 155.7k / 166.3k) and worst week; the loss-side set turns 2024 RED. They are recent-only gains. On top of the fitted layers (FL1) they make everything worse (ALL DD 51.1k -> 68.5k / 93.7k, L6M DD 27.0k -> 39.0k / 44.2k, income -17% / -11%). So for the live trio the delivered fit stays FL1 with the books' own LS managers; the per-book profit / loss picks below are the best settings found, ALL labelled WEAK (every one fails the 58% walk-forward gate: 31-48% better periods) and none improves the layered live row. The earlier Josh question: the trail is in the live books already (MF1, MF3 TR 50/1R, MF2 G 50/67); the screen's best trail is TR 50/2R on MF1 and MF2 and G 75/75 on MF3 (NY-FIB's G75/30 is in the grid and ranks below); no-target (MF3's own form) is what the live runs.

BUILD KEYS, live trio, best setting per book (weak; NOT adopted over FL1): key language as the live build: G = keep/arm (percent of peak kept / percent of target to arm), TR = arm% / k (chandelier k x risk behind best), CUTAT = minutes / open R, STK = minutes / best R below, RE = one-re-entry rule.
```
MF1  (NR7, stop 40 / target 80)  G=-   TR=50/2.0  CUTAT=15/-0.50  STK=-     RE=1   # as built TR=50/1.0, no CutAt   [WEAK 45% / 42%]
MF2  (RSI, stop 60 / target 60)  G=-   TR=50/2.0  CUTAT=-         STK=-     RE=0   # as built G=67/50                [WEAK 48% / 31%]
MF3  (PNF, no target)            G=75/75 TR=-     CUTAT=15/-0.75  STK=-     RE=0   # as built TR=50/1.0 CUTAT 15/-0.75   [WEAK 45% / 45%]
```

## 8. Real-size re-pick lineup C3A (all-new: RDO4 tm30 x2, RDO5 tm15 inverse x4, RDO6 wrenko_10 x2, RDO18 vol_2600 x6, RDO25 vsess_30 x4 = 18 lots; MF1..MF5): per-book profit-side and loss-side screen (65 sets x 42 months, exact engine at the lineup lots, bare layers, 1-lot cell events scaled to lots, in-sample). Identity: LS manager attached inert == bare mf_multi lineup trade for trade (daily difference 0.0 over 42 months). Same grid as section 7 plus the no-target forms (NT_ = target removed, manager rr = old target/stop).

| book | side | best setting | ALL net / DD / worst wk | BARE ALL | L6M net / DD | BARE L6M | prior-year band vs bare (23/24/25) | WF better / equal / worse | gate 58% | settings tried |
|---|---|---|---|---|---|---|---|---|---|---|
| MF1 | loss | CUT15_75 | +1379k / 85.5k / -64.5k | +1383k / 85.5k / -64.5k | +336k / 46.8k | +333k / 47.3k | 023G 024G 025G | 3% / 96% / 1% | WEAK | 5 |
| MF1 | profit | NT_TR50_1 | +1379k / 87.0k / -64.2k | +1383k / 85.5k / -64.5k | +346k / 39.6k | +333k / 47.3k | 023G 024G 025G | 42% / 27% / 31% | WEAK | 8 |
| MF2 | loss | CUT15_50 | +1361k / 84.6k / -64.5k | +1383k / 85.5k / -64.5k | +343k / 45.7k | +333k / 47.3k | 023G 024G 025G | 49% / 42% / 9% | WEAK | 5 |
| MF2 | profit | NT_G75_30_TR50 | +1241k / 78.8k / -55.2k | +1383k / 85.5k / -64.5k | +304k / 37.2k | +333k / 47.3k | 023G 024G 025G | 57% / 3% / 40% | WEAK | 8 |
| MF3 | loss | CUT30_50 | +1373k / 84.3k / -64.5k | +1383k / 85.5k / -64.5k | +340k / 45.9k | +333k / 47.3k | 023G 024G 025G | 36% / 52% / 12% | WEAK | 5 |
| MF3 | profit | XI_T | +1383k / 85.5k / -64.5k | +1383k / 85.5k / -64.5k | +333k / 47.3k | +333k / 47.3k | 023G 024G 025G | 0% / 100% / 0% | WEAK | 8 |
| MF4 | loss | CUT30_50 | +1374k / 85.5k / -64.5k | +1383k / 85.5k / -64.5k | +336k / 46.0k | +333k / 47.3k | 023G 024G 025G | 21% / 73% / 6% | WEAK | 5 |
| MF4 | profit | G67_50 | +1294k / 83.4k / -53.6k | +1383k / 85.5k / -64.5k | +390k / 37.7k | +333k / 47.3k | 023G 024G 025G | 52% / 3% / 45% | WEAK | 8 |
| MF5 | loss | CUT15_75 | +1390k / 85.5k / -64.5k | +1383k / 85.5k / -64.5k | +338k / 46.3k | +333k / 47.3k | 023G 024G 025G | 10% / 90% / 0% | WEAK | 5 |
| MF5 | profit | XI_T | +1383k / 85.5k / -64.5k | +1383k / 85.5k / -64.5k | +333k / 47.3k | +333k / 47.3k | 023G 024G 025G | 0% / 100% / 0% | WEAK | 8 |

Reading: on the real-size re-pick books the LS-manager settings change little (bare ALL net moves within 1-10%, max DD 78.8k-87.0k vs 85.5k); the largest effects are MF2 (RDO5) G75/30 + TR50/1 no-target (DD 85.5k -> 78.8k, worst week -64.5k -> -55.2k, income -10%) and MF4 (RDO18) G67/50 (L6M +390k vs +333k, worst week -53.6k). ES/RTY/YM screens (XI) never fire on MF3 / MF5 (identical to bare). Every pick fails the 58% walk-forward gate (best 57%): all WEAK. Labelled settings, not "none".

BUILD KEYS, C3A real-size re-pick (profit side, loss side per book; WEAK unless stated; bracket = the frozen cell bracket, manager rr = old target / stop):
```
MF1 RDO4  tm30 x2   bracket stop 60 / tgt 120  G=-      TR=50/1.0 NO-TARGET   CUTAT=15/-0.75  STK=-  RE=1   # WEAK 42% / 3%
MF2 RDO5  tm15 INV x4  bracket stop 30 / tgt 120 G=75/30 TR=50/1.0 NO-TARGET   CUTAT=15/-0.50  STK=-  RE=1   # WEAK 57% (nearest to the gate) / 49%
MF3 RDO6  wrenko_10 x2 bracket stop 60 / tgt 60  G=-      TR=-    XI=tight ES/RTY/YM 1.5s arm 50% (no trades changed)  CUTAT=30/-0.50  STK=-  RE=1   # WEAK
MF4 RDO18 vol_2600 x6  bracket stop 15 / tgt 40  G=67/50  TR=-    with target   CUTAT=30/-0.50  STK=-  RE=1   # WEAK 52% / 21%
MF5 RDO25 vsess_30 x4  bracket stop 60 / tgt 20  G=-      TR=-    XI=tight (no trades changed)  CUTAT=15/-0.75  STK=-  RE=1   # WEAK
```
(G = keep% / arm% of target, TR = arm% / k x risk, CUTAT = minutes / open R, RE = one-new-extreme re-entry kept.) Combined (profit-only, profit + loss, and on top of the fitted session layers JT) headline for C3A: sets TL3_EXF_C3A_LSC_PS / PSL / PS_JT / PSL_JT queued class -5 (168 rows each... 4 sets x 42); table follows when they land. Cost for the rest: C1, C2, C3B per-book screens 8.7k rows already queued class -3, about 1 h; their combos about 20 min; the RDO22 / 15 / 16 / 21 / 30 books are NOT in any lineup yet (they are outside the carried lineups): per book 13 settings x 42 months = 550 rows (about 4 min each), so all five about 25 min once asked.

## 9. WIDE-TARGET books first, ranked per Josh 1752Z: (1) max DD, (2) worst week, (3) profit given back, (4) income last (PASS = DD, worst week and give-back all better than the fixed bracket and income >= 80% of it). C3A real-size lineup, RDO4 tm30 (MF1, 2 lots, stop 60 / target 120) and RDO5 tm15 inverse (MF2, 4 lots, stop 30 / target 120); both CONVENTION-PROOF books (1810Z). Exact engine at the lineup lots, bare layers, 1-lot cell events scaled to lots, p484, 42 months, in-sample. Per-BOOK numbers (that book's trades only). Give-back = mean over trades of (best open profit reached, exact MFE = trades.parquet best_px, minus realised result) in points and $ per trade; 'then LOSS' = share of trades that reached >= 50% (75%) of the 120-pt target distance and then closed net negative. FIXED/BARE = the cell's fixed bracket with an inert manager (the reference row). 56 wide-grid sets + the 13 standard ones; G = keep% / arm% of target: W_G75_50 = keep 75% once the peak is 50% of the target; NT_ = target removed (the NY-FIB form); TR a/k = chandelier k x risk behind the best once the peak is a% of target. Only PASS rows and the reference are shown; full table in code/ex_fit/ls_read2.py output.

**MF1 (target distance 120 pts)** ranked by DD (ALL), worst week, give-back $, DD L6M (rank sum), income last. Reference = fixed bracket / bare manager.
| setting | rank sum | give-back avg pts / $ per trade | give-back total | % >=50% target then LOSS (n) / $ lost | % >=75% then loss / $ lost | ALL net / DD / ww | L6M | L3M | verdict |
|---|---|---|---|---|---|---|---|---|---|
| W_G85_50 | 43 | 32.3 / $1291 | $1482k | 0% (349) / $-0k | 0% / $-0k | +264k / 21.2k / -13.7k | +52k / 20.7k / -13.7k | +35k / 12.8k / -12.6k | PASS |
| W_G75_50 | 45 | 34.2 / $1367 | $1585k | 0% (355) / $-0k | 0% / $-0k | +279k / 20.9k / -14.3k | +54k / 20.5k / -14.3k | +32k / 12.4k / -12.1k | PASS |
| NT_W_G85_50 | 47 | 32.4 / $1294 | $1484k | 0% (349) / $-0k | 0% / $-0k | +264k / 21.2k / -13.7k | +52k / 20.7k / -13.7k | +35k / 12.8k / -12.6k | PASS |
| NT_W_G75_50 | 49 | 34.9 / $1394 | $1599k | 0% (350) / $-0k | 0% / $-0k | +279k / 20.9k / -14.3k | +55k / 20.5k / -14.3k | +34k / 12.4k / -12.1k | PASS |
| NT_W_G67_50 | 71 | 37.0 / $1480 | $1698k | 0% (351) / $-0k | 0% / $-0k | +258k / 22.1k / -14.9k | +46k / 22.1k / -14.9k | +30k / 12.4k / -11.6k | PASS |
| NT_W_TR30_1 | 76 | 41.5 / $1658 | $1889k | 0% (324) / $0k | 0% / $-0k | +297k / 23.6k / -15.2k | +87k / 17.2k / -15.2k | +20k / 15.4k / -15.2k | PASS |
| G67_50 | 92 | 35.6 / $1425 | $1666k | 0% (360) / $-0k | 0% / $-0k | +263k / 23.6k / -14.9k | +54k / 23.6k / -14.9k | +29k / 13.3k / -13.1k | PASS |
| W_G85_60 | 96 | 35.3 / $1413 | $1632k | 7% (353) / $46k | 0% / $-0k | +266k / 25.0k / -15.4k | +55k / 22.4k / -12.6k | +30k / 13.5k / -11.3k | PASS |
| W_G67_50 | 96 | 35.6 / $1425 | $1666k | 0% (360) / $-0k | 0% / $-0k | +263k / 23.6k / -14.9k | +54k / 23.6k / -14.9k | +29k / 13.3k / -13.1k | PASS |
| FIXED/BARE | 99 | 40.6 / $1622 | $2022k | 17% (395) / $123k | 8% / $35k | +314k / 36.6k / -16.1k | +75k / 16.4k / -14.4k | +19k / 15.1k / -11.1k | REFERENCE |
| NT_W_G85_60 | 100 | 35.4 / $1418 | $1634k | 7% (353) / $46k | 0% / $-0k | +268k / 25.0k / -15.4k | +55k / 22.8k / -12.6k | +30k / 13.5k / -11.3k | PASS |
| TR50_1 | 102 | 38.7 / $1550 | $1860k | 0% (376) / $0k | 0% / $-0k | +313k / 34.9k / -15.7k | +88k / 20.8k / -12.7k | +35k / 10.4k / -9.1k | PASS |
| NT_TR50_1 | 106 | 42.6 / $1704 | $1955k | 0% (351) / $0k | 0% / $-0k | +310k / 32.5k / -15.7k | +88k / 21.1k / -10.4k | +28k / 10.4k / -7.3k | PASS |
| NT_W_TR50_1 | 110 | 42.6 / $1704 | $1955k | 0% (351) / $0k | 0% / $-0k | +310k / 32.5k / -15.7k | +88k / 21.1k / -10.4k | +28k / 10.4k / -7.3k | PASS |
**MF2 (target distance 120 pts)** ranked by DD (ALL), worst week, give-back $, DD L6M (rank sum), income last. Reference = fixed bracket / bare manager.
| setting | rank sum | give-back avg pts / $ per trade | give-back total | % >=50% target then LOSS (n) / $ lost | % >=75% then loss / $ lost | ALL net / DD / ww | L6M | L3M | verdict |
|---|---|---|---|---|---|---|---|---|---|
| NT_W_TR30_1 | 41 | 27.9 / $2234 | $2813k | 0% (183) / $-0k | 0% / $-0k | +287k / 34.8k / -14.2k | +47k / 16.0k / -10.0k | +20k / 16.0k / -7.1k | PASS |
| W_G85_60 | 62 | 28.3 / $2264 | $2888k | 5% (239) / $26k | 0% / $-0k | +296k / 34.5k / -14.3k | +50k / 26.1k / -14.3k | +9k / 18.7k / -7.5k | PASS |
| NT_W_G85_60 | 66 | 28.4 / $2271 | $2888k | 5% (239) / $26k | 0% / $-0k | +298k / 34.5k / -14.3k | +51k / 26.1k / -14.3k | +9k / 18.7k / -7.5k | PASS |
| W_G75_60 | 73 | 29.2 / $2332 | $2999k | 5% (240) / $26k | 0% / $-0k | +300k / 35.1k / -14.3k | +56k / 27.1k / -14.3k | +20k / 19.5k / -7.5k | PASS |
| NT_W_G75_60 | 78 | 29.7 / $2377 | $3023k | 5% (239) / $26k | 0% / $-0k | +316k / 35.1k / -14.3k | +52k / 27.1k / -14.3k | +9k / 19.5k / -7.5k | PASS |
| W_G67_60 | 87 | 29.7 / $2374 | $3069k | 5% (242) / $26k | 0% / $-0k | +301k / 35.1k / -14.3k | +64k / 27.6k / -14.3k | +31k / 19.8k / -7.5k | PASS |
| NT_W_G67_60 | 91 | 30.6 / $2446 | $3112k | 5% (239) / $26k | 0% / $-0k | +315k / 35.1k / -14.3k | +63k / 27.6k / -14.3k | +25k / 19.8k / -7.5k | PASS |
| FIXED/BARE | 102 | 30.6 / $2449 | $3216k | 12% (248) / $67k | 8% / $22k | +347k / 37.4k / -14.3k | +91k / 35.0k / -14.3k | +27k / 27.3k / -8.9k | REFERENCE |

PICKS (best by the 1752Z ranking; walk-forward judged on DD / worst week, 67 two-week periods better / equal / worse than the fixed bracket; prior-year ulcer band vs fixed):
* RDO4 MF1: **G=75/50 with target (W_G75_50)**: book max DD 36.6k -> 20.9k (-43%), worst week -16.1k -> -14.3k, give-back $2,022k -> $1,585k (-22%), trades that reached 50% of the target and then lost 17% -> 0% (395 trades, $123k lost -> $0), income 314k -> 279k (-11%); L6M DD 20.5k vs 16.4k fixed (a little worse recently), L3M DD 12.4k vs 15.1k. WF 45 / 34 / 21 (worse in only 21% of periods; better share 45% < 58%) = WEAK; bands 2023 +2% G, 2024 -7% G, 2025 -30% G. Same result without a target (NT_W_G75_50). G=85/50 is the lower-give-back neighbour (give-back $1,482k, DD 21.2k, income -16%).
* RDO5 MF2: **TR=30/1.0 without target (NT_W_TR30_1)**: book max DD 37.4k -> 34.8k (-7%), worst week -14.3k -> -14.2k, give-back $3,216k -> $2,813k (-13%), 'reached 50% then lost' 12% -> 0%, income 347k -> 287k (-17%); L6M DD 35.0k -> 16.0k (-54%), L3M DD 27.3k -> 16.0k. WF 60 / 16 / 24 = PASSES the 58% gate on DD / worst week; bands 2023 -19%, 2024 -3%, 2025 -8% (all GREEN). The G=75/30 ratchet (NY-FIB form) cuts L6M DD to 10.9k but costs 42% of the income (not PASS).
* RDO6 MF3 (60 / 60, target distance 60): the standard grid (section 8) has no setting that changes it materially (XI no-op); the wide grid is not run on it (target is not wide).

WHICH 30 NOV CONCLUSIONS CHANGE (EX_BOTH_EXITS.md / EX_OOS3.md ranked on income and return per DD, walk-forward on net): (1) "non-fixed exits do not improve the both-sided cells": on the wide-target RDO4 and RDO5 a give-back ratchet / trail DOES pass when ranked on DD, worst week and give-back, at -7% to -17% income; (2) "no exit passes walk-forward": on DD / worst week RDO5 TR30/1 passes (60%), RDO4 G75/50 is weak (45% better, 21% worse); (3) the give-back lock LT30 / LT50 of that page is the same family as G; its 4-of-10 helpful cells are consistent with this table. Those pages did not test G=keep/arm with 85% keeps, no-target trails, or the loss-side keys, so they do not cover this.

BUILD KEYS, real-size re-pick, wide-target books (order 1732Z / 1752Z; replaces the section 8 lines for MF1 / MF2):
```
MF1 RDO4 tm30 x2        bracket stop 60 / tgt 120   G=75/50 (target kept; NY-FIB form NT_ identical)  TR=-        CUTAT=15/-0.75  STK=-  RE=1   # WEAK (WF 45/34/21), DD -43%, worst wk +11%, give-back -22%, income -11%
MF2 RDO5 tm15 INV x4    bracket stop 30 / tgt 120   G=-  TR=30/1.0 NO-TARGET                          CUTAT=15/-0.50  STK=-  RE=1   # PASS (WF 60/16/24), DD -7%, L6M DD -54%, give-back -13%, income -17%
MF3 RDO6 wrenko_10 x2   bracket stop 60 / tgt 60    G=-  TR=-   (no setting changes it)               CUTAT=30/-0.50  STK=-  RE=1   # WEAK
MF4 RDO18 / MF5 RDO25   volume-clock books: NOT fitted further on T-record bars (1810Z); fit on run-merged bars when Asia_LINEUP_FROZEN_RM.json exists
```
Cost for the rest: RDO22 / 15 / 16 / 21 / 30 are in no carried lineup yet: 26 settings x 42 months = ~1.1k rows each, ~10 min each at the present ~150 rows per minute, about 1 h for the five, plus ~20 min to combine with the fitted session layers; the live trio's wide grid (MF1 target 80, MF2 60) is not needed (targets not wide).

## 10. Gate passers (Asia_GATE_PASS.csv: MX05, MX43, MX16, MX14, MX02) and RDO4 / RDO6: profit-side and loss-side BUILD KEYS (exact, 1-lot cell sets, 44 settings each incl. wide G/TR grid with and without target, 42m, in-sample, book-only; ranked DD, worst week, give-back, income last; PASS = all three better than the fixed bracket and income >= 80%). 'Neighbours' = next-ranked settings (G keep 67/75/85 x arm 30/40/50/60 grid, TR 30/50 x k 1/2). Gate's failing bracket steps: RDO4 e_t120_s120, RDO6 e_t60_s120 (keys fit on the base bracket only; not re-fit there). WF label WEAK if the better share < 58%.

```
RDO4 tm30  x2 (stop 60 / tgt 120)  G=75/50 (target kept)  TR=-  CUTAT=15/-0.75  STK=-  RE=1   # PASS, WEAK (WF 45/34/21), DD -43%, give-back -22%, income -11%; fit at base bracket, e_t120_s120 is the gate failing step
RDO6 wrenko_10 x2 (60 / 60)        G=-  TR=50/1.0 (target kept)  CUTAT=30/-0.50  STK=-  RE=1   # PASS, WEAK (WF 51/30/19), DD -7%, ww -16%, give-back -10%, income 0%; failing step e_t60_s120
```

MX05 (exact, 1 lot, target distance 120 pts, 42m, in-sample; ranked DD, worst wk, give-back, income last): KEY  G/TR: TR=30/1.0 NO-TARGET  | loss side: CUTAT=15/-0.50.
profit side NT_W_TR30_1: PASS; 2 of 38 settings PASS the rule. WF (67 two-week periods better/equal/worse on DD, ww): 40/43/16 = WEAK.
before (fixed bracket) ALL DD / ww / net 11.0k / -7.2k / +177k, give-back $975k, reach-50%-then-loss 16% ($55k); after 10.5k / -4.9k / +159k, give-back $922k, 0% ($-0k). L6M DD/ww/net before 11.0k / -7.2k / +40k after 6.8k / -4.9k / +48k.
neighbours/next-ranked (DD / ww / net): W_G85_30 8.8k / -3.9k / +103k; W_G67_30 9.2k / -3.5k / +117k; NT_W_G85_30 8.8k / -3.9k / +103k; NT_W_G67_30 9.2k / -3.5k / +120k
loss side best CUT15_50 (CUTAT=15/-0.50): DD 10.0k / -7.1k / +168k vs fixed 11.0k / -7.2k / +177k; WF 6/85/9.


MX43 (exact, 1 lot, target distance 120 pts, 42m, in-sample; ranked DD, worst wk, give-back, income last): KEY  G/TR: TR=50/1.0  | loss side: CUTAT=15/-0.50.
profit side TR50_1: PASS; 7 of 38 settings PASS the rule. WF (67 two-week periods better/equal/worse on DD, ww): 21/67/12 = WEAK.
before (fixed bracket) ALL DD / ww / net 14.5k / -7.2k / +163k, give-back $997k, reach-50%-then-loss 16% ($59k); after 13.3k / -5.8k / +154k, give-back $923k, 0% ($-0k). L6M DD/ww/net before 14.5k / -7.2k / +37k after 7.8k / -5.6k / +46k.
neighbours/next-ranked (DD / ww / net): W_G75_40 10.2k / -5.9k / +127k; W_G85_40 10.0k / -5.6k / +117k; NT_W_G85_40 10.0k / -5.6k / +117k; NT_W_G75_40 10.2k / -5.9k / +129k
loss side best CUT15_50 (CUTAT=15/-0.50): DD 13.9k / -7.1k / +150k vs fixed 14.5k / -7.2k / +163k; WF 6/85/9.


MX16 (exact, 1 lot, target distance 120 pts, 42m, in-sample; ranked DD, worst wk, give-back, income last): KEY  G/TR: G=85/50 TR=- (target kept)  | loss side: CUTAT=15/-0.50.
profit side W_G85_50: PASS; 6 of 38 settings PASS the rule. WF (67 two-week periods better/equal/worse on DD, ww): 39/34/27 = WEAK.
before (fixed bracket) ALL DD / ww / net 20.7k / -8.0k / +173k, give-back $1294k, reach-50%-then-loss 23% ($60k); after 13.1k / -6.2k / +140k, give-back $920k, 0% ($-0k). L6M DD/ww/net before 20.7k / -6.7k / +29k after 13.1k / -3.7k / +31k.
neighbours/next-ranked (DD / ww / net): W_G85_30 13.4k / -4.4k / +90k; NT_W_G85_30 13.4k / -4.4k / +92k; G75_30 13.9k / -4.5k / +96k; G75_30_TR50 13.9k / -4.5k / +96k
loss side best CUT15_50 (CUTAT=15/-0.50): DD 18.4k / -7.9k / +177k vs fixed 20.7k / -8.0k / +173k; WF 7/85/7.


MX14 (exact, 1 lot, target distance 120 pts, 42m, in-sample; ranked DD, worst wk, give-back, income last): KEY  G/TR: TR=30/1.0 NO-TARGET  | loss side: CUTAT=15/-0.50.
profit side NT_W_TR30_1: PASS; 3 of 38 settings PASS the rule. WF (67 two-week periods better/equal/worse on DD, ww): 52/30/18 = WEAK.
before (fixed bracket) ALL DD / ww / net 8.7k / -3.5k / +93k, give-back $800k, reach-50%-then-loss 12% ($16k); after 8.5k / -3.5k / +80k, give-back $697k, 0% ($-0k). L6M DD/ww/net before 8.6k / -3.5k / +25k after 4.0k / -2.5k / +14k.
neighbours/next-ranked (DD / ww / net): W_G85_30 8.7k / -3.9k / +51k; W_G67_30 9.2k / -3.4k / +64k; NT_W_G85_30 8.7k / -3.9k / +51k; NT_W_G67_30 9.2k / -3.4k / +66k
loss side best CUT15_50 (CUTAT=15/-0.50): DD 9.7k / -3.4k / +86k vs fixed 8.7k / -3.5k / +93k; WF 1/91/7.



MX02 (exact, 1 lot, target distance 40 pts, 42m, in-sample; ranked DD, worst wk, give-back, income last): KEY  G/TR: G=75/30 TR=- (target kept)  | loss side: CUTAT=30/-0.50.
profit side G75_30: NO PASS (best rank); 0 of 38 settings PASS the rule. WF (67 two-week periods better/equal/worse on DD, ww): 57/15/28 = WEAK.
before (fixed bracket) ALL DD / ww / net 8.5k / -5.1k / +104k, give-back $525k, reach-50%-then-loss 15% ($86k); after 8.2k / -2.7k / +29k, give-back $246k, 1% ($0k). L6M DD/ww/net before 8.5k / -3.8k / +15k after 8.2k / -2.6k / +2k.
neighbours/next-ranked (DD / ww / net): G75_30_TR50 8.2k / -2.7k / +29k; W_G85_30 8.2k / -2.6k / +24k; NT_W_G85_30 8.2k / -2.6k / +24k; NT_G75_30_TR50 8.2k / -2.7k / +29k
loss side best CUT30_50 (CUTAT=30/-0.50): DD 7.5k / -4.8k / +100k vs fixed 8.5k / -5.1k / +104k; WF 4/87/9.


## 11. THE FOUR-BOOK ASIA (build v61: MX43 + RDO6 + MX02 + MX16) as ONE exact lineup, 6 lots each, with the build keys (MX43 TR50/1.0 + CUTAT 15/-0.5; RDO6 TR50/1.0 + CUTAT 30/-0.5; MX02 CUTAT 30/-0.5; MX16 G85/50 + CUTAT 15/-0.5), bars as the gate sets (time rows first-record-time, RDO6 wrenko corrected scale, MX16 range bars), NO session layers and NO day rules (bare of day rules), exact engine, p484, 42m, in-sample. Weights searched on the 1-lot keyed profit-side daily series (CUTAT ignored in the search, linear), top two per total then run EXACT; min 1 lot per book. P0..P4 as EX_BARE; quarters Aug-Oct 2023 and Jan-Mar 2025.

| row (exact, real lots, in-sample) | ALL net | P0 / P1 / P2 / P3 / P4 (k) | P+ | worst period | max DD | worst week | Aug-Oct 23 net / DD | Jan-Mar 25 net / DD | L6M net / DD | L3M net / DD |
|---|---|---|---|---|---|---|---|---|---|---|
| LIVE trio BARE (18 lots) | +1918k | +837 / +293 / +181 / +185 / +195 | 5/5 | +181k | 116.1k | -76.0k | +27k / 49.6k | -60k / 116.1k | +858k / 108.0k | +201k / 108.0k |
| LIVE trio AS BUILT (18 lots) | +1070k | +455 / +166 / +131 / +79 / +77 | 5/5 | +77k | 51.1k | -36.5k | +42k / 20.5k | -8k / 42.4k | +443k / 31.3k | +82k / 31.3k |
| LIVE trio FITTED FL1 (18 lots) | +1071k | +480 / +161 / +123 / +75 / +74 | 5/5 | +74k | 51.1k | -36.0k | +41k / 20.5k | -17k / 47.5k | +468k / 27.0k | +96k / 21.6k |
| FOUR-BOOK MX43+RDO6+MX02+MX16, 6 lots each = 24, WITH keys (v61) | +2394k | +645 / +417 / +323 / +437 / +124 | 5/5 | +124k | 182.1k | -134.8k | +89k / 68.0k | +274k / 65.8k | +623k / 111.9k | +215k / 97.9k |
| four-book 24 lots, fixed brackets (no keys) | +2884k | +543 / +608 / +458 / +481 / +359 | 5/5 | +359k | 189.5k | -138.3k | +104k / 62.8k | +255k / 95.1k | +519k / 161.2k | +172k / 156.6k |
| four-book keys, searched weights 24 lots [3, 3, 10, 8] | +2250k | +469 / +392 / +297 / +507 / +158 | 5/5 | +158k | 141.9k | -115.1k | +67k / 72.7k | +291k / 57.6k | +427k / 124.5k | +140k / 105.2k |
| four-book keys, 2nd weights 24 lots [1, 4, 11, 8] | +2095k | +431 / +340 / +267 / +505 / +154 | 5/5 | +154k | 145.5k | -123.3k | +66k / 74.6k | +289k / 63.4k | +378k / 145.5k | +76k / 112.4k |
| four-book keys, searched weights 18 lots [1, 3, 8, 6] | +1707k | +357 / +275 / +212 / +401 / +143 | 5/5 | +143k | 102.9k | -88.4k | +53k / 53.8k | +221k / 46.8k | +320k / 90.1k | +85k / 82.7k |
| four-book keys, 2nd weights 18 lots [3, 2, 7, 6] | +1789k | +373 / +321 / +241 / +382 / +132 | 5/5 | +132k | 108.6k | -84.9k | +54k / 54.4k | +222k / 41.0k | +347k / 96.0k | +128k / 73.4k |

Reading, plainly: against the FITTED live trio (FL1, 51.1k max DD, -36.0k worst week, +1,071k) the four-book Asia at 6 lots each is WORSE on drawdown (182.1k, 3.6x) and worst week (-134.8k, 3.7x) and better on income (+2,394k, 2.2x); at equal lots (18) with the searched weights 1/3/8/6 it is still worse on DD (102.9k vs 51.1k) and worst week (-88.4k vs -36.0k) and better on income (+1,707k vs +1,071k, +59%) and on the worst quarters (Jan-Mar 2025 +221k vs live -17k; Aug-Oct 2023 +53k vs +41k). Against the live trio BARE (116.1k / -76.0k) the 18-lot four-book is lower on DD (-11%) but a worse worst week (-88.4k vs -76.0k). It is not a drawdown improvement over the layered live trio; it is an income and worst-quarter improvement. The keys help the four books at 24 lots vs fixed brackets (max DD 182.1k vs 189.5k, L6M DD 111.9k vs 161.2k, L3M 97.9k vs 156.6k) but cost 17% of income (+2,394k vs +2,884k) and P4 (+124k vs +359k): the keys are a recent-period gain. No session layers are applied here (sizer, halts, book lock): the live trio has them, so section 11b below tests the day-loss stop and stack cap on the four-book.
Best weights (MX43 / RDO6 / MX02 / MX16): 24 lots 3/3/10/8 (DD 141.9k, ww -115.1k, income +2,250k); 18 lots 1/3/8/6 (102.9k / -88.4k / +1,707k) or 3/2/7/6 (108.6k / -84.9k / +1,789k, better worst week and income). The search shifts weight into MX02 and MX16 (smaller DD per lot); note the weight search is on linear 1-lot series and the exact rows confirm it (24 lots: -22% DD vs equal 6/6/6/6).

## 11b. FIRST ANSWER on the four-book v61 mix (24 lots, with keys, exact, 42m, in-sample): the choppy-market ER sizer (SZW: lots x factor when ER(20, 5 min) is below the threshold, half-up, min 1) and the day-loss / stack-stop family, one layer at a time added to the keyed mix. Units scale with lots: DLA = per-book day loss halt in R (R = book stop x lots), DLB = stack day halt in $ per lot per book, STK = whole-stack day stop in R (R = per-book stop x lots = $7,200 here; levels 1.5 R .. 6 R), CG = skip after n same-side losses, SC = StackCut share. Cuts are vs the keyed mix (KEYS24).

| setting | ALL net | max DD | worst week | worst day | L6M net / DD | income cost | worst-week cut | worst-day cut | DD cut |
|---|---|---|---|---|---|---|---|---|---|
| none (KEYS24 reference) | +2394k | 182.1k | -134.8k | -77.2k | +623k / 111.9k | | | | |
| DLA.2 | +2313k | 147.1k | -104.4k | -38.6k | +539k / 135.6k | -3% | 23% | 50% | 19% |
| DLA.3 | +2330k | 153.6k | -113.7k | -43.4k | +547k / 131.9k | -3% | 16% | 44% | 16% |
| DLA.4 | +2302k | 171.2k | -121.7k | -49.8k | +549k / 132.4k | -4% | 10% | 36% | 6% |
| DLA.5 | +2359k | 166.1k | -113.8k | -54.1k | +613k / 120.0k | -1% | 16% | 30% | 9% |
| DLA.6 | +2404k | 166.0k | -118.6k | -61.0k | +627k / 116.7k | 0% | 12% | 21% | 9% |
| DLB.3 | +1818k | 157.7k | -106.5k | -29.9k | +297k / 157.7k | -24% | 21% | 61% | 13% |
| DLB.5 | +2240k | 167.7k | -103.0k | -41.6k | +493k / 161.5k | -6% | 24% | 46% | 8% |
| DLB.7 | +2396k | 165.4k | -118.1k | -64.1k | +623k / 111.9k | 0% | 12% | 17% | 9% |
| DLB.14 | +2347k | 172.5k | -125.1k | -67.5k | +605k / 121.0k | -2% | 7% | 12% | 5% |
| STK.1 | +1998k | 141.8k | -76.1k | -28.4k | +431k / 114.7k | -17% | 44% | 63% | 22% |
| STK.2 | +2037k | 170.9k | -89.4k | -31.6k | +358k / 157.1k | -15% | 34% | 59% | 6% |
| STK.4 | +2087k | 186.2k | -114.4k | -37.3k | +420k / 186.2k | -13% | 15% | 52% | -2% |
| STK.5 | +2274k | 168.8k | -99.5k | -41.1k | +517k / 168.8k | -5% | 26% | 47% | 7% |
| STK.6 | +2392k | 159.2k | -111.9k | -55.0k | +609k / 134.1k | -0% | 17% | 29% | 13% |
| CG.1 | +2222k | 162.2k | -109.1k | -51.7k | +529k / 139.4k | -7% | 19% | 33% | 11% |
| CG.2 | +2342k | 176.2k | -130.5k | -69.8k | +596k / 112.1k | -2% | 3% | 10% | 3% |
| CG.3 | +2399k | 182.1k | -134.8k | -77.2k | +636k / 104.5k | 0% | 0% | 0% | 0% |
| SC.1 | +2266k | 185.0k | -126.2k | -74.2k | +605k / 120.9k | -5% | 6% | 4% | -2% |
| SC.2 | +2198k | 188.3k | -122.0k | -72.5k | +593k / 123.9k | -8% | 9% | 6% | -3% |
| SC.3 | +2070k | 189.7k | -123.8k | -69.4k | +610k / 141.5k | -14% | 8% | 10% | -4% |
| SZW.1 | +2090k | 153.2k | -102.5k | -55.5k | +470k / 96.5k | -13% | 24% | 28% | 16% |
| SZW.2 | +1863k | 113.7k | -70.9k | -44.5k | +472k / 82.3k | -22% | 47% | 42% | 38% |
| SZW.3 | +1696k | 104.4k | -70.4k | -44.5k | +420k / 72.7k | -29% | 48% | 42% | 43% |
| SZW.4 | +2218k | 158.2k | -114.0k | -65.8k | +582k / 103.9k | -7% | 15% | 15% | 13% |

Reading: (a) ER sizer on the mix: SZW2 (ER < 0.30, lots x 0.5): DD -38%, worst week -47%, worst day -42% for -22% income and L6M DD 82.3k vs 111.9k (L6M net -24%); SZW3 (ER < 0.40, the live Asia value) DD -43%, worst week -48%, income -29%; SZW4 (< 0.30 x 0.75) DD -13% for -7% income; SZW1 (< 0.20 x 0.5) -16% DD for -13% income. The sizer is the strongest single DD cut, at a price over the 20% income rule except SZW1 / SZW4. (b) Day-loss stops: per-book DLA 1.5 R: worst day -50%, worst week -23%, DD -19%, income only -3% (best cost for the cut) but L6M DD worse (135.6k vs 111.9k) = a history cut, not a recent one; whole-stack STK 6 R ($43.2k): free (income -0%), DD -13%, worst week -17%, worst day -29%; STK 1.5 R: worst week -44%, worst day -63%, DD -22% for -17% income. DLB (per lot dollars) and CG 1-3 are weaker; SC (StackCut) does not help (DD +2..3%, income -5..-8%). (c) Not yet screened here: zones, book lock, CAP, no-trade set, DLC, one-re-entry (35 sets, 1.2k rows, queued class -3 / -5), then the joint.
Provisional BUILD KEYS (first answer, to be replaced by the joint): SZW2 [ER(20,5m) < 0.30 -> x0.5 half-up min 1] weak-pass on cost, STK 6R (whole-stack day loss stop -6.0 R) free, DLA 1.5R per book (-1.5R) cheap cut. In the live key language: SZW=2  STK=-6.0R  DLA=-1.5R.

## 11c. Session-layer SCREEN on the four-book keyed mix (24 lots, exact, 42m, in-sample; each row = ONE layer added to the keyed mix; cuts vs the keyed mix; units scale with lots: R, per-lot). Not screened: late-entry (no late-event files exist for the four new books; would need event variants), day profit cap = CAP (+R levels 1/5/7 shown), no-trade set = NTS.

| setting | ALL net | max DD | worst week | worst day | L6M net / DD | income cost | worst-week cut | worst-day cut | DD cut |
|---|---|---|---|---|---|---|---|---|---|
| none (KEYS24 reference) | +2394k | 182.1k | -134.8k | -77.2k | +623k / 111.9k | | | | |
| DLA.2 | +2313k | 147.1k | -104.4k | -38.6k | +539k / 135.6k | -3% | 23% | 50% | 19% |
| DLA.3 | +2330k | 153.6k | -113.7k | -43.4k | +547k / 131.9k | -3% | 16% | 44% | 16% |
| DLA.4 | +2302k | 171.2k | -121.7k | -49.8k | +549k / 132.4k | -4% | 10% | 36% | 6% |
| DLA.5 | +2359k | 166.1k | -113.8k | -54.1k | +613k / 120.0k | -1% | 16% | 30% | 9% |
| DLA.6 | +2404k | 166.0k | -118.6k | -61.0k | +627k / 116.7k | 0% | 12% | 21% | 9% |
| DLB.3 | +1818k | 157.7k | -106.5k | -29.9k | +297k / 157.7k | -24% | 21% | 61% | 13% |
| DLB.5 | +2240k | 167.7k | -103.0k | -41.6k | +493k / 161.5k | -6% | 24% | 46% | 8% |
| DLB.7 | +2396k | 165.4k | -118.1k | -64.1k | +623k / 111.9k | 0% | 12% | 17% | 9% |
| DLB.14 | +2347k | 172.5k | -125.1k | -67.5k | +605k / 121.0k | -2% | 7% | 12% | 5% |
| STK.1 | +1998k | 141.8k | -76.1k | -28.4k | +431k / 114.7k | -17% | 44% | 63% | 22% |
| STK.2 | +2037k | 170.9k | -89.4k | -31.6k | +358k / 157.1k | -15% | 34% | 59% | 6% |
| STK.4 | +2087k | 186.2k | -114.4k | -37.3k | +420k / 186.2k | -13% | 15% | 52% | -2% |
| STK.5 | +2274k | 168.8k | -99.5k | -41.1k | +517k / 168.8k | -5% | 26% | 47% | 7% |
| STK.6 | +2392k | 159.2k | -111.9k | -55.0k | +609k / 134.1k | -0% | 17% | 29% | 13% |
| CG.1 | +2222k | 162.2k | -109.1k | -51.7k | +529k / 139.4k | -7% | 19% | 33% | 11% |
| CG.2 | +2342k | 176.2k | -130.5k | -69.8k | +596k / 112.1k | -2% | 3% | 10% | 3% |
| CG.3 | +2399k | 182.1k | -134.8k | -77.2k | +636k / 104.5k | 0% | 0% | 0% | 0% |
| SC.1 | +2266k | 185.0k | -126.2k | -74.2k | +605k / 120.9k | -5% | 6% | 4% | -2% |
| SC.2 | +2198k | 188.3k | -122.0k | -72.5k | +593k / 123.9k | -8% | 9% | 6% | -3% |
| SC.3 | +2070k | 189.7k | -123.8k | -69.4k | +610k / 141.5k | -14% | 8% | 10% | -4% |
| SZW.1 | +2090k | 153.2k | -102.5k | -55.5k | +470k / 96.5k | -13% | 24% | 28% | 16% |
| SZW.2 | +1863k | 113.7k | -70.9k | -44.5k | +472k / 82.3k | -22% | 47% | 42% | 38% |
| SZW.3 | +1696k | 104.4k | -70.4k | -44.5k | +420k / 72.7k | -29% | 48% | 42% | 43% |
| SZW.4 | +2218k | 158.2k | -114.0k | -65.8k | +582k / 103.9k | -7% | 15% | 15% | 13% |
| NTS.1 | +2215k | 152.1k | -108.4k | -77.2k | +556k / 106.9k | -7% | 20% | 0% | 16% |
| NTS.2 | +2394k | 182.1k | -134.8k | -77.2k | +623k / 111.9k | 0% | 0% | 0% | 0% |
| BL.1 | +2054k | 164.7k | -114.1k | -71.6k | +569k / 92.1k | -14% | 15% | 7% | 10% |
| BL.3 | +2347k | 168.8k | -121.4k | -73.9k | +632k / 96.9k | -2% | 10% | 4% | 7% |
| BL.5 | +2360k | 182.1k | -134.8k | -77.2k | +657k / 97.2k | -1% | 0% | 0% | 0% |
| BL.9 | +2407k | 182.1k | -134.8k | -77.2k | +644k / 111.9k | 1% | 0% | 0% | 0% |
| CAP.1 | +2403k | 172.6k | -125.2k | -67.6k | +623k / 111.9k | 0% | 7% | 12% | 5% |
| CAP.5 | +2390k | 164.3k | -116.9k | -53.3k | +604k / 110.9k | -0% | 13% | 31% | 10% |
| CAP.7 | +2403k | 172.6k | -125.2k | -67.6k | +623k / 111.9k | 0% | 7% | 12% | 5% |
| DLC.2 | +2439k | 164.8k | -114.0k | -53.4k | +660k / 114.7k | 2% | 15% | 31% | 10% |
| DLC.4 | +2385k | 172.6k | -125.2k | -67.6k | +602k / 119.6k | -0% | 7% | 12% | 5% |
| DLC.6 | +2414k | 189.6k | -137.7k | -70.0k | +668k / 109.9k | 1% | -2% | 9% | -4% |
| DLA.1 | +1875k | 160.1k | -96.1k | -30.2k | +321k / 160.1k | -22% | 29% | 61% | 12% |
| DLB.1 | +1229k | 129.6k | -65.9k | -17.5k | +276k / 121.0k | -49% | 51% | 77% | 29% |
| DLB.2 | +1700k | 173.1k | -88.2k | -23.7k | +327k / 173.1k | -29% | 35% | 69% | 5% |
| ZONE.MF1.2 | +2329k | 167.1k | -123.3k | -77.2k | +570k / 116.1k | -3% | 8% | 0% | 8% |
| ZONE.MF1.5 | +2257k | 152.2k | -112.1k | -77.2k | +523k / 117.8k | -6% | 17% | 0% | 16% |
| ZONE.MF1.7 | +2370k | 172.7k | -129.0k | -77.2k | +599k / 112.5k | -1% | 4% | 0% | 5% |
| ZONE.MF2.2 | +2348k | 164.7k | -116.9k | -73.6k | +613k / 104.2k | -2% | 13% | 5% | 10% |
| ZONE.MF2.5 | +2279k | 161.8k | -113.2k | -70.0k | +625k / 104.1k | -5% | 16% | 9% | 11% |
| ZONE.MF2.7 | +2351k | 168.0k | -120.7k | -77.2k | +609k / 111.4k | -2% | 10% | 0% | 8% |
| ZONE.MF3.2 | +2300k | 178.6k | -131.3k | -77.2k | +615k / 106.4k | -4% | 3% | 0% | 2% |
| ZONE.MF3.5 | +2181k | 175.1k | -127.8k | -77.2k | +593k / 101.2k | -9% | 5% | 0% | 4% |
| ZONE.MF3.7 | +2335k | 178.6k | -131.3k | -77.2k | +616k / 105.2k | -2% | 3% | 0% | 2% |
| ZONE.MF4.2 | +2287k | 178.1k | -131.8k | -77.2k | +584k / 112.1k | -4% | 2% | 0% | 2% |
| ZONE.MF4.5 | +2195k | 174.2k | -128.9k | -77.2k | +561k / 118.9k | -8% | 4% | 0% | 4% |
| ZONE.MF4.7 | +2340k | 179.1k | -131.8k | -77.2k | +602k / 113.6k | -2% | 2% | 0% | 2% |
| RE0.MF1.0 | +2505k | 193.1k | -140.2k | -77.2k | +685k / 119.4k | 5% | -4% | 0% | -6% |
| RE0.MF2.0 | +2531k | 188.7k | -133.1k | -77.2k | +618k / 109.3k | 6% | 1% | 0% | -4% |
| RE0.MF3.0 | +2430k | 184.1k | -136.8k | -79.2k | +669k / 105.5k | 2% | -1% | -3% | -1% |
| RE0.MF4.0 | +2462k | 172.2k | -122.4k | -70.4k | +617k / 126.6k | 3% | 9% | 9% | 5% |

Free (income within 3%) and cutting DD: DLC2 (halt a book after 2 consecutive full-stop losses): +2% income, DD -10%, worst week -15%, worst day -31%; CAP5 (day profit cap +5R): 0% income, DD -10%, worst week -13%, worst day -31%; BL3 (BookLock arm 1.5R?, give-back table value 3): -2% income, DD -7%, L6M DD 96.9k (-13%); STK6 (whole-stack -6R): 0% income, DD -13%; DLA 1.5R per book: -3% income, DD -19%, worst day -50% (but L6M DD 135.6k, worse). Costly: ER sizer SZW2 -22% income for DD -38% / worst week -47%; DLB1 -49%; STK 1.5R -17%; DLA1 -22%. Zones per book: small and mostly negative (income -1 to -9%, DD -2% to -17%; ZONE MF1 5: DD -16% for -6%). One-re-entry OFF (RE0): income +2 to +6% but DD +1..+6% worse except MF4 (DD -5%, ww -9%, L6M DD 126.6k worse): the re-entry stays ON. NTS1 (no-trade-set halving 0.5): -7% income, DD -16%, ww -20%. These are single-layer rows; the joint, weights, bracket re-fit and causal walk-forward follow (stages 1-4).

## 11d. Sizer SZW3 (ER(20) of 5-min closes < 0.40 -> lots x 0.5 half-up min 1, the live v62 default) combined with the free layers, on the KEYED four-book mix, exact, real size, 42m, in-sample. R (stack stop, cap) = median over the four books of stop x $20 x lots = $7,200 at 6 lots each, $3,600 at 3/2/7/6. Rule text in the MORNING.md 00:20Z LEAD NOTE.

| row | ALL net | max DD | worst week | worst day | L6M net / DD | L3M net / DD | Aug-Oct 23 net / DD | Jan-Mar 25 net / DD |
|---|---|---|---|---|---|---|---|---|
| 24 lots keyed, no layers | +2394k | 182.1k | -134.8k | -77.2k | +623k / 111.9k | +215k / 97.9k | +89k / 68.0k | +274k / 65.8k |
| 24 lots + SZ | +1696k | 104.4k | -70.4k | -44.5k | +420k / 72.7k | +159k / 56.4k | +60k / 35.1k | +201k / 44.2k |
| 24 lots + SZ + DLC2 | +1697k | 94.4k | -56.5k | -29.0k | +440k / 74.3k | +154k / 58.8k | +60k / 35.1k | +188k / 54.5k |
| 24 lots + SZ + STK6 | +1696k | 104.4k | -70.4k | -44.5k | +420k / 72.7k | +159k / 56.4k | +60k / 35.1k | +201k / 44.2k |
| 24 lots + SZ + DLC2 + STK6 | +1697k | 94.4k | -56.5k | -29.0k | +440k / 74.3k | +154k / 58.8k | +60k / 35.1k | +188k / 54.5k |
| 24 lots + SZ + DLC2 + CAP5 + STK6 | +1697k | 94.4k | -56.5k | -29.0k | +440k / 74.3k | +154k / 58.8k | +60k / 35.1k | +188k / 54.5k |
| 18 lots 3/2/7/6 keyed, no layers | +1789k | 108.6k | -84.9k | -41.5k | +347k / 96.0k | +128k / 73.4k | +54k / 54.4k | +222k / 41.0k |
| 18 lots 3/2/7/6 + SZ | +1336k | 66.1k | -50.3k | -26.6k | +273k / 60.6k | +114k / 45.9k | +35k / 31.6k | +158k / 28.5k |
| 18 lots 3/2/7/6 + SZ + DLC2 | +1323k | 66.6k | -46.7k | -25.8k | +289k / 59.5k | +113k / 46.6k | +35k / 31.6k | +145k / 37.2k |
| 18 lots 3/2/7/6 + SZ + STK6 | +1334k | 66.1k | -47.9k | -26.1k | +271k / 60.5k | +111k / 45.9k | +35k / 31.6k | +158k / 28.5k |
| 18 lots 3/2/7/6 + SZ + DLC2 + STK6 | +1319k | 66.6k | -46.7k | -25.7k | +287k / 59.5k | +112k / 46.6k | +35k / 31.6k | +145k / 37.2k |
| 18 lots 3/2/7/6 + SZ + DLC2 + CAP5 + STK6 | +1299k | 74.4k | -50.4k | -25.0k | +263k / 74.4k | +97k / 48.6k | +35k / 31.6k | +145k / 37.7k |

Reading: with the sizer ON, the whole-stack stop (6R) and the day profit cap (5R) are inert at 24 lots (identical rows) and almost inert at 18 lots; DLC2 (per-book halt after 2 consecutive full stops) is the layer that still works: at 24 lots DD 104.4k -> 94.4k (-10%), worst week -70.4k -> -56.5k (-20%), worst day -44.5k -> -29.0k (-35%), income +0.0%; at 18 lots worst week -50.3k -> -46.7k, worst day -26.6k -> -25.8k, DD flat (66.1k -> 66.6k), income -1%. CAP5 makes the 18-lot mix worse (DD 74.4k, income -2%). RECOMMENDED for tonight: SZW3 + DLC2 + STK -6R (STK costs nothing and is the stack backstop; at 18 lots it trims the worst week -50.3k -> -47.9k alone). BUILD KEY: SZW=3  DLC=2 (per-book, halt after 2 consecutive full-stop losses, rest of session, open trade runs)  STK=-6.0R with R = median stop x 20 x median lots per book (= \$7,200 at 6 lots; \$3,600 at 3/2/7/6)  CAP=off. Sizer costs income: 24 lots +2,394k -> +1,696k (-29%), DD 182.1k -> 104.4k (-43%), worst week -134.8k -> -70.4k (-48%), worst day -77.2k -> -44.5k (-42%); 18 lots +1,789k -> +1,336k (-25%), DD 108.6k -> 66.1k (-39%), worst week -84.9k -> -50.3k (-41%), worst day -41.5k -> -26.6k (-36%). WF label: single full-sample runs, no refit walk-forward yet (WEAK-unknown); DLC2 recents: L6M DD 74.3k vs 72.7k (flat), Jan-Mar 2025 DD worse (54.5k vs 44.2k).

## 12. STAGE 1b: trail / give-back (profit) and loss-side re-fit AT the top brackets per book (exact 1-lot single-book, 42m, in-sample; 57 sets per book = base + 2 top brackets x (14 profit incl. NT forms + 5 loss); reference = the base bracket WITH the build key; ranked DD, worst week, L6M / L3M DD, give-back, then income; PASS = DD, worst week, give-back all better and income >= 80% of the reference).

== MX16
| bracket (stop x / tgt x), side, setting | rank | ALL net / DD / ww | L6M net / DD | L3M DD | give-back | PASS vs base-bracket build key | WF vs ref |
|---|---|---|---|---|---|---|---|
| REF base bracket + build key | | +139k / 11.8k / -6.2k | +33k / 11.8k | 4.5k | $910k | | |
| 1.5x / 0.5, P, W_G75_30 | 37 | +50k / 9.1k / -3.9k | +8k / 5.2k | 4.9k | $486k | - | 52/9/39 |
| 1.5x / 0.5, P, NT_W_G75_30 | 40 | +59k / 9.4k / -3.9k | +6k / 5.2k | 4.9k | $488k | - | 52/9/39 |
| 1.5x / 0.5, P, W_G85_50 | 48 | +85k / 9.9k / -5.5k | +14k / 7.2k | 3.6k | $615k | - | 43/15/42 |
| 1.5x / 0.5, P, NT_W_G85_50 | 49 | +91k / 9.9k / -5.5k | +14k / 7.2k | 3.6k | $612k | - | 45/13/42 |
| 1.5x / 0.5, P, NT_W_G85_30 | 50 | +45k / 10.0k / -4.0k | +3k / 5.5k | 4.9k | $445k | - | 51/13/36 |
| 1.5x / 0.5, L, CUT30_50 | 51 | +94k / 9.8k / -5.9k | +18k / 6.3k | 3.7k | $610k | - | 45/12/43 |
| 1.5x / 0.5, P, W_G85_30 | 52 | +38k / 10.0k / -4.0k | +2k / 5.9k | 4.9k | $449k | - | 51/13/36 |
| 1.5x / 0.75, P, W_G85_30 | 53 | +80k / 11.9k / -5.9k | +17k / 5.9k | 2.8k | $576k | - | 45/13/42 |
(57 of 57 sets done)

== MX43
| bracket (stop x / tgt x), side, setting | rank | ALL net / DD / ww | L6M net / DD | L3M DD | give-back | PASS vs base-bracket build key | WF vs ref |
|---|---|---|---|---|---|---|---|
| REF base bracket + build key | | +138k / 14.7k / -5.7k | +39k / 8.4k | 6.0k | $917k | | |
| 0.5x / 1.5, P, TR30_1 | 26 | +92k / 9.1k / -4.2k | +18k / 7.4k | 5.4k | $734k | - | 60/13/27 |
| 0.5x / 1.5, P, NT_TR30_1 | 35 | +93k / 9.1k / -4.2k | +18k / 8.0k | 5.4k | $736k | - | 60/13/27 |
| 0.5x / none, L, STK30_25 | 68 | +83k / 10.7k / -4.2k | +14k / 10.7k | 5.4k | $673k | - | 61/15/24 |
| 0.5x / 1.5, P, W_G75_30 | 69 | +98k / 8.7k / -5.0k | +18k / 8.0k | 6.3k | $673k | - | 61/12/27 |
| 0.5x / 1.5, P, NT_W_G75_30 | 74 | +95k / 8.7k / -5.0k | +18k / 8.0k | 6.3k | $675k | - | 61/12/27 |
| 0.5x / none, L, CUT30_50 | 76 | +104k / 10.6k / -4.2k | +11k / 10.6k | 5.4k | $748k | - | 58/13/28 |
| 0.5x / 1.5, P, TR50_1 | 83 | +106k / 10.7k / -4.4k | +17k / 10.7k | 5.4k | $809k | - | 58/9/33 |
| 0.5x / none, P, TR50_1 | 90 | +101k / 11.1k / -4.2k | +12k / 11.1k | 5.4k | $748k | - | 60/15/25 |
(57 of 57 sets done)

== RDO6
| bracket (stop x / tgt x), side, setting | rank | ALL net / DD / ww | L6M net / DD | L3M DD | give-back | PASS vs base-bracket build key | WF vs ref |
|---|---|---|---|---|---|---|---|
| REF base bracket + build key | | +126k / 12.8k / -8.0k | +50k / 7.2k | 6.7k | $930k | | |
| 1.5x / 0.5, P, NT_W_G67_50 | 37 | +54k / 10.0k / -3.4k | +9k / 6.8k | 3.1k | $393k | - | 63/15/22 |
| 1.5x / 0.5, P, NT_W_G75_50 | 37 | +49k / 10.1k / -3.5k | +8k / 6.4k | 3.4k | $355k | - | 63/13/24 |
| 1.5x / 0.5, P, NT_W_G85_50 | 42 | +38k / 11.0k / -3.6k | +6k / 6.9k | 3.3k | $324k | - | 63/13/24 |
| 1.5x / 0.5, P, TR50_1 | 43 | +113k / 9.7k / -3.3k | +36k / 6.2k | 3.9k | $585k | PASS | 46/22/31 |
| 1.5x / 0.5, P, W_G75_50 | 45 | +44k / 12.8k / -3.2k | +7k / 6.3k | 3.4k | $350k | - | 64/12/24 |
| 1.5x / 0.5, P, W_G67_50 | 48 | +46k / 12.7k / -3.4k | +9k / 6.7k | 3.1k | $376k | - | 61/18/21 |
| 1.5x / 0.5, L, CUT30_50 | 49 | +113k / 9.7k / -3.3k | +36k / 6.2k | 3.9k | $585k | PASS | 46/22/31 |
| 1.5x / 0.5, P, TR30_1 | 52 | +113k / 9.8k / -3.3k | +34k / 6.9k | 3.8k | $582k | PASS | 46/21/33 |
(57 of 57 sets done)

== MX02
| bracket (stop x / tgt x), side, setting | rank | ALL net / DD / ww | L6M net / DD | L3M DD | give-back | PASS vs base-bracket build key | WF vs ref |
|---|---|---|---|---|---|---|---|
| REF base bracket + build key | | +100k / 7.5k / -4.8k | +8k / 7.5k | 6.9k | $523k | | |
| 1x / 1.0, P, W_G75_30 | 52 | +29k / 8.4k / -2.2k | +1k / 8.4k | 3.9k | $246k | - | 55/16/28 |
| 1x / 1.0, P, NT_W_G75_30 | 55 | +29k / 8.4k / -2.2k | +1k / 8.4k | 3.9k | $247k | - | 55/16/28 |
| 1x / 1.0, P, W_G85_30 | 59 | +23k / 8.5k / -2.1k | -0k / 8.5k | 4.0k | $224k | - | 54/21/25 |
| 0.5x / 0.75, L, CUT30_50 | 62 | +68k / 5.8k / -3.0k | +11k / 3.1k | 2.8k | $397k | - | 49/19/31 |
| 1x / 1.0, P, NT_W_G85_30 | 64 | +23k / 8.5k / -2.1k | -0k / 8.5k | 4.0k | $224k | - | 54/21/25 |
| 0.5x / 0.75, L, CUT30_75 | 71 | +72k / 6.4k / -3.4k | +10k / 3.1k | 3.0k | $400k | - | 52/15/33 |
| 0.5x / 0.75, L, CUT15_75 | 75 | +70k / 6.4k / -3.4k | +8k / 3.4k | 3.4k | $400k | - | 51/16/33 |
| 0.5x / 0.75, L, CUT15_50 | 75 | +65k / 7.0k / -3.4k | +9k / 3.6k | 3.4k | $397k | - | 49/22/28 |
(57 of 57 sets done)

VERDICTS per book (plain): 
* MX16 (120/30): NO setting at any of the three brackets PASSES the 80%-income rule. Base bracket + G=85/50 + CUTAT 15/-0.50 (the build key) stays. The nearest: stop x1.5 / target x0.5 (45 / 60) with G=75/30: DD 9.1k (-23%), worst week -3.9k (-37%), give-back $486k (-47%), L6M DD 5.2k, but income +50k (-64%): a safety option, not a key. 
* MX43 (120/60): base + TR=50/1.0 + CUTAT 15/-0.50 stays (nothing passes). The bracket stop 30 / target 180 (0.5x / 1.5x) with TR=30/1.0 gives DD 9.1k (-38%), worst week -4.2k (-26%), give-back $734k (-20%) at income +92k (-33%), WF 60/13/27 = passes the 58% WF gate but fails the income rule; shown as the safety alternative.
* RDO6 (60/60): only stop x1.5 / target x0.5 (90 / 30) PASSES (TR=50/1.0 key unchanged: +113k, -10% income, DD 9.7k, worst week -3.3k, give-back $585k, WF 46/22/31 WEAK) = NOT CLEARED, needs EX-GATE's re-run at that bracket; the G keys at that bracket cut give-back to $350-390k but cost 57-61% of income. Base bracket stays tonight.
* MX02 (40/60, CUTAT only): NO trail passes at the 40/60 bracket: G=75/30 halves give-back ($523k -> $246k) and worst week (-4.8k -> -2.2k) for -71% income and DD 8.4k (worse than 7.5k). At the tighter bracket stop x0.5 / target x0.75 (30 / 30) the loss side CUTAT 30/-0.50: DD 5.8k (-23%), worst week -3.0k (-38%), give-back $397k (-24%), income +68k (-32%), WF 49/19/31 WEAK: not a pass; base stays with CUTAT=30/-0.50 and no trail.
Trailing stops that PASS: only at RDO6 (90/30 bracket, uncleared) and the earlier per-book sections 9-10 results (RDO4, MX05/43/16/14). The grid at the other brackets shows the ratchets trade 30-70% of income for DD: so the fixed-pick recommendation of section 10 stands.

## 13. Asia v66 baseline (MX02 x5, MX16 x3, N0122 x3, N0083 x7 = 18 lots, keys as fitted, SZW3 + DLC(family key 2 = HALT AFTER 3 CONSECUTIVE FULL STOPS) + STK -6R): exact, real size, in-sample. Baseline +1,013k / DD 50.6k / worst week -44.2k / worst day -15.0k. NOTE: the layer table's DLC2 is N = 3 consecutive full-stop losses (DLC1 = 2): corrected 02:20Z.

### 13.1 Prior periods and calendar years (15-30% not-a-disaster band: a period passes if its max DD <= 1.30 x the full-sample DD = 65.8k and its net > 0)
ALL: net 1013k DD 50.6k ww -44.2k
| period | net | max DD in period | DD / full-sample DD | worst week | worst day | FL1 net / DD | status vs band (DD <= 1.30 x 50.6k = 65.8k and net > 0) |
|---|---|---|---|---|---|---|---|
| P0 | +190k | 25.6k | 51% | -18.3k | -12.2k | +480k / 27.0k | inside |
| P1 | +204k | 50.6k | 100% | -44.2k | -11.0k | +161k / 39.8k | inside |
| P2 | +146k | 36.0k | 71% | -24.8k | -15.0k | +123k / 40.4k | inside |
| P3 | +202k | 23.1k | 46% | -9.8k | -12.2k | +75k / 47.5k | inside |
| P4 | +126k | 33.8k | 67% | -19.6k | -12.0k | +74k / 48.9k | inside |
| 2023 | +66k | 35.8k | 71% | -18.1k | -10.9k | +47k / 51.1k | inside |
| 2024 | +209k | 33.8k | 67% | -19.6k | -12.2k | +242k / 48.9k | inside |
| 2025 | +359k | 36.0k | 71% | -24.8k | -15.0k | +168k / 50.3k | inside |
| 2026 | +379k | 50.6k | 100% | -44.2k | -12.2k | +615k / 39.8k | inside |

### 13.2 v66 layer variants (worst-week fix) and N0097 additions, and exact OOS picks (exact, real size, keys + layers; baseline = 5/3/3/7 with SZW3 + DLC N=3 + STK -6R). Lot vectors: MX02 / MX16 / N0122 / N0083 (+ N0097): N97_a 5/3/3/7 + 2 = 20 lots; N97_b 4/3/3/6 + 2; N97_c 5/2/3/6 + 2; N97_d 4/2/3/7 + 2 (18 lots each, b-d). OOS_A = 5/6/0/7 (chosen on P1..P4), OOS_C = MX43 0, RDO6 3, N0122 5, N0083 7, MX16 3, MX02 0 (chosen on P0 + P2 + P4).

| row | ALL net | max DD | worst week | worst day | 2nd worst week | L6M net / DD | L3M net / DD |
|---|---|---|---|---|---|---|---|
| v66 baseline 5/3/3/7 (DLC N=3, SZW3, STK-6R) | +1013k (+0%) | 50.6k | -44.2k | -15.0k | -24.8k | +184k / 25.6k | +64k / 25.6k |
| V_DLC1 | +1008k (-0%) | 52.7k | -46.9k | -15.9k | -26.0k | +181k / 29.3k | +52k / 29.3k |
| V_SZ4 | +1087k (+7%) | 60.8k | -54.0k | -17.5k | -29.1k | +197k / 33.9k | +57k / 33.9k |
| V_STK5 | +1007k (-1%) | 50.6k | -44.2k | -15.9k | -24.8k | +178k / 31.5k | +58k / 31.5k |
| V_STK4 | +960k (-5%) | 55.9k | -49.4k | -14.3k | -24.8k | +164k / 34.1k | +60k / 29.6k |
| V_DLC1_STK5 | +1008k (-0%) | 52.7k | -46.9k | -15.9k | -26.0k | +181k / 29.3k | +52k / 29.3k |
| N97_a | +1086k (+7%) | 51.8k | -45.3k | -15.0k | -28.8k | +200k / 26.7k | +62k / 26.7k |
| N97_b | +960k (-5%) | 45.8k | -38.9k | -11.9k | -25.7k | +185k / 22.0k | +60k / 21.1k |
| N97_c | +912k (-10%) | 42.7k | -40.0k | -14.2k | -26.6k | +157k / 24.5k | +42k / 24.0k |
| N97_d | +885k (-13%) | 42.2k | -36.7k | -13.8k | -23.5k | +163k / 20.5k | +49k / 20.5k |
| OOS_A | +1028k (+1%) | 59.7k | -33.1k | -18.6k | -27.8k | +184k / 59.7k | +82k / 36.8k |
| OOS_C | +1017k (+0%) | 66.4k | -45.2k | -18.7k | -25.1k | +283k / 33.6k | +75k / 28.4k |

### 13.3 EX-GATE add-on cells (Asia_GATE_V3C_exact.csv) judged on the v66 baseline
Linear equal-DD screen (1-lot keyed baseline series + exact 1-lot add-on, no layers; baseline scaled to hold its DD; scaling capped at 1.0 so a DD-lowering add-on is not credited extra):

baseline (linear 1-lot keyed, no layers) net 1529k DD 76.5k ww -64.8k L6M DD 39.5k
| add-on | lots | net | DD | worst wk | L6M DD | equal-DD version: baseline x f, net / worst wk / L6M DD | income gain at equal DD |
|---|---|---|---|---|---|---|---|
| V3C02 | +2 | +1621k | 75.1k | -66.7k | 42.4k | f=1.00: +1621k / -66.7k / 42.4k | +6.0% |
| V3C02 | +3 | +1667k | 74.4k | -67.7k | 44.1k | f=1.00: +1667k / -67.7k / 44.1k | +9.0% |
| V3C02 | +4 | +1713k | 73.8k | -68.6k | 46.1k | f=1.00: +1713k / -68.6k / 46.1k | +12.0% |
| V3B12 | +2 | +1795k | 75.5k | -72.1k | 48.8k | f=1.00: +1795k / -72.1k / 48.8k | +17.4% |
| V3B12 | +3 | +1927k | 77.5k | -75.7k | 53.4k | f=0.98: +1902k / -74.7k / 52.8k | +24.4% |
| V3B12 | +4 | +2060k | 82.0k | -79.3k | 60.1k | f=0.91: +1928k / -73.7k / 57.5k | +26.1% |
| V3C10 | +2 | +1786k | 73.0k | -66.2k | 53.5k | f=1.00: +1786k / -66.2k / 53.5k | +16.8% |
| V3C10 | +3 | +1915k | 73.3k | -67.0k | 65.6k | f=1.00: +1915k / -67.0k / 65.6k | +25.2% |
| V3C10 | +4 | +2043k | 78.7k | -67.7k | 78.3k | f=0.93: +1942k / -63.3k / 76.5k | +27.0% |
| V3B02 | +2 | +1685k | 82.4k | -68.7k | 38.2k | f=0.92: +1567k / -63.7k / 35.3k | +2.5% |
| V3B02 | +3 | +1764k | 85.5k | -70.7k | 38.5k | f=0.88: +1573k / -62.6k / 33.8k | +2.9% |
| V3B02 | +4 | +1842k | 89.9k | -72.6k | 38.8k | f=0.82: +1559k / -60.6k / 31.9k | +2.0% |
| V3B03 | +2 | +1729k | 79.7k | -67.3k | 49.9k | f=0.96: +1664k / -64.5k / 48.2k | +8.8% |
| V3B03 | +3 | +1829k | 81.6k | -68.5k | 55.2k | f=0.93: +1725k / -64.0k / 52.6k | +12.8% |
| V3B03 | +4 | +1929k | 83.6k | -69.7k | 60.6k | f=0.91: +1786k / -63.6k / 56.9k | +16.8% |
| V3B14 | +2 | +1714k | 68.1k | -59.6k | 49.3k | f=1.00: +1714k / -59.6k / 49.3k | +12.1% |
| V3B14 | +3 | +1806k | 65.9k | -57.0k | 56.8k | f=1.00: +1806k / -57.0k / 56.8k | +18.1% |
| V3B14 | +4 | +1899k | 72.1k | -54.5k | 64.2k | f=1.00: +1899k / -54.5k / 64.2k | +24.2% |
| V3B16 | +2 | +1637k | 79.8k | -65.3k | 38.2k | f=0.96: +1570k / -62.4k / 36.6k | +2.7% |
| V3B16 | +3 | +1692k | 81.8k | -65.5k | 38.4k | f=0.93: +1584k / -60.9k / 35.8k | +3.6% |
| V3B16 | +4 | +1746k | 83.8k | -65.7k | 38.6k | f=0.90: +1598k / -59.5k / 34.9k | +4.5% |
| V3B13 | +2 | +1731k | 81.5k | -67.3k | 43.0k | f=0.93: +1629k / -62.9k / 40.8k | +6.5% |
| V3B13 | +3 | +1832k | 84.4k | -68.5k | 47.7k | f=0.90: +1672k / -61.7k / 44.1k | +9.3% |
| V3B13 | +4 | +1933k | 87.3k | -69.7k | 52.3k | f=0.86: +1715k / -60.5k / 49.2k | +12.2% |
| V3B07 | +2 | +1633k | 78.3k | -65.9k | 44.9k | f=0.98: +1597k / -64.4k / 44.0k | +4.4% |
| V3B07 | +3 | +1685k | 79.2k | -66.5k | 47.7k | f=0.96: +1631k / -64.2k / 46.3k | +6.6% |
| V3B07 | +4 | +1737k | 80.1k | -67.0k | 50.4k | f=0.95: +1665k / -64.0k / 48.5k | +8.9% |
| V3C07 | +2 | +1612k | 87.4k | -71.5k | 41.9k | f=0.86: +1393k / -62.2k / 36.5k | -8.9% |
| V3C07 | +3 | +1654k | 92.9k | -74.8k | 44.0k | f=0.79: +1325k / -60.9k / 35.9k | -13.3% |
| V3C07 | +4 | +1695k | 98.4k | -78.2k | 46.1k | f=0.71: +1257k / -59.6k / 42.1k | -17.8% |
| V3B00 | +2 | +1706k | 79.9k | -68.8k | 40.9k | f=0.95: +1634k / -65.7k / 39.0k | +6.9% |
| V3B00 | +3 | +1795k | 83.6k | -70.7k | 41.6k | f=0.90: +1645k / -64.4k / 37.7k | +7.6% |
| V3B00 | +4 | +1884k | 87.3k | -72.7k | 42.3k | f=0.85: +1656k / -63.0k / 36.7k | +8.3% |

Exact (keys + SZW3 + DLC N=3 + STK-6R), baseline 5/3/3/7 + the add-on lots:

| row (v66 baseline 5/3/3/7 + add-on lots, keys + layers, exact) | ALL net | max DD | worst week | worst day | L6M net / DD | L3M net / DD |
|---|---|---|---|---|---|---|
| v66 baseline 18 lots | +1013k (+0%) | 50.6k | -44.2k | -15.0k | +184k / 25.6k | +64k / 25.6k |
| A_V3B14_3 | +1250k (+23%) | 47.2k | -39.7k | -16.7k | +238k / 40.8k | +78k / 40.8k |
| A_V3C02_3 | +1132k (+12%) | 50.7k | -46.7k | -15.0k | +214k / 29.6k | +72k / 29.6k |
| A_V3B12_2 | +1232k (+22%) | 48.8k | -45.1k | -14.9k | +250k / 27.3k | +86k / 27.3k |
| A_V3B03_2 | +1145k (+13%) | 51.5k | -45.4k | -15.0k | +229k / 31.0k | +73k / 23.9k |

### 13.4 Add-ons out of sample, V3B14 recent DD, combination (04:20-04:50Z)
OOS method and tables are in the MORNING.md 04:20Z note. Exact rows (keys + SZW3 + DLC N=3 + STK -6R; the add-ons carry NO exit keys: KEYS6['MF7'/'MF8'] = none, manager inert; in-sample):

| exact row (keys + SZW3 + DLC N=3 + STK-6R; add-ons keyless, in-sample) | ALL net | max DD | worst week | worst day | L6M net / DD | L3M net / DD |
|---|---|---|---|---|---|---|
| baseline 5/3/3/7 (18 lots) | +1013k (+0%) | 50.6k | -44.2k | -15.0k | +184k / 25.6k | +64k / 25.6k |
| + B14 x3 (21) | +1250k (+23%) | 47.2k | -39.7k | -16.7k | +238k / 40.8k | +78k / 40.8k |
| + B12 x2 (20) | +1232k (+22%) | 48.8k | -45.1k | -14.9k | +250k / 27.3k | +86k / 27.3k |
| + B14 x2 (20) | +1156k (+14%) | 48.4k | -42.3k | -14.7k | +215k / 33.3k | +72k / 33.3k |
| swap: MX02 4, MX16 2, N0083 6 + B14 x3 (18) | +1000k (-1%) | 39.5k | -29.6k | -13.2k | +190k / 30.7k | +61k / 30.7k |
| + B14 x3 + B12 x2 (23) | +1470k (+45%) | 48.3k | -40.7k | -16.2k | +303k / 40.2k | +101k / 40.2k |
| equal 18: MX02 4, MX16 2, N0122 2, N0083 5 + B14 x3 + B12 x2 | +1146k (+13%) | 43.6k | -23.8k | -12.5k | +242k / 32.9k | +84k / 32.9k |

## 14. LONDON add-ons held-out (EX-LON2 non-L2 passers vs the live London row TL3_DX_LO_EXJ_V47: exact $283k / DD 119.3k / worst week -33.5k, 42m window; 05:50Z)
Method: baseline = exact live London series (all books); add-on = exact 1-lot bare MF1 series of TL3_HF_<cell> x k lots (0..8; the London layers SZW3 / DLC / STK are NOT applied to the add-on: approximation, pessimistic on DD as in the Asia check); 10 splits: choose k on 3 of the 5 periods P0..P4 (max training income with training DD and worst week within 5% of the baseline), read on the other 2; held-out deltas in $k (income, worst week: negative = worse) and % (DD: negative = lower).

| cell | in-sample +2 lots: net / DD / ww | held-out (tol 5%): picked | lots by split | income delta (\$k, mean) | DD delta (mean %) | worst wk delta (\$k) | splits DD<=base / ww>=base |
|---|---|---|---|---|---|---|---|
| LNB06 | +435k / 80.3k / -31.2k | 10/10 | 1577778888 | +219 | -13.2% | -5.0 | 7 / 4 |
| LNB03 | +427k / 93.8k / -29.7k | 9/10 | 0233333333 | +71 | +6.7% | +0.1 | 6 / 6 |
| LNB09 | +452k / 86.1k / -28.0k | 10/10 | 4386866868 | +199 | -2.5% | -0.1 | 6 / 6 |
| LNB07 | +412k / 95.4k / -28.0k | 10/10 | 8358668666 | +166 | -0.4% | -0.3 | 7 / 5 |
| LNC08 | +500k / 75.6k / -26.5k | 10/10 | 1678888888 | +305 | -3.9% | -1.4 | 7 / 6 |
| LNC10 | +414k / 95.1k / -31.1k | 10/10 | 2165655855 | +127 | -6.0% | -3.3 | 5 / 4 |
| LNC03 | +471k / 122.4k / -37.7k | 4/10 | 1102002000 | +17 | +5.5% | -1.3 | 6 / 6 |
| LNA03 | +357k / 101.6k / -37.8k | 4/10 | 6105005000 | +26 | +5.0% | -3.7 | 7 / 6 |
| LNA08 | +319k / 98.2k / -36.4k | 10/10 | 8218118111 | +30 | -3.9% | -3.5 | 7 / 4 |
| LNB04 | +387k / 98.1k / -35.5k | 9/10 | 0181531531 | +56 | +2.0% | -6.5 | 7 / 5 |
| LND02 | +366k / 116.9k / -31.4k | 7/10 | 1060230233 | +36 | +9.1% | -1.8 | 4 / 5 |

## 15. LONDON: LNB06 + LNC08 added to the live London books, keys and layers (07:50-08:30Z; exact engine; in-sample unless HELD-OUT)
METHOD (label: exact + sum of daily series): the new books LNB06 + LNC08 run as ONE exact lineup (Asia layer machinery, lots l each, 42m) with keys (LNC08 G=67/60 target kept; LNB06 no key) and layers SZW3 + DLC N=3 (+ STK -6R); the live London ladder is NOT in those sets, so 'live + new' = exact daily series of TL3_DX_LO_EXJ_V47 (as built) + exact daily series of the new lineup (no cross-book layer interaction; no London-stack adapter built: live London keeps its own layers). Held-out: choose lots l in {0,2,3,4,6,8} on 3 of 5 periods (training DD and worst week within 5% of live), read on the other 2; 10 splits; deltas are mean per held-out window.

| row (exact; London live = exact, new books = exact standalone lineup, sum of daily series; in-sample) | ALL net | max DD | worst week | worst day | L6M net / DD | L3M net / DD |
|---|---|---|---|---|---|---|---|
| London live AS BUILT (V47) | +283k | 119.3k | -33.5k | -26.6k | +178k / 33.8k | +80k / 33.8k |
| London live BARE (BAREV47) | +921k | 224.3k | -107.3k | -81.8k | +528k / 39.8k | +234k / 39.8k |
| live + new bare lots 2 | +625k | 78.5k | -29.2k | -31.1k | +260k / 37.0k | +97k / 32.1k |
| live + new key lots 2 | +599k | 82.9k | -32.7k | -31.1k | +257k / 39.0k | +102k / 28.9k |
| live + new szdlc lots 2 | +439k | 88.5k | -34.0k | -28.1k | +209k / 36.2k | +82k / 31.3k |
| live + new full lots 2 | +439k | 88.5k | -34.0k | -28.1k | +209k / 36.2k | +82k / 31.3k |
| live + new bare lots 3 | +786k | 95.6k | -31.5k | -34.2k | +300k / 38.9k | +105k / 36.9k |
| live + new key lots 3 | +747k | 88.3k | -32.7k | -34.2k | +296k / 41.9k | +113k / 27.1k |
| live + new szdlc lots 3 | +591k | 85.2k | -33.9k | -31.3k | +249k / 38.9k | +93k / 28.9k |
| live + new full lots 3 | +591k | 85.2k | -33.9k | -31.3k | +249k / 38.9k | +93k / 28.9k |
| live + new bare lots 4 | +920k | 116.0k | -33.9k | -37.4k | +340k / 44.5k | +112k / 41.6k |
| live + new key lots 4 | +867k | 106.2k | -33.9k | -37.4k | +334k / 44.8k | +123k / 28.3k |
| live + new szdlc lots 4 | +574k | 87.5k | -35.1k | -31.4k | +239k / 38.8k | +83k / 28.9k |
| live + new full lots 4 | +574k | 87.5k | -35.1k | -31.4k | +239k / 38.8k | +83k / 28.9k |
| live + new bare lots 6 | +1197k | 158.1k | -38.7k | -47.1k | +405k / 58.7k | +114k / 51.5k |
| live + new key lots 6 | +1113k | 143.3k | -38.7k | -47.1k | +408k / 58.6k | +143k / 43.8k |
| live + new szdlc lots 6 | +706k | 103.5k | -36.3k | -38.4k | +268k / 41.5k | +84k / 29.1k |
| live + new full lots 6 | +706k | 103.5k | -36.3k | -38.4k | +268k / 41.5k | +84k / 29.1k |
| live + new bare lots 8 | +1449k | 202.9k | -44.1k | -73.6k | +475k / 74.8k | +123k / 64.9k |
| live + new key lots 8 | +1350k | 183.3k | -44.1k | -57.7k | +480k / 75.2k | +161k / 64.9k |
| live + new szdlc lots 8 | +821k | 128.1k | -37.6k | -46.1k | +296k / 44.3k | +84k / 39.6k |
| live + new full lots 8 | +821k | 128.1k | -37.6k | -46.1k | +296k / 44.3k | +84k / 39.6k |
--- new books alone:

Bare vs bare (live BARE TL3_DX_LO_BAREV47 = +921k / DD 224.3k / ww -107.3k, all keys and layers off):
|---|---|---|---|---|---|---|
| live BARE | +921k | 224.3k | -107.3k | -81.8k | +528k / 39.8k | +234k / 39.8k |
| live BARE + LNB06 x2 + LNC08 x2 bare | +1263k | 199.8k | -105.3k | -74.3k | +610k / 48.2k | +251k / 48.2k |
| live BARE + LNB06 x3 + LNC08 x3 bare | +1424k | 189.4k | -104.3k | -70.6k | +650k / 53.0k | +259k / 53.0k |
| live BARE + LNB06 x4 + LNC08 x4 bare | +1558k | 192.4k | -103.4k | -67.0k | +690k / 57.8k | +266k / 57.8k |
| live BARE + LNB06 x6 + LNC08 x6 bare | +1835k | 193.4k | -101.7k | -64.7k | +754k / 67.5k | +268k / 67.5k |

Reading: (1) The two new books are independent of the live London books (correlation 0.03 and -0.04; to each other 0.21), so they cut DD: as built live +283k / DD 119.3k / ww -33.5k becomes (bare new books, 2 lots each) +625k / 78.5k / -29.2k, (3 lots) +786k / 95.6k / -31.5k, (4 lots) +920k / 116.0k / -33.9k: income triples at equal DD. (2) Keys (LNC08 G=67/60) trim DD at 4 lots 116.0k -> 106.2k for -6% income. (3) The layers SZW3 + DLC N=3 halve the new books' income (live + new at 4 lots: +920k bare -> +574k with layers) and cut DD 116.0k -> 87.5k; STK -6R is inert (identical rows); layers are NOT free here: at equal DD the bare 2-lot (78.5k, +625k) beats the 4-lot layered (87.5k, +574k). (4) HELD-OUT exact (new books only added): bare: picks 0/3/4/4/4/4/4/4/4/4 lots each, income +\$243k per held-out window vs live, DD -18.8%, worst wk -1.2k, DD <= live in 9/10; keys: +\$226k, DD -17.9%; layers: +\$139k, DD -19.0%, ww -2.2k, DD<= live 9/10, ww>= live 4/10. So the DD cut of about 19% holds out of sample with or without layers; the layers cost income but not DD protection. (5) Pair LNB06 + LNC08: corr 0.214 daily / 0.166 weekly; 2 + 2 lots bare +341k / DD 47.0k / ww -22.1k alone (standalone, exact, in-sample). Resize (lots per book, both books equal): 1x = 2 lots each, 1.5x = 3, 2x = 4 (matching the exact grid; asymmetric lots not run): with keys + layers live + new: 2 lots +439k / 88.5k / -34.0k; 3 lots +591k / 85.2k / -33.9k; 4 lots +574k / 87.5k / -35.1k; 6 lots +706k / 103.5k / -36.3k. Give-back rule: LNB06 has no key passing (income -35..85%): shipped as 'no key'; the layers carry the loss protection.

## 16. LONDON: the new books INSIDE the live London run with shared layers (ln_adapter: exact, in-sample unless HELD-OUT; 37 months = the months the live London V47 set exists (2023-09..2026-10 minus Nov 2025 + 2023-04..08 missing); layers SZW3 + DLC N=3 + STK -6R on the whole ladder MF1..MF3 + new books; keys LNC08 G=67/60; LNB06 none)

### 16.1 asymmetric lots LNB06 a x LNC08 b grid (0/2/3/4/6/8 each; 35 combos x bare / keys+layers = 70 sets; ranked by DD, then income)

done sets 71 of 71
| row (exact, in-sample, London ladder + new books as streams in the live run) | ALL net | max DD | worst wk | worst day | L6M net / DD | L3M DD | give-back of the new books (\$k) |
|---|---|---|---|---|---|---|---|
| live as built | +283k | 119.3k | -33.5k | -26.6k | +178k / 33.8k | 33.8k | |
| full (keys+layers) 4_0 | +319k | 55.9k | -32.9k | -27.7k | +118k / 22.0k | 22.0k | 879 |
| full (keys+layers) 3_0 | +327k | 57.5k | -23.8k | -20.6k | +125k / 19.2k | 18.2k | 791 |
| full (keys+layers) 3_2 | +417k | 60.2k | -22.3k | -26.1k | +144k / 20.6k | 14.9k | 1297 |
| full (keys+layers) 2_0 | +250k | 61.1k | -21.1k | -20.6k | +104k / 20.3k | 17.3k | 433 |
| full (keys+layers) 4_2 | +392k | 62.6k | -42.5k | -37.3k | +136k / 21.8k | 17.0k | 1388 |
| full (keys+layers) 0_3 | +337k | 64.4k | -22.2k | -24.3k | +129k / 27.8k | 24.5k | 930 |
| full (keys+layers) 2_3 | +405k | 64.9k | -22.7k | -27.8k | +142k / 26.6k | 19.3k | 1352 |
| full (keys+layers) 6_0 | +383k | 65.5k | -44.8k | -39.6k | +130k / 30.9k | 30.9k | 1333 |
| full (keys+layers) 0_2 | +239k | 67.1k | -31.7k | -26.5k | +110k / 22.6k | 19.8k | 505 |
| full (keys+layers) 2_2 | +326k | 67.9k | -21.3k | -26.1k | +123k / 21.4k | 15.0k | 937 |
| full (keys+layers) 2_4 | +410k | 68.6k | -23.7k | -28.8k | +141k / 25.3k | 20.3k | 1435 |
| full (keys+layers) 3_3 | +496k | 69.1k | -24.6k | -30.1k | +163k / 24.2k | 17.3k | 1724 |
| full (keys+layers) 0_4 | +344k | 69.5k | -24.6k | -24.5k | +128k / 26.5k | 25.5k | 1013 |

Layer effect on the LIVE LADDER ALONE (L00 = V47 + SZW3 + DLC N=3 + STK -6R across MF1..MF3, no new books, exact, in-sample): +283k -> +156k (-45% income), max DD 119.3k -> 83.4k (-30%), worst week -33.5k -> -21.1k, worst day -26.6k -> -20.6k, L3M DD 33.8k -> 18.5k. With the new books inside the stack (exact, 3 + 3 lots, keys + layers): +496k / DD 69.1k / worst wk -24.6k / worst day -30.1k / L6M DD 24.2k: income +75% over live as built at DD -42% and worst week -27%; 2 + 2: +326k / 67.9k / -21.3k; 4 + 4: +471k / 74.1k / -42.5k (a single bad week); 6 + 6: +648k / 98.2k / -27.4k. Bare new books (no layers) added to the unlayered live: 2 + 2 +623k / 78.5k / -29.2k; 3 + 3 +784k / 95.6k / -31.5k; 4 + 4 +918k / 116.0k / -33.9k; 6 + 6 +1,196k / 158.1k / -38.7k (these are the section-15 sums, now confirmed by the inside-the-run bare rows: within 0.3% of the section-15 sums: the bare rows ARE the shared-stack run without layers). DD at EQUAL INCOME (best DD among grid combos with net >= k x live as built): bare: 1x +455k / 75.3k (0 + 2 lots), 2x +587k / 76.2k (4 + 0), 2.5x +728k / 80.0k (6 + 0); with keys + layers: 1x +319k / 55.9k (4 + 0), 1.5x +496k / 69.1k (3 + 3), 2x +566k / 82.1k (6 + 4), 2.5x +726k / 114.6k (6 + 8). HELD-OUT exact (choose the (a, b) combo on 3 of 5 periods, DD and worst week within 5% of live as built; read on the other 2; 10 splits; mean per window vs live): bare new books: income +\$276k, DD -2.3%, worst week 3.5k worse, DD <= live in 7/10, worst week >= live in 3/10; keys + layers: it picks the largest grid point 8 + 8 in all 10 splits (the layers keep training DD under the live DD even at 8 + 8): income +\$235k, DD -32.4%, worst week +1.4k better, DD <= live 9/10, worst week >= live 7/10. So the DD cut seen in-sample (-30% from the layers alone, -42% with 3 + 3 new books) holds out of sample (-32%), at a price of about 45% of the live income from the layers; the held-out income gain comes from the new books. Give-back of the new books (section 16.1 column, \$k per grid row, total over the 37 months: e.g. 3 + 3 keys + layers \$1,724k). Section 15 sums are SUPERSEDED for bare-vs-bare (identical) and for the layer effect (the sum overstated the layer cost on the new books and missed the layer effect on the live ladder).

### 16.2 Third and fourth books (LNB09, LNC10) on top of LNB06 x3 + LNC08 x3, inside the live London run (exact, in-sample; stored larger-UTC-piece range rule = the NT8 rule; keys LNC08 G=67/60, LNC10 G=67/60 no-target, LNB06 / LNB09 none; layers SZW3 + DLC N=3 + STK -6R across the whole ladder)

done 30 of 30

bare: base = live + LNB06 x3 + LNC08 x3 (no keys no layers): net +784k DD 95.6k ww -31.5k worst day -34.2k L6M +300k / DD 38.9k
| + LNB09 x c + LNC10 x d | ALL net | max DD | worst week | worst day | L6M net / DD | give-back of the 4 new books | vs 3+3 base: income / DD / ww |
|---|---|---|---|---|---|---|---|
| 3 / 0 | +1038k | 82.7k | -30.5k | -44.1k | +355k / 44.4k | \$3755k | +32% / -13% / +1.0k |
| 4 / 0 | +1118k | 85.3k | -32.4k | -48.4k | +373k / 51.8k | \$4193k | +43% / -11% / -0.9k |
| 2 / 0 | +957k | 85.8k | -28.8k | -39.7k | +337k / 36.9k | \$3317k | +22% / -10% / +2.7k |
| 4 / 2 | +1253k | 90.0k | -35.2k | -52.8k | +405k / 48.4k | \$5124k | +60% / -6% / -3.7k |
| 3 / 2 | +1173k | 90.6k | -33.0k | -48.4k | +387k / 43.8k | \$4686k | +50% / -5% / -1.5k |
| 2 / 2 | +1092k | 93.6k | -30.8k | -44.1k | +370k / 40.6k | \$4248k | +39% / -2% / +0.7k |
| 4 / 3 | +1317k | 94.4k | -36.6k | -55.0k | +421k / 50.4k | \$5592k | +68% / -1% / -5.1k |
| 3 / 3 | +1238k | 95.8k | -34.3k | -50.6k | +403k / 47.1k | \$5154k | +58% / +0% / -2.9k |
| 2 / 3 | +1156k | 99.3k | -32.2k | -46.3k | +386k / 43.8k | \$4716k | +47% / +4% / -0.7k |
| 4 / 4 | +1378k | 100.4k | -38.0k | -57.2k | +436k / 53.7k | \$6062k | +76% / +5% / -6.5k |
HELD-OUT exact (bare): extra books c / d chosen on 3 periods (DD, ww within 5% of the 3+3 base), read on 2: ['4_0', '-', '4_2', '-', '4_0', '-', '-', '4_0', '-', '-'] | income +37k | DD +6.1% | ww -0.5k | DD<=base 6/10 ww>=base 9/10

full: base = live + LNB06 x3 + LNC08 x3 (keys + layers): net +496k DD 69.1k ww -24.6k worst day -30.1k L6M +163k / DD 24.2k
| + LNB09 x c + LNC10 x d | ALL net | max DD | worst week | worst day | L6M net / DD | give-back of the 4 new books | vs 3+3 base: income / DD / ww |
|---|---|---|---|---|---|---|---|
| 3 / 0 | +702k | 65.7k | -26.2k | -30.1k | +201k / 24.2k | \$2611k | +42% / -5% / -1.6k |
| 2 / 0 | +611k | 66.2k | -24.5k | -30.1k | +181k / 21.7k | \$2198k | +23% / -4% / +0.1k |
| 4 / 0 | +712k | 66.4k | -27.4k | -30.1k | +198k / 25.5k | \$2694k | +44% / -4% / -2.8k |
| 3 / 2 | +757k | 70.3k | -25.2k | -31.3k | +211k / 24.3k | \$3190k | +53% / +2% / -0.5k |
| 4 / 2 | +772k | 72.2k | -26.4k | -31.3k | +209k / 24.3k | \$3262k | +56% / +4% / -1.7k |
| 2 / 2 | +661k | 72.5k | -23.5k | -20.2k | +188k / 27.8k | \$2722k | +33% / +5% / +1.2k |
| 3 / 3 | +811k | 73.3k | -26.1k | -32.5k | +224k / 27.8k | \$3657k | +63% / +6% / -1.5k |
| 4 / 3 | +825k | 75.1k | -26.1k | -32.5k | +221k / 27.8k | \$3729k | +66% / +9% / -1.5k |
| 2 / 3 | +719k | 75.6k | -26.7k | -32.5k | +203k / 26.6k | \$3243k | +45% / +9% / -2.1k |
| 0 / 2 | +558k | 77.1k | -25.9k | -31.3k | +173k / 27.6k | \$2291k | +13% / +11% / -1.3k |
HELD-OUT exact (full): extra books c / d chosen on 3 periods (DD, ww within 5% of the 3+3 base), read on 2: ['2_0', '4_2', '4_3', '3_2', '4_2', '3_2', '4_2', '4_2', '4_2', '4_2'] | income +95k | DD +5.0% | ww +1.0k | DD<=base 5/10 ww>=base 4/10

### 16.3 Resize at equal drawdown, lots per book, both ways (grid = LNB06 a / LNC08 b in {0,2,3,4,6,8} and 3 / 3 + LNB09 c / LNC10 d in {0,2,3,4}; live as built = +283k / DD 119.3k / ww -33.5k / worst day -26.6k; live BARE = +921k / 224.3k / -107.3k)
| DD cap | bare new books (no keys, no layers): best income, lots | keys + layers: best income, lots |
|---|---|---|
| <= 60k | none | LNB06 3 / LNC08 0: +327k / DD 57.5k / ww -23.8k / worst day -20.6k |
| <= 70k | none | LNB06 3 / LNC08 3 / LNB09 4 / LNC10 0: +712k / DD 66.4k / ww -27.4k / worst day -30.1k |
| <= 80k | LNB06 6 / LNC08 0: +728k / DD 80.0k / ww -32.5k / worst day -30.0k | LNB06 3 / LNC08 3 / LNB09 4 / LNC10 3: +825k / DD 75.1k / ww -26.1k / worst day -32.5k |
| <= 100k | LNB06 3 / LNC08 3 / LNB09 4 / LNC10 3: +1317k / DD 94.4k / ww -36.6k / worst day -55.0k | LNB06 3 / LNC08 3 / LNB09 4 / LNC10 4: +826k / DD 80.1k / ww -26.1k / worst day -32.5k |
| <= 119k | LNB06 3 / LNC08 3 / LNB09 4 / LNC10 4: +1378k / DD 100.4k / ww -38.0k / worst day -57.2k | LNB06 3 / LNC08 3 / LNB09 4 / LNC10 4: +826k / DD 80.1k / ww -26.1k / worst day -32.5k |

### 16.4 Robustness: stored rule (main) vs full-date range rule (_fr), exact 1 lot, MF1, 37-42 months
| cell | stored rule: ALL / DD / P0..P4 (k) | full-date rule: ALL / DD / P0..P4 (k) |
|---|---|---|
| LNB06 | +76k / 14.8k / +11 +29 +11 +16 +15 | +46k / 15.7k / +1 +18 +3 +13 +15 |
| LNC08 | +108k / 17.2k / +23 +15 +21 +41 +11 | +99k / 17.3k / +35 +20 +9 +33 +4 |
| LNB09 | +85k / 13.3k / +12 +35 +10 +6 +13 | +55k / 11.7k / +8 +17 -1 +11 +9 (P2 negative = fails) |
| LNC10 | +65k / 15.2k / +9 +25 +11 +13 +5 | +49k / 15.0k / +11 +23 +6 +8 +0 |

Reading and RECOMMENDATION (London, exact, stored rule): (1) the third / fourth books add income in-sample (LNB09 + LNC10 at 3 + 3 on top: +58% bare / +63% keyed + layered) at about +0% to +6% DD, but HELD-OUT (choose c, d on 3 periods, read on 2) the added books are worth only +\$37k (bare, DD +6.1%) and +\$95k (keys + layers, DD +5.0%) per window with DD at or below the 3 + 3 base in 5-6 of 10 splits: marginal, so LNB09 and LNC10 are OPTIONAL (LNB09 also fails P2 under the full-date rule, LNB06 is thin under it: +46k). (2) Bare vs keyed + layered at equal DD: up to DD 80k the keyed + layered book set earns more (<= 70k: +712k at 66.4k with 3 / 3 / 4 / 0 against none for bare; <= 80k: +825k at 75.1k with 3 / 3 / 4 / 3 against +728k at 80.0k bare with LNB06 6 lots only) with better worst weeks (-26.1k vs -32.5k) and worst days; above 80k the bare new books earn more (+1,317k at 94.4k) but with worst day -55k and worst week -36.6k, and no layers on the live ladder (live bare DD 224k). RECOMMEND: keyed + layered, LNB06 3 + LNC08 3 (+496k / DD 69.1k / ww -24.6k) as the London v1, LNB09 4 and LNC10 3 only if more income is wanted (+825k / 75.1k / -26.1k); give-back of the keyed set is $2.2-3.7M total over 37 months against $3.3-6.1M bare. Held-out for the two-book core: DD -32% vs live as built, income +\$235k per window, worst week +1.4k, DD <= live in 9 of 10 splits.

## 17. NY AM: new cells NMC01 / NMA04 / NMA06 / NMA07 / NMC09 inside the NY-FIB run (exact engine; 37 months 2023-09..2026-10 = the months the NY stack set exists; in-sample unless HELD-OUT; stored rule). Adapter ny_adapter.py: NY-FIB (MF1 of TL3_DX_NY_SBK4_K1T30) run ALONE with its own as-built layers (ER sizer thr 0.30 x0.5 on all tags, same-side governor, $28.8k stack loss cap, FIB key gb 75/30 + tstop 120) and the cells as extra dx_algo streams MF6..MF10, as-built layers extended to the new tags. 'bare' = cells keyless inside the as-built layers; 'lay' = + DLC N=3 per book and the R-based STK -6R in place of the dollar cap (note: -6R = $43.2k is LOOSER than the as-built $28.8k, so 'lay' differs from 'bare' mainly through DLC). Lot vectors are NMC01 / NMA04 / NMA06 / NMA07 / NMC09 lots, cap 4 per cell, from a linear pre-screen of the exact 1-lot series (ranking by DD + worst week).

done 13 of 13
| row (exact, in-sample, 37 months; NY-FIB + cells inside one run) | ALL net | max DD | worst week | worst day | L6M net / DD | give-back of the new cells \$k | held-out below |
|---|---|---|---|---|---|---|---|
| NY-FIB as built (MF1 of the 4-book set) | +1098k | 112.1k | -48.5k | -31.4k | +321k / 89.6k | | |
| FIBonly | +1054k | 109.4k | -48.7k | -31.4k | +307k / 101.6k | 0 | |
| bare_c22222 | +1596k | 97.1k | -48.2k | -32.2k | +464k / 78.7k | 2506 | |
| bare_c31040 | +1640k | 74.7k | -42.9k | -35.0k | +460k / 67.5k | 1998 | |
| bare_c31400 | +1692k | 75.1k | -43.0k | -34.2k | +483k / 64.3k | 2262 | |
| bare_c33333 | +1955k | 87.2k | -47.1k | -32.8k | +570k / 68.2k | 4464 | |
| bare_c44423 | +2032k | 88.0k | -46.7k | -34.9k | +592k / 63.3k | 4620 | |
| bare_c44444 | +2097k | 92.4k | -48.0k | -34.4k | +613k / 63.3k | 5049 | |
| lay_c22222 | +1621k | 107.7k | -48.2k | -27.0k | +491k / 76.7k | 2456 | |
| lay_c31040 | +1657k | 74.7k | -42.9k | -30.2k | +477k / 67.5k | 1994 | |
| lay_c31400 | +1708k | 75.1k | -43.0k | -30.4k | +501k / 64.3k | 2264 | |
| lay_c33333 | +1978k | 91.1k | -47.1k | -31.9k | +588k / 65.8k | 4426 | |
| lay_c44423 | +2051k | 88.0k | -46.7k | -34.9k | +609k / 63.3k | 4601 | |
| lay_c44444 | +2117k | 91.0k | -48.0k | -34.4k | +631k / 63.3k | 5030 | |
HELD-OUT exact bare (pick the lot vector on 3 of 5 periods, read on 2; mean per window vs NY-FIB): ['c44444', 'c33333', 'c33333', 'c44444', 'c44444', 'c44444', 'c44423', 'c44423', '-', 'c44423'] | income +307k | DD -7.7% | ww -2.8k | DD<=FIB 5/10 ww>=FIB 5/10
HELD-OUT exact lay (pick the lot vector on 3 of 5 periods, read on 2; mean per window vs NY-FIB): ['c44444', 'c33333', 'c33333', 'c44444', 'c44444', 'c44444', 'c44423', 'c44423', 'c22222', 'c44423'] | income +341k | DD -9.9% | ww -2.4k | DD<=FIB 5/10 ww>=FIB 7/10

Reading (exact): (1) The FIB-only run (+1,054k / DD 109.4k / ww -48.7k) is the right base for the add-ons (the as-built 4-book run gives MF1 +1,098k / 112.1k: the other three books interact through the stack cap). (2) Adding the five cells at 2 lots each: +1,596k / DD 97.1k / ww -48.2k (bare), +1,621k / 107.7k (lay); at (3,0,4,0,1): +1,640k / 74.7k / -42.9k (DD -32% vs FIB-only, income +56%); at 3 lots each: +1,955k / 87.2k; at (4,4,4,2,3): +2,032k / 88.0k / -46.7k; at 4 each: +2,097k / 92.4k / -48.0k (bare) or +2,117k / 91.0k (lay). So at equal DD to NY-FIB (about 110k) the cells roughly double the income, and at about 75k DD (-32%) they still add +56%. (3) Worst week hardly moves (-48.7k -> -42.9k .. -48.0k): the NY-FIB worst week is not diversified by these cells. (4) DLC N=3 / STK add almost nothing here (bare vs lay within 1-2% income, DD equal or +3%): NY-FIB already carries the ER sizer, governor and stack cap. (5) HELD-OUT exact (pick the lot vector on 3 of the 5 periods, read on the other 2, 10 splits, mean per window vs the NY-FIB MF1 series): bare: income +\$307k, DD -7.7%, worst week 2.8k worse, DD <= FIB in 5/10; lay: +\$341k, DD -9.9%, worst week 2.4k worse, DD <= FIB in 5/10 (worst week >= FIB 7/10): the DD cut halves out of sample (-32% in-sample at the (3,0,4,0,1) point, -8..-10% held-out) while the income gain holds (+\$300-340k per window). Keys on give-back: grids queued (section 17 keys follow).

### 17.2 Keys per cell, judged on give-back (exact 1 lot, 42m, in-sample; WF = 67 two-week periods better / equal / worse on DD and worst week; PASS = DD, ww, give-back all better and income >= 80%)

NMC01 (exact, 1 lot, target distance 60 pts, 42m, in-sample; ranked DD, worst wk, give-back, income last): KEY  G/TR: TR=50/1.0  | loss side: STK=30/0.25.
profit side TR50_1: PASS; 1 of 38 settings PASS the rule. WF (67 two-week periods better/equal/worse on DD, ww): 36/54/10 = WEAK.
before (fixed bracket) ALL DD / ww / net 13.2k / -5.6k / +134k, give-back $452k, reach-50%-then-loss 15% ($108k); after 12.8k / -5.0k / +127k, give-back $450k, 17% ($100k). L6M DD/ww/net before 8.7k / -2.7k / +29k after 6.8k / -4.0k / +14k.
neighbours/next-ranked (DD / ww / net): W_G85_40 12.5k / -4.3k / +46k; W_G85_30 15.7k / -4.4k / +19k; NT_W_G85_40 12.5k / -4.3k / +46k; W_G85_50 16.6k / -4.2k / +61k
loss side best STK30_25 (STK=30/0.25): DD 12.1k / -5.5k / +112k vs fixed 13.2k / -5.6k / +134k; WF 22/58/19.

NMA04 (exact, 1 lot, target distance 40 pts, 42m, in-sample; ranked DD, worst wk, give-back, income last): KEY  G/TR: G=75/30 TR=- (target kept)  | loss side: STK=30/0.25.
profit side G75_30: NO PASS (best rank); 0 of 38 settings PASS the rule. WF (67 two-week periods better/equal/worse on DD, ww): 58/3/39 = ok.
before (fixed bracket) ALL DD / ww / net 18.0k / -7.1k / +114k, give-back $765k, reach-50%-then-loss 17% ($188k); after 13.0k / -4.6k / +2k, give-back $284k, 0% ($-0k). L6M DD/ww/net before 5.9k / -2.8k / +34k after 7.5k / -3.0k / -1k.
neighbours/next-ranked (DD / ww / net): G75_30_TR50 13.0k / -4.6k / +2k; W_G75_30 13.0k / -4.6k / +2k; NT_G75_30_TR50 13.2k / -4.6k / +2k; W_G85_60 10.4k / -5.8k / +48k
loss side best STK30_25 (STK=30/0.25): DD 18.0k / -7.1k / +116k vs fixed 18.0k / -7.1k / +114k; WF 16/73/10.

NMA06 (exact, 1 lot, target distance 40 pts, 42m, in-sample; ranked DD, worst wk, give-back, income last): KEY  G/TR: G=50/30 TR=- (target kept)  | loss side: STK=30/0.25.
profit side G50_30: NO PASS (best rank); 0 of 38 settings PASS the rule. WF (67 two-week periods better/equal/worse on DD, ww): 48/24/28 = WEAK.
before (fixed bracket) ALL DD / ww / net 6.4k / -3.5k / +79k, give-back $278k, reach-50%-then-loss 16% ($51k); after 4.6k / -3.3k / +34k, give-back $171k, 0% ($-0k). L6M DD/ww/net before 2.7k / -1.7k / +22k after 3.0k / -2.1k / +7k.
neighbours/next-ranked (DD / ww / net): W_G85_30 5.0k / -3.3k / +23k; W_G67_30 4.8k / -3.4k / +32k; G75_30 4.9k / -3.3k / +29k; NT_W_G85_30 5.0k / -3.3k / +23k
loss side best STK30_25 (STK=30/0.25): DD 7.4k / -3.1k / +72k vs fixed 6.4k / -3.5k / +79k; WF 9/87/4.

NMA07 (exact, 1 lot, target distance 40 pts, 42m, in-sample; ranked DD, worst wk, give-back, income last): KEY  G/TR: G=75/30 TR=- (target kept)  | loss side: CUTAT=15/-0.50.
profit side G75_30: NO PASS (best rank); 0 of 38 settings PASS the rule. WF (67 two-week periods better/equal/worse on DD, ww): 55/19/25 = WEAK.
before (fixed bracket) ALL DD / ww / net 8.1k / -2.2k / +44k, give-back $212k, reach-50%-then-loss 22% ($37k); after 3.5k / -1.6k / +20k, give-back $102k, 0% ($-0k). L6M DD/ww/net before 3.0k / -1.9k / +14k after 2.5k / -1.1k / +3k.
neighbours/next-ranked (DD / ww / net): G75_30_TR50 3.5k / -1.6k / +20k; W_G75_30 3.5k / -1.6k / +20k; W_G85_30 3.1k / -1.6k / +15k; NT_G75_30_TR50 3.5k / -1.6k / +21k
loss side best CUT15_50 (CUTAT=15/-0.50): DD 7.8k / -2.1k / +45k vs fixed 8.1k / -2.2k / +44k; WF 0/100/0.

NMC09 (exact, 1 lot, target distance 25 pts, 42m, in-sample; ranked DD, worst wk, give-back, income last): KEY  G/TR: G=67/40 TR=- (target kept)  | loss side: CUTAT=15/-0.50.
profit side W_G67_40: NO PASS (best rank); 0 of 38 settings PASS the rule. WF (67 two-week periods better/equal/worse on DD, ww): 51/27/22 = WEAK.
before (fixed bracket) ALL DD / ww / net 12.9k / -3.5k / +58k, give-back $472k, reach-50%-then-loss 21% ($78k); after 8.5k / -2.1k / +18k, give-back $220k, 1% ($0k). L6M DD/ww/net before 3.4k / -2.9k / +13k after 8.4k / -2.1k / -4k.
neighbours/next-ranked (DD / ww / net): NT_W_G67_40 8.6k / -2.1k / +19k; NT_W_G67_30 9.4k / -2.2k / +6k; G50_30 8.0k / -2.2k / +3k; W_G67_30 9.5k / -2.2k / +4k
loss side best CUT15_50 (CUTAT=15/-0.50): DD 12.9k / -3.5k / +58k vs fixed 12.9k / -3.5k / +58k; WF 0/100/0.


KEY LINES (live key language): NMC01 (pasl_10, 60 / 120): TR=50/1.0 target kept, loss side none (PASS, WEAK WF 36/54/10: DD 13.2k -> 12.8k, ww -5.6k -> -5.0k, give-back \$452k -> \$450k, income -5%: a no-op); NMA04 (tm30 fade, 40 / 60): NO key (G=75/30 cuts DD 28% and ww 35% but income -98%; G=85/60 DD -42% / income -58%); NMA06: NO key (G=50/30 income -57%); NMA07: NO key (G=75/30 income -55%); NMC09 (INV): NO key (G=67/40 income -69%). No loss-side key helps (STK 30/0.25 costs 15-70% of income for 8% DD at best). Plain: on the NY cells the ratchets trade 55-98% of income for the DD; no cell passes except NMC01's near-no-op. RECOMMEND: NO keys (the cells run on their fixed brackets) inside the as-built NY layers.

RECOMMENDATION (NY AM, exact, in-sample unless held-out; base NY-FIB alone +1,054k / DD 109.4k / ww -48.7k): add the cells KEYLESS inside the as-built NY layers (the extra DLC N=3 / STK -6R of 'lay' changes income by +1% and DD by -1..+10% and is not worth it): for LOW DD use NMC01 x3 + NMA06 x4 + NMC09 x1 (+1,640k / DD 74.7k / ww -42.9k: DD -32%, income +56%; held-out DD benefit about -8..-10%); for INCOME use NMC01 x3, NMA04 x3, NMA06 x3, NMA07 x3, NMC09 x3 (+1,955k / 87.2k / -47.1k; capacity 15 extra lots on top of FIB 4 lots: check against the NY AM lot cap); held-out income gain +\$307-341k per window. The NY-FIB worst week (-48.7k) is not diversified by any of these cells (best -42.9k).

### 17.3 Searched lot weights, 4-book base, concurrency (exact unless marked; FIB-only base = TL3_EXF_NY_FIBonly +1,054k / DD 109.4k / ww -48.7k; 4-book stack as built +2,281k / DD 113.0k / ww -57.3k / worst day -42.5k)

(a) SEARCHED weights (exhaustive grid 0-4 lots per cell = 3,124 vectors, linear on the exact 1-lot series + exact FIB-only series, no layers); chosen on 3 of the 5 periods by DD first, then worst week, then income, with training DD and worst week not worse than FIB alone; read on the 2 held-out periods:

| training periods | vector chosen (DD first, then ww, then income; training DD and ww not worse than FIB) | held-out income vs FIB | DD vs FIB | worst week vs FIB | DD<=FIB | ww>=FIB |
|---|---|---|---|---|---|---|
| P0+P1+P2 | [4, 2, 4, 1, 0] | +243k | +29.3% | -5.2k | NO | NO |
| P0+P1+P3 | [4, 2, 3, 0, 1] | +317k | +24.1% | +10.4k | NO | yes |
| P0+P1+P4 | [3, 2, 3, 4, 3] | +375k | -5.1% | +4.4k | yes | yes |
| P0+P2+P3 | [4, 2, 2, 4, 4] | +362k | -1.6% | -5.2k | yes | NO |
| P0+P2+P4 | [3, 4, 0, 4, 0] | +264k | +14.8% | -0.3k | NO | NO |
| P0+P3+P4 | [3, 3, 2, 4, 3] | +454k | +5.0% | +3.7k | NO | yes |
| P1+P2+P3 | [3, 0, 3, 0, 0] | +192k | -16.9% | +11.8k | yes | yes |
| P1+P2+P4 | [2, 0, 0, 4, 1] | +174k | -17.3% | +7.4k | yes | yes |
| P1+P3+P4 | [1, 0, 2, 4, 0] | +191k | -17.5% | +2.6k | yes | yes |
| P2+P3+P4 | [2, 1, 0, 4, 0] | +215k | -23.0% | +9.5k | yes | yes |
HELD-OUT (10 splits): income +279k mean, DD -0.8% mean, ww +3.9k mean; DD<=FIB in 6/10, ww>=FIB in 7/10
full-sample best (DD+ww rank):  [([3, 0, 4, 2, 0], 1799, np.float64(81.4), np.float64(-39.4)), ([3, 0, 4, 1, 0], 1758, np.float64(81.6), np.float64(-39.2)), ([3, 1, 4, 1, 0], 1868, np.float64(80.2), np.float64(-40.2)), ([3, 0, 4, 1, 1], 1808, np.float64(81.1), np.float64(-40.2)), ([3, 1, 3, 1, 0], 1
FIXED vectors, held-out windows (the 2 periods left out of each of the 10 splits; DD<=FIB count of 10, mean DD change):
  c31040 (3, 0, 4, 0, 1): DD<=FIB 7/10, mean held-out DD change -8.2%
  c44423 (4, 4, 4, 2, 3): DD<=FIB 4/10, mean held-out DD change -6.4%
  c44444 (4, 4, 4, 4, 4): DD<=FIB 4/10, mean held-out DD change -7.6%
  c22222 (2, 2, 2, 2, 2): DD<=FIB 9/10, mean held-out DD change -13.1%
  c33333 (3, 3, 3, 3, 3): DD<=FIB 6/10, mean held-out DD change -12.6%
  c31400 (3, 1, 4, 0, 0): DD<=FIB 7/10, mean held-out DD change -9.2%

(b) CONCURRENCY (exact trades.parquet of the FIB-only + 5-cell sets, lots counted entry to exit across all books):

| set | peak simultaneous open lots (all books incl. FIB) | when | days with peak >= 16 lots | 99th pct of daily peak | max lots entered in one day (date) |
|---|---|---|---|---|---|
| FIBonly | 6 | 2023-09-06 11:04 | 0 | 6.0 | 102 (2026-06-09) |
| bare_c22222 | 15 | 2025-09-24 09:43 | 0 | 14.0 | 111 (2026-06-09) |
| bare_c33333 | 20 | 2025-09-24 09:43 | 21 | 18.0 | 118 (2026-06-09) |
| bare_c44423 | 21 | 2025-05-02 10:10 | 40 | 19.0 | 120 (2026-06-09) |
| bare_c44444 | 24 | 2025-09-24 09:43 | 73 | 22.0 | 120 (2026-06-09) |
| bare_c31040 | 14 | 2024-11-20 09:50 | 0 | 13.0 | 105 (2026-06-09) |
| bare_c31400 | 14 | 2023-09-19 09:56 | 0 | 13.0 | 109 (2026-06-09) |

(c) The three vectors with the best held-out record re-run on the 4-BOOK stack base (exact, bare cells added to MF1 + MF2 + MF4 + MF5 as built):

| NY AM 4-book stack as built (MF1 FIB + MF2 + MF4 + MF5), exact, 37 months | ALL net | max DD | worst week | worst day | L6M net / DD |
|---|---|---|---|---|---|
| 4-book as built | +2281k | 113.0k | -57.3k | -42.5k | +865k / 78.8k |
| 4-book + cells 22222 | +2781k | 119.5k | -62.1k | -41.9k | +1001k / 68.3k |
   held-out windows (all 10 splits, vector fixed): DD<=4-book 10/10, mean DD change -17.6%, income +191k, ww -2.9k
| 4-book + cells 31400 | +2890k | 119.4k | -61.4k | -42.0k | +1033k / 58.1k |
   held-out windows (all 10 splits, vector fixed): DD<=4-book 10/10, mean DD change -22.6%, income +224k, ww +0.3k
| 4-book + cells 31040 | +2858k | 116.9k | -59.8k | -42.8k | +1016k / 59.3k |
   held-out windows (all 10 splits, vector fixed): DD<=4-book 10/10, mean DD change -25.4%, income +215k, ww +2.8k

PLAIN READING: (1) The searched weights are UNSTABLE: the vector chosen on each training window differs from split to split ([4,2,4,1,0], [3,2,3,4,3], [1,0,2,4,0] ...) and the held-out result is income +\$279k per window but DD only -0.8% on average, DD <= FIB in 6 of 10 splits and worst week >= FIB in 7 of 10; the lot vectors picked on P0-containing training windows fail on the held-out periods and the ones picked without P0 pass. No searched vector reliably lowers held-out DD. (2) Among the six FIXED vectors the one that holds out best is the SMALL one: (2,2,2,2,2): DD <= FIB in 9 of 10 held-out windows, mean DD -13.1%; (3,3,3,3,3) 6/10, -12.6%; (3,1,4,0,0) 7/10, -9.2%; (3,0,4,0,1) 7/10, -8.2%; (4,4,4,4,4) only 4/10, -7.6%; (4,4,4,2,3) 4/10, -6.4%. So in-sample -32% (3,0,4,0,1) shrinks to -8% held-out; lower lots hold the DD benefit better; income holds (+\$174-454k per window). (3) On the 4-book stack the cells (2,2,2,2,2) / (3,1,4,0,0) / (3,0,4,0,1) lift the whole-window income from +2,281k to +2,781k / +2,890k / +2,858k (+22% / +27% / +25%) but the whole-window max DD is slightly HIGHER (119.5k / 119.4k / 116.9k vs 113.0k, +3..+6%) and the worst week worse (-62.1k / -61.4k / -59.8k vs -57.3k); per held-out window the DD is lower (10/10 windows, -18% / -23% / -25%) because the stack's max DD sits across the period boundary (the full-window DD is a path property): the in-sample window and the held-out windows disagree on the 4-book base, so say it plainly: the cells add about +25% income and do NOT lower the 4-book stack's full-window drawdown. (4) CONCURRENCY (FIB alone has at most 6 lots open): FIB + (2,2,2,2,2) peaks at 15 simultaneous lots (never >= 16); (3,0,4,0,1) and (3,1,4,0,0): 14 (never >= 16); (3,3,3,3,3): 20 (>= 16 lots on 21 days); (4,4,4,2,3): 21 (40 days); (4,4,4,4,4): 24 (73 days); the top-5 queue (~16 contracts) fits only the three small vectors; (3,3,3,3,3) and above exceed it on 21-73 days. Peak-open times: 2025-09-24 09:43 ET (2,2,2,2,2 / 3,3,3,3,3 / 4,4,4,4,4), 2025-05-02 10:10 ET, 2024-11-20 09:50 ET, 2023-09-19 09:56 ET. RECOMMEND (NY AM): cells keyless at (3,1,4,0,0) or (3,0,4,0,1) [14 lots peak, fits the 16-lot queue; FIB-alone +56% income, held-out DD -8..-9% (7/10)] or (2,2,2,2,2) for the steadiest held-out DD (9/10, -13%, 15 lots peak); do NOT use the 3-per-cell or 4-per-cell vectors (queue). NMA04 fade packs: waiting for EX-LON2's results.

## 18. NY AM: cells fitted with NY-FIB (exact engine, stored rule, 37 months 2023-09..2026-10, in-sample unless the last column; NY layers AS BUILT = ER sizer thr 0.30 x0.5, same-side governor, $28.8k stack cap, FIB key G 75/30 (kept); 'Asia-style' rows = + DLC N=3 per book + R-based STK -6R = NOT recommended). L6M / L3M = last 6 / 3 months of the data (to 2026-10-30). Cells keyless. 'peak open lots' counts every book including FIB (and on the 4-book base MF2 / MF4 / MF5); 'days >= 16' = days the peak reached 16 simultaneous lots (the ~16-contract top-5 queue); 'days with >= 2 trades open' = days two or more trades overlapped (NY-FIB itself runs several trades a day, so this is near 100% everywhere and not a discriminator). Worst simultaneous loss = the worst-day column. Held-out column: the vector is FIXED, read on the 10 two-period held-out windows of the 3-pick / 2-read splits (DD at or below the base in x of 10, mean DD change, mean worst-week change vs the base: positive = better).

| base | lots (NMC01 / NMA04 / NMA06 / NMA07 / NMC09 / NMD03) | layers | ALL net | max DD | worst wk | worst day | L6M net / DD | L3M net / DD | give-back of cells | peak open lots | days >= 16 lots | days with >= 2 trades open (of days traded) | held-out windows DD<=base / mean DD / ww worse-better |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| fib | none | as built | +1054k | 109.4k | -48.7k | -31.4k | +307k / 101.6k | +22k / 101.6k | | | | | |
| fib | 0 / 0 / 0 / 0 / 0 / 2 | as built | +1130k | 105.2k | -48.5k | -32.0k | +322k / 99.8k | +30k / 99.8k | \$184k | 8 | 0 | 261 of 782 | 7/10, -1.8%, 0.2k |
| fib | 0 / 0 / 0 / 0 / 0 / 4 | as built | +1199k | 102.9k | -48.5k | -32.6k | +337k / 98.1k | +38k / 98.1k | \$372k | 10 | 0 | 261 of 782 | 7/10, -2.5%, 0.4k |
| fib | 2 / 2 / 2 / 2 / 2 / 0 | as built | +1596k | 97.1k | -48.2k | -32.2k | +464k / 78.7k | +75k / 78.7k | \$2506k | 15 | 0 | 768 of 795 | 10/10, -13.0%, 2.0k |
| fib | 2 / 2 / 2 / 2 / 2 / 0 | Asia-style | +1621k | 107.7k | -48.2k | -27.0k | +491k / 76.7k | +94k / 76.7k | \$2456k | 15 | 0 | 766 of 795 | 7/10, -16.0%, 4.0k |
| fib | 2 / 2 / 2 / 2 / 2 / 2 | as built | +1671k | 92.9k | -48.2k | -32.8k | +480k / 76.9k | +83k / 76.9k | \$2691k | 15 | 0 | 770 of 795 | 10/10, -13.3%, 2.2k |
| fib | 2 / 2 / 2 / 2 / 2 / 4 | as built | +1740k | 90.6k | -48.2k | -33.4k | +495k / 75.7k | +91k / 75.7k | \$2879k | 16 | 7 | 770 of 795 | 10/10, -13.3%, 2.4k |
| fib | 3 / 0 / 4 / 0 / 1 / 0 | as built | +1640k | 74.7k | -42.9k | -35.0k | +460k / 67.5k | +96k / 67.5k | \$1998k | 14 | 0 | 708 of 795 | 10/10, -23.8%, 5.3k |
| fib | 3 / 0 / 4 / 0 / 1 / 0 | Asia-style | +1657k | 74.7k | -42.9k | -30.2k | +477k / 67.5k | +103k / 67.5k | \$1994k | 14 | 0 | 708 of 795 | 10/10, -23.8%, 6.2k |
| fib | 3 / 0 / 4 / 0 / 1 / 2 | as built | +1716k | 71.6k | -42.9k | -35.6k | +475k / 67.0k | +104k / 67.0k | \$2181k | 14 | 0 | 732 of 795 | 10/10, -23.2%, 5.7k |
| fib | 3 / 0 / 4 / 0 / 1 / 4 | as built | +1785k | 70.4k | -42.9k | -36.2k | +490k / 66.6k | +112k / 66.6k | \$2369k | 15 | 0 | 732 of 795 | 10/10, -22.5%, 5.9k |
| fib | 3 / 1 / 4 / 0 / 0 / 0 | as built | +1692k | 75.1k | -43.0k | -34.2k | +483k / 64.3k | +93k / 64.3k | \$2262k | 14 | 0 | 730 of 793 | 10/10, -24.2%, 5.4k |
| fib | 3 / 1 / 4 / 0 / 0 / 0 | Asia-style | +1708k | 75.1k | -43.0k | -30.4k | +501k / 64.3k | +102k / 64.3k | \$2264k | 14 | 0 | 730 of 793 | 10/10, -24.2%, 6.8k |
| fib | 3 / 1 / 4 / 0 / 0 / 2 | as built | +1768k | 72.7k | -43.0k | -34.8k | +498k / 63.8k | +101k / 63.8k | \$2446k | 14 | 0 | 736 of 793 | 10/10, -23.9%, 5.6k |
| fib | 3 / 1 / 4 / 0 / 0 / 4 | as built | +1837k | 71.2k | -43.0k | -35.4k | +512k / 63.3k | +108k / 63.3k | \$2634k | 15 | 0 | 736 of 793 | 10/10, -23.4%, 5.9k |
| fib | 3 / 3 / 3 / 3 / 3 / 0 | as built | +1955k | 87.2k | -47.1k | -32.8k | +570k / 68.2k | +111k / 68.2k | \$4464k | 20 | 21 | 768 of 795 | 7/10, -14.9%, 2.5k |
| fib | 3 / 3 / 3 / 3 / 3 / 0 | Asia-style | +1978k | 91.1k | -47.1k | -31.9k | +588k / 65.8k | +116k / 65.8k | \$4426k | 20 | 21 | 768 of 795 | 7/10, -17.5%, 4.7k |
| fib | 3 / 4 / 4 / 0 / 0 / 1 | as built | +1879k | 81.9k | -44.8k | -34.3k | +548k / 63.8k | +109k / 63.8k | \$3426k | 17 | 5 | 736 of 793 | 7/10, -15.3%, 3.2k |
| fib | 4 / 0 / 4 / 0 / 2 / 3 | as built | +1820k | 72.2k | -42.2k | -37.1k | +493k / 64.5k | +110k / 64.5k | \$2552k | 16 | 4 | 732 of 795 | 10/10, -24.2%, 6.3k |
| fib | 4 / 0 / 4 / 0 / 2 / 4 | as built | +1843k | 72.2k | -42.2k | -37.4k | +497k / 64.5k | +112k / 64.5k | \$2596k | 16 | 6 | 732 of 795 | 10/10, -23.9%, 6.3k |
| fib | 4 / 4 / 4 / 0 / 4 / 0 | as built | +1979k | 87.9k | -46.5k | -34.0k | +570k / 63.8k | +113k / 63.8k | \$4491k | 22 | 28 | 759 of 795 | 5/10, -14.4%, 1.8k |
| fib | 4 / 4 / 4 / 0 / 4 / 0 | Asia-style | +1999k | 87.9k | -46.5k | -34.0k | +587k / 63.8k | +118k / 63.8k | \$4472k | 22 | 28 | 759 of 795 | 5/10, -14.4%, 2.2k |
| fib | 4 / 4 / 4 / 2 / 3 / 0 | as built | +2032k | 88.0k | -46.7k | -34.9k | +592k / 63.3k | +121k / 63.3k | \$4620k | 21 | 40 | 768 of 795 | 5/10, -14.0%, 1.8k |
| fib | 4 / 4 / 4 / 2 / 3 / 0 | Asia-style | +2051k | 88.0k | -46.7k | -34.9k | +609k / 63.3k | +126k / 63.3k | \$4601k | 21 | 40 | 768 of 795 | 5/10, -14.0%, 2.2k |
| fib | 4 / 4 / 4 / 4 / 4 / 0 | as built | +2097k | 92.4k | -48.0k | -34.4k | +613k / 63.3k | +126k / 63.3k | \$5049k | 24 | 73 | 768 of 795 | 5/10, -12.4%, 1.6k |
| fib | 4 / 4 / 4 / 4 / 4 / 0 | Asia-style | +2117k | 91.0k | -48.0k | -34.4k | +631k / 63.3k | +131k / 63.3k | \$5030k | 24 | 73 | 768 of 795 | 5/10, -12.4%, 2.0k |
| fib | 4 / 4 / 4 / 4 / 4 / 4 | as built | +2244k | 91.2k | -48.0k | -34.6k | +643k / 62.3k | +142k / 62.3k | \$5418k | 24 | 87 | 770 of 795 | 5/10, -11.3%, 2.0k |
| four | none | as built | +2281k | 113.0k | -57.3k | -42.5k | +865k / 78.8k | +209k / 78.8k | | | | | |
| four | 0 / 0 / 0 / 0 / 0 / 2 | as built | +2356k | 113.0k | -57.3k | -40.9k | +878k / 78.8k | +216k / 78.8k | \$180k | 23 | 236 | 785 of 795 | 9/10, -1.5%, -0.2k |
| four | 0 / 0 / 0 / 0 / 0 / 4 | as built | +2425k | 112.9k | -57.2k | -39.3k | +891k / 78.9k | +223k / 78.9k | \$365k | 25 | 249 | 785 of 795 | 9/10, -3.0%, -0.7k |
| four | 2 / 2 / 2 / 2 / 2 / 0 | as built | +2781k | 119.5k | -62.1k | -41.9k | +1001k / 68.3k | +260k / 68.3k | \$2498k | 29 | 324 | 795 of 796 | 10/10, -17.6%, -2.9k |
| four | 2 / 2 / 2 / 2 / 2 / 2 | as built | +2866k | 117.9k | -62.0k | -41.9k | +1014k / 68.0k | +267k / 68.0k | \$2676k | 29 | 332 | 795 of 796 | 10/10, -18.5%, -3.0k |
| four | 2 / 2 / 2 / 2 / 2 / 4 | as built | +2931k | 116.3k | -62.0k | -41.9k | +1024k / 67.8k | +274k / 67.8k | \$2859k | 31 | 335 | 795 of 796 | 10/10, -19.2%, -3.3k |
| four | 3 / 0 / 4 / 0 / 1 / 0 | as built | +2858k | 116.9k | -59.8k | -42.8k | +1016k / 59.3k | +282k / 59.3k | \$1995k | 28 | 320 | 793 of 796 | 10/10, -25.4%, 2.8k |
| four | 3 / 0 / 4 / 0 / 1 / 2 | as built | +2919k | 115.3k | -59.7k | -42.8k | +1015k / 59.4k | +289k / 59.4k | \$2174k | 28 | 326 | 793 of 796 | 10/10, -26.5%, 2.5k |
| four | 3 / 0 / 4 / 0 / 1 / 4 | as built | +2988k | 113.8k | -59.6k | -42.8k | +1033k / 59.5k | +295k / 59.5k | \$2358k | 30 | 335 | 793 of 796 | 10/10, -27.0%, 2.6k |
| four | 3 / 1 / 4 / 0 / 0 / 0 | as built | +2890k | 119.4k | -61.4k | -42.0k | +1033k / 58.1k | +274k / 58.1k | \$2256k | 29 | 334 | 792 of 796 | 10/10, -22.6%, 0.3k |
| four | 3 / 1 / 4 / 0 / 0 / 2 | as built | +2951k | 117.8k | -61.3k | -42.0k | +1032k / 58.2k | +281k / 58.2k | \$2436k | 29 | 338 | 792 of 796 | 10/10, -23.7%, 0.5k |
| four | 3 / 1 / 4 / 0 / 0 / 4 | as built | +3025k | 116.3k | -61.2k | -42.0k | +1051k / 58.3k | +288k / 58.3k | \$2620k | 29 | 347 | 792 of 796 | 10/10, -24.6%, 0.6k |
| four | 3 / 4 / 4 / 0 / 0 / 1 | as built | +3017k | 123.1k | -66.9k | -42.3k | +1070k / 65.8k | +281k / 65.8k | \$3409k | 32 | 378 | 792 of 796 | 10/10, -24.1%, -3.5k |
| four | 4 / 4 / 4 / 0 / 4 / 0 | as built | +3112k | 127.9k | -67.7k | -43.9k | +1098k / 69.7k | +284k / 69.7k | \$4484k | 33 | 425 | 794 of 796 | 10/10, -26.3%, -5.5k |

PLAIN READING. (1) NY-FIB alone: +1,054k / DD 109.4k / worst wk -48.7k / worst day -31.4k / L6M +307k / L3M +22k (the as-built 4-book run: +2,281k / 113.0k / -57.3k). (2) On FIB ALONE the cells lower the in-sample DD in every row and the SMALL vectors hold it out: (3,1,4,0,0,2): +1,768k / DD 72.7k (-34%) / worst wk -43.0k / worst day -34.8k / L6M +498k / DD 63.8k, peak 14 lots, held-out DD <= FIB in 10 of 10 windows, mean -23.9%, worst week 5.6k better; (3,0,4,0,1,2): +1,716k / 71.6k / -42.9k, 10/10, -23.2%; (3,0,4,0,1,0): +1,640k / 74.7k, 10/10, -23.8%; (2,2,2,2,2,0) +1,596k / 97.1k, 10/10, -13.0%. The BIG vectors earn more but hold out worse and break the queue: (4,4,4,0,4,0) +1,979k / 87.9k, held-out 5/10; (4,4,4,4,4,0) +2,097k / 92.4k, 5/10, 24 peak lots (73 days >= 16); (3,3,3,3,3,0) 20 peak lots (21 days). The 'searched weights at equal DD to FIB alone' (4,4,4,0,4,0) is NOT recommended (22 peak lots, held-out 5/10). (3) NMD03 (the fade leg): alone +2 / +4 lots on FIB: +1,130k / +1,199k, DD 105.2k / 102.9k (-4% / -6%), held-out 7/10, -1.8% / -2.5%, worst week unchanged, peak 8 / 10 lots; as a leg on top of the small vectors it adds +60-70k for 2 lots and -1..-3k DD (e.g. (3,0,4,0,1): 74.7k -> 71.6k with 2 lots): small, consistent, queue-safe. (4) RESIZE (cap 4 lots per cell): 1x (3,1,4,0,0,2) +1,768k / 72.7k; 1.5x (4,0,4,0,2,3) +1,820k / 72.2k / worst day -37.1k / peak 16 / 4 days >= 16; 2x (4,0,4,0,2,4) +1,843k / 72.2k / peak 16 / 6 days >= 16: the resize SATURATES (cap 4 per cell): lots beyond 1x add under 4% income at the same DD and touch the queue. (5) ON THE 4-BOOK STACK BASE the same vectors lift income by +25..+36% (e.g. (3,1,4,0,0,2) +2,951k vs +2,281k) but the full-window max DD is HIGHER by 3-13% (117.8k vs 113.0k; the large vector 127.9k) and the worst week worse by 4-10k; the held-out windows show lower DD (10/10, -22..-27%) because the 4-book DD peak spans a period boundary; the 4-book stack already runs 23 lots at peak, so any cell adds capacity risk (29-33 peak lots, 330-425 days >= 16). So on the 4-book base the cells ADD INCOME BUT DO NOT LOWER THE FULL-WINDOW DRAWDOWN. (6) Layers: the Asia-style DLC N=3 + STK-6R rows change income by +1% and DD by -4% .. +10% (worse at (2,2,2,2,2): 97.1k -> 107.7k): not recommended. (7) Keys (give-back + loss cut): earlier cells NMC01 TR=50/1.0 only (near no-op), NMA04 / NMA06 / NMA07 / NMC09 none pass (income -55..-98%); NMD03 / NMD02 / NME05 / NME07 key grids (7,392 rows) are queued, NOT yet read: the recommended row is KEYLESS. (8) Held-out of the recommended row: DD <= FIB in 10/10 windows (mean -23.9%, worst week +5.6k better, income +\$300k+ per window): the in-sample DD cut (-34%) holds out on the FIB-alone base; on the 4-book base the DD benefit is not in the full window.
ONE ROW TO CODE (NY AM, NY-FIB kept): NMC01 x3, NMA04 x1, NMA06 x4, NMD03 x2 (10 cell lots; peak 14 simultaneous lots with FIB, below the 16-contract queue); no keys; NY layers as built (no Asia-style layers); exact in-sample on FIB alone: +1,768k / DD 72.7k / worst week -43.0k / worst day -34.8k / L6M +498k (DD 63.8k) / L3M +101k; held-out DD <= FIB 10 of 10 windows. Caveat: on the 4-book base it adds +29% income at a +4% higher full-window DD.

### 18.2 Section-18 table with give-back, co-occurrence of the new cells and the 4-book peak-lot check (exact, stored rule, 37 months, in-sample unless the last column; NY layers as built; L6M / L3M = last 6 / 3 months of the data to 2026-10-30)
Columns added: give-back TOTAL (FIB + 4-book streams + cells, $k) and cells only; peak open lots and days >= 16 lots; days with NY-FIB open together with 2 or more NEW cells (of the new cells' books MF6..MF11) and the worst such day's P&L (date) = the worst simultaneous loss across the new books plus FIB; L3M net / DD for every row. FIB-alone base: +1,054k / DD 109.4k; give-back 9,460k. 4-book base: +2,281k / DD 113.0k; give-back 28,026k; the 4-book stack alone already peaks at 23 open lots.

| base | lots (NMC01 / NMA04 / NMA06 / NMA07 / NMC09 / NMD03) | layers | ALL net | max DD | worst wk | worst day | L6M net / DD | L3M net / DD | give-back total \$k (FIB + cells; cells only) | peak open lots / days >= 16 | days with FIB + 2 or more NEW cells open together; worst such day P&L (date) | held-out DD<=base / mean DD / ww |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| fib | none | as built | +1054k | 109.4k | -48.7k | -31.4k | +307k / 101.6k | +22k / 101.6k | 9460; 0 | 6 | 0 days | |
| fib | 0 / 0 / 0 / 0 / 0 / 2 | as built | +1130k | 105.2k | -48.5k | -32.0k | +322k / 99.8k | +30k / 99.8k | 9644; 184 | 8 / 0 | 0 of 782 days; +0.0k (None) | 7/10, -1.8%, 0.2k |
| fib | 0 / 0 / 0 / 0 / 0 / 4 | as built | +1199k | 102.9k | -48.5k | -32.6k | +337k / 98.1k | +38k / 98.1k | 9832; 372 | 10 / 0 | 0 of 782 days; +0.0k (None) | 7/10, -2.5%, 0.4k |
| fib | 2 / 2 / 2 / 2 / 2 / 0 | as built | +1596k | 97.1k | -48.2k | -32.2k | +464k / 78.7k | +75k / 78.7k | 11966; 2506 | 15 / 0 | 553 of 795 days; -30.1k (2026-08-05) | 10/10, -13.0%, 2.0k |
| fib | 2 / 2 / 2 / 2 / 2 / 2 | as built | +1671k | 92.9k | -48.2k | -32.8k | +480k / 76.9k | +83k / 76.9k | 12151; 2691 | 15 / 0 | 593 of 795 days; -31.7k (2025-03-14) | 10/10, -13.3%, 2.2k |
| fib | 2 / 2 / 2 / 2 / 2 / 4 | as built | +1740k | 90.6k | -48.2k | -33.4k | +495k / 75.7k | +91k / 75.7k | 12339; 2879 | 16 / 7 | 593 of 795 days; -32.6k (2025-03-14) | 10/10, -13.3%, 2.4k |
| fib | 3 / 0 / 4 / 0 / 1 / 0 | as built | +1640k | 74.7k | -42.9k | -35.0k | +460k / 67.5k | +96k / 67.5k | 11458; 1998 | 14 / 0 | 341 of 795 days; -31.1k (2026-08-05) | 10/10, -23.8%, 5.3k |
| fib | 3 / 0 / 4 / 0 / 1 / 2 | as built | +1716k | 71.6k | -42.9k | -35.6k | +475k / 67.0k | +104k / 67.0k | 11641; 2181 | 14 / 0 | 383 of 795 days; -31.1k (2026-08-05) | 10/10, -23.2%, 5.7k |
| fib | 3 / 0 / 4 / 0 / 1 / 4 | as built | +1785k | 70.4k | -42.9k | -36.2k | +490k / 66.6k | +112k / 66.6k | 11829; 2369 | 15 / 0 | 383 of 795 days; -31.1k (2026-08-05) | 10/10, -22.5%, 5.9k |
| fib | 3 / 1 / 4 / 0 / 0 / 0 | as built | +1692k | 75.1k | -43.0k | -34.2k | +483k / 64.3k | +93k / 64.3k | 11722; 2262 | 14 / 0 | 364 of 793 days; -24.8k (2026-08-13) | 10/10, -24.2%, 5.4k |
| fib | 3 / 1 / 4 / 0 / 0 / 2 | as built | +1768k | 72.7k | -43.0k | -34.8k | +498k / 63.8k | +101k / 63.8k | 11906; 2446 | 14 / 0 | 442 of 793 days; -29.1k (2026-02-04) | 10/10, -23.9%, 5.6k |
| fib | 3 / 1 / 4 / 0 / 0 / 4 | as built | +1837k | 71.2k | -43.0k | -35.4k | +512k / 63.3k | +108k / 63.3k | 12094; 2634 | 15 / 0 | 442 of 793 days; -27.5k (2026-02-04) | 10/10, -23.4%, 5.9k |
| fib | 3 / 3 / 3 / 3 / 3 / 0 | as built | +1955k | 87.2k | -47.1k | -32.8k | +570k / 68.2k | +111k / 68.2k | 13925; 4464 | 20 / 21 | 553 of 795 days; -31.9k (2026-08-05) | 7/10, -14.9%, 2.5k |
| fib | 3 / 4 / 4 / 0 / 0 / 1 | as built | +1879k | 81.9k | -44.8k | -34.3k | +548k / 63.8k | +109k / 63.8k | 12886; 3426 | 17 / 5 | 441 of 793 days; -27.0k (2024-10-23) | 7/10, -15.3%, 3.2k |
| fib | 4 / 0 / 4 / 0 / 2 / 3 | as built | +1820k | 72.2k | -42.2k | -37.1k | +493k / 64.5k | +110k / 64.5k | 12012; 2552 | 16 / 4 | 383 of 795 days; -31.4k (2026-08-05) | 10/10, -24.2%, 6.3k |
| fib | 4 / 0 / 4 / 0 / 2 / 4 | as built | +1843k | 72.2k | -42.2k | -37.4k | +497k / 64.5k | +112k / 64.5k | 12056; 2596 | 16 / 6 | 383 of 795 days; -31.4k (2026-08-05) | 10/10, -23.9%, 6.3k |
| fib | 4 / 4 / 4 / 0 / 4 / 0 | as built | +1979k | 87.9k | -46.5k | -34.0k | +570k / 63.8k | +113k / 63.8k | 13952; 4491 | 22 / 28 | 484 of 795 days; -32.1k (2026-08-05) | 5/10, -14.4%, 1.8k |
| fib | 4 / 4 / 4 / 2 / 3 / 0 | as built | +2032k | 88.0k | -46.7k | -34.9k | +592k / 63.3k | +121k / 63.3k | 14080; 4620 | 21 / 40 | 553 of 795 days; -34.9k (2025-03-14) | 5/10, -14.0%, 1.8k |
| fib | 4 / 4 / 4 / 4 / 4 / 0 | as built | +2097k | 92.4k | -48.0k | -34.4k | +613k / 63.3k | +126k / 63.3k | 14509; 5049 | 24 / 73 | 554 of 795 days; -34.4k (2026-08-05) | 5/10, -12.4%, 1.6k |
| fib | 4 / 4 / 4 / 4 / 4 / 4 | as built | +2244k | 91.2k | -48.0k | -34.6k | +643k / 62.3k | +142k / 62.3k | 14879; 5418 | 24 / 87 | 594 of 795 days; -34.4k (2026-08-05) | 5/10, -11.3%, 2.0k |
| four | none | as built | +2281k | 113.0k | -57.3k | -42.5k | +865k / 78.8k | +209k / 78.8k | 28026; 0 | 6 (FIB) / 23 (4-book) | 0 days | |
| four | 0 / 0 / 0 / 0 / 0 / 2 | as built | +2356k | 113.0k | -57.3k | -40.9k | +878k / 78.8k | +216k / 78.8k | 28206; 180 | 23 / 236 | 0 of 795 days; +0.0k (None) | 9/10, -1.5%, -0.2k |
| four | 0 / 0 / 0 / 0 / 0 / 4 | as built | +2425k | 112.9k | -57.2k | -39.3k | +891k / 78.9k | +223k / 78.9k | 28385; 365 | 25 / 249 | 0 of 795 days; +0.0k (None) | 9/10, -3.0%, -0.7k |
| four | 2 / 2 / 2 / 2 / 2 / 0 | as built | +2781k | 119.5k | -62.1k | -41.9k | +1001k / 68.3k | +260k / 68.3k | 30520; 2498 | 29 / 324 | 553 of 796 days; -41.9k (2026-08-05) | 10/10, -17.6%, -2.9k |
| four | 2 / 2 / 2 / 2 / 2 / 2 | as built | +2866k | 117.9k | -62.0k | -41.9k | +1014k / 68.0k | +267k / 68.0k | 30690; 2676 | 29 / 332 | 591 of 796 days; -41.9k (2026-08-05) | 10/10, -18.5%, -3.0k |
| four | 2 / 2 / 2 / 2 / 2 / 4 | as built | +2931k | 116.3k | -62.0k | -41.9k | +1024k / 67.8k | +274k / 67.8k | 30878; 2859 | 31 / 335 | 591 of 796 days; -41.9k (2026-08-05) | 10/10, -19.2%, -3.3k |
| four | 3 / 0 / 4 / 0 / 1 / 0 | as built | +2858k | 116.9k | -59.8k | -42.8k | +1016k / 59.3k | +282k / 59.3k | 30010; 1995 | 28 / 320 | 341 of 796 days; -42.8k (2026-08-05) | 10/10, -25.4%, 2.8k |
| four | 3 / 0 / 4 / 0 / 1 / 2 | as built | +2919k | 115.3k | -59.7k | -42.8k | +1015k / 59.4k | +289k / 59.4k | 30208; 2174 | 28 / 326 | 382 of 796 days; -42.8k (2026-08-05) | 10/10, -26.5%, 2.5k |
| four | 3 / 0 / 4 / 0 / 1 / 4 | as built | +2988k | 113.8k | -59.6k | -42.8k | +1033k / 59.5k | +295k / 59.5k | 30356; 2358 | 30 / 335 | 382 of 796 days; -42.8k (2026-08-05) | 10/10, -27.0%, 2.6k |
| four | 3 / 1 / 4 / 0 / 0 / 0 | as built | +2890k | 119.4k | -61.4k | -42.0k | +1033k / 58.1k | +274k / 58.1k | 30263; 2256 | 29 / 334 | 364 of 796 days; -38.4k (2024-09-04) | 10/10, -22.6%, 0.3k |
| four | 3 / 1 / 4 / 0 / 0 / 2 | as built | +2951k | 117.8k | -61.3k | -42.0k | +1032k / 58.2k | +281k / 58.2k | 30461; 2436 | 29 / 338 | 438 of 796 days; -37.6k (2024-09-04) | 10/10, -23.7%, 0.5k |
| four | 3 / 1 / 4 / 0 / 0 / 4 | as built | +3025k | 116.3k | -61.2k | -42.0k | +1051k / 58.3k | +288k / 58.3k | 30633; 2620 | 29 / 347 | 438 of 796 days; -37.4k (2024-12-19) | 10/10, -24.6%, 0.6k |
| four | 3 / 4 / 4 / 0 / 0 / 1 | as built | +3017k | 123.1k | -66.9k | -42.3k | +1070k / 65.8k | +281k / 65.8k | 31409; 3409 | 32 / 378 | 437 of 796 days; -41.0k (2024-09-04) | 10/10, -24.1%, -3.5k |
| four | 4 / 0 / 4 / 0 / 2 / 3 | as built | +3023k | 116.0k | -62.0k | -43.2k | +1038k / 58.6k | +293k / 58.6k | 30533; 2541 | 30 / 339 | 382 of 796 days; -43.2k (2026-08-05) | 10/10, -27.7%, 2.8k |
| four | 4 / 0 / 4 / 0 / 2 / 4 | as built | +3047k | 116.0k | -62.0k | -43.2k | +1042k / 58.6k | +295k / 58.6k | 30577; 2585 | 31 / 344 | 382 of 796 days; -43.2k (2026-08-05) | 10/10, -27.9%, 2.7k |
| four | 4 / 4 / 4 / 0 / 4 / 0 | as built | +3112k | 127.9k | -67.7k | -43.9k | +1098k / 69.7k | +284k / 69.7k | 32454; 4484 | 33 / 425 | 482 of 796 days; -43.9k (2026-08-05) | 10/10, -26.3%, -5.5k |
| four | 4 / 4 / 4 / 4 / 4 / 4 | as built | +3407k | 126.8k | -66.8k | -46.2k | +1195k / 68.7k | +311k / 68.7k | 33369; 5395 | 37 / 473 | 592 of 796 days; -46.2k (2026-08-05) | 10/10, -23.5%, -7.1k |

READING (18.2): (1) GIVE-BACK: every cell vector adds give-back in proportion to its lots (cells only \$2.2M at 10 lots (3,1,4,0,0,2) = +24% of FIB's \$9.5M on +68% income); no key lowers it (see keys below). (2) CO-OCCURRENCE: with the recommended (3,1,4,0,0,2) NY-FIB and at least two of the new cells are open together on 442 of 793 trading days; the worst such day lost -29.1k (2026-02-04) against the worst day overall -34.8k; the other worst co-occurrence days: -31.1k / -31.4k / -34.4k on 2026-08-05 and -31.7k / -34.9k on 2025-03-14 for the larger vectors: the cells lose together with FIB on the same few days (2026-08-05, 2025-03-14, 2024-09-04 on the 4-book base: -38.4k / -41.0k). (3) 4-BOOK PEAK-LOT CHECK: the 4-book stack alone peaks at 23 open lots; adding the cells raises the peak to 25 (NMD03 x4 only), 28-29 (the small vectors), 30-33 (3 / 3.. and the larger) and 37 (all four per cell); days with >= 16 open lots go from 236+ to 320-473: any of these vectors exceeds the 16-contract queue on 1/3 to 1/2 of the days, i.e. on the 4-book base the cells are NOT queue-safe at any lot count above about 2-3 lots. Lower-lot 4-book variants (1,1,2,0,0,1) / (2,0,2,0,0,1) / (2,1,2,0,0,0) / (1,0,2,0,0,1) are running (148 rows, class -5 front; the queue was slow at 14:00Z: numbers follow in 18.3). (4) KEYS: NMD03 / NMD02 / NME05 / NME07 key grids: NMD03 745 of 1,848 rows done at 14:00Z, the others queued: the recommended row stays keyless until a key passes on give-back.

### 18.3 LOWER-LOT variants on the 4-book base that keep the peak near the stack's own 23 lots (exact, in-sample; base 4-book as built +2,281k / DD 113.0k / ww -57.3k / worst day -42.5k / L6M DD 78.8k; held-out windows = fixed vector read on the 10 two-period windows)

| base | lots (NMC01 / NMA04 / NMA06 / NMA07 / NMC09 / NMD03) | layers | ALL net | max DD | worst wk | worst day | L6M net / DD | L3M net / DD | give-back total; cells only ($k) | peak open lots / days >= 16 | days FIB + 2 or more new cells open together; worst such day | held-out DD<=base / mean DD / ww |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| four | 1 / 0 / 2 / 0 / 0 / 1 | as built | +2563k | 110.1k | -57.7k | -41.7k | +938k / 69.1k | +246k / 69.1k | 28895; 886 | 24 / 268 | 199 of 796 days; -39.3k (2024-10-02) | 10/10, -12.4%, -1.0k |
| four | 1 / 1 / 2 / 0 / 0 / 1 | as built | +2646k | 113.1k | -58.5k | -40.1k | +969k / 69.1k | +246k / 69.1k | 29573; 1560 | 25 / 291 | 437 of 796 days; -38.9k (2024-09-04) | 10/10, -11.6%, -3.5k |
| four | 2 / 0 / 2 / 0 / 0 / 1 | as built | +2617k | 112.4k | -60.0k | -41.7k | +947k / 67.9k | +248k / 67.9k | 28967; 958 | 25 / 272 | 199 of 796 days; -39.3k (2024-10-02) | 10/10, -13.8%, -0.8k |
| four | 2 / 1 / 2 / 0 / 0 / 0 | as built | +2656k | 116.9k | -60.9k | -40.9k | +969k / 67.9k | +243k / 67.9k | 29507; 1493 | 26 / 291 | 364 of 796 days; -38.5k (2024-09-04) | 10/10, -12.9%, -3.5k |

Reading: (1,0,2,0,0,1) = NMC01 x1 + NMA06 x2 + NMD03 x1 (4 cell lots) is the 4-book variant that works: +2,563k (+12%) / full-window DD 110.1k (-2.6%, the first 4-book variant that does not raise the DD) / worst week -57.7k (flat) / worst day -41.7k / L6M +938k with DD 69.1k (-12% vs 78.8k) / L3M DD 69.1k; give-back +\$0.9M on the cells; peak open lots 24 (stack alone 23); days >= 16 lots 268 (the stack alone has 236+); held-out windows DD <= stack in 10/10, mean -12.4%. Adding NMA04 x1 (1,1,2,0,0,1): +2,646k but DD 113.1k (no gain); (2,0,2,0,0,1) +2,617k / 112.4k; (2,1,2,0,0,0) +2,656k / 116.9k. So on the 4-book base the cells at ~4 lots add +12% income at equal-to-lower DD; beyond that the DD rises.

### 18.4 NMD03 key (exact 1 lot): TR=50/2.0 PASS by rule (DD 3.2k -> 2.5k, give-back $160k -> $155k, income -11
### 18.4 NMD03 key (exact 1 lot, in-sample)
TR=50/2.0 passes the rule (DD 3.2k -> 2.5k, worst week -1.8k -> -1.5k, give-back $160k -> $155k, income -11%, WF 6/85/9 weak); the loss side CUTAT 15/-0.5 has no effect. The recommended rows stay KEYLESS. NMD02, NME05 and NME07 key grids are pending.

### 18.5 v74 check: are the NY AM session layers applied to the new cells? (exact, 37 months; set TL3_EXF_NY7_four_l4 = whole NY AM stack + NMC01 x1 + NMA06 x2 + NMD03 x1; read from the set JSON and the exact trades)
| layer (NY AM as built) | setting | applied to the new cells | evidence |
|---|---|---|---|
| choppy-market sizer | ER(20, 5-min) < 0.30 -> lots x 0.5 half-up, min 1, tags '*' | YES | NMA06: 329 trades at 1 lot, 241 at 2 lots of 570 |
| stop-run pause | not in the NY as-built | n/a | no dl_hooks |
| same-side-loss skip | 2 same-side losses, no evidence -> skip; gov_book = FIB + MF2 + MF4 + MF5 + the 3 new tags | YES | tags extended |
| book lock | arm 2.0 R, keep 0.67, weekly floor -12 R; R = base lots x size mult x stop x $20 | YES | NMD03 26 BookLock exits |
| per-book loss halt in R | none in the NY as-built | n/a | |
| per-book day caps | stream cap +$72,000 / -$21,600 on every book | YES (copied; = 72 R for NMD03: inert there) | |
| fixed session loss stop | $28,800 on CLOSED day P&L of the listed books | YES: the new cells' closed P&L counts and they are halted by it | DayHalt exits: NMA06 1, NMD03 3 |
| late-entry rule | not in the NY as-built | n/a | |
| zones | none in the NY set | n/a | |
| stack cut share | None | n/a | |
R of a new cell = its own stop x $20 x lots (NMD03 stop 15 pts: 1-lot R = $300; NMA06 stop 60: $1,200 per lot; NMC01 stop 120: $2,400): YES. Time exits: NMA06 and NMD03 carry the 60-minute time exit (UWTime exits, max hold 60 min); NMC01 (T0 bracket) has an event exit time of at most 150 min (median hold 28 min, 163 UWTime exits). NOT applied to the new cells: the live books' own fitted LS keys (FIB gb 75/30 + tstop 120, MF2 xs, MF4 tstop 90, MF5 stuck) -- by design the new cells keep their tested bracket; the 'one re-entry' key (mxre) in the new cells' algo entries is ignored by dx_algo (only mx_algo reads it). Nothing was missed, so the as-fitted row IS the all-applied row.

Both rows (exact, in-sample; held-out = fixed vector on the 10 two-period windows vs the 4-book stack):
| row (exact, 37 months, in-sample unless last column) | ALL net | max DD | worst wk | worst day | L6M net / DD | L3M net / DD | give-back total; new cells (\$k) | held-out windows DD<=stack / mean DD / ww |
|---|---|---|---|---|---|---|---|---|
| 4-book as built (no new cells) | +2281k | 113.0k | -57.3k | -42.5k | +865k / 78.8k | +209k / 78.8k | 28026; 0 | 10/10, +0.0%, 0.0k |
| + NMC01 x1 / NMA06 x2 / NMD03 x1, NY layers as built = ALL APPLIED (as fitted) | +2563k | 110.1k | -57.7k | -41.7k | +938k / 69.1k | +246k / 69.1k | 28895; 886 | 10/10, -12.4%, -1.0k |
| + same, plus Asia-style SZW3 / DLC N=3 / STK -6R (optional layers; NOT in the NY as-built) | +2,485k | 110.1k | -57.7k | -40.4k | +916k / 69.1k | +214k / 69.1k | 28,324; 877 | 10/10, -12.1%, +0.5k |

Prior-day lines: my adapter builds NO prior-day lines; it scales the event files HF_<cell>.parquet that EX-LON2 built (lots only). Events on 2-6 Nov by ET year (2023 / 2024 / 2025 / 2026): NMC01 1 / 3 / 3 / 1; NMA04 1 / 6 / 6 / 1; NMA06 2 / 2 / 3 / 0; NMD03 0 / 3 / 2 / 0; NMD02 0 / 3 / 2 / 0 (2025-11 is zeroed in all exact sets). Whether any of those lines came from the holed store I cannot see: EX-LON2 states the holes (11-02..11-05) touch only tape on 11-05 / 11-06 and not the exact windows, so the exact and held-out numbers stand.

## 19. NY AM v76 with KEYS ON, trailing in the new books (exact, stored rule, 37 months, in-sample unless the last column; NY layers as built applied to the new cells; keys: NMC01 TR=50/1.0 target kept, NMD03 TR=50/2.0 target kept (+ its 60-min exit), NMA06 / NMC09 / NMA04 bracket + time exit). TR=a/b MEANING (engine code th_ls/ls_mgr.py + th_dynexit/dx_algo.py): arm when the best open profit reaches a% of the cell's target distance, then a persistent trail b x the cell's STOP distance behind the BEST price (resting stop, ratchets each second, only tightens): the build's meaning, no re-run needed. G=a/k = peaklock: once best >= a% of target the stop keeps k% of the PEAK open profit; BE = G with keep 0.

| base | row | ALL net | max DD | worst wk | worst day | L6M net / DD | L3M net / DD | give-back total; new cells (\$k) | held-out windows (10): DD<=base / mean DD / ww |
|---|---|---|---|---|---|---|---|---|---|
| fib | base as built | +1054k | 109.4k | -48.7k | -31.4k | | | 9460 | |
| fib | v76: NMC01 3 / NMA06 4 / NMC09 1 / NMD03 2 KEYS ON | +1692k | 73.7k | -42.9k | -34.8k | +443k / 73.7k | +90k / 73.7k | 11653; 2192 | 10/10, -21.1%, 4.7k |
| fib | v76: NMC01 3 / NMA06 4 / NMC09 1 / NMD03 2 keyless | +1716k | 71.6k | -42.9k | -35.6k | +475k / 67.0k | +104k / 67.0k | 11641; 2181 | 10/10, -23.2%, 5.7k |
| fib | NMA04 1 in place of NMC09 KEYS ON | +1744k | 71.1k | -43.0k | -34.0k | +466k / 69.3k | +87k / 69.3k | 11917; 2457 | 10/10, -22.5%, 4.7k |
| fib | NMA04 1 in place of NMC09 keyless | +1768k | 72.7k | -43.0k | -34.8k | +498k / 63.8k | +101k / 63.8k | 11906; 2446 | 10/10, -23.9%, 5.6k |
| four | base as built | +2281k | 113.0k | -57.3k | -42.5k | | | 28026 | |
| four | v76: NMC01 3 / NMA06 4 / NMC09 1 / NMD03 2 KEYS ON | +2899k | 111.8k | -58.1k | -42.8k | +983k / 59.4k | +274k / 59.4k | 30222; 2186 | 10/10, -28.3%, 2.2k |
| four | v76: NMC01 3 / NMA06 4 / NMC09 1 / NMD03 2 keyless | +2919k | 115.3k | -59.7k | -42.8k | +1015k / 59.4k | +289k / 59.4k | 30208; 2174 | 10/10, -26.5%, 2.5k |
| four | NMA04 1 in place of NMC09 KEYS ON | +2932k | 114.4k | -59.7k | -42.0k | +1000k / 58.2k | +267k / 58.2k | 30476; 2448 | 10/10, -26.3%, 0.1k |
| four | NMA04 1 in place of NMC09 keyless | +2951k | 117.8k | -61.3k | -42.0k | +1032k / 58.2k | +281k / 58.2k | 30461; 2436 | 10/10, -23.7%, 0.5k |

READING (19.1): the two passing trails barely move the lineup: keys ON vs keyless: income -24k (-1.4%) on FIB alone (+1,692k vs +1,716k), max DD 73.7k vs 71.6k (+3%), L6M DD 73.7k vs 67.0k (worse), give-back total \$11,653k vs \$11,641k (NOT reduced: +0.1%). On the 4-book base the keys ON lower the DD 115.3k -> 111.8k and the worst week -59.7k -> -58.1k for -20k income (-0.7%) and the same give-back (\$30,222k vs \$30,208k). The NMC01 TR=50/1.0 trail (arm 30 pts, stop 120 pts behind) and the NMD03 TR=50/2.0 (arm 20 pts, 30 pts behind with a 15-pt initial stop) are too loose to bind: plainly, the passing keys do not cut give-back in the lineup; the late-arming / partial grid (19.2, running) is where a real give-back cut would have to come from. NMA04 x1 in place of NMC09 x1: keys ON +1,744k / DD 71.1k / ww -43.0k (FIB alone) and +2,932k / 114.4k (4-book): equal or slightly better than the v76 lineup on FIB alone (DD 71.1k vs 73.7k, income +52k) and 2.6k worse on the 4-book DD. Held-out (fixed vector, 10 two-period windows): all rows DD <= base in 10 of 10, mean -21% to -23% (FIB alone), -26% to -28% (4-book).

### 19.2 Late-arming / partial trail search per new book (exact 1 lot, 42 months, in-sample; target kept; 24 settings each: G = arm 60/70/80/90% of target x keep 30/50/67/85% of the peak, TR = arm 50/70% x trail 0.25/0.5/0.75 x STOP behind the best, BE = break-even after 50/70% (peaklock keep 0). Time-based tighten in the last third of the time exit: NOT run (no engine hook; needs a new rule). Shown: the top 5 by give-back cut per $1 of income lost, with walk-forward (67 two-week periods better / equal / worse on DD and worst week); WF < 58% better = weak: every setting below is WEAK. The setting is delivered even though it fails the pass rule; the cost is the income-change column.)

**NMC01** (exact 1 lot, 42m, in-sample; reference bracket + time exit as tested: net +134k / DD 13.2k / ww -5.6k / give-back \$452k):
| setting | income change | DD | worst wk | give-back change | give-back cut per \$1 of income lost | WF b/e/w (DD, ww) |
|---|---|---|---|---|---|---|
| L_G80_30 | +3k | 12.6k | -5.6k | -23k (-5%) | no income lost | 27/55/18 |
| L_TR70_075 | +5k | 13.7k | -5.6k | -11k (-2%) | no income lost | 27/63/10 |
| L_G90_30 | -1k | 11.7k | -5.6k | -5k (-1%) | 7.06 | 9/79/12 |
| L_G80_50 | -6k | 13.4k | -5.6k | -25k (-6%) | 4.34 | 27/42/31 |
| L_G80_67 | -10k | 13.7k | -6.0k | -33k (-7%) | 3.31 | 28/48/24 |

**NMA04** (exact 1 lot, 42m, in-sample; reference bracket + time exit as tested: net +114k / DD 18.0k / ww -7.1k / give-back \$765k):
| setting | income change | DD | worst wk | give-back change | give-back cut per \$1 of income lost | WF b/e/w (DD, ww) |
|---|---|---|---|---|---|---|
| L_G70_85 | -51k | 12.6k | -5.7k | -268k (-35%) | 5.25 | 52/6/42 |
| L_G90_85 | -24k | 14.5k | -4.7k | -122k (-16%) | 5.03 | 33/33/34 |
| L_G60_85 | -66k | 10.4k | -5.8k | -328k (-43%) | 4.95 | 52/7/40 |
| L_G70_67 | -46k | 12.0k | -4.7k | -193k (-25%) | 4.23 | 48/10/42 |
| L_G80_85 | -48k | 13.9k | -5.5k | -187k (-24%) | 3.91 | 34/24/42 |

**NMA06** (exact 1 lot, 42m, in-sample; reference bracket + time exit as tested: net +79k / DD 6.4k / ww -3.5k / give-back \$278k):
| setting | income change | DD | worst wk | give-back change | give-back cut per \$1 of income lost | WF b/e/w (DD, ww) |
|---|---|---|---|---|---|---|
| L_G60_85 | -35k | 6.5k | -3.5k | -64k (-23%) | 1.81 | 25/42/33 |
| L_G70_85 | -28k | 5.5k | -3.5k | -41k (-15%) | 1.45 | 22/46/31 |
| L_G60_67 | -28k | 6.8k | -3.2k | -38k (-14%) | 1.34 | 25/45/30 |
| L_G80_85 | -20k | 6.6k | -3.5k | -25k (-9%) | 1.22 | 19/61/19 |
| L_TR50_025 | -27k | 5.4k | -3.2k | -33k (-12%) | 1.20 | 33/36/31 |

**NMC09** (exact 1 lot, 42m, in-sample; reference bracket + time exit as tested: net +58k / DD 12.9k / ww -3.5k / give-back \$472k):
| setting | income change | DD | worst wk | give-back change | give-back cut per \$1 of income lost | WF b/e/w (DD, ww) |
|---|---|---|---|---|---|---|
| L_G60_85 | -38k | 12.1k | -3.1k | -203k (-43%) | 5.31 | 42/34/24 |
| L_G80_85 | -25k | 11.9k | -3.0k | -126k (-27%) | 5.08 | 30/49/21 |
| L_G70_85 | -35k | 13.1k | -3.0k | -163k (-35%) | 4.68 | 40/42/18 |
| L_TR50_025 | -40k | 8.2k | -3.0k | -189k (-40%) | 4.68 | 37/39/24 |
| L_TR50_075 | -19k | 5.9k | -3.0k | -86k (-18%) | 4.62 | 31/42/27 |

**NMD03** (exact 1 lot, 42m, in-sample; reference bracket + time exit as tested: net +57k / DD 3.2k / ww -1.8k / give-back \$160k):
| setting | income change | DD | worst wk | give-back change | give-back cut per \$1 of income lost | WF b/e/w (DD, ww) |
|---|---|---|---|---|---|---|
| L_TR70_025 | -14k | 2.5k | -1.5k | -23k (-14%) | 1.60 | 13/85/1 |
| L_TR50_025 | -28k | 3.0k | -1.5k | -45k (-28%) | 1.57 | 27/63/10 |
| L_TR70_05 | -11k | 2.6k | -1.5k | -16k (-10%) | 1.49 | 13/82/4 |
| L_G70_85 | -14k | 2.6k | -1.5k | -20k (-13%) | 1.47 | 13/82/4 |
| L_G60_85 | -22k | 2.7k | -1.5k | -31k (-20%) | 1.42 | 21/72/7 |

**NMC01** (exact 1 lot, 42m, in-sample; reference bracket + time exit as tested: net +134k / DD 13.2k / ww -5.6k / give-back \$452k):
| setting | income change | DD | worst wk | give-back change | give-back cut per \$1 of income lost | WF b/e/w (DD, ww) |
|---|---|---|---|---|---|---|
| L_G80_30 | +3k | 12.6k | -5.6k | -23k (-5%) | no income lost | 27/55/18 |
| L_TR70_075 | +5k | 13.7k | -5.6k | -11k (-2%) | no income lost | 27/63/10 |
| L_G90_30 | -1k | 11.7k | -5.6k | -5k (-1%) | 7.06 | 9/79/12 |
| L_G80_50 | -6k | 13.4k | -5.6k | -25k (-6%) | 4.34 | 27/42/31 |
| L_G80_67 | -10k | 13.7k | -6.0k | -33k (-7%) | 3.31 | 28/48/24 |

**NMA04** (exact 1 lot, 42m, in-sample; reference bracket + time exit as tested: net +114k / DD 18.0k / ww -7.1k / give-back \$765k):
| setting | income change | DD | worst wk | give-back change | give-back cut per \$1 of income lost | WF b/e/w (DD, ww) |
|---|---|---|---|---|---|---|
| L_G70_85 | -51k | 12.6k | -5.7k | -268k (-35%) | 5.25 | 52/6/42 |
| L_G90_85 | -24k | 14.5k | -4.7k | -122k (-16%) | 5.03 | 33/33/34 |
| L_G60_85 | -66k | 10.4k | -5.8k | -328k (-43%) | 4.95 | 52/7/40 |
| L_G70_67 | -46k | 12.0k | -4.7k | -193k (-25%) | 4.23 | 48/10/42 |
| L_G80_85 | -48k | 13.9k | -5.5k | -187k (-24%) | 3.91 | 34/24/42 |

**NMA06** (exact 1 lot, 42m, in-sample; reference bracket + time exit as tested: net +79k / DD 6.4k / ww -3.5k / give-back \$278k):
| setting | income change | DD | worst wk | give-back change | give-back cut per \$1 of income lost | WF b/e/w (DD, ww) |
|---|---|---|---|---|---|---|
| L_G60_85 | -35k | 6.5k | -3.5k | -64k (-23%) | 1.81 | 25/42/33 |
| L_G70_85 | -28k | 5.5k | -3.5k | -41k (-15%) | 1.45 | 22/46/31 |
| L_G60_67 | -28k | 6.8k | -3.2k | -38k (-14%) | 1.34 | 25/45/30 |
| L_G80_85 | -20k | 6.6k | -3.5k | -25k (-9%) | 1.22 | 19/61/19 |
| L_TR50_025 | -27k | 5.4k | -3.2k | -33k (-12%) | 1.20 | 33/36/31 |

**NMC09** (exact 1 lot, 42m, in-sample; reference bracket + time exit as tested: net +58k / DD 12.9k / ww -3.5k / give-back \$472k):
| setting | income change | DD | worst wk | give-back change | give-back cut per \$1 of income lost | WF b/e/w (DD, ww) |
|---|---|---|---|---|---|---|
| L_G60_85 | -38k | 12.1k | -3.1k | -203k (-43%) | 5.31 | 42/34/24 |
| L_G80_85 | -25k | 11.9k | -3.0k | -126k (-27%) | 5.08 | 30/49/21 |
| L_G70_85 | -35k | 13.1k | -3.0k | -163k (-35%) | 4.68 | 40/42/18 |
| L_TR50_025 | -40k | 8.2k | -3.0k | -189k (-40%) | 4.68 | 37/39/24 |
| L_TR50_075 | -19k | 5.9k | -3.0k | -86k (-18%) | 4.62 | 31/42/27 |

**NMD03** (exact 1 lot, 42m, in-sample; reference bracket + time exit as tested: net +57k / DD 3.2k / ww -1.8k / give-back \$160k):
| setting | income change | DD | worst wk | give-back change | give-back cut per \$1 of income lost | WF b/e/w (DD, ww) |
|---|---|---|---|---|---|---|
| L_TR70_025 | -14k | 2.5k | -1.5k | -23k (-14%) | 1.60 | 13/85/1 |
| L_TR50_025 | -28k | 3.0k | -1.5k | -45k (-28%) | 1.57 | 27/63/10 |
| L_TR70_05 | -11k | 2.6k | -1.5k | -16k (-10%) | 1.49 | 13/82/4 |
| L_G70_85 | -14k | 2.6k | -1.5k | -20k (-13%) | 1.47 | 13/82/4 |
| L_G60_85 | -22k | 2.7k | -1.5k | -31k (-20%) | 1.42 | 21/72/7 |

[exited with code 0]

### 19.3 JOINT lots x keys, exact verification and the ONE recommended row (exact, stored rule, 37 months, in-sample unless the last column; NY layers as built; keys = the late-arming G forms from 19.2)
| base | row | ALL net | max DD | worst wk | worst day | L6M net / DD | L3M net / DD | give-back total; new cells (\$k) | held-out windows DD<=base / mean DD / ww |
|---|---|---|---|---|---|---|---|---|---|
| fib | base as built | +1054k | 109.4k | -48.7k | -31.4k | | | 9460 | |
| fib | J1 KEYED: NMC01 2 / NMA04 2 (G=70/85) / NMA06 4 / NMD03 4 | +1677k | 68.4k | -48.0k | -33.8k | +472k / 67.8k | +91k / 67.8k | 11774; 2313 | 10/10, -16.7%, 4.2k |
| fib | J2 same lots, keyless | +1726k | 78.6k | -47.0k | -33.4k | +494k / 71.7k | +100k / 71.7k | 11868; 2408 | 10/10, -15.9%, 4.2k |
| fib | J3 KEYED: NMC01 3 (G=90/30) / NMA06 2 / NMD03 4 | +1636k | 82.4k | -42.5k | -36.2k | +438k / 73.5k | +83k / 73.5k | 11049; 1588 | 10/10, -20.3%, 7.3k |
| fib | J4 same lots, keyless | +1638k | 79.1k | -41.3k | -36.2k | +441k / 70.9k | +85k / 70.9k | 11049; 1589 | 10/10, -21.0%, 8.1k |
| four | base as built | +2281k | 113.0k | -57.3k | -42.5k | | | 28026 | |
| four | J1 KEYED: NMC01 2 / NMA04 2 (G=70/85) / NMA06 4 / NMD03 4 | +2861k | 107.8k | -58.4k | -42.7k | +1007k / 60.6k | +271k / 60.6k | 30337; 2298 | 10/10, -18.5%, -3.5k |
| four | J2 same lots, keyless | +2910k | 112.1k | -61.3k | -42.4k | +1029k / 63.3k | +281k / 63.3k | 30428; 2391 | 10/10, -19.1%, -4.1k |
| four | J3 KEYED: NMC01 3 (G=90/30) / NMA06 2 / NMD03 4 | +2858k | 116.2k | -62.3k | -40.0k | +996k / 64.7k | +266k / 64.7k | 29549; 1578 | 10/10, -23.4%, 2.9k |
| four | J4 same lots, keyless | +2854k | 116.2k | -62.3k | -40.0k | +998k / 62.1k | +268k / 62.1k | 29548; 1580 | 10/10, -20.7%, 3.6k |

JOINT SEARCH (linear on the exact 1-lot keyed series, lots 0-4 per book x {none, best give-back-cut-per-income-lost, min-DD key} per book, <= 12 cell lots, DD first at income >= 97% of the keyless reference): the DD-first joint row is NMC01 2 / NMA04 2 / NMA06 4 / NMC09 0 / NMD03 4 with ONE key, NMA04 G=70/85; the other books' keys add nothing at equal DD (their rows appear with identical DD in the search).
RECOMMENDED ROW (the one to code, trailing in the new books): NY-FIB (live key) + NMC01 x2 (bracket + time exit as tested, no key) + NMA04 x2 with G=70/85 (arm when open profit reaches 70% of its 40-pt target, the stop then keeps 85% of the peak open profit) + NMA06 x4 (bracket + 60-min exit) + NMD03 x4 (bracket + 60-min exit), NMC09 x0; NY layers as built applied to all. EXACT, in-sample, FIB alone: +1,677k / max DD 68.4k (-37% vs FIB alone 109.4k) / worst week -48.0k / worst day -33.8k / L6M +472k (DD 67.8k) / L3M +91k (DD 67.8k) / give-back \$11.77M total (cells \$2.31M); peak 16 open lots (3 days at 16). Held-out (fixed vector, 10 two-period windows): DD <= FIB in 10 of 10, mean -16.7%, worst week +4.2k better. On the 4-book base: +2,861k / DD 107.8k / ww -58.4k / worst day -42.7k / L6M DD 60.6k; peak 29 lots (322 days >= 16): the 4-book base is again not queue-safe. WHAT THE TRAIL BUYS (plain): keyed vs the same lots keyless: DD 78.6k -> 68.4k (-13%) and L6M DD 71.7k -> 67.8k, income -3% (+1,726k -> +1,677k), cell give-back \$2.41M -> \$2.31M (-4%): the G=70/85 ratchet on NMA04 cuts that one book's give-back by 35% but the whole lineup's by 1% because NMA04 is 2 of 14 lots and NY-FIB's own give-back (\$9.5M) dominates. COMPARISON (honest): the earlier keyless row NMC01 3 / NMA04 1 / NMA06 4 / NMD03 2 (section 18) earned MORE (+1,768k, +5%) with a better worst week (-43.0k vs -48.0k), peak 14 lots, held-out DD -23.9%, but a higher full-window DD (72.7k vs 68.4k) and no trail; the keyed row is the lowest-DD row at the same income and the only one with a give-back cut; the choice between them is a 6% DD against 5% income and 5k of worst week trade. J3 (NMC01 3 with G=90/30 + NMA06 2 + NMD03 4): +1,636k / 82.4k / -42.5k worst week, peak 13, lowest give-back (\$11.05M, -7% vs J1): the best worst-week and give-back, a worse DD.

### 19.4 Give-back search ON NY-FIB's own key, and the last-third tighten (exact, 37 months FIB alone for FIB; exact 1 lot for the cells; in-sample)

(a) FIB's profit-side key replaced by the late-arming / partial grid (live G 75/30 + tstop 120 -> grid setting + tstop 120); reference = FIB as built (+1,054k / DD 109.4k / ww -48.7k / give-back $9,460k); WF = 67 two-week periods better / equal / worse on DD and worst week:
NY-FIB as built (G 75/30 + tstop 120, FIB alone, exact, 37 months): net +1054k DD 109.4k ww -48.7k give-back \$9460k
done 25 of 25
| FIB profit-side key (replaces G 75/30; tstop 120 kept) | income change | DD | worst wk | give-back change | cut per \$ of income lost | L6M net / DD | WF b/e/w |
|---|---|---|---|---|---|---|---|
| L_G60_85 | +54k (+5%) | 120.0k | -50.1k | -527k (-6%) | no income lost | +419k / 89.2k | 49/0/51 |
| L_G70_85 | +264k (+25%) | 100.5k | -50.1k | -741k (-8%) | no income lost | +447k / 81.4k | 51/0/49 |
| L_G80_85 | +187k (+18%) | 98.1k | -50.0k | -966k (-10%) | no income lost | +332k / 98.1k | 48/0/52 |
| L_G90_85 | +61k (+6%) | 99.9k | -50.0k | -1221k (-13%) | no income lost | +313k / 94.8k | 45/1/54 |
| L_NOKEY | -6k (-1%) | 102.7k | -51.9k | -1440k (-15%) | 232.74 | +386k / 81.1k | 51/0/49 |
| L_G90_50 | -147k (-14%) | 124.9k | -63.3k | -1109k (-12%) | 7.53 | +287k / 75.7k | 46/0/54 |
| L_G90_30 | -168k (-16%) | 103.8k | -65.2k | -1125k (-12%) | 6.69 | +246k / 77.2k | 45/0/55 |
| L_G90_67 | -189k (-18%) | 127.1k | -62.6k | -1050k (-11%) | 5.55 | +316k / 74.7k | 48/1/51 |

(b) 'Tighten in the last third of the time exit' (new research hook th_ls/ls_mgr_tt.py = LS + tt [start_min, keep]; identity without tt): exact 1 lot, 42m, in-sample:
| book (time exit; tighten starts at the last third) | keep of the peak | income change | DD | worst wk | give-back change | WF b/e/w (DD, ww) |
|---|---|---|---|---|---|---|
| NMA06 (ref net +79k / DD 6.4k / give-back \$278k) | | | | | | |
| | tighten at 40 min to keep 0 (break-even) | -6k (-8%) | 6.0k | -3.5k | +3k (+1%) | 3/90/7 |
| | tighten at 40 min to keep 50% | -8k (-10%) | 6.4k | -3.5k | +2k (+1%) | 6/88/6 |
| | tighten at 40 min to keep 75% | -7k (-8%) | 6.7k | -3.5k | -1k (-0%) | 6/90/4 |
| NMD03 (ref net +57k / DD 3.2k / give-back \$160k) | | | | | | |
| | tighten at 40 min to keep 0 (break-even) | -0k (-0%) | 3.2k | -1.8k | +0k (+0%) | 0/100/0 |
| | tighten at 40 min to keep 50% | +0k (+0%) | 3.2k | -1.8k | -0k (-0%) | 0/100/0 |
| | tighten at 40 min to keep 75% | +0k (+1%) | 3.2k | -1.8k | -1k (-0%) | 0/100/0 |
| NMC09 (ref net +58k / DD 12.9k / give-back \$472k) | | | | | | |
| | tighten at 7 min to keep 0 (break-even) | +1k (+2%) | 10.8k | -3.5k | -22k (-5%) | 7/91/1 |
| | tighten at 7 min to keep 50% | -2k (-3%) | 11.0k | -3.8k | -21k (-5%) | 10/88/1 |
| | tighten at 7 min to keep 75% | -5k (-8%) | 12.5k | -3.7k | -15k (-3%) | 9/90/1 |
| NMA04 (ref net +114k / DD 18.0k / give-back \$765k) | | | | | | |
| | tighten at 100 min to keep 0 (break-even) | +0k (+0%) | 18.0k | -7.1k | -0k (-0%) | 0/100/0 |
| | tighten at 100 min to keep 50% | -0k (-0%) | 18.0k | -7.1k | +0k (+0%) | 0/99/1 |
| | tighten at 100 min to keep 75% | -1k (-1%) | 18.0k | -7.1k | +0k (+0%) | 0/99/1 |

(c) WHOLE-LINEUP effect of changing NY-FIB's profit-side key (FIB alone + the cells, exact, 37 months, in-sample; held-out = fixed vector, 10 two-period windows vs FIB alone as built):
| lineup | FIB key | ALL net | max DD | worst wk | worst day | L6M net / DD | L3M net / DD | give-back total; cells (\$k) | held-out windows DD<=FIB-alone as built / mean DD / ww |
|---|---|---|---|---|---|---|---|---|---|
| J1 lots (NMC01 2 / NMA04 2 G70/85 / NMA06 4 / NMD03 4) | live G 75/30 + tstop 120 | +1677k | 68.4k | -48.0k | -33.8k | +472k / 67.8k | +91k / 67.8k | 11774; 2313 | 10/10, -16.7%, 4.2k |
| J1 lots (NMC01 2 / NMA04 2 G70/85 / NMA06 4 / NMD03 4) | G70_85 + tstop 120 | +1941k | 94.3k | -49.5k | -31.1k | +611k / 49.0k | +152k / 49.0k | 11035; 2317 | 5/10, +5.2%, -0.7k |
| J1 lots (NMC01 2 / NMA04 2 G70/85 / NMA06 4 / NMD03 4) | G80_85 + tstop 120 | +1867k | 88.9k | -45.4k | -38.3k | +498k / 66.7k | +103k / 66.7k | 10804; 2310 | 7/10, -5.2%, 2.8k |
| J1 lots (NMC01 2 / NMA04 2 G70/85 / NMA06 4 / NMD03 4) | G90_85 + tstop 120 | +1741k | 98.1k | -45.4k | -38.3k | +479k / 57.7k | +142k / 57.7k | 10549; 2310 | 5/10, +3.4%, 0.6k |
| J1 lots (NMC01 2 / NMA04 2 G70/85 / NMA06 4 / NMD03 4) | no ratchet (tstop 120 only) | +1674k | 100.8k | -51.7k | -38.3k | +552k / 71.5k | +193k / 45.4k | 10330; 2310 | 5/10, +5.3%, -3.2k |
| section-18 lots (NMC01 3 / NMA04 1 / NMA06 4 / NMD03 2) keyless | live G 75/30 + tstop 120 | +1768k | 72.7k | -43.0k | -34.8k | +498k / 63.8k | +101k / 63.8k | 11906; 2446 | 10/10, -23.9%, 5.6k |
| section-18 lots (NMC01 3 / NMA04 1 / NMA06 4 / NMD03 2) keyless | G70_85 + tstop 120 | +2034k | 86.1k | -49.5k | -29.9k | +639k / 39.7k | +163k / 39.7k | 11165; 2447 | 5/10, -0.4%, -0.6k |
| section-18 lots (NMC01 3 / NMA04 1 / NMA06 4 / NMD03 2) keyless | G80_85 + tstop 120 | +1959k | 84.3k | -49.5k | -39.5k | +525k / 61.5k | +114k / 61.5k | 10937; 2443 | 7/10, -9.1%, 2.8k |
| section-18 lots (NMC01 3 / NMA04 1 / NMA06 4 / NMD03 2) keyless | G90_85 + tstop 120 | +1832k | 87.6k | -49.5k | -39.5k | +505k / 56.2k | +153k / 56.2k | 10683; 2443 | 5/10, -2.8%, 0.4k |
| section-18 lots (NMC01 3 / NMA04 1 / NMA06 4 / NMD03 2) keyless | no ratchet (tstop 120 only) | +1766k | 90.4k | -49.5k | -39.5k | +578k / 64.8k | +204k / 41.7k | 10464; 2443 | 6/10, -3.0%, -2.2k |

(d) PD_C shifts (EX-LON2: TL3_HF_PCA04_* for NMA04, PCD03_* for NMD03; exact 1 lot, 42m) and the section-18 row (3,1,4,0,0,2) with the shifted series substituted (linear substitution of the exact 1-lot series: row - lots x as built + lots x shifted, layers ignored in the substitution):
| cell | PD_C shift | 1-lot net | DD | P0..P4 net (k) | 5/5 positive | section-18 row with the shifted series (3,1,4,0,0,2): net / DD / ww | J2 keyless (2,2,4,0,0,4): net / DD / ww |
|---|---|---|---|---|---|---|---|
| NMA04 | as built (TL3_HF_NMA04) | +110k | 12.2k | +33 +19 +15 +3 +14 | True | | |
| NMA04 | x (rebuilt, no shift) | +95k | 9.3k | +24 +16 +9 +5 +19 | True | | |
| NMA04 | m4 | +116k | 12.3k | +31 +19 +11 +10 +15 | True | +1774k / 73.1k / -43.0k | +1738k / 82.9k / -47.0k |
| NMA04 | m2 | +103k | 12.2k | +33 +19 +13 +7 +14 | True | +1760k / 77.1k / -43.0k | +1712k / 90.9k / -47.0k |
| NMA04 | m1 | +108k | 12.3k | +34 +20 +15 +3 +11 | True | +1765k / 77.4k / -43.0k | +1722k / 91.6k / -47.0k |
| NMA04 | p1 | +113k | 11.1k | +34 +20 +16 +5 +12 | True | +1770k / 72.8k / -43.0k | +1732k / 78.5k / -47.0k |
| NMA04 | p2 | +111k | 11.2k | +33 +16 +14 +3 +13 | True | +1769k / 72.8k / -43.0k | +1728k / 81.6k / -47.0k |
| NMA04 | p4 | +102k | 13.4k | +29 +23 +14 -4 +8 | False | +1760k / 70.3k / -43.0k | +1710k / 77.5k / -47.0k |
| NMD03 | as built (TL3_HF_NMD03) | +46k | 3.2k | +9 +7 +10 +2 +7 | True | | |
| NMD03 | x (rebuilt, no shift) | +45k | 2.7k | +9 +9 +7 +3 +6 | True | | |
| NMD03 | m4 | +50k | 3.2k | +9 +10 +10 +1 +7 | True | +1775k / 71.4k / -43.0k | +1741k / 71.9k / -47.0k |
| NMD03 | m2 | +47k | 3.2k | +9 +10 +11 +2 +7 | True | +1770k / 72.7k / -43.0k | +1731k / 77.8k / -47.0k |
| NMD03 | m1 | +45k | 3.2k | +9 +8 +10 +2 +6 | True | +1767k / 72.7k / -43.0k | +1724k / 78.6k / -47.0k |
| NMD03 | p1 | +46k | 2.4k | +9 +7 +10 +3 +6 | True | +1769k / 72.7k / -43.0k | +1728k / 78.5k / -47.0k |
| NMD03 | p2 | +43k | 2.5k | +9 +5 +10 +3 +6 | True | +1762k / 72.7k / -43.0k | +1715k / 78.5k / -47.0k |
| NMD03 | p4 | +43k | 2.6k | +9 +4 +11 +2 +8 | True | +1761k / 72.7k / -43.0k | +1713k / 74.2k / -47.0k |
reference rows: section-18 row (3,1,4,0,0,2) net +1768k DD 72.7k; J2 keyless net +1726k DD 78.6k

READING 19.4: (1) NY-FIB's own key: the live G 75/30 (arm at 30% of target, keep 75%) + tstop 120 is NOT the lowest give-back on FIB alone: no ratchet gives give-back -15% and DD -6% for -1% income; G 70/85 gives +25% income, -8% DD, -8% give-back: all WEAK (WF 51/49). But in the WHOLE LINEUP the live key is the one that produces the low drawdown: section-18 lots with the live key: +1,768k / DD 72.7k / held-out 10/10 (-23.9%) / give-back \$11.91M; with FIB G 80/85: +1,959k (+11%) / DD 84.3k (+16%) / give-back \$10.94M (-8%) / held-out 7/10 (-9.1%); with G 70/85: +2,034k / 86.1k / held-out 5/10; no ratchet: +1,766k / 90.4k / give-back \$10.46M (-12%) / L3M DD 41.7k (the best recent DD) / held-out 6/10. So the give-back cut Josh asked for is available only by giving up DD and held-out reliability: -8% give-back costs +16% DD (G 80/85), -12% give-back costs +24% DD (no ratchet). (2) Last-third tighten: nil (19.4 b). (3) PD_C: NMA04 shifted -4 / -2 / -1 / +1 / +2 / +4 stays positive in all five periods except +4 (P3 -4k); 1-lot net +102k to +116k (as built +110k; the rebuilt unshifted set x is +95k, a 15k difference to flag); NMD03 positive in all five periods at every shift (+43k to +50k). The section-18 row with the shifted series: NMA04 shifts net +1,760k to +1,774k and DD 70.3k to 77.4k (as built 72.7k), worst week unchanged -43.0k; NMD03 shifts +1,761k to +1,775k, DD 71.4k to 72.7k: the row HOLDS under every PD_C shift (income within +/-0.8%, DD within +6% / -3%). J2 (keyless J1 lots) 77.5k to 91.6k: more sensitive. (4) NMA04 G=70/85 failed walk-forward: J2 = the same lots keyless: +1,726k / DD 78.6k / ww -47.0k, held-out 10/10, -15.9%; J1 (keyed) +1,677k / 68.4k / -48.0k, held-out 10/10, -16.7%; and the section-18 keyless row (3,1,4,0,0,2) +1,768k / 72.7k / -43.0k, held-out 10/10, -23.9%, peak 14 lots, PD_C-robust, FIB's live key: it BEATS J2 on every column (income +2%, DD -8%, worst week +4k) and J1 on income, worst week, peak lots and held-out (J1's DD is 6% lower but rests on the key that failed walk-forward). RECOMMENDATION (one): the section-18 row, keyless in the new cells, with NY-FIB's live key unchanged: NMC01 x3 + NMA04 x1 + NMA06 x4 + NMD03 x2 on bracket + time exit; reason: lowest drawdown among rows with a passing held-out (10/10, -23.9%), best worst week (-43.0k), 14 open lots (queue-safe), PD_C-robust, no key that failed walk-forward. The trailing the new books can carry on a cost-per-give-back basis (19.2: NMA04 G=70/85 -35% give-back for -45% of the book, NMD03 TR=70/0.25 -14% for -25%) is optional and weak; the real give-back lives in NY-FIB's own key (G 80/85 -8% give-back for +16% DD) and is Josh's call.

### 19.5 The NMA04 'x' gap explained, and the NMD02 / NME05 / NME07 key reads (exact 1 lot, 42m, in-sample)
**The +95k vs +110k flag (NMA04).** It is NOT a defect in the as-built set and not a different bar root: TL3_HF_PCA04_x is EX-LON2's CONTROL with the PD_C line REMOVED, not an unshifted rebuild (I mislabelled it in 19.4). Event files: as built HF_NMA04.parquet 1,540 events (+110k, 1,228 trades); PCA04_x 1,176 events (+95k, 942 trades); the shifted sets m1 / p1 / m4 / p4 have 1,542 / 1,538 / 1,545 / 1,519 events, i.e. they are rebuilds of the same line (net +108k / +113k / +116k / +102k, bracketing the as-built +110k). Comparing events: 578 events exist only in the as-built file (they come from the PD_C line: EX-LON2's note of 15:26Z: 578 of 1,540 are lost when the line is removed = 37% of NMA04 trades), 214 only in the 'x' file; the 469 as-built-only trades net +6k, the 183 'x'-only trades -8k: the line adds about +15k to NMA04 (+110k vs +95k) and that is the gap. The exact lineups used the as-built file HF_NMA04.parquet (and HF_NMD03.parquet), the same events the NMA04 +110k refers to. No re-fit is needed: the shifted PD_C rebuilds (m1 / p1) reproduce the as-built number, and the section-18 row with the shifted series held (19.4 d).
**NMD02 / NME05 / NME07 key reads:**
| cell | key (give-back first) | DD | worst wk | give-back | income | WF b/e/w | verdict |
|---|---|---|---|---|---|---|---|
| NMD02 (40 / 60 bracket class e_t40_s30) | TR=50/1.0 target kept: PASS (1 of 38) | 4.5k -> 4.1k | -2.4k -> -2.0k | \$241k -> \$223k (-7%) | +70k -> +65k (-7%) | 24/64/12 weak | marginal; loss side no effect (0/97/3) |
| NME05 (vsess_50 trend, 120 target) | no key passes (0 of 38); best G=75/30: DD 7.4k -> 7.1k, ww -4.7k -> -2.9k, give-back \$423k -> \$277k (-35%) but income +106k -> +51k (-52%); G=75/50: DD 6.0k, income +65k (-39%) | | | | | 48/33/19 weak | give-back is cut, the income cost is half the book |
| NME07 (vsess_50 bands_atrchan) | TR=30/2.0 no-target: PASS (1 of 38): DD 13.2k -> 12.2k, ww -4.1k -> -3.9k, give-back \$673k -> \$654k (-3%), income +96k -> +85k (-11%) | | | | | 40/40/19 weak | marginal |
None of the three changes the recommended row (NMC01 x3 + NMA04 x1 + NMA06 x4 + NMD03 x2, keyless on the cells, NY-FIB's live key): NMD02, NME05 and NME07 are not in it.

## 20. LONDON ALL NEW (live London books REMOVED; exact engine, stored rule, 37 months 2023-09..2026-10 (the months the London base set exists), in-sample unless the last column; the live London set TL3_DX_LO_EXJ_V47 with its dx_algo streams MF1..MF3 deleted and the pool cells as streams MF4..; adapter code/ex_fit/ln_all.py). Pool = non-L2 exact 5/5-period cells, at most 2 per trigger family: macd-turn family LNB06 / LNB09 / LNB03 / LNB07, fib60 false-break LNC08 / LNC10 (INV), stoch zone LNC03, profile va fade LNA03 / LNA08, fib5 reject native LNB04, fib5 reject INV fades LNH07 / LNG01 / LNI07, dwm drift fade LNI09, kagi trendline LNI06. Vectors v1..v3 come from the linear DD-first search at income >= 283k / 500k + fade / 800k + fade; v4..v6 from the second search (LNH07 / LNI07 fades). 'lay' = + SZW3 + DLC N=3 + STK -6R across the all-new stack. Held-out column = the fixed vector read on the 10 two-period windows of the 3-pick / 2-read splits, vs live London as built.

| row (exact, 37 months, in-sample) | lots | ALL net | max DD | worst wk | worst day | L6M net / DD | L3M net / DD | give-back total \$k | peak open lots | held-out windows DD<=live as built / mean DD / income |
|---|---|---|---|---|---|---|---|---|---|---|
| live London AS BUILT (V47) |  | +283k | 119.3k | -33.5k | -26.6k | +178k / 33.8k | +80k / 33.8k | 7276 | 11 | 10/10, +0.0%, +0k |
| live London BARE (BAREV47) |  | +921k | 224.3k | -107.3k | -81.8k | +528k / 39.8k | +234k / 39.8k | 12447 | 14 | 2/10, +82.4%, +179k |
| live + LNB06 x2 + LNC08 x2, bare new books |  | +623k | 78.5k | -29.2k | -31.1k | +260k / 37.0k | +97k / 32.1k | 8905 | 15 | 9/10, -26.0%, +144k |
| live + LNB06 x2 + LNC08 x2, keys + layers |  | +326k | 67.9k | -21.3k | -26.1k | +123k / 21.4k | +50k / 15.0k | 6637 | 15 | 10/10, -44.8%, +36k |
| bare_v1 | 6 | +322k | 20.5k | -10.3k | -12.4k | +89k / 20.5k | +44k / 20.5k | 2716 | 6 | 10/10, -76.1%, +29k |
| lay_v1 | 6 | +296k | 19.1k | -7.8k | -7.4k | +82k / 12.7k | +40k / 12.7k | 2325 | 6 | 10/10, -80.6%, +20k |
| bare_v2 | 9 | +502k | 33.4k | -18.0k | -16.5k | +130k / 25.9k | +66k / 25.9k | 4220 | 9 | 10/10, -64.4%, +103k |
| lay_v2 | 9 | +423k | 24.5k | -11.4k | -9.5k | +108k / 23.5k | +49k / 23.5k | 3255 | 8 | 10/10, -72.5%, +75k |
| bare_v3 | 13 | +831k | 47.6k | -15.8k | -19.7k | +211k / 46.6k | +111k / 46.6k | 5905 | 13 | 9/10, -44.8%, +226k |
| lay_v3 | 13 | +667k | 37.5k | -15.0k | -16.6k | +164k / 24.9k | +90k / 24.9k | 4496 | 12 | 10/10, -63.0%, +168k |
| bare_v4 | not done |
| lay_v4 | not done |
| bare_v5 | not done |
| lay_v5 | not done |
| bare_v6 | not done |
| lay_v6 | not done |

FIRST READING (partial, keys not yet fitted): (1) ALL-NEW BEATS LIVE + NEW at every size: live as built +283k / DD 119.3k / worst wk -33.5k; live + LNB06 x2 + LNC08 x2 (bare new) +623k / DD 78.5k; all-new v1 (6 lots) +322k / DD 20.5k / ww -10.3k (DD -83% vs live at +14% income), v2 (9 lots, with a fade) +502k / DD 33.4k, v3 (13 lots, with a fade) +831k / DD 47.6k / ww -15.8k (income 2.9x live at DD -60%). (2) Layers on the all-new stack: v3 lay +667k / DD 37.5k (-21% DD for -20% income), v2 lay +423k / DD 24.5k, v1 lay +296k / DD 19.1k: modest DD cut, 15-20% of the income. (3) held-out windows: DD at or below live in 9-10 of 10 windows with mean -45% to -80%. (4) Peak open lots: 6 / 9 / 13 for the bare vectors (the live London peaks at 11 incl. its big books); well under any lot cap. v4-v6 (LNH07 / LNI07 fade variants), the key fits, the fade's effect on DD, and the recommended row follow.

### 20.2 All-new vectors v4..v6 and the key fits per book (exact; the same basis as 20.1)
| bare_v1 | 6 | +322k | 20.5k | -10.3k | -12.4k | +89k / 20.5k | +44k / 20.5k | 2716 | 6 | 10/10, -76.1%, +29k |
| lay_v1 | 6 | +296k | 19.1k | -7.8k | -7.4k | +82k / 12.7k | +40k / 12.7k | 2325 | 6 | 10/10, -80.6%, +20k |
| bare_v2 | 9 | +502k | 33.4k | -18.0k | -16.5k | +130k / 25.9k | +66k / 25.9k | 4220 | 9 | 10/10, -64.4%, +103k |
| lay_v2 | 9 | +423k | 24.5k | -11.4k | -9.5k | +108k / 23.5k | +49k / 23.5k | 3255 | 8 | 10/10, -72.5%, +75k |
| bare_v3 | 13 | +831k | 47.6k | -15.8k | -19.7k | +211k / 46.6k | +111k / 46.6k | 5905 | 13 | 9/10, -44.8%, +226k |
| lay_v3 | 13 | +667k | 37.5k | -15.0k | -16.6k | +164k / 24.9k | +90k / 24.9k | 4496 | 12 | 10/10, -63.0%, +168k |
| bare_v4 | 9 | +520k | 34.4k | -19.0k | -18.2k | +128k / 26.0k | +73k / 26.0k | 4382 | 9 | 10/10, -63.6%, +109k |
| lay_v4 | 9 | +440k | 25.7k | -11.0k | -9.5k | +106k / 18.7k | +55k / 18.7k | 3417 | 8 | 10/10, -75.8%, +80k |
| bare_v5 | 12 | +742k | 53.4k | -37.3k | -26.8k | +192k / 35.7k | +115k / 35.1k | 6360 | 12 | 10/10, -46.5%, +199k |
| lay_v5 | 12 | +601k | 30.4k | -16.9k | -13.9k | +158k / 24.8k | +97k / 23.2k | 4956 | 11 | 10/10, -63.6%, +143k |
| bare_v6 | 9 | +537k | 42.8k | -22.0k | -16.6k | +114k / 39.8k | +66k / 32.7k | 4762 | 9 | 9/10, -50.6%, +113k |
| lay_v6 | 9 | +457k | 32.6k | -19.9k | -11.1k | +93k / 32.6k | +49k / 20.6k | 3797 | 9 | 10/10, -61.4%, +85k |

Key fits (late-arming / partial grid, 24 settings, exact 1 lot, 42m, in-sample, all WEAK on walk-forward): ranking by give-back cut per dollar of income lost; the cheap ones (income cost <= 10%) are the keys used in the fitted rows F1; F2 adds the dearer ones:

**LNB09** (exact 1 lot, 42m, in-sample; reference bracket + time exit as tested: net +84k / DD 12.1k / ww -5.3k / give-back \$466k):
| setting | income change | DD | worst wk | give-back change | give-back cut per \$1 of income lost | WF b/e/w (DD, ww) |
|---|---|---|---|---|---|---|
| L_G90_67 | -0k | 10.8k | -5.6k | -56k (-12%) | no income lost | 21/67/12 |
| L_G90_30 | -1k | 11.7k | -5.3k | -24k (-5%) | 22.24 | 15/70/15 |
| L_G90_85 | -7k | 10.3k | -4.7k | -106k (-23%) | 14.61 | 27/64/9 |
| L_G60_85 | -45k | 8.6k | -3.5k | -208k (-45%) | 4.59 | 42/34/24 |
| L_G80_85 | -33k | 8.9k | -4.8k | -139k (-30%) | 4.16 | 28/51/21 |

**LNB07** (exact 1 lot, 42m, in-sample; reference bracket + time exit as tested: net +50k / DD 15.0k / ww -4.4k / give-back \$720k):
| setting | income change | DD | worst wk | give-back change | give-back cut per \$1 of income lost | WF b/e/w (DD, ww) |
|---|---|---|---|---|---|---|
| L_G90_30 | +0k | 15.0k | -3.7k | -19k (-3%) | no income lost | 10/85/4 |
| L_TR70_025 | -15k | 11.1k | -4.2k | -239k (-33%) | 15.77 | 36/45/19 |
| L_TR70_075 | -11k | 11.5k | -3.7k | -131k (-18%) | 12.03 | 39/37/24 |
| L_G70_85 | -20k | 11.1k | -4.2k | -240k (-33%) | 11.88 | 40/45/15 |
| L_BE50 | -11k | 14.8k | -3.7k | -107k (-15%) | 9.92 | 34/45/21 |

**LNA03** (exact 1 lot, 42m, in-sample; reference bracket + time exit as tested: net +40k / DD 7.6k / ww -3.6k / give-back \$401k):
| setting | income change | DD | worst wk | give-back change | give-back cut per \$1 of income lost | WF b/e/w (DD, ww) |
|---|---|---|---|---|---|---|
| L_G70_50 | -2k | 9.0k | -3.2k | -10k (-2%) | 6.55 | 3/97/0 |
| L_TR70_025 | -3k | 8.5k | -3.2k | -12k (-3%) | 4.05 | 4/94/1 |
| L_BE70 | -1k | 7.6k | -3.6k | -4k (-1%) | 3.49 | 0/100/0 |
| L_G90_67 | -1k | 7.6k | -3.6k | -5k (-1%) | 3.16 | 0/99/1 |
| L_G90_85 | -2k | 7.6k | -3.6k | -5k (-1%) | 2.65 | 0/100/0 |

**LNB04** (exact 1 lot, 42m, in-sample; reference bracket + time exit as tested: net +70k / DD 12.2k / ww -5.7k / give-back \$414k):
| setting | income change | DD | worst wk | give-back change | give-back cut per \$1 of income lost | WF b/e/w (DD, ww) |
|---|---|---|---|---|---|---|
| L_G90_30 | +0k | 11.0k | -5.7k | -1k (-0%) | no income lost | 7/84/9 |
| L_G90_50 | -1k | 10.8k | -5.7k | -2k (-0%) | 2.60 | 7/85/7 |
| L_G80_85 | -13k | 10.0k | -5.9k | -25k (-6%) | 1.93 | 18/66/16 |
| L_G90_67 | -2k | 10.6k | -5.7k | -4k (-1%) | 1.93 | 7/88/4 |
| L_G60_85 | -38k | 13.1k | -6.2k | -65k (-16%) | 1.71 | 22/37/40 |

**LNG01** (exact 1 lot, 42m, in-sample; reference bracket + time exit as tested: net +39k / DD 16.7k / ww -5.1k / give-back \$541k):
| setting | income change | DD | worst wk | give-back change | give-back cut per \$1 of income lost | WF b/e/w (DD, ww) |
|---|---|---|---|---|---|---|
| L_G60_85 | -39k | 14.5k | -4.1k | -120k (-22%) | 3.12 | 36/34/30 |
| L_G70_85 | -35k | 15.9k | -5.1k | -82k (-15%) | 2.35 | 27/52/21 |
| L_G60_67 | -36k | 17.5k | -3.7k | -75k (-14%) | 2.07 | 36/30/34 |
| L_TR50_025 | -47k | 24.6k | -3.7k | -93k (-17%) | 1.98 | 39/30/31 |
| L_G80_85 | -29k | 16.6k | -5.1k | -53k (-10%) | 1.85 | 19/58/22 |

**LNC03** (exact 1 lot, 42m, in-sample; reference bracket + time exit as tested: net +112k / DD 21.4k / ww -10.0k / give-back \$903k):
| setting | income change | DD | worst wk | give-back change | give-back cut per \$1 of income lost | WF b/e/w (DD, ww) |
|---|---|---|---|---|---|---|
| L_G70_50 | +0k | 19.6k | -11.2k | -26k (-3%) | no income lost | 24/64/12 |
| L_G60_50 | +4k | 21.6k | -11.2k | -46k (-5%) | no income lost | 33/54/13 |
| L_G60_85 | +10k | 18.1k | -11.0k | -172k (-19%) | no income lost | 31/48/21 |
| L_G60_67 | +12k | 18.4k | -11.0k | -96k (-11%) | no income lost | 31/51/18 |
| L_G70_67 | +13k | 17.9k | -11.0k | -61k (-7%) | no income lost | 24/60/16 |

### 20.3 Fitted all-new rows (keys + layers) and the fade effect (exact, 37 months, in-sample; layers = SZW3 + DLC N=3 + STK -6R across the all-new stack; F1 = cheap keys: LNC08 G=67/60 target kept, LNB09 G=90/85, LNC03 G=60/85; F2 = F1 + LNB07 TR=70/0.25 + LNB04 G=80/85)

| live London AS BUILT (V47) |  | +283k | 119.3k | -33.5k | -26.6k | +178k / 33.8k | +80k / 33.8k | 7276 | 11 | 10/10, +0.0%, +0k |
| live London BARE (BAREV47) |  | +921k | 224.3k | -107.3k | -81.8k | +528k / 39.8k | +234k / 39.8k | 12447 | 14 | 2/10, +82.4%, +179k |
| live + LNB06 x2 + LNC08 x2, bare new books |  | +623k | 78.5k | -29.2k | -31.1k | +260k / 37.0k | +97k / 32.1k | 8905 | 15 | 9/10, -26.0%, +144k |
| live + LNB06 x2 + LNC08 x2, keys + layers |  | +326k | 67.9k | -21.3k | -26.1k | +123k / 21.4k | +50k / 15.0k | 6637 | 15 | 10/10, -44.8%, +36k |
| bare_v1 | 6 | +322k | 20.5k | -10.3k | -12.4k | +89k / 20.5k | +44k / 20.5k | 2716 | 6 | 10/10, -76.1%, +29k |
| lay_v1 | 6 | +296k | 19.1k | -7.8k | -7.4k | +82k / 12.7k | +40k / 12.7k | 2325 | 6 | 10/10, -80.6%, +20k |
| bare_v2 | 9 | +502k | 33.4k | -18.0k | -16.5k | +130k / 25.9k | +66k / 25.9k | 4220 | 9 | 10/10, -64.4%, +103k |
| lay_v2 | 9 | +423k | 24.5k | -11.4k | -9.5k | +108k / 23.5k | +49k / 23.5k | 3255 | 8 | 10/10, -72.5%, +75k |
| bare_v3 | 13 | +831k | 47.6k | -15.8k | -19.7k | +211k / 46.6k | +111k / 46.6k | 5905 | 13 | 9/10, -44.8%, +226k |
| lay_v3 | 13 | +667k | 37.5k | -15.0k | -16.6k | +164k / 24.9k | +90k / 24.9k | 4496 | 12 | 10/10, -63.0%, +168k |
| bare_v4 | 9 | +520k | 34.4k | -19.0k | -18.2k | +128k / 26.0k | +73k / 26.0k | 4382 | 9 | 10/10, -63.6%, +109k |
| lay_v4 | 9 | +440k | 25.7k | -11.0k | -9.5k | +106k / 18.7k | +55k / 18.7k | 3417 | 8 | 10/10, -75.8%, +80k |
| bare_v5 | 12 | +742k | 53.4k | -37.3k | -26.8k | +192k / 35.7k | +115k / 35.1k | 6360 | 12 | 10/10, -46.5%, +199k |
| lay_v5 | 12 | +601k | 30.4k | -16.9k | -13.9k | +158k / 24.8k | +97k / 23.2k | 4956 | 11 | 10/10, -63.6%, +143k |
| bare_v6 | 9 | +537k | 42.8k | -22.0k | -16.6k | +114k / 39.8k | +66k / 32.7k | 4762 | 9 | 9/10, -50.6%, +113k |
| lay_v6 | 9 | +457k | 32.6k | -19.9k | -11.1k | +93k / 32.6k | +49k / 20.6k | 3797 | 9 | 10/10, -61.4%, +85k |
| bare_nf | 8 | +477k | 35.1k | -12.9k | -16.5k | +109k / 27.4k | +58k / 24.4k | 3721 | 8 | 10/10, -64.0%, +92k |
| lay_nf | 8 | +397k | 21.5k | -10.6k | -10.1k | +87k / 18.6k | +40k / 13.7k | 2755 | 8 | 10/10, -77.6%, +63k |
| v4_F1 |  | +414k | 24.9k | -11.6k | -9.8k | +99k / 16.6k | +54k / 15.7k | 3402 | 8 | 10/10, -76.2%, +70k |
| v4_F2 |  | +402k | 26.1k | -12.0k | -9.8k | +96k / 17.7k | +41k / 17.7k | 3323 | 8 | 10/10, -77.3%, +64k |
| v5_F1 |  | +574k | 30.0k | -15.6k | -14.2k | +138k / 23.0k | +93k / 22.1k | 4817 | 11 | 10/10, -66.4%, +131k |
| v5_F2 |  | +555k | 29.3k | -15.4k | -14.2k | +135k / 23.2k | +71k / 23.2k | 4684 | 11 | 10/10, -68.2%, +121k |
HELD-OUT pick-3 / read-2 over 11 candidate rows (lowest training DD with training income >= live as built): chosen per split ['v4_F2', 'v4_F2', 'v4_F2', 'v4_F2', 'lay_v1', 'v4_F2', 'lay_nf', 'lay_v1', 'lay_nf', 'lay_nf']
  read: DD <= live in 10 of 10 windows, mean DD -76.7%, income +54k per window, worst week +20.7k

READING: (1) FITTED v4 (F1): LNC08 x1 (G=67/60 target kept) + LNB09 x1 (G=90/85) + LNB07 x2 + LNA03 x3 + LNB04 x1 + LNH07 x1, layers on: +414k / DD 24.9k / worst week -11.6k / worst day -9.8k / L6M +99k (DD 16.6k) / L3M +54k (DD 15.7k) / give-back \$3.40M / peak 8 open lots; versus live London as built +283k / DD 119.3k / -33.5k / -26.6k: income +46%, DD -79%, worst week -65%, worst day -63%. The cheap keys cost 6% of income (+440k -> +414k) for a 3% DD cut and a flat give-back: keys do little for the lineup, as in NY. (2) v5 F1 (12 lots, adds LNC03 and LNC08 x2): +574k / 30.0k / -15.6k / peak 11. (3) FADE EFFECT: the 8-lot base without a fade vs v4 with LNH07 x1 (exact, layered): +397k / DD 21.5k / ww -10.6k vs +440k / 25.7k / -11.0k: the fade LNH07 adds +43k income (+11%) and DD +4.2k, worst week -0.4k: it does NOT lower DD or worst week in the mix; bare: +477k / 35.1k / -12.9k vs +520k / 34.4k / -19.0k (DD -0.7k, worst week 6k worse): the best fade is an income / diversification leg, not a drawdown reducer; the EX-LON2 fade LNI07 is worse than LNH07 in the mix (v6: +457k / 32.6k / -19.9k layered). (4) held-out pick-3 / read-2 over 11 candidate rows (lowest training DD with training income >= live as built): picks v4 F2 in 5 of 10 splits, lay_nf in 3, lay_v1 in 2: read: DD <= live in 10 of 10 windows, mean -76.7%, income +54k per window, worst week +20.7k better.

### 20.4 Second row WITHOUT the profile-fade family (LNA03 / LNA08 / LNI02) and with CODED books only (LNC08, LNC10, LNB09, LNB07, LNB03, LNH07, LNC03; exact, 37 months, in-sample): c1 = LNC10 1 / LNB09 1 / LNB07 2 / LNH07 1; c2 = LNC08 2 / LNB09 1 / LNB07 2 / LNC03 1 (no fade); c3 = LNC08 2 / LNB07 3 / LNH07 2; c4 = LNC08 3 / LNC10 1 / LNB03 2 / LNB07 4 / LNH07 1. 'lay' = + SZW3 / DLC N=3 / STK-6R; 'layK' = + cheap keys (F1)
| live London AS BUILT (V47) |  | +283k | 119.3k | -33.5k | -26.6k | +178k / 33.8k | +80k / 33.8k | 7276 | 11 | 10/10, +0.0%, +0k |
| bare_c1 | 5 | +313k | 32.3k | -13.8k | -16.6k | +71k / 25.1k | +45k / 23.3k | 2903 | 5 | 10/10, -65.5%, +26k |
| lay_c1 | 5 | +245k | 33.0k | -10.9k | -9.0k | +61k / 19.1k | +35k / 13.8k | 2269 | 5 | 10/10, -73.0%, +1k |
| layK_c1 |  | +235k | 34.1k | -10.9k | -9.3k | +56k / 19.4k | +32k / 13.1k | 2272 | 5 | 10/10, -72.9%, -2k |
| bare_c2 | 6 | +476k | 48.7k | -38.8k | -25.1k | +119k / 35.6k | +61k / 18.9k | 3520 | 6 | 10/10, -48.5%, +98k |
| lay_c2 | 6 | +347k | 27.7k | -19.0k | -13.4k | +87k / 27.7k | +43k / 15.2k | 2502 | 6 | 10/10, -67.1%, +46k |
| layK_c2 |  | +321k | 27.6k | -18.8k | -13.5k | +67k / 27.6k | +39k / 12.9k | 2363 | 6 | 10/10, -69.1%, +33k |
| bare_c3 | 7 | +392k | 73.9k | -53.8k | -32.1k | +99k / 38.8k | +67k / 28.3k | 4282 | 7 | 9/10, -34.8%, +71k |
| lay_c3 | 7 | +245k | 37.5k | -14.8k | -10.8k | +62k / 26.5k | +44k / 21.1k | 2666 | 7 | 10/10, -65.5%, +11k |
| layK_c3 |  | +232k | 36.0k | -14.8k | -10.8k | +60k / 26.6k | +47k / 21.1k | 2643 | 7 | 10/10, -64.8%, +5k |
| bare_c4 | 11 | +705k | 94.4k | -69.8k | -46.4k | +164k / 82.4k | +76k / 42.9k | 6570 | 11 | 5/10, +3.6%, +192k |
| lay_c4 | 11 | +454k | 75.6k | -22.8k | -17.7k | +93k / 60.6k | +45k / 42.0k | 4367 | 11 | 9/10, -36.2%, +98k |
| layK_c4 |  | +422k | 72.0k | -22.8k | -17.6k | +90k / 60.7k | +50k / 27.0k | 4332 | 11 | 9/10, -36.2%, +84k |
| v4_F1 |  | +414k | 24.9k | -11.6k | -9.8k | +99k / 16.6k | +54k / 15.7k | 3402 | 8 | 10/10, -76.2%, +70k |
| v5_F1 |  | +574k | 30.0k | -15.6k | -14.2k | +138k / 23.0k | +93k / 22.1k | 4817 | 11 | 10/10, -66.4%, +131k |
HELD-OUT pick-3 / read-2 over 19 candidate rows (lowest training DD with training income >= live as built): chosen per split ['v4_F2', 'v4_F2', 'v4_F2', 'v4_F2', 'lay_v1', 'v4_F2', 'lay_n1', 'lay_v1', 'lay_n1', 'lay_n1']
  read: DD <= live in 10 of 10 windows, mean DD -80.2%, income +31k per window, worst week +21.3k

### 20.5 No-profit-fade rows WITH the LNH07 fade (coded books only; exact, 37 months, in-sample; layers on): c5 = LNC08 2 / LNB09 1 / LNB07 2 / LNC03 1 / LNH07 1 (7 lots): +390k / DD 35.6k / ww -17.1k / worst day -13.4k / L6M +106k (DD 29.0k); keyed (F1) +362k / 34.0k; c6 = LNC08 3 / LNB09 1 / LNB07 2 / LNC03 1 / LNH07 1 (8 lots): +511k / DD 42.8k / ww -18.0k / worst day -13.9k / L6M +139k (DD 25.3k) / L3M +67k; keyed +463k / DD 37.5k. Held-out: DD <= live in 10 of 10 windows, mean -62% to -67%. Versus the profile-fade row v4-F1 (+414k / 24.9k / -11.6k): without LNA03, a fade-bearing row needs LNC08 x3 to match its income and then carries 70% more DD (42.8k vs 24.9k) and 55% more worst week; keyed c6 (+463k / 37.5k / -18.0k) is the best no-profile-fade row; both beat live as built (+283k / 119.3k / -33.5k) on DD by 64-69%.

## 21. HEDGE TEST on the whole book (EX-REGIME order; exact engine, 37 common months, in-sample; base = Asia TL3_EXF_M6_W18b + London TL3_EXF_LAF_v4_F1 + NY AM TL3_EXF_NYX_fib_J1G + NY PM TL3_DX_NP_SBK2_F2 daily series summed; hedge = the HEDGE set of its session minus that session's base set; combinations add increments, at most one hedge per session)
whole book base (Asia W18b + London v4-F1 + NY AM J1G + NY PM F2, 37 months): net +3958k / DD 80.8k / ww -66.7k / worst day -42.9k / L6M +961k, DD 38.7k
| hedge set (exact increment on its session) | increment net | whole book net | max DD | worst wk | worst day | equal-income DD ratio (hedged DD / base DD scaled to the same income) | worst-wk ratio |
|---|---|---|---|---|---|---|---|
| LO_LND07_x4 | +136k | +4094k | 83.1k | -46.2k | -37.5k | 0.99 | 0.67 |
| LO_LNA04_x4 | +151k | +4109k | 73.5k | -41.3k | -49.2k | 0.88 | 0.60 |
| LO_LNE04_x8 | +174k | +4132k | 71.3k | -51.0k | -42.9k | 0.85 | 0.73 |
| NY_NMC04_x4 | +218k | +4176k | 84.3k | -70.2k | -42.9k | 0.99 | 1.00 |
| NY_NMA07_x2 | +65k | +4023k | 80.6k | -66.4k | -42.9k | 0.98 | 0.98 |
| LO_LND07_x4 + NY_NMC04_x4 | +354k | +4312k | 87.9k | -49.7k | -37.5k | 1.00 | 0.68 |
| LO_LND07_x4 + NY_NMA07_x2 | +201k | +4158k | 82.4k | -45.9k | -37.5k | 0.97 | 0.66 |
| LO_LNA04_x4 + NY_NMC04_x4 | +369k | +4327k | 75.9k | -44.8k | -49.2k | 0.86 | 0.62 |
| LO_LNA04_x4 + NY_NMA07_x2 | +216k | +4174k | 73.5k | -41.1k | -49.2k | 0.86 | 0.58 |
| LO_LNE04_x8 + NY_NMC04_x4 | +392k | +4350k | 73.7k | -54.5k | -42.9k | 0.83 | 0.74 |
| LO_LNE04_x8 + NY_NMA07_x2 | +239k | +4196k | 72.3k | -50.8k | -42.9k | 0.84 | 0.72 |
| NY_NMC04_x4 + NY_NMA07_x2 | +283k | +4241k | 84.1k | -70.0k | -42.9k | 0.97 | 0.98 |
| LO_LND07_x4 + NY_NMC04_x4 + NY_NMA07_x2 | +419k | +4377k | 87.2k | -49.5k | -37.5k | 0.98 | 0.67 |
| LO_LNA04_x4 + NY_NMC04_x4 + NY_NMA07_x2 | +434k | +4392k | 75.9k | -44.6k | -49.2k | 0.85 | 0.60 |
| LO_LNE04_x8 + NY_NMC04_x4 + NY_NMA07_x2 | +457k | +4415k | 73.7k | -54.3k | -42.9k | 0.82 | 0.73 |
