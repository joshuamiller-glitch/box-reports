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
