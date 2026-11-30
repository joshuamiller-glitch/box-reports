**ROUND 9 POINTER (EX_SLEEVE_R9.md, base row ids `TL3_DX_LO_EXJ_V47nonft` / `TL3_DX_LO_EXJ_V47`): the v47 sleeve on the true all-day rows: `V47nonft` regular $4,589,502 / -98,342 / -56,445 / -65,438 vs + sleeve $4,888,139 / -96,894 / -57,141 / -57,141; `V47` (NFT) $4,491,600 / -100,713 / -66,999 / -66,999 vs $4,790,236 / -99,266 / -67,695 / -67,695. Bootstrap: sleeve P(week < -$10k in a year) 2-4% (day-level), 12-month P&L p5 +$60k; weekly correlation with the regular +0.01 (diversifies, positive in 3 of the regular's 5 worst weeks). Lots (drawdown first): NY09 6, NY06-D 6, NP01 6, AS02 2, F006 2 = `V47nonft` $5,166,333 / -95,592 / -54,576.**

# FINAL SLEEVE SPEC v47 (round 8, 30 Nov ~17:30Z; supersedes the lists below where they differ; details in EX_SLEEVE_R8.md)
Sleeve = NY09 6/150 swing300 stop (cap 300), market +1 s; NY06-D 5/150; AS02 6/150; NP01 6/150; F006 25/150 (stored 662-event convention, 18:00 ET roll); Y03, F005, AS06 OFF; 2 lots each, bell exit, day cap $3,000 per book per day (0.5 x 150 x 2 x $20).
| book | L3M | L6M | 2026 | ALL | E / L |
|---|---|---|---|---|---|
| NY09 6/150 swing300 | +7.8k / -0.8k / -0.8k | +14.6k / -0.8k / -0.8k | +31.5k / -0.8k / -0.8k | +73.8k / -7.5k / -4.3k | 45.2k / 28.5k |
| NY06-D 5/150 | +4.3k / 0 / 0 | +8.4k / 0 / 0 | +10.0k / -2.0k / -2.0k | +48.7k / -3.9k / -3.3k | 35.3k / 13.3k |
| AS02 6/150 | +0.7k / -5.3k / -5.3k | +3.9k / -5.3k / -5.3k | +12.1k / -5.3k / -5.3k | +38.7k / -5.5k / -5.3k | 23.0k / 15.7k |
| NP01 6/150 | +3.1k / 0 / 0 | +5.5k / 0 / 0 | +6.2k / -1.9k / -1.9k | +31.6k / -2.8k / -2.8k | 23.0k / 8.6k |
| F006 25/150 | +6.6k / -10.8k / -4.9k | +23.7k / -10.8k / -4.9k | +60.8k / -10.8k / -4.9k | +131.8k / -10.8k / -7.2k | 64.3k / 67.5k |
| **sleeve joint (engine-fee basis)** | +24.4k / -6.1k / -5.9k | +69.5k / -6.1k / -5.9k | +133.7k / -6.4k / -5.9k | **+378.4k / -6.6k / -5.9k** | |
**v47 real base (EX_JOINT round 6; p484; from 2023-09), regular alone vs + sleeve (income / max DD / worst week / weekly DD):** ALL 4,589,502 / -98,342 / -56,445 / -65,438 vs **4,888,139 / -96,894 / -57,141 / -57,141**; EARLIER 2,182,116 / -83,821 / -54,934 vs 2,351,861 / -83,414 / -56,413; LATER 2,407,386 / -98,342 / -56,445 vs 2,536,278 / -96,894 / -57,141; L6M 1,731,194 / -53,509 / -31,517 vs 1,784,912 / -52,297 / -30,305; L3M 565,387 / -53,509 / -31,517 vs 586,757 / -52,297 / -30,305. Sleeve alone on that base ALL +298,636 / -11,123 / -6,786 / -9,026. **The sleeve adds +6.5% income, $1.4k of max DD and $8.3k of weekly DD; the ALL-months worst week is $0.7k deeper (the sleeve adds a small loss in the regular set's own worst week); L6M / L3M worst week is $1.2k shallower.** NY09 on plain market: swing300 6/150 is the default (worst single trade -$5,857; 7/150 slightly better but not adopted; the watched stop-entry and its tail rules: see R8 sections 2).

# EX_SLEEVE (agent EX-SLEEVE, 30 Nov 2026; research only): FINAL SLEEVE SPEC at the top, then rounds 1-6

**AUDIT NOTE (AUD_, 30 Nov): this page was rebuilt (retyped) in round 5; every headline table was re-scored from the exact trade files and agrees (see AUD_EX_SLEEVE.md). Two cells were corrected (F006 L and NY09 E / L in the spec table); the pre-edit copy is EX_SLEEVE.md.bak. Round clock labels (~14:00Z etc.) are the agent's own and run ahead of the file times.**

# FINAL SLEEVE SPEC (as of round 6, ~14:30Z; for the relay)
Basis for every number: EXACT engine, CAUSAL (events = bar-close second + 1 s), 2 lots unless stated, engine fee, 42 months 2023-04..2026-10 (Nov 2025 absent), IN-SAMPLE (choice of cells), EARLIER (E) 2023-04..2025-09, LATER (L) 2025-10..2026-10. Cell = net $ / weekly max DD / worst week. Regular set = SUNDAY keys build as built. All joints are sums of separate exact runs (no shared caps). Day cap = no new entry once the book's closed P&L of the trading day <= -0.5 x panel stop x lots x $20 (post-hoc replay).

**ROUND 7 POINTER (see EX_SLEEVE_R7.md): F006 25/150 headline = STORED-set (previous-bar-close, live convention) numbers: $123,921 uncapped / $131,820 with the day cap ($3,000 at 2 lots for panel stop 150; the earlier $2,400 gives the identical result); the $112,310 / $118,786 numbers are the open-time variant only; 25/150 beats 25/120 under both conventions. NY09 build entry (market at the first print through the trigger) is worse than both my stop-entry model and a plain market order (T6 ALL +$61.0k / DD -$16.0k vs +$73.8k / -$7.5k market, +$77.2k stop-entry model); the 7/150 swing pick holds under market entry but not under the build entry. AS02's flat L3M is one -$5,967 stop (the only full stop in 42 months); keep 6/150.**

**CHANGES SINCE ROUND 4 (read first):** (1) **F006 moves from 25/120 to 25/150 with the day cap** (round 5): alone +$131.8k / DD -$10.8k / worst week -$7.2k (as coded with cap +$91.0k / -$14.4k / -$8.1k); six-book sleeve joint (cap) +$368.2k / -$6.4k / -$5.9k (as coded +$327.5k / -$9.7k / -$7.6k); all-day regular + sleeve (cap) $5,094,498 / -111,345 / -66,055 / -89,465 (+$40.8k income, same max DD and worst week; L6M max DD -$54,967 vs -$53,657). It beats 25/120 at every box scale 38-42 of its lbrk row; 0 of 12 date-shifted nulls and 0 of 1,000 matched random-entry draws reach its net; the tape agrees; the gain is 2025-26 (a regime effect: more and better trades, adverse excursion tail up to the stop). Worst single trade -$6.0k (was -$4.8k). (2) Weekly floors and a sleeve weekly stack stop do not help (round 5). (3) **Recents-first re-pick (round 6, neighbours only): NY09 swing300 7/150 (or 8/150) and NY06-D 5/150 beat 6/150 and 4/150 in recents and ALL; AS02 and NP01 stay.** (4) NY09 build default = swing cap-300 stop with the stop-entry (round 4).

**RECENTS-FIRST COLUMNS (engine, causal, 2 lots, day cap on; net / weekly DD / worst week; L3M = 2026-08..10, L6M = 2026-05..10; in-sample):**
| book (bracket) | L3M | L6M | 2026 | ALL | note |
|---|---|---|---|---|---|
| NY09 swing300 6/150, market | +7.8k / -0.8k / -0.8k (40 tr) | +14.6k / -0.8k / -0.8k | +31.5k / -0.8k / -0.8k | +73.8k / -7.5k / -4.3k | as coded |
| NY09 swing300 6/150, stop-entry slip 0.5 | +8.8k / 0 / +0.2k | +15.7k / 0 / 0 | +28.6k / -3.0k / -3.0k | +77.2k / -8.9k / -5.8k | live variant |
| **NY09 swing300 7/150** (round 6 pick, drawdown first) | +9.3k / -0.7k / -0.7k | +16.7k / -0.7k / -0.7k | +33.1k / -2.9k / -2.9k | +80.7k / -7.0k / -4.1k | better than 6/150 on every column |
| NY09 swing300 8/150 | +10.9k / -0.6k / -0.6k | +19.4k / -0.6k / -0.6k | +38.6k / -2.8k / -2.8k | +90.4k / -7.9k / -5.6k | best recents, worst week $1.3k deeper than 7/150 |
| NY06-D 4/150 | +3.5k / 0 / 0 (22 tr) | +6.7k / 0 / 0 | +8.1k / -2.0k / -2.0k | +38.5k / -3.8k / -3.4k | |
| **NY06-D 5/150** (round 6 pick) | +4.3k / 0 / 0 | +8.4k / 0 / 0 | +10.0k / -2.0k / -2.0k | +48.7k / -3.9k / -3.3k | 6/150 gives DD -8.2k: no |
| AS02 6/150 | +0.7k / -5.3k / -5.3k (36 tr) | +3.9k / -5.3k / -5.3k | +12.1k / -5.3k / -5.3k | +38.7k / -5.5k / -5.3k | **weakest recent book: L3M about flat**; 4/150, 5/150, 10/150 negative or lower in L3M; keep 6/150 and 2 lots, watch |
| NP01 6/150 | +3.1k / 0 / 0 (13 tr) | +5.5k / 0 / 0 | +6.2k / -1.9k / -1.9k | +31.6k / -2.8k / -2.8k | 25/120 has L6M +15.0k but ALL DD -12.1k: no |
| **F006 25/150** + cap | +6.6k / -10.8k / -4.9k (45 tr) | +23.7k / -10.8k / -4.9k | +60.8k / -10.8k / -4.9k | +131.8k / -10.8k / -7.2k | 25/120: L3M **-5.3k** / -14.4k / -6.6k, L6M +10.4k, 2026 +37.2k |
| Y03 10/120 k1.0 N750 | +1.9k / -5.5k / -4.4k (57 tr) | +13.3k / -8.0k / -4.4k | +13.0k / -8.0k / -4.4k | +53.8k / -8.1k / -5.4k | needs the exact bar size |
| **SLEEVE JOINT** as coded (F006 25/120) | +11.6k / -7.0k / -5.7k | +54.5k / -7.0k / -5.7k | +108.2k / -7.0k / -5.7k | +327.4k / -9.7k / -7.6k | |
| sleeve with F006 25/150 | +23.5k / -6.1k / -5.9k | +67.8k / -6.1k / -5.9k | +131.8k / -6.4k / -5.9k | +368.2k / -6.4k / -5.9k | |
| **sleeve with F006 25/150 + NY09 7/150 + NY06-D 5/150** | **+25.9k / -5.7k / -5.7k** | **+71.6k / -5.9k / -5.7k** | **+135.2k / -5.9k / -5.7k** | **+385.3k / -6.6k / -5.7k** | all-day with regular: $5,111,600 / -111,225 / -65,735 / -89,305 (L6M $1,761,349 / -54,847 / -25,791; L3M $630,927 / -54,847 / -4,914) |
**Flags: no sleeve book is negative over the last 3 months at its recommended bracket; the only negative L3M cell was F006 25/120 (-$5.3k, 7 stops in 45 trades), fixed by 25/150; AS02 is flat (+$0.7k) with worst week -$5.3k.** Neighbour-only picks (NY09 7/150 or 8/150 swing, NY06-D 5/150) are in-sample from a 3-4 cell bracket grid each; 6/150 and 4/150 stay on the plateau.

| book | bracket / stop | entry | lots | ALL net / DD / worst week | E net | L net | note |
|---|---|---|---|---|---|---|---|
| NY09 (IRR NY AM) | 6 / 150 (round 6: 7 / 150) target, STRUCTURE stop: 5-min swing N5 + 0.5 x 5-min ATR(14) beyond the last confirmed swing, >= 15 pt from the reference, clipped 15-300, fixed for the trade (IRS_SWM55_PACK.md) | stop-entry 1 pt beyond the reference mid, cancel after 60 s (fill modelled at trigger print + 0.5 pt) | 2 (4 or 6 OK: net per lot flat to 10) | market: +74.5k / -7.3k / -4.3k; **stop-entry slip 0.5: +77.2k / -8.9k / -5.8k**; slip 1.0: +69.8k / -9.0k / -5.8k | market 45.5k (stop-entry slip 0.5: 45.0k) | market 29.0k (stop-entry slip 0.5: 32.1k) | default in the build (R4-3: swing300 beats fixed 150 in the sleeve joint; fixed 150 + SE alone has DD -6.2k) |
| NY06-D | 4 / 150 (round 6: 5 / 150) | market +1 s | 2 (6 OK: $18.9k per lot) | +38.5k / -3.8k / -3.4k | 27.8k | 10.8k | 0 stop exits |
| AS02 | 6 / 150 | market +1 s | **2 only** (net per lot 19.4k / 14.7k / 14.4k at 2 / 3 / 4) | +38.7k / -5.5k / -5.3k | 23.0k | 15.7k | stop-entry would kill it ($0.8k, hypothetical) |
| NP01 | 6 / 150 | market +1 s | 2-4 (6 OK; $11.5k per lot at 10) | +31.6k / -2.8k / -2.8k | 23.0k | 8.6k | stop-entry would cut it to $7.0k (hypothetical) |
| F006 (lbrk_3_40 profile nodes) | **25 / 150 (round 5; was 25 / 120)** | market +1 s | 2 (4 OK; 6 lots: max DD -$117.8k in the all-day joint) | +131.8k / -10.8k / -7.2k (with cap) | 64.3k | 67.5k (59.6k without the day cap; AUD fix: E + L must equal the capped ALL) | later-half regime effect; box scale tolerance about +-3% |
| Y03 (Asia vol_750 Keltner walk, k 1.0) | 10 / 120 | market +1 s | 2 | +55.0k / -8.1k / -5.4k | 42.2k | 12.8k | bar size must be exactly N = 750 x s_vol: a 1% error = $6k alone (R4-1) |
**Sleeve JOINT (six books, 2 lots, with day cap):** F006 25/120: +$327.5k / DD -$9.7k / worst week -$7.6k / worst day -$8.5k (E +$220.4k / -$6.2k / -$6.2k; L +$107.0k / -$10.1k / -$7.6k); F006 25/150: +$368.2k / -$6.4k / -$5.9k; with the NY09 stop-entry (slip 0.5) and F006 25/120: +$330.9k / -$9.4k / -$7.65k.
**ALL-DAY regular + sleeve (income / max DD / worst week / weekly DD):** regular alone $4,745,617 / -112,255 / -72,317 / -94,227; + sleeve as coded (cap) $5,053,727 / -111,345 / -66,055 / -89,465 (E $2,745,511 / -98,547 / -66,055; L $2,308,216 / -111,345 / -64,478; L6M $1,744,234 / -53,657 / -25,311; L3M $616,547 / -53,657 / -5,114); with F006 25/150 $5,094,498 / same DD and worst week; with F006 25/150 + NY09 7/150 + NY06-D 5/150 $5,111,600 / -111,225 / -65,735 / -89,305. Every book except Y03 lowers the all-day worst week (EX_JOINT); Y03 raises it $1.3k.
**Lots (recommended): NY09 4-6, NY06-D 4-6, F006 4, NP01 4, AS02 2, Y03 2** (R4-5 row C2, F006 25/120 basis): income $5,373,360 (+$320k over 2 lots) / max DD -$109,682 / worst week -$68,806 / weekly DD -$85,366; conservative B (4, 4, 4, 2, 4, 2): $5,268,627 / -110,293 / -67,256 / -86,197. The all-day worst week rises $1.2-2.8k with size. (F006 at 25/150 was not re-run at the mixed lots.)
**Day cap: ON for every book** (sleeve joint worst week -$8.4k to -$7.6k, worst day -$11.5k to -$8.5k).
**Rejected after test:** F005 (no bar-size plateau); timed cuts and time-steps on NY09 (net loss, no worst-week gain, also under the stop-entry); hybrid stop-entry; weekly floors / sleeve weekly stack stop; ATR x4 / x4.5 / x5 on F006 in the live regular set (deeper all-day DD; superseded by the plain 150 stop); Y03 k1.2 (raises the all-day worst week $0.8k, $13-20k less income); stop-entry on AS02 / NP01.
**OPEN LIVE-FILL QUESTIONS (rows cannot answer):** see R5-4 at the end of Round 5 for the seven NY09 questions with the deciding number each: (1) fill vs trigger <= 0.5 pt, (2) fill rate vs 92% modelled, (3) wait median / p90 vs 60 s, (4) reference price within 1 tick, (5) stop placement and stop fill within 1-3 pt, (6) live fees and slip vs $2.36 per 2-lot trade, (7) day cap $3,000 and bell exit within 1 pt. Also: Y03 volume threshold within about 1%; the F006 live stop 150 and its row scale within +-3%; the structure stop needs live 5-min bars of the live contract.
Details and all other numbers: rounds 1-6 below; code in code/ex_sleeve/.


---
# ROUND 1 (30 Nov 2026 ~08:45Z; items 1, 2 and 5 of DIRECTIVE_20261130_0806Z.md)

**LABELS (every number).** EXACT ENGINE (replay hook mf_multi / dx_algo_ir), CAUSAL basis (event timestamp = bar-close second + 1 s, the Z / Y03 sets), 2 lots unless stated, engine fee, 42 months 2023-04..2026-10 (Nov 2025 absent), IN-SAMPLE for the choice of every cell. EARLIER 2023-04..2025-09 (E), LATER 2025-10..2026-10 (L), ALL (A). Cell format: net $ / weekly max drawdown / worst week / worst day (daily-sum, Sunday weeks). "JOINT" = the sum of the books' alone daily P&L (each book is its own exact run; no joint engine run, no cross-book rules). DAY CAP = the relay's rule replayed POST-HOC on the exact trade files (no new entry once the book's closed P&L of the trading day <= -0.5 x panel stop x lots x $20; panel stop 150 pt, 120 for F006 / Y03): closed P&L only, so this equals the engine's `dlcap` key by construction; dropped trades are not replaced. "st" = exits named Stop (not only full stops). Code: code/ex_sleeve/ (ex_build.py, ex_build5.py, ex_build_f005.py, mf_multi_ex.py in code/th_combo, EXS_mgr.py, scoring item1_all.py / item2.py / item5.py). Sets TL3_DX_<S>_EXS*_A.

## ANSWER FIRST (round 1)
1. **The sleeve as coded (market +1 s, stop at fill, 2 lots): ALL +$325.7k, weekly DD -$10.2k, worst week -$8.4k, worst day -$11.5k (E +$220.7k / -$6.2k / -$6.2k; L +$105.0k / -$10.5k / -$8.4k).** With the day cap: +$327.5k / -$9.7k / -$7.6k / -$8.5k (L +$107.0k / -$10.1k / -$7.6k): the cap helps the worst week and day (F006 owns it: 15 of the 21 dropped trades) and costs nothing. **The weak link is F006 in LATER (18 Stop exits in 197 trades, worst week -$10.3k alone); it carries the sleeve's L worst week.**
2. **Does the live variant keep the structure-stop gain? Partly. (a) stop at the signal reference instead of the fill: irrelevant (NY09 swing -$295 of $74k; fixed stop identical to the dollar). (b) NY09 as a stop-entry 1 pt beyond the reference, dropped after 60 s: the NET gain of the swing stop over the fixed 150 stop survives but shrinks from +$12.3k to +$4.2k (E +$2.2k, L +$2.0k), and the DRAWDOWN gain is gone: under (c) both, swing300 -$8.9k DD / -$5.8k worst week against fixed 150 -$6.2k / -$5.7k.** The stop-entry itself is the big mover on the fixed stop (fixed 150: $62.2k -> $73.2k, DD -$9.8k -> -$6.2k, 50 fewer trades, 4 stops instead of 7). (Round 4 revises the drawdown-first default: see R4-3.) **Fill-model caveat: the stop-entry fill is MODELLED (first print through the trigger + 0.5 pt adverse, no latency, no queue); at +1.0 pt the gain mostly goes (swing $70.6k, fixed $64.9k); at a 0-pt trigger it is a plain market order (no change).**
3. **Lots: NY09, NY06-D, F006, Y03 scale almost linearly to 10 lots (net per lot -2% to -13%; round-trip cost vs 2 lots 0.0-0.5 pt per trade). AS02 and NP01 do not: AS02 net per lot $19.4k (2 lots) -> $14.4k (4) -> $11.1k (6) -> $7.0k (10), cost 0.55 / 0.91 / 1.39 pt per trade; NP01 flat to 6 lots ($15.8k per lot) then $11.5k at 10 (1.27 pt).** Joint sleeve at 10 lots: +$1.37M, weekly DD -$61.9k, worst week -$43.6k (linear in lots: 5 x the 2-lot worst week -$8.4k = -$42.1k).
4. **Timed cuts on top of the NY09 structure stop do NOT help: cut 15 min / 75 pt costs $7.2k (74.5k -> 67.3k) with the worst week unchanged and the E DD worse; time-step cuts the net by $11-18k and doubles the Stop exits (13 -> 18-25). F006 3-min ATR x4 trims the joint DD and worst week (-$10.2k -> -$6.3k, -$8.4k -> -$5.9k) for -$13k net (-4%); x5 does it with +$10.7k net (sleeve-alone view; see R3-1 for the all-day joint). F005 is NOT bar-size robust: vol_1100 $81.3k, neighbours vol_900 $16.5k / 1000 $9.5k / 1050 $53.1k / 1150 $7.9k / 1200 $49.7k / 1300 $13.5k; its 30 min / 50 pt cut helps only at 1100 (and 1200 by +$2.7k) and hurts at 1050 (-$17.7k), 1150 (-$25.1k), 1300.**

## 1. Item 1: the sleeve as coded, alone and joint (2 lots, causal exact; net / weekly DD / worst week / worst day; trades, Stop exits)
| book | window | no cap | with day cap | cap dropped |
|---|---|---|---|---|
| NY09 6/150 + swing structure stop cap 300 | A | +74,467 / -7,296 / -4,277 / -5,232 (637 tr, 13 st) | +73,754 / -7,533 / -4,277 / -5,232 | 3 |
| | E | +45,487 / -7,296 / -4,277 / -5,232 | +45,249 / -7,533 / -4,277 / -5,232 | |
| | L | +28,980 / -4,625 / -2,964 / -4,042 (176 tr, 2 st) | +28,504 / -5,101 / -3,440 / -4,042 | |
| NY06-D 4/150 | A | +38,541 / -3,766 / -3,427 / -3,585 (345 tr, 0 st) | same | 0 |
| | E / L | +27,764 / -3,766 / -3,427 ; +10,776 / -1,952 / -1,952 | same | |
| AS02 6/150 | A | +38,745 / -5,542 / -5,254 / -5,730 (432 tr, 1 st) | same | 0 |
| | E / L | +22,996 / -5,542 / -2,342 ; +15,749 / -5,254 / -5,254 | same | |
| NP01 6/150 | A | +31,576 / -2,827 / -2,827 / -2,827 (171 tr, 0 st) | same | 0 |
| | E / L | +22,962 / -2,827 / -2,827 ; +8,614 / -1,872 / -1,872 | same | |
| F006 25/120 | A | +87,382 / -13,482 / -10,327 / -13,319 (493 tr, 23 st) | +91,027 / -14,376 / -8,137 / -4,807 (478 tr) | 15 |
| | E | +59,271 / -7,219 / -7,219 / -4,807 (296 tr, 5 st) | same | 0 |
| | L | +28,110 / -13,482 / -10,327 / -13,319 (197 tr, 18 st) | +31,755 / -14,376 / -8,137 / -4,807 | 15 |
| Y03 10/120 | A | +54,989 / -8,149 / -5,350 / -4,822 (585 tr, 9 st) | +53,806 / -8,149 / -5,350 / -4,822 | 3 |
| | E / L | +42,193 / -6,522 / -4,430 ; +12,796 / -8,149 / -5,350 | L +11,613 | |
| **JOINT (6 books)** | **A** | **+325,700 / -10,178 / -8,413 / -11,506 (2,663 tr, 46 st)** | **+327,450 / -9,666 / -7,581 / -8,529 (2,642 tr, 43 st)** | 21 |
| | E | +220,674 / -6,161 / -6,161 / -6,190 | +220,437 / -6,161 / -6,161 / -6,190 | |
| | L | +105,026 / -10,458 / -8,413 / -11,506 | +107,013 / -10,102 / -7,581 / -8,529 | |

### 1b. Variants (NY09 changed, other five as coded; (a) and (c) also move the other five to reference-anchored stops, which changes only F006, see below)
Definitions: BASE = market order at event + 1 s, stop = FILL -/+ distance (what the engine does and what the earlier packs ran). (a) = stop at the book MID of the event second (the signal reference) -/+ distance. (b) = no market order: a resting stop-entry at the event-second mid +/- 1 pt, filled on the first print through it at print +/- 0.5 pt, cancelled after 60 s (module code/th_combo/mf_multi_ex.py; with both options off it reproduces the base trade for trade: 2 months checked, 0 differences). (c) = (a) + (b).
| NY09 variant | stop | A | E | L | trades / Stop exits (A) |
|---|---|---|---|---|---|
| BASE | swing300 | +74,467 / -7,296 / -4,277 / -5,232 | +45,487 / -7,296 / -4,277 | +28,980 / -4,625 / -2,964 | 637 / 13 |
| BASE | fixed 150 | +62,206 / -9,844 / -6,272 / -6,002 | +36,617 / -9,844 / -6,272 | +25,589 / -9,306 / -5,685 | 633 / 7 |
| (a) reference stop | swing300 | +74,172 / -7,336 / -4,387 / -5,342 | +45,167 / -7,336 / -4,387 | +29,005 / -4,600 / -2,939 | 637 / 13 |
| (a) reference stop | fixed 150 | +62,206 / -9,844 / -6,272 / -6,002 (identical) | | | 633 / 7 |
| (b) stop-entry | swing300 | +77,725 / -8,783 / -5,777 / -6,252 | +45,576 / -8,783 / -5,777 | +32,149 / -2,960 / -2,960 | 587 / 8 |
| (b) stop-entry | fixed 150 | +73,230 / -6,236 / -5,725 / -5,952 | +42,931 / -6,236 / -5,725 | +30,299 / -4,527 / -4,527 | 587 / 4 |
| (c) both | swing300 | +77,185 / -8,883 / -5,827 / -6,302 | +45,036 / -8,883 / -5,827 | +32,149 / -2,960 / -2,960 | 587 / 8 |
| (c) both | fixed 150 | +73,000 / -6,236 / -5,725 / -6,062 | +42,811 / -6,236 / -5,725 | +30,189 / -4,637 / -4,637 | 587 / 4 |
**Structure-stop gain (swing300 minus fixed 150), ALL net / DD / worst week:** BASE +12.3k / +2.5k / +2.0k; (a) +12.0k (fixed unchanged); (b) +4.5k / -2.5k / -0.1k; (c) +4.2k / -2.6k / -0.1k. EARLIER gain under (c) +2.2k, LATER +2.0k: the sign survives on both halves, the size is a third; the drawdown gain reverses. Why: the 1 pt stop-entry drops the 50 signals that never continue, which are the trades the structure stop was rescuing; what is left is a wide variable stop on trades that already moved with you.
Plateau of the structure stop under the live variant (stop-entry + reference stop, 2 lots; ALL net / DD / worst week): c300 +77,185 / -8,883 / -5,827; c200 +73,230 / -8,883 / -6,632; c150 +69,275 / -8,633 / -5,725; 5-min N3 buffer 0.5 +77,775 / -7,394 / -5,827 (LATER 1 stop); N8 +72,740 / -8,144 / -6,577; buffer 0.75 +78,305 / -7,804 / -6,057; buffer 0.25 +76,840 / -8,263 / -5,577; fixed 150 +73,000 / -6,236 / -5,725. No swing cell beats the fixed stop on DD under the live variant alone; N3 / buffer 0.75 are the closest.
Stop-entry sensitivity (NY09 swing300 / fixed 150; ALL net; trigger 1 pt unless stated): fill slip 0.25 pt $78.7k / $74.2k; 0.5 (used) $77.7k / $73.2k; 1.0 pt $70.6k / $64.9k; trigger 0 pt $74.6k / $61.5k (no filter, same as the market order); trigger 2 pt $63.9k / $63.3k (541 trades). The filter works around 1 pt and is sensitive to the fill price: **the stop-entry result is a MODEL result; the live fill (queue, slippage on the stop trigger) decides it.**
(a) on the other books (reference-anchored stop, market entry): NY06-D, NP01 identical; AS02 +$15; Y03 -$160; **F006 +$13.7k ($87.4k -> $101.0k): this is two trades that flip from Stop to Target (+$11.6k) because the reference stop sits a few points wider than the fill stop; read it as noise (9 other stopped trades: -$740), not as a rule.**

### 1c. Joint sleeve per variant (six books; ALL net / DD / worst week / worst day; E and L worst week)
| variant | no cap | with day cap | E worst week / L worst week (cap) |
|---|---|---|---|
| as coded (BASE) | +325,700 / -10,178 / -8,413 / -11,506 | +327,450 / -9,666 / -7,581 / -8,529 | -6,161 / -7,581 |
| (a) reference stops (all books) | +338,922 / -8,072 / -6,452 / -11,581 | +337,925 / -7,053 / -5,786 / -8,444 | -5,786 / -5,683 |
| (b) NY09 stop-entry | +328,958 / -10,248 / -8,483 / -11,506 | +331,421 / -9,416 / -7,651 / -8,529 | -6,399 / -7,651 |
| (c) both (live) | +341,935 / -7,372 / -6,452 / -11,581 | +341,651 / -7,372 / -5,796 / -8,444 | -5,796 / -5,683 |
(NY09 with the fixed 150 stop instead of swing300 gives: BASE +313.4k / -14.7k / -10.4k; (c) +337.8k / -7.0k / -6.5k; with cap (c) +337.2k / -7.0k / -6.0k.) Most of the (a) / (c) improvement over BASE is the two F006 flips (+$11.6k); NY09's own effect is the table in 1b.

## 2. Item 2: lots (same events, exact engine book-walk fills; each book alone; ALL window)
Net per lot = ALL net / lots. Round-trip cost vs 2 lots = mean over the same entries of (gross pts per lot at 2 lots minus at N lots), $20 per pt per lot; entry slippage = mean signed entry-price difference vs the 2-lot run (pt, + = worse). Worst week / DD are the book's own.
| book | lots | net | net per lot | weekly DD | worst week | worst day | E net / L net | entry slip (pt) | round-trip cost pt (= $ per lot per trade) |
|---|---|---|---|---|---|---|---|---|---|
| NY09 6/150 swing300 | 2 | 74,467 | 37,234 | -7,296 | -4,277 | -5,232 | 45,487 / 28,980 | | |
| | 4 | 148,693 | 37,173 | -14,667 | -8,569 | -10,475 | 90,919 / 57,774 | 0.08 | 0.00 (0.1) |
| | 6 | 223,225 | 37,204 | -21,987 | -12,840 | -15,727 | 136,446 / 86,779 | 0.15 | 0.00 (0.0) |
| | 10 | 365,037 | 36,504 | -37,452 | -21,544 | -26,252 | 224,039 / 140,998 | 0.28 | 0.04 (0.8) |
| NY06-D 4/150 | 2 | 38,541 | 19,270 | -3,766 | -3,427 | -3,585 | 27,764 / 10,776 | | |
| | 4 | 75,476 | 18,869 | -7,542 | -6,864 | -7,189 | 55,143 / 20,333 | 0.07 | 0.05 (0.9) |
| | 6 | 113,559 | 18,926 | -11,329 | -10,286 | -10,769 | 83,005 / 30,554 | 0.13 | 0.04 (0.8) |
| | 10 | 188,351 | 18,835 | -18,931 | -17,235 | -18,019 | 137,658 / 50,692 | 0.25 | 0.05 (1.0) |
| AS02 6/150 | 2 | 38,745 | 19,372 | -5,542 | -5,254 | -5,730 | 22,996 / 15,749 | | |
| | 4 | 57,590 | 14,398 | -11,200 | -10,519 | -11,474 | 39,948 / 17,643 | 0.13 | 0.55 (11.0) |
| | 6 | 66,465 | 11,078 | -16,977 | -15,848 | -17,259 | 49,211 / 17,253 | 0.24 | 0.91 (18.3) |
| | 10 | 69,951 | 6,995 | -44,787 | -26,487 | -28,869 | 48,797 / 21,154 | 0.46 | 1.39 (27.7) |
| NP01 6/150 | 2 | 31,576 | 15,788 | -2,827 | -2,827 | -2,827 | 22,962 / 8,614 | | |
| | 4 | 63,258 | 15,814 | -5,660 | -5,660 | -5,660 | 46,014 / 17,244 | 0.07 | -0.01 (-0.2) |
| | 6 | 94,034 | 15,672 | -8,502 | -8,502 | -8,502 | 68,271 / 25,763 | 0.14 | 0.03 (0.7) |
| | 10 | 114,507 | 11,451 | -20,335 | -20,335 | -20,335 | 89,760 / 24,747 | 0.27 | 1.27 (25.4) |
| F006 25/120 | 2 | 87,382 | 43,691 | -13,482 | -10,327 | -13,319 | 59,271 / 28,110 | | |
| | 4 | 168,298 | 42,074 | -27,058 | -20,718 | -26,714 | 112,893 / 55,405 | 0.13 | 0.12 (2.3) |
| | 6 | 240,480 | 40,080 | -40,625 | -31,165 | -40,148 | 166,779 / 73,700 | 0.24 | 0.32 (6.4) |
| | 10 | 380,194 | 38,019 | -68,823 | -52,193 | -67,122 | 263,304 / 116,890 | 0.46 | 0.48 (9.6) |
| Y03 10/120 | 2 | 54,989 | 27,494 | -8,149 | -5,350 | -4,822 | 42,193 / 12,796 | | |
| | 4 | 106,069 | 26,517 | -16,434 | -10,739 | -9,610 | 80,581 / 25,487 | 0.14 | 0.08 (1.7) |
| | 6 | 156,148 | 26,025 | -24,973 | -16,154 | -14,457 | 119,099 / 37,049 | 0.26 | 0.13 (2.5) |
| | 10 | 249,882 | 24,988 | -42,392 | -27,099 | -24,162 | 190,696 / 59,186 | 0.49 | 0.21 (4.3) |
**JOINT (six books, same lots each; ALL net / DD / worst week / worst day):** 2 lots +325,700 / -10,178 / -8,413 / -11,506; 4 lots +619,385 / -20,602 / -16,926 / -23,072; 6 lots +893,911 / -31,542 / -25,739 / -34,683; 10 lots +1,367,923 / -61,866 / -43,574 / -57,945. EARLIER / LATER worst week at 10 lots: -$31.9k / -$43.6k. Net per 2-lot unit of the sleeve: $325.7k at 2 lots, $273.6k at 10 lots (-16%, -$52.1k); AS02 loses $24.8k of that and NP01 $8.7k, F006 $11.4k, Y03 $5.0k, NY09 $1.5k, NY06-D $0.9k. The engine accepted 10 lots on every book (no lot truncation seen). **Live variant at size (NY09 stop-entry + reference stop, swing300): 4 lots +$153.8k / DD -$17.8k, 10 lots +$376.5k (net per lot $37.6k, no degradation) / DD -$44.5k / worst week -$29.2k; fixed 150: 10 lots +$354.3k / -$31.4k / -$29.9k.** Reading: size AS02 and NP01 at 2-4 lots, the other four can follow the lot count; the worst week is linear in lots.

## 5. Item 5: timed cuts and structure stops together (NY09 6/150 swing300; F005 12/150; F006 25/120; joint with the item-1 sleeve)
**NY09 swing300 + extras (alone; ALL / E / L net, weekly DD, worst week).** Cut = once, N min after the fill, if the open loss >= X POINTS (not a share of the variable stop; new manager key `cutpt`, code/ex_sleeve/EXS_mgr.py; identity with a 9,999-pt cut checked on a month). Time-step = ir_mgr `tstep` (every N min the stop moves by F% of the stop distance toward the entry).
| rule | A | E | L | Stop exits (A) |
|---|---|---|---|---|
| swing300 alone (base) | +74,467 / -7,296 / -4,277 / -5,232 | +45,487 | +28,980 / -4,625 / -2,964 | 13 |
| + cut 15 min / 75 pt | +67,292 / -8,905 / -4,277 / -5,232 | +38,312 / -8,905 | +28,980 (identical to base) | 13 |
| + cut 15 / 50 | +66,622 / -7,849 / -4,219 / -4,684 | +41,817 | +24,805 / -5,760 / -3,742 | 11 |
| + cut 15 / 100 | +70,607 / -7,849 / -4,277 / -5,232 | +41,627 | +28,980 | 13 |
| + cut 10 / 75 | +70,802 / -6,326 / -4,277 / -5,232 | +41,822 / -6,326 | +28,980 | 12 |
| + cut 30 / 75 | +60,287 / -10,409 / -6,412 / -6,882 | +37,377 | +22,910 | 12 |
| + time-step 15 min / 10% | +63,347 / -9,514 / -6,952 / -8,387 | +38,202 | +25,145 / -8,970 / -6,952 | 18 |
| + time-step 15 / 25% | +56,874 / -8,358 / -5,262 / -5,982 | +34,060 | +22,815 | 25 |
| + time-step 10 / 10% | +61,127 / -8,949 / -5,762 / -7,197 | +34,142 | +26,985 | 20 |
| + time-step 10 / 25% | +56,364 / -8,977 / -5,092 / -6,002 | +33,435 | +22,930 | 25 |
| + cut 15/75 + time-step 15/10 | +62,612 / -8,905 / -6,952 / -8,387 | +37,467 | +25,145 | 17 |
| + cut 15/75 + time-step 15/25 | +54,969 / -9,967 / -4,547 / -5,982 | +32,155 | +22,815 | 24 |
| fixed 150 (reference) | +62,206 / -9,844 / -6,272 / -6,002 | +36,617 | +25,589 | 7 |
**Verdict: nothing beats the swing stop alone.** The cut at 15 min / 75 pt never fires in LATER and in EARLIER removes recoveries (-$7.2k) without touching the worst week or the worst trade (-$5,232: the big loss comes inside 15 minutes); the 10-minute cut lowers EARLIER DD (-$6.3k vs -$7.3k) for -$3.7k net. Time-steps add stops and lose money.
**F006 25/120 (3-min ATR stop x k; alone; A / E / L net, DD / worst week of A).** base +87,382 / -13,482 / -10,327 (E +59,271, L +28,110) | x3 +78,480 / -12,180 / -7,056 (E +38,934, L +39,547) | x3.5 +83,198 / -14,805 / -8,971 | **x4 +74,177 / -15,935 / -9,521 (E +47,715, L +26,463)** | x4.5 +85,783 / -16,218 / -11,196 | **x5 +98,049 / -10,498 / -9,027 (E +53,723, L +44,325)**. Alone, x4 is NOT better than the base on DD (-$15.9k vs -$13.5k).
**F005 12/150 (Asia vol_N bars + Supertrend 10 x4.0, causal; alone; A net / DD / worst week | E net | L net):**
| bar N | bare | cut 30 min / 50 pt | cut minus bare (A) |
|---|---|---|---|
| 900 | +16,473 / -48,207 / -13,354 \| -24,916 \| +41,388 | +14,843 / -46,869 / -11,119 \| -28,443 \| +43,286 | -1.6k |
| 1000 | +9,527 / -35,042 / -15,121 \| +23,881 \| -14,354 | +9,913 / -38,914 / -12,634 \| +26,089 \| -16,175 | +0.4k |
| 1050 | +53,112 / -23,385 / -16,369 \| +25,143 \| +27,969 | +35,441 / -16,145 / -9,129 \| +19,646 \| +15,795 | -17.7k |
| **1100 (F005)** | **+81,299 / -23,182 / -10,099 \| +56,616 \| +24,683** | **+85,164 / -16,234 / -9,309 \| +54,116 \| +31,049** | +3.9k |
| 1150 | +7,902 / -49,594 / -14,327 \| +17,385 \| -9,484 | -17,173 / -60,075 / -11,459 \| +14,743 \| -31,915 | -25.1k |
| 1200 | +49,735 / -24,466 / -6,619 \| -516 \| +50,250 | +52,460 / -22,086 / -7,784 \| +5,919 \| +46,541 | +2.7k |
| 1300 | +13,450 / -26,589 / -7,482 \| +11,781 \| +1,669 | +9,718 / -33,734 / -7,532 \| +18,724 \| -9,005 | -3.7k |
The F005 level is a spike at vol_1100 (row builder = EX_Y03_volrow.py, reproduces bars_c vol_1100; events at 1100 reproduce the stored causal events 833 of 833). At 1100 the other cut sizes: 30/25 +84,748 / -12,254 / -5,134 (L +48,405, 0 Stop exits); 30/75 +85,551 / -20,250; 15/50 +70,656 / -29,512; 60/50 +64,920; 10/50 +66,236. **The cut is as bar-size specific as the book.**
**JOINT with the item-1 sleeve (A net / DD / worst week / worst day; day cap shown separately):**
| joint | no cap | with day cap | L worst week (cap) |
|---|---|---|---|
| sleeve as coded | +325,700 / -10,178 / -8,413 / -11,506 | +327,450 / -9,666 / -7,581 / -8,529 | -7,581 |
| NY09 + cut 15/75 | +318,525 / same DD / same ww | +320,275 / same | -7,581 |
| NY09 + cut 10/75 | +322,035 / same | +323,547 / same | -7,581 |
| NY09 + time-step 15/10 | +314,580 / -14,523 / -12,758 / -11,506 | +316,330 / -14,011 / -11,926 | -11,926 |
| F006 3-min ATR x4 | +312,496 / -6,263 / -5,941 / -6,438 | +313,858 / -6,263 / -5,941 / -7,004 | -4,459 |
| F006 3-min ATR x5 | +336,368 / -6,597 / -5,811 / -10,206 | +342,672 / -5,838 / -5,811 / -8,344 | -3,728 |
| sleeve + F005 bare (7 books) | +406,999 / -18,623 / -11,712 / -13,067 | +414,955 / -9,859 / -7,290 / -9,389 | -7,290 |
| sleeve + F005 cut 30/50 | +410,865 / -14,110 / -10,922 / -10,551 | +417,068 / -8,379 / -6,693 / -6,614 | -6,423 |
| sleeve + F005 cut 30/25 | +410,449 / -9,935 / -7,181 / -10,551 | +413,432 / -7,465 / -6,693 / -6,614 | -6,423 |
(Sleeve-alone view; the F006 ATR rows are re-read in the all-day regular joint in Round 3. F005 rests on N = 1100 only.)

## Caveats (round 1)
- All picks are in-sample on 42 months. Day cap is post-hoc (no replacement trades). Joint = sum of alone runs: stacking rules, same-side lot caps and the real account interaction between books are NOT in these rows.
- Stop-entry (b) is a model of the fill (sensitivity above); it has not been checked against a live order. The reference price = the engine's book mid at the event second.
- Slippage in item 2 is measured against the same engine at 2 lots; it does not include queue effects on stops or latency spikes.


---
# ROUND 2 (30 Nov, ~09:40Z; same basis; ~4,900 more exact rows; scripts code/ex_sleeve/round2.py, ex_build*.py)
Stop-entry = rows (c) = reference-anchored stop + resting stop-entry 1 pt beyond the event-second mid. Fill model: first print through the trigger + slip pt adverse, no latency; "wait" = cancel after N s.

## R1. NY09 stop-entry sensitivity: ALL net (E / L) and weekly DD, wait 60 s unless stated (market-order base for comparison: swing300 $74.5k / DD -7.3k; fixed 150 $62.2k / -9.8k; 4/150 Z10 $35.0k / -9.2k)
| fill slip (pt) | swing300 | fixed 150 | 4/150 (Z10) | 4/150 + 3-min ATR x4.5 |
|---|---|---|---|---|
| 0 | 83,208 (47.6k / 35.6k) DD -8.8k | 78,983 (45.3k / 33.6k) -5.7k | 62,729 (36.1k / 26.6k) -5.8k | 62,839 -4.9k |
| 0.5 | 77,185 (45.0k / 32.1k) -8.9k | 73,000 (42.8k / 30.2k) -6.2k | 55,276 (28.6k / 26.6k) -6.3k | 55,326 -5.4k |
| 1.0 | 69,844 (38.3k / 31.5k) -9.0k | 64,604 (35.0k / 29.6k) -9.2k | 49,541 (29.1k / 20.4k) -6.5k | 46,111 -8.4k (L stop) |
| 1.5 | 62,809 (35.9k / 26.9k) -9.0k | 56,284 (32.7k / 23.6k) -9.2k | 41,838 (21.6k / 20.2k) -7.9k | 34,718 -8.6k |
| 2.0 | 56,886 (33.8k / 23.1k) -9.2k | 47,991 (30.6k / 17.4k) -9.3k | 31,623 (11.4k / 20.2k) -8.2k | 24,473 -10.3k |
Wait window (slip 0.5): swing 30 s $77.2k / 60 s $77.2k / 90 s $78.1k; fixed $73.0k / 73.0k / 73.9k; Z10 $53.2k / 55.3k / 55.9k; longer waits add $0.9-2.7k and 90 s lowers the fixed DD to -6.0k. At slip 0 the 30 / 60 / 90 s nets are $83.0k / 83.2k / 84.2k (swing). Trades 567-604 (AUD fix: 575 was the minimum of the slip 0-1.5 rows only): the window changes which signals fill, not much else.
Break-even against the plain market order (ALL net, wait 60): swing300 about 0.7 pt of slip, fixed 150 about 1.2 pt, 4/150 about 1.9 pt. Worst week barely moves with slip (swing -5.8k to -5.9k, fixed -5.7k to -5.8k); weekly DD for fixed 150 is -5.7k at 0 pt, -6.2k at 0.5, then about -9.2k from 1.0 pt (a later-half stop appears). **Reading for the live fill: if the stop trigger fills within 0.5 pt of the printed trigger price, the stop-entry nets $73-77k and beats the market order; at 1.0 pt both stops give about -9k DD and $65-70k, and the stop-entry stops paying against a plain market order from about 1.2 pt (fixed) / 0.7 pt (swing).** (Round 4 revises which stop to default to.) The 4/150 books are less robust (they lose the edge by 1.9 pt) but at 0-0.5 pt they have the lowest worst week (-5.8k, ATR variant -4.5k) and zero DD in the later half.

## R2. Item-5 cuts under the live variant (c) on NY09 swing300 (base (c) $77,185 / DD -8,883 / worst week -5,827 / worst day -6,302; E $45.0k, L $32.1k)
| rule | A | worst week / worst day | E / L | Stop exits |
|---|---|---|---|---|
| cut 15 min / 75 pt | +73,940 / -8,883 | -5,827 / -6,302 | 41.8k / 32.1k | 8 |
| cut 15 / 100 | identical to base | | | 8 |
| cut 15 / 50 | +67,597 / -8,193 | -4,309 / -3,982 | 39.7k / 27.9k (L worst week -3,837 vs -2,960) | 6 |
| cut 10 / 75 | +69,185 / -12,183 | -9,127 / -6,302 | 37.0k / 32.1k | 8 |
| time-step 15 / 10% | +72,725 / -7,543 | -7,022 / -8,447 | 44.9k / 27.8k | 13 |
Verdict: still nothing worth adding. The only rule that lowers the worst week (15 / 50: -4.3k vs -5.8k, worst day -4.0k vs -6.3k) costs $9.6k net (-12%), loses $4.2k in the LATER half and makes the later worst week worse; the 10 min cut re-opens a -$9.1k week. (Identity: a 9,999-pt cut reproduces the (c) trades; module code/ex_sleeve/dx_algo_irx.py.)

## R3. F006 later-half stop exits (18 Stop exits in 197 later trades; alone, 2 lots unless stated; A net / DD / worst week / worst day | E net | L net)
| variant | A | E | L |
|---|---|---|---|
| base 25/120 | +87,382 / -13,482 / -10,327 / -13,319 | +59,271 (ww -7.2k) | +28,110 (ww -10.3k, 18 st) |
| base + day cap | +91,027 / -14,376 / -8,137 / -4,807 | +59,271 | +31,755 (15 st) |
| base, 1 lot (half size) | +44,168 / -6,741 / -5,188 / -6,685 | +30,036 | +14,133 |
| base 1 lot + cap | +45,562 / -6,672 / -4,001 / -4,294 | +30,036 | +15,526 |
| 3-min ATR x4 | +74,177 / -15,935 / -9,521 / -8,252 | +47,715 | +26,463 (47 st) |
| 3-min ATR x5 | +98,049 / -10,498 / -9,027 / -12,019 | +53,723 (ww -5.7k) | +44,325 (28 st) |
| ATR x5 + cap | +106,249 / -9,965 / -5,687 / -4,622 | +57,146 (ww -4.9k) | +49,104 (25 st) |
| ATR x5, 1 lot + cap | +51,696 / -5,219 / -2,834 / -3,689 | +27,119 | +24,576 |
| ATR x4, 1 lot | +37,506 / -7,928 / -4,746 / -4,121 | +24,160 | +13,346 |
| ATR x5 + cut 30 min / 50 pt | +97,953 / -9,898 / -7,327 / -10,319 | +41,067 (ww -4.7k) | +56,886 (ww -7.3k, 15 st) |
| ATR x5 + cut 15/50 | +93,025 / -9,725 / -9,027 | +48,636 | +44,389 |
| ATR x5 + cut 30/25 | +81,521 / -9,925 / -6,606 / -6,712 | +31,791 | +49,730 |
| ATR x4.5 + cut 30/50 | +93,102 / -11,628 / -6,606 / -6,352 | +40,010 | +53,092 |
| ATR x5 / x4 + time-step 15/10 | +63,762 / -13,055 ; +55,266 / -15,404 | | |
| structure 5-min N5 buf 0.5 | +86,804 / -11,182 / -9,137 / -12,130 | +51,253 | +35,551 (31 st) |
| structure N8 buf 0.5 | +112,618 / -9,587 / -9,137 / -12,130 | +55,038 | +57,580 |
| structure N5 + cut 30/50 | +90,657 / -9,137 / -9,137 / -12,130 | +45,808 | +44,849 |
| cut 30/50 only (fixed stop) | +99,014 / -9,763 / -8,472 / -11,464 | +53,679 | +45,335 |
| cut 30/25 only | +85,192 / -11,309 / -6,974 / -7,372 | +37,615 | +47,577 (6 st) |
| time-step 15/10 or 15/25 only | +53,486 / -32,139 ; +26,407 / -33,150 | | |
**Joint with the item-1 sleeve (F006 swapped; with day cap; A net / DD / worst week / worst day; E ww / L ww):** base +327,450 / -9,666 / -7,581 / -8,529 (-6.2k / -7.6k); base 1 lot +282,439 / -6,745 / -4,530 / -6,123 (-4.5k / -4.3k); ATR x5 +342,672 / -5,838 / -5,811 / -8,344 (-5.8k / -3.7k); ATR x5 1 lot +289,903 / -6,658 / -4,930 / -6,033 (-4.9k / -3.7k); ATR x5 + cut 30/50 +334,161 / -9,013 / -5,811 / -7,874; cut 30/50 only +335,110 / -8,533 / -6,161 / -7,874. (This is the six-book SLEEVE view; Round 3 shows it does not carry into the all-day regular joint.)

## R4. F005 plateau test (bare 12/150, ALL net / DD): vol_N x Supertrend multiplier (ATR 10)
| N | x3.0 | x3.5 | x4.0 (F005) | x4.5 | x5.0 |
|---|---|---|---|---|---|
| 900 | +23.9k / -45.3k | +26.2k / -44.2k | +16.5k / -48.2k | +36.1k / -31.7k | +13.1k / -20.1k |
| 1000 | +11.7k / -38.9k | -18.7k / -54.9k | +9.5k / -35.0k | +15.3k / -35.6k | -34.1k / -72.6k |
| 1050 | +26.4k / -24.6k | +33.7k / -20.8k | +53.1k / -23.4k | +34.9k / -28.0k | +7.6k / -22.2k |
| 1100 | +91.0k / -14.8k (L +64.9k) | +60.9k / -18.3k | +81.3k / -23.2k (L +24.7k) | -10.4k / -46.2k | +38.0k / -12.3k |
| 1150 | +51.8k / -22.9k | +34.7k / -24.7k | +7.9k / -49.6k | -3.7k / -40.2k | -3.6k / -17.6k |
| 1200 | +12.6k / -50.6k | +30.5k / -26.4k | +49.7k / -24.5k | -13.1k / -42.7k | +11.0k / -29.0k |
| 1300 | +5.1k / -41.8k | +5.9k / -38.1k | +13.5k / -26.6k | +30.0k / -14.9k | +50.5k / -15.1k |
**No bar-size-robust F005 exists in this grid:** only N = 1100 is positive for 4 of 5 multipliers and only with weekly DD -12k to -23k and a later half that swings from -27k to +65k; every other N has a neighbour with a negative or near-zero net. Treat F005 as a one-cell result (LEAD: do not build F005 on this evidence).

## R5. AS02 / NP01 lots 2 / 3 / 4 and hypothetical stop-entry (A net / DD / worst week / worst day; E, L)
| book | lots | A | net per lot | E / L |
|---|---|---|---|---|
| AS02 | 2 | +38,745 / -5,542 / -5,254 / -5,730 | 19,372 | +23.0k / +15.7k |
| AS02 | 3 | +44,143 / -8,374 / -7,884 / -8,607 | 14,714 | +30.7k / +13.5k |
| AS02 | 4 | +57,590 / -11,200 / -10,519 / -11,474 | 14,398 | +39.9k / +17.6k |
| NP01 | 2 | +31,576 / -2,827 / -2,827 / -2,827 | 15,788 | +23.0k / +8.6k |
| NP01 | 3 | +47,450 / -4,244 / -4,244 / -4,244 | 15,817 | +34.5k / +12.9k |
| NP01 | 4 | +63,258 / -5,660 / -5,660 / -5,660 | 15,815 | +46.0k / +17.2k |
AS02 loses 24% of its per-lot net already at 3 lots (and the LATER half is lower at 3 lots, $13.5k, than at 2, $15.7k); NP01 scales cleanly to 4 (and to 6). **HYPOTHETICAL stop-entry (not the live build; same fill model, 1 pt, 60 s, slip 0.5): AS02 +$0.8k (market $38.7k; 107 of 432 trades never fill) and NP01 +$7.0k (market $31.6k): the stop-entry destroys both; Y03 +$69.2k / DD -9.0k (market $55.0k / -8.1k; seref +$70.1k / -8.0k, 458 trades): a possible gain, not drawdown-better, label HYPOTHETICAL and untested against a live fill.**

---
# ROUND 3 (30 Nov, ~10:25Z; exact engine, causal, REAL 2-lot rows, in-sample; E = 2023-04..2025-09, L = 2025-10..2026-10; scripts code/ex_sleeve/r3joint.py, r3b.py)

## R3-1. F006 ATR as REAL 2-lot rows in the ALL-DAY regular joint, and the reconciliation with EX_JOINT
Method: EX_JOINT's own basis and code (p484 = gross - $4.84 x lots, ET exit day + 7 h, Mon-Sun weeks, regular set TL3_DX_NY_V40C_C + AS_R6_BUILD_ONE + NP_V40C_C + LO_R6_...: $4,745,617 / max DD -$112,255 / worst week -$72,317 / weekly DD -$94,227), plus the six sleeve legs (NY09 swing300 market, NY06-D, AS02, NP01, Y03 k1.0 as coded; F006 swapped). Cell = income / max DD / worst week / weekly DD, window ALL.
| F006 leg (2 lots unless stated) | no cap | with day cap (post-hoc, $2,400 F006 / $3,000 others) |
|---|---|---|
| as coded | $5,051,824 / -111,345 / -66,055 / -89,465 (E -66,055 / L -64,478) | $5,053,727 / -111,345 / -66,055 / -89,465 |
| ATR x4 | $5,038,327 / -116,235 / -67,453 / -94,355 | $5,039,864 / -116,235 / -67,453 / -94,355 |
| ATR x4.5 | $5,050,013 / -117,110 / -67,763 / -95,230 | $5,052,706 / -117,110 / -67,763 / -95,230 |
| **ATR x5** | $5,062,374 / -114,430 / -67,998 / -92,550 (L -67,998) | **$5,068,818 / -111,340 / -67,998 / -89,460** |
| ATR x5 + cut 30 / 50 | $5,062,183 / -113,520 / -67,998 / -91,640 | $5,060,226 / -113,520 / -67,998 / -91,640 |
| ATR x5, 1-lot run x2 (EX_JOINT's method) | $5,063,094 / -114,450 / -68,003 / -92,575 | $5,069,528 / -111,340 / -68,003 / -89,465 |
| ATR x5, 1 lot (half size) | $5,015,572 / -113,131 / -68,724 / -92,246 | $5,017,863 / -111,576 / -68,724 / -90,691 |
| no F006 at all | $4,968,051 / -111,812 / -69,445 / -91,917 | |
| regular set alone | $4,745,617 / -112,255 / -72,317 / -94,227 | |
**Which view is right: both measure what they say, and the all-day regular joint is the decision metric.** (i) The x2 scaling of the 1-lot rows is NOT the cause: the real 2-lot x5 row gives -$114,430 max DD against EX_JOINT's -$114,450 (worst week -$67,998 vs -$68,003). (ii) My earlier statement (x5 + cap improves the sleeve joint) is a statement about the six-book sleeve ALONE, whose worst week sits in the later half where F006's fixed-120 stops cluster. Inside the all-day regular joint the sleeve's weeks are small against the regular set's own -$72.3k week (19-25 Jan 2026) and the Jun 2023 week; there F006 as coded makes the best worst week (-$66,055) and the ATR variants give back $1.4-2.0k of it and $3-6k of max DD. (iii) The day cap closes the DD gap for x5 only: x5 + cap max DD -$111,340, weekly DD -$89,460, income +$15.1k, but worst week stays $1.9k worse. **Conclusion: for the live regular set the ATR variants are not an improvement; the sleeve-alone gain of x5 does not carry into the all-day joint (Round 5 then finds the plain 150 stop does).**

## R3-2. F006 ATR plateau (alone, 2 lots; with the post-hoc day cap) and the all-day joint
| 3-min ATR k | alone A | alone with cap A | joint ALL (no cap / cap): income, max DD, worst week |
|---|---|---|---|
| as coded (fixed 120) | +87,382 / -13,482 / -10,327 \| E 59.3k \| L 28.1k | +91,027 / -14,376 / -8,137 | $5,051.8k / -111.3k / -66.1k (cap $5,053.7k, same) |
| 3.0 | +78,480 / -12,180 / -7,056 \| 38.9k \| 39.5k | +71,944 / -11,528 / -7,787 | |
| 4.0 | +74,177 / -15,935 / -9,521 \| 47.7k \| 26.5k | +77,435 / -14,903 / -10,252 | $5,038.3k / -116.2k / -67.5k |
| 4.5 | +85,783 / -16,218 / -11,196 \| 53.4k \| 32.4k | +90,218 / -16,948 / -11,927 | $5,050.0k / -117.1k / -67.8k |
| 4.75 | +91,757 / -16,668 / -11,471 \| 53.3k \| 38.4k | +95,556 / -17,398 / -12,202 | $5,056.0k / -117.5k / -67.9k |
| **5.0** | +98,049 / -10,498 / -9,027 \| 53.7k \| 44.3k | +106,249 / -9,965 / -5,687 | $5,062.4k / -114.4k / -68.0k (cap $5,068.8k / -111.3k / -68.0k) |
| 5.25 | +96,333 / -10,163 / -9,727 \| 53.5k \| 42.8k | +106,534 / -10,775 / -6,037 | $5,060.7k / -114.6k / -68.2k (cap $5,069.1k / -111.3k / -68.2k) |
| 5.5 | +95,466 / -10,838 / -10,377 \| 57.6k \| 37.9k | +105,499 / -11,840 / -6,542 | $5,059.8k / -115.0k / -68.2k (cap $5,068.1k / -111.5k / -68.2k) |
| 6.0 | +97,033 / -13,819 / -11,662 \| 59.7k \| 37.4k | +104,869 / -13,895 / -7,482 | $5,061.4k / -111.8k / -66.1k (cap $5,067.5k / -111.8k / -66.1k) |
| 7.0 | +132,202 / -10,338 / -10,052 \| 66.8k \| 65.4k | +133,218 / -6,978 / -6,254 | $5,096.6k / -112.3k / -66.1k (cap $5,095.8k) |
Reading: x5 is not a lone pick on net (x4.75-x6 all $92-98k) and x5 / x5.25 / x5.5 form a plateau on alone-DD with the cap, but in the all-day joint the plateau is worse than as coded on worst week (-$68.0k to -$68.2k) and max DD; x6 and x7 keep the as-coded worst week. The monotone family is explained in R4-2 (it is a wider-stop effect).

## R3-3. NY09 fixed 150: stop-entry vs market under slip, with a hybrid (stop-entry only when the last-second move in the signal direction is <= X pt, else market)
| rule | slip 0.5 A / E / L, DD | slip 1.0 A, DD | slip 1.5 A, DD |
|---|---|---|---|
| market (no stop-entry) | +62,206 / 36.6k / 25.6k, -9,844 | same | same |
| pure stop-entry | +73,000 / 42.8k / 30.2k, -6,236 | +64,604, -9,193 | +56,284, -9,233 |
| hybrid X = 0.25 | +58,547 / 27.4k / 31.2k, -9,904 | +56,997, -9,924 | +50,377, -9,944 |
| hybrid X = 0.50 | +59,657 / 28.5k / 31.2k, -9,949 | +57,849, -9,989 | +51,209, -10,029 |
| hybrid X = 1.00 | +59,068 / 28.1k / 30.9k, -10,430 | +57,233, -10,470 | +47,888, -10,510 |
| hybrid X = 2.00 | +63,092 / 32.4k / 30.7k, -11,000 | +61,137, -11,080 | +51,672, -11,160 |
Swing300 (market $74,467, DD -7,296): pure stop-entry slip 0.5 $77,185 / -8,883, slip 1.0 $69,844 / -8,963; hybrid X 0.5 / 1.0 at slip 0.5 $71,002 / -8,182 and $70,414 / -8,177. **Verdict: the hybrid is worse than both pure arms** (it sends the signals that run to market and keeps the earlier-half loss); no hybrid recommended.

## R3-4. Y03 k1.2 N750 (the build row proposal) vs k1.0 N750 (the sleeve)
Alone (2 lots, 10 / 120): k1.0 +$54,989 / DD -8,149 / worst week -5,350 (E +42.2k; L +12.8k, 8 Stop exits) on 585 trades. **k1.2 +$39,789 / DD -11,928 / worst week -6,277 (E +23.5k; L +16.3k, 2 Stop exits) on 278 trades.** With the day cap: +$53.8k / -8.1k vs +$39.4k / -11.9k. k1.2 N800 +$33.6k / -5.4k / -4.7k (L +13.6k); N850 +$31.8k / -5.7k / -3.2k (L +18.9k); N700 +$3.1k / -20.5k.
All-day regular joint (F006 as coded; Y03 swapped; income / max DD / worst week / weekly DD): k1.0 $5,051,824 / -111,345 / -66,055 / -89,465 (L worst week -64,478); **k1.2 N750 $5,038,871 / -111,991 / -66,841 / -97,961 (L worst week -63,199)**; with the cap $5,053,727 vs $5,041,544. So k1.2 costs $13k income and $0.8k of worst week (all months), $8.5k of weekly DD, and only the LATER worst week is better (+$1.3k). **The sleeve row stays k1.0 N750.**


---
# ROUND 4 (30 Nov, ~11:40Z; exact engine, causal, real rows, in-sample; all-day joint = EX_JOINT basis p484, five windows: ALL / EARLIER 2023-04..2025-09 / LATER 2025-10..2026-10 / L6M 2026-05..10 / L3M 2026-08..10; cell = income / max DD / worst week / weekly DD for ALL, then income / max DD / worst week for the other four; regular set alone: ALL $4,745,617 / -112,255 / -72,317 / -94,227; E $2,537,848 / -101,504 / -70,806; L $2,207,769 / -112,255 / -72,317; L6M $1,693,159 / -53,696 / -27,660; L3M $606,549 / -53,696 / -6,602)

## R4-1 and R4-6. Y03 bar size in the all-day regular joint (regular + NY09 swing300 + NY06-D + AS02 + NP01 + F006 as coded + this Y03; day cap not applied here)
| Y03 row | ALL | EARLIER | LATER | L6M | L3M |
|---|---|---|---|---|---|
| **k1.0 N750 (sleeve)** | 5,051,824 / -111,345 / -66,055 / -89,465 | 2,745,741 / -98,547 / -66,055 | 2,306,082 / -111,345 / -64,478 | 1,740,528 / -53,657 / -25,311 | 617,543 / -53,657 / -5,114 |
| k1.2 N750 | 5,038,871 / -111,991 / -66,841 / -97,961 | 2,728,416 / -98,937 / -66,841 | 2,310,454 / -111,991 / -63,199 | 1,741,226 / -53,657 / -25,306 | 623,615 / -53,657 / -5,114 |
| k1.2 N800 | 5,032,915 / -112,116 / -66,841 / -91,402 | 2,725,072 / -100,462 / -66,841 | 2,307,842 / -112,116 / -65,199 | 1,733,755 / -53,657 / -24,931 | 619,134 / -53,657 / -5,509 |
| k1.2 N850 | 5,031,062 / -112,126 / -66,841 / -93,326 | 2,717,936 / -99,257 / -66,841 | 2,313,125 / -112,126 / -62,428 | 1,736,693 / -53,657 / -25,311 | 614,079 / -53,657 / -5,509 |
**(6) Does k1.2 still raise the all-day worst week? Yes, by $0.8k at N750, N800 and N850 alike (-$66,841 vs -$66,055; the regular set alone is -$72,317, so every Y03 row still improves the regular set by $5.5k); the LATER worst week is better (-$63.2k / -$65.2k / -$62.4k vs -$64.5k), income is $13-20k lower, weekly DD is $2k (N800) to $8.5k (N750) worse.** N800 has the best k1.2 weekly DD (-$91.4k). Alone: k1.2 N750 $39.8k / DD -11.9k (278 trades), N800 $33.6k / -5.4k (244), N850 $31.8k / -5.7k (250).
**k1.0 with the threshold mis-set (alone / joint ALL worst week / joint ALL weekly DD; the rows are rebuilt volume bars at N x s_vol):**
| N (error) | alone ALL net / DD / ww | alone E / L | joint ALL income / max DD / worst week / weekly DD | joint L3M ww |
|---|---|---|---|---|
| 727 (-3%) | +25,191 / -23,405 / -11,942 | +10.9k / +14.3k | 5,021,938 / -112,121 / -67,236 / -91,016 | -9,928 |
| 735 (-2%) | +28,250 / -23,186 / -6,706 | +30.3k / -2.0k | 5,025,041 / -110,955 / -67,036 / -94,250 | -10,314 |
| 742 (-1%) | +6,184 / -25,858 / -9,645 | +20.5k / -14.3k | 5,003,033 / -111,846 / -66,060 / -90,351 | -10,319 |
| **750 (0)** | **+54,989 / -8,149 / -5,350** | +42.2k / +12.8k | 5,051,824 / -111,345 / -66,055 / -89,465 | -5,114 |
| 758 (+1%) | +6,312 / -13,775 / -5,987 | +7.5k / -1.2k | 5,003,249 / -111,470 / -66,097 / -97,200 | -5,509 |
| 765 (+2%) | +40,998 / -19,190 / -10,112 | +31.2k / +9.8k | 5,038,016 / -111,896 / -66,055 / -97,490 | -5,509 |
| 772 (+3%) | +35,913 / -16,430 / -9,554 | +15.9k / +20.1k | 5,032,543 / -113,153 / -66,551 / -100,410 | -5,509 |
(also, rows built by EX_JOINT / EX_Y03: N700 $5,004,818 / -111,705 / -66,630 / -90,210; N800 $4,984,262 / -112,645 / -66,655 / -97,590; N850 $5,004,385 / -111,585 / -66,325 / -94,490; N650 $5,010,192 / -111,741 / -66,060 / -96,810; N900 $4,976,086 / -114,757 / -66,336 / -102,015.)
**Reading: Y03 k1.0 is a single-cell result: a 1% error in the threshold turns $55.0k into $6k (alone), 2-3% error $36-41k with DD -$16k to -$19k. In the all-day joint the WORST WEEK does not move (-$66.1k to -$67.2k at any error up to 3%, still $5-6k better than the regular set alone), but income falls $13-49k, the weekly DD worsens by $1-11k, and the L3M worst week reaches -$10k (-3% to -1%) from -$5.1k.** Y03 needs the exact bar size; if the live threshold cannot be held to about 1% the book is worth about $0 alone and costs joint income; the joint worst-week argument for Y03 is unaffected by the error.

## R4-2. F006 ATR x6 / x7 plateau (5.5-10) and why it is monotone
| 3-min ATR k | median stop (pt) / share below 120 | alone A net / DD / ww | E | L | Stop exits |
|---|---|---|---|---|---|
| 5.5 | | +95,466 / -10,838 / -10,377 | 57.6k | 37.9k | 83 |
| 6 | 62 / 80% | +97,033 / -13,819 / -11,662 | 59.7k | 37.4k | 73 |
| 6.5 | | +132,274 / -13,038 / -12,992 | 70.6k | 61.6k | 58 |
| 7 | 72 / 74% | +132,202 / -10,338 / -10,052 | 66.8k | 65.4k | 55 |
| 7.5 | | +128,724 / -11,838 / -10,977 | 63.2k | 65.6k | 47 |
| 8 | | +127,559 / -12,908 / -11,702 | 58.4k | 69.1k | 40 |
| 9 | | +115,444 / -18,223 / -14,514 | 55.0k | 60.5k | 35 |
| 10 | | +108,516 / -23,358 / -16,199 | 53.2k | 55.3k | 28 |
| **fixed stop with the same events and target 25** | | | | | |
| 120 (as coded) | | +87,382 / -13,482 / -10,327 | 59.3k | 28.1k | 23 |
| 150 | | +123,921 / -15,716 / -13,872 | 64.3k | 59.6k | 11 |
| 200 | | +107,463 / -25,168 / -15,299 | 59.3k | 48.1k | 9 |
| 250 | | +116,098 / -20,551 / -9,247 | 55.3k | 60.8k | 5 |
| 300 | | +135,937 / -16,348 / -7,490 | 55.3k | 80.7k | 0 |
**Why it is monotone: it is NOT "no ATR stop with 120 behind it" (the event stop is the ATR distance itself, clipped 15-600 pt; at x7 the median is 72 pt, 74% of the stops are tighter than 120 and 26% wider, up to 593). The gain is the same one a plain WIDER fixed stop gives: fixed 150 $123.9k, fixed 300 $135.9k with zero stop exits (later half +$80.7k). The 120-pt stop is simply too tight for the 25-pt-target lbrk entries, and the ATR family only re-discovers that on the days when volatility is high; x7 / x6.5 ($132k) matches fixed 150-300 ($116-136k).** All-day regular joint (income / max DD / worst week / weekly DD, ALL): fixed 150 $5,088,407 / -111,345 / -66,055 / -89,465; fixed 200 $5,071,957 / same; fixed 300 $5,100,460 / same; x6.5 $5,096,723 / -112,085 / -66,055 / -90,205; x7.5 $5,093,145 / -111,345 / -66,055 / -89,465; x8 $5,092,008 / same; x9 $5,079,908 / same; x10 $5,072,987 / same. Every wide-stop F006 row keeps the as-coded joint max DD and worst week and adds $20-49k of income (+$36.6k at fixed 150, +$48.6k at 300); the cost is in the last 6 months: L6M max DD -$54.97k (150), -$57.1k (200), -$59.0k (300) vs -$53.66k as coded (x6.5-x8 are -$51.9k to -$52.5k, better). **LEAD for the relay: F006 25/150 (a bracket neighbour, one number) is the simplest version of the x7 gain: +$36.5k alone, +$36.6k all-day joint, same joint worst week and max DD, L6M DD $1.3k deeper; it is in-sample on one stop grid.**

## R4-3 and (directive item 3). NY09 as the build enters it (stop-entry 1 pt, 60 s): fixed 150 vs swing cap 300, with the relay's day cap
Alone (ALL net / DD / worst week; E / L net): swing300 SE slip 0.5 +77,185 / -8,883 / -5,827 (45.0k / 32.1k); fixed150 SE 0.5 +72,762 / -6,236 / -5,962 (42.6k / 30.2k); swing300 SE 1.0 +69,607 / -8,963 / -5,847 (38.1k / 31.5k); fixed150 SE 1.0 +64,129 / -9,668 / -5,982 (34.6k / 29.6k); market: swing +73,754 / -7,533 / -4,277, fixed +61,731 / -9,844 / -6,272.
**Six-book sleeve joint with the cap (others as coded; ALL net / DD / worst week / worst day; E ww / L ww):** swing300 market +327,450 / -9,666 / -7,581 / -8,529; **swing300 SE 0.5 +330,881 / -9,416 / -7,651 / -8,529 (E -6,399 / L -7,651)**; swing300 SE 1.0 +323,303 / -9,436 / -7,671; fixed150 market +315,427 / -13,871 / -9,541; fixed150 SE 0.5 +326,458 / -11,376 / -9,611; fixed150 SE 1.0 +317,825 / -11,396 / -9,631.
**All-day regular joint (with day cap; ALL / E / L / L6M / L3M identical on DD and worst week across the NY09 choices):** swing300 market $5,053,727 / -111,345 / -66,055 / -89,465; fixed150 market $5,041,726 / same; swing300 SE 0.5 $5,057,502 / -111,345 / -66,045 / -89,470 (E $2,745,598 / -98,767 / -66,045; L $2,311,904 / -111,345 / -64,713; L6M $1,745,318 / -53,657 / -25,316; L3M $617,606 / -53,657 / -5,119); fixed150 SE 0.5 $5,053,087 / same worst week and DD; swing300 SE 1.0 $5,049,946; fixed150 SE 1.0 $5,044,476 (L6M ww -25,906); fixed150 SE 1.5 $5,036,184.
**One line: default to the swing cap-300 stop with the stop-entry: in the sleeve joint (cap) it has the lower drawdown and worst week at both slips (-$9.4k / -$7.65k vs fixed -$11.4k / -$9.6k) and the higher net ($330.9k vs $326.5k at 0.5 pt; $323.3k vs $317.8k at 1.0 pt); in the all-day regular joint the two are identical on max DD and worst week (the choice is $4-8k of income there); the earlier "fixed 150 is drawdown-first" holds only for NY09 alone (DD -$6.2k vs -$8.9k at 0.5 pt). This revises my round-2 / round-3 remark.**

## R4-5. Mixed lots (AS02 and Y03 at 2 lots; swing300 stop = market entry as coded; day cap scaled with lots; ALL / E / L / L6M / L3M = income / max DD / worst week)
| lots (NY09, NY06-D, F006, AS02, NP01, Y03) | ALL (income / max DD / worst week / weekly DD) | EARLIER | LATER | L6M | L3M |
|---|---|---|---|---|---|
| 2, 2, 2, 2, 2, 2 (as coded, with cap) | 5,053,727 / -111,345 / -66,055 / -89,465 | 2,745,511 / -98,547 / -66,055 | 2,308,216 / -111,345 / -64,478 | 1,744,234 / -53,657 / -25,311 | 616,547 / -53,657 / -5,114 |
| **B: 4, 4, 4, 2, 4, 2** | **5,268,627 / -110,293 / -67,256 / -86,197** | 2,886,426 / -96,504 / -67,256 | 2,382,202 / -110,293 / -56,352 | 1,779,581 / -54,053 / -23,405 | 624,616 / -54,053 / -3,222 |
| B with F006 at 2 | 5,187,449 / -110,749 / -67,256 / -88,644 | 2,834,971 / -96,910 / -67,256 | 2,352,479 / -110,749 / -61,288 | 1,770,098 / -52,410 / -24,405 | 630,296 / -52,410 / -4,202 |
| C: 6, 6, 6, 2, 4, 2 | 5,445,878 / -117,806 / -68,806 / -91,529 | 3,005,991 / -94,775 / -68,806 | 2,439,887 / -117,806 / -50,897 | 1,809,595 / -55,171 / -21,708 | 629,860 / -55,171 / -1,260 |
| C2: 6, 6, 4, 2, 4, 2 | 5,373,360 / -109,682 / -68,806 / -85,366 | 2,954,272 / -95,146 / -68,806 | 2,419,089 / -109,682 / -54,264 | 1,800,282 / -53,518 / -22,694 | 635,506 / -53,518 / -2,265 |
| all 4 lots (Y03 2) | 5,284,339 / -112,433 / -69,246 / -91,936 | 2,901,488 / -96,028 / -69,246 | 2,382,851 / -112,433 / -55,420 | 1,782,631 / -53,583 / -23,773 | 624,952 / -53,583 / -4,076 |
Sleeve alone with cap: as coded +$327.5k / -9.7k / -7.6k; B +$554.3k / -17.5k / -16.4k; C +$742.2k / -28.4k / -26.1k; C2 +$666.1k / -21.2k / -18.8k.
**Reading: the all-day worst week is set by the regular set's own weeks and rises only $1.2k (B) to $2.8k (C) while income rises $215k (B) to $392k (C); max DD is $1.1k better at B and $1.7k better at C2, but C is $6.5k worse (-$117.8k: F006 at 6 lots). Best on drawdown-first among these: C2 (6 lots on NY09 and NY06-D, F006 at 4, NP01 at 4, AS02 2): max DD -$109,682, weekly DD -$85.4k, income +$320k over as coded; the price is a $2.8k deeper worst week (-$68.8k, still $3.5k better than the regular alone) and a sleeve that is alone -$21k DD. B is the conservative choice (-$67.3k).** AS02 stays at 2 lots (book-walk cost, item 2). All numbers are additive legs (no shared day cap / depth consumption between the sleeve and the regular set).



---
# ROUND 5 (30 Nov, ~13:00Z; exact engine, causal, real 2-lot rows, in-sample; windows ALL / EARLIER / LATER / L6M / L3M; scripts code/ex_sleeve/r5.py, ex_build_f006.py, ex_f006_rows.py, ex_f006_events.py)

## R5-1 / directive 1022Z item 4. F006 as a book: stop width (target 25), target neighbours, bar-size robustness, audit
**Plateau or monotone? Neither: a knee at 150 and a wide plateau above 120.** Alone, 2 lots (ALL net / DD / worst week | E net | L net | Stop exits | worst single trade):
| stop | alone | E / L | Stop exits | worst trade | with day cap: net / DD / worst week | L6M / L3M net (cap) |
|---|---|---|---|---|---|---|
| 120 (as coded) | +87,382 / -13,482 / -10,327 | 59.3k / 28.1k | 23 | -4,822 | +91,027 / -14,376 / -8,137 | +10.4k / -5.3k |
| **150** | +123,921 / -15,716 / -13,872 | 64.3k / 59.6k | 11 | -6,037 | **+131,820 / -10,848 / -7,219** | +23.7k / +6.6k |
| 200 | +107,463 / -25,168 / -15,299 | 59.3k / 48.1k | 9 | -8,022 | +114,755 / -17,043 / -7,219 | +11.6k / +0.4k |
| 250 | +116,098 / -20,551 / -9,247 | 55.3k / 60.8k | 5 | -10,027 | | +17.3k / +1.2k |
| 300 | +135,937 / -16,348 / -7,490 | 55.3k / 80.7k | 0 | -10,827 | | +36.9k / +1.1k |
Net is not monotone (120 $87k, 150 $124k, 200 $107k, 250 $116k, 300 $136k) but every stop of 150-300 is $20-49k above 120, and EARLIER is nearly flat across them ($55-64k): **the gain is in the later half (L $48-81k vs $28k) and in 2025-2026 (per-year with cap: 2025 120: $7.9k, 150: $26.3k, 300: $18.6k; 2026 $37.2k / $60.8k / $73.9k; 2023 $6.8k and 2024 $37-39k the same).** The drawdown alone gets worse with width (DD -$10.8k at 150 with cap, -$17.0k at 200, -$20.3k at 250, -$16.3k at 300) and the worst single trade grows with the stop (-$4.8k, -$6.0k, -$8.0k, -$10.0k, -$10.8k): at 300 there are 0 stop exits, so the stop is effectively removed; the loss moves into the bell exits (UWTime losses $-126.9k at 120 -> $-187.5k at 300). **150 is the drawdown-first knee: it is the only width that improves net AND, with the day cap, the drawdown (-$10.8k vs -$14.4k) and worst week (-$7.2k vs -$8.1k); 250-300 buy more net with the stop effectively gone and a worst single trade of $10k.**
All-day regular joint (income / max DD / worst week / weekly DD; with the day cap shown, no-cap rows differ by < $6k):
| F006 stop | ALL | EARLIER | LATER | L6M | L3M |
|---|---|---|---|---|---|
| 120 | 5,053,727 / -111,345 / -66,055 / -89,465 | 2,745,511 / -98,547 / -66,055 | 2,308,216 / -111,345 / -64,478 | 1,744,234 / -53,657 / -25,311 | 616,547 / -53,657 / -5,114 |
| **150** | **5,094,498 / -111,345 / -66,055 / -89,465** | 2,750,536 / -98,547 / -66,055 | 2,343,962 / -111,345 / -64,478 | 1,757,509 / -54,967 / -25,311 | 628,487 / -54,967 / -5,114 |
| 200 | 5,077,433 / same | 2,745,556 | 2,331,877 | 1,745,424 / -57,057 | 622,292 / -57,057 |
| 250 | 5,079,048 / same | 2,741,546 | 2,337,502 | 1,751,049 / -58,972 | 623,032 / -58,972 |
| 300 | 5,098,608 / same | 2,741,501 | 2,357,107 | 1,770,655 / -59,017 | 622,987 / -59,017 |
Targets and brackets at stop 150 / 200 (alone with cap | sleeve joint with cap | all-day with cap): 20/150 $114.2k / -7.2k / -7.2k | $350.6k / -7.1k / -6.3k | $5,076,761 / -111,945 / -66,455; **25/150 $131.8k / -10.8k / -7.2k | $368.2k / -6.4k / -5.9k | $5,094,498 / -111,345 / -66,055**; 30/150 $145.3k / -14.2k / -7.2k | $381.8k / -6.2k / -5.5k | $5,108,114 / -113,770 / -65,707; 20/200, 30/200 are worse on DD (-$10.8k / -$22.4k alone). The target is a plateau 20-30; 25/150 keeps the all-day max DD and worst week of the as-coded book exactly, 30/150 trades $1.6k of max DD for $0.3k of worst week and $14k more income.
**Bar-size robustness (lbrk_3_P box scale, P x s_rng; re-derived rows 38-42 = -5% to +5% of 40, same trigger code; the P = 40 re-derived events do NOT equal the stored Z05 events: 553 of 662 reproduce with today's profile-line files, a discrepancy I could not resolve and flag to IRX; compare within the P family only):** stop 120 / stop 150 alone ALL net (E / L): P38 $70.2k / $79.8k (E 25.8k / 22.6k); P39 $70.5k / $83.2k; **P40 $86.9k / $112.3k**; P41 $94.2k / $103.5k; P42 $52.9k / $57.9k (DD -$21.3k / -$34.6k). Stop 150 is above stop 120 at all five scales (+$9.6k, +$12.7k, +$25.4k, +$9.3k, +$5.1k); the book stays positive in every cell and loses 30-50% at +-5% of the scale; no collapse, but the weekly DD reaches -$21k to -$35k at P42, and in the all-day joint (cap, stop 150) P38-P42: $5,040k / $5,048k / $5,081k / $5,066k / $5,015k with worst week -$65.5k to -$67.1k and max DD -$109.6k to -$111.9k (P42 L6M worst week -$31.3k): **F006 tolerates about +-3% of the scale (P39-P41) without leaving the as-coded joint drawdown; +5% costs the L6M.**
**Audit kit on 25/150:** (a) date-shift null: the same 662 events shifted by +-7 .. +-42 days (12 draws, same exits, exact engine): net mean -$22.0k, sd $29.9k, best +$17.8k; **0 of 12 reach +$123.9k** and all 12 have weekly DD -$21k to -$102k (real -$15.7k). (b) per-year as above (2023-2024 flat vs 120, 2025-2026 carry the gain: **a later-half effect, not a 42-month one**). (c) tape check (IR2 convention, stored events, order at +1 s, 150 ms, 2 lots, $4.84 per lot): 120 $93.8k (IRX_ENGINE_VS_TAPE), **150 $132.3k, 200 $115.8k, 300 $143.7k** vs engine $87.4k / $123.9k / $107.5k / $135.9k: the tape reproduces the ordering and the size of the widening. (d) matched-bracket random-entry null NOT run (needs an entry generator; the date-shift null is the available control). **Verdict: 25/150 is a real, tape-confirmed improvement over 25/120 that rests on 2025-2026; it is on a plateau for width 150-300 and for target 20-30 and box scale 39-41, but not a family where wider is better without limit.**

## R5-2. Per-book weekly floor on the sleeve books (halt the book until week end once its closed week P&L <= -k R; R = panel stop x 2 lots x $20: $6,000 for 150-stop books, $4,800 for F006 / Y03; day cap on; coordinated with EX_JOINT, which owns the regular books / London)
Sleeve joint with the cap as base (F006 25/120): +$327,450 / DD -$9,666 / worst week -$7,581. Floor k = 1.0 per book: +$324.7k (99.2%) / -$11.7k / -$9.6k (WORSE; E unchanged, L worse: F006 stopped once in a week is halted before it recovers); 1.5 per book: +$325.5k / -$11.7k / -$9.6k; 2.0 and 3.0: no effect (a single full stop is about -1 R). F006-only floor: 0.5 R +$327.3k / -$8.9k / -$6.2k (the only helpful cell, L worst week -$5.7k), 0.75 +$329.5k / -$10.2k, 1.0 -$11.7k / -$9.6k. Non-F006 books: 1.0 R costs $1.6k and changes nothing in DD. With F006 25/150 as base (+$368,243 / -$6,428 / -$5,938): floor 1.0 per book -$0.8k, no DD or worst-week change; 0.5 per book +$353.4k (96.0%) / **-$11.0k (worse)** / same worst week; sleeve-scope 0.5 R x 6,000: +$336.1k (91%) / -$16.6k. **Verdict: no weekly floor on the sleeve books; the one F006 0.5 R cell on the as-coded 120 bracket is a non-monotone single cell (0.75 and 1.0 are worse) and disappears with 150.** (EX_JOINT regular-book floors: not duplicated.)

## R5-3. The sleeve's own worst weeks (sleeve joint, day cap, F006 25/120; Sunday weeks)
1. **13-19 Oct 2025 -$7,581: F006 -$7,179 (two full stops on 13 and 14 Oct, -$4,782 and -$4,397) + NY09 -$2,607 (a bell exit -$4,042 on 17 Oct); the other four +$2.2k.** 2. 21-27 Apr 2025 -$6,161: F006 one stop (-$4,807) + Y03 bell exit (-$3,017). 3. 25-31 Aug 2025 -$5,786: F006 stop -$4,767 on 26 Aug + two bell exits. 4. 5-11 Oct 2026 -$5,698: AS02 stop -$5,967 (9 Oct) + F006 stop -$4,797 (8 Oct). 5. 2-8 Oct 2023 -$4,555: F006 four bell-exit losses in four days (-$7,219, no stops). **F006 is in all five; four of them are full stops of 120 pt.** The day cap does not help (each loss is the book's only trade of its day: worst day -$8.5k with the cap); the weekly floors above do not help; **widening F006 to 150 removes the first four from the top (sleeve worst week -$5.9k, now 5-11 Oct 2026 AS02 -$5.3k + F006 -$3.1k; then 2-8 Oct 2023 F006 -$7.2k bell exits -$4.6k net, 10-16 Feb 2025 NY09 -$3.4k, 9-15 Dec 2024, 9-15 Feb 2026 Y03 -$3.5k)**. With 25/150 + cap the sleeve is +$368.2k / -$6.4k / -$5.9k: income +12%, drawdown and worst week 21-22% better. No sleeve weekly stack stop (0.5 / 1.0 / 1.5 / 2.0 R of $6,000): 1.0-2.0 inert, 0.5 loses 9% income and deepens DD.

## R5-4 / directive item 6. The seven NY09 live-fill questions, each answerable from the live trade log once NY09 trades (stop-entry 1 pt beyond the reference, 60 s)
1. **Fill vs trigger:** over the first 20 NY09 fills, is (fill price - trigger price) x side <= 0.5 pt on average? Decides: model slip 0.5 pt holds; swing300 nets $77.2k, the stop-entry beats the market order up to ~0.7 pt average slip (swing) / ~1.2 pt (fixed).
2. **Fill rate:** what share of NY09 signals fills within 60 s? Model: 587 of 637 (92%); below ~85% the filter is stronger than modelled (the lost signals are mostly fading ones).
3. **Wait window:** of the filled orders, in what time distribution (median / 90th percentile seconds from placement)? Model net moves only $1-3k between 30 / 60 / 90 s; flag if the 90th percentile is > 60 s.
4. **Reference price:** is (live reference price - book mid at the event second) within +-1 tick? The model references the mid; a gap of 1 pt moves the trigger by 1 pt and the net by about $7k per pt of slip.
5. **Stop placement and exits:** for stopped trades, is the stop price = the swing level +- 0.5 x ATR5 set from the live 5-min bars, and is the stop fill within 1-3 pt of the stop price? Model: 8 Stop exits in 42 months, median stop 139 pt, cap 300.
6. **Fees and slip on size:** live commission per round turn vs the engine $2.36 per 2-lot trade, and the average entry slip at 2 lots vs 0.28 pt at 10 lots (NY09 measured 0.08 pt at 4 lots).
7. **Day cap and bell exit:** does the book stop taking entries once its day is down $3,000 (0.5 x 150 pt x 2 lots x $20), and does the 12:00 ET bell exit fill within 1 pt of the print? (Bell-exit trades carry the sleeve's biggest losses: -$4.0k.)
Decision numbers: average fill slip <= 0.5 pt -> keep the stop-entry; 0.5-1.0 pt -> the stop-entry nets $69.8k vs $74.5k for the market order on swing300, switch back to market; fill rate or wait outside the table -> re-run round 2.



---
# ROUND 6 (30 Nov, ~14:00Z; exact engine for brackets, tape for the null; in-sample; scripts code/ex_sleeve/r6_null.py, r6_recent.py)

## R6-1. Matched random-entry null for F006 25/150 (tape, IR2 convention, order +1 s, 150 ms, 2 lots, $4.84 per lot, day cap $2,400 post-hoc)
Each real event keeps its trading date and session (Asia), gets a uniform random second inside the session (from 1 minute after the open to 30 minutes before the bell) and a random side with the real long share; same bracket 25/150, same hold-to-bell, same count; 1,000 draws. **Real events (stored ev_8 events, tape): net $139,877, weekly DD -$11,135, worst week -$8,879. Null: mean -$30,880, sd $34,409, best draw +$67,526, 95th percentile +$22,376; 0 of 1,000 draws reach the real net (the best draw is under half of it); null weekly DD mean -$55.7k.** Same bracket on random entries loses money: the profile-node retest signal, not the bracket, carries the result. (Run for the stop 150 only; the 12 date-shift draws of round 5 agree.)

## R6-2. Is the F006 width gain only 2025-26? Last 6 / 3 months, 2026, and trade drift (with day cap; net / weekly DD / worst week)
| stop | L3M (45 tr) | L6M (105 tr) | 2026 (160 tr) | 2025 | E 2023-04..2025-09 |
|---|---|---|---|---|---|
| 120 | -5,326 / -14,376 / -6,617 | +10,430 / -14,376 / -8,137 | +37,157 / -14,376 / -8,137 | +7,903 / -7,448 / -7,179 | +59,271 / -7,219 / -7,219 |
| **150** | **+6,614 / -10,848 / -4,940** | **+23,712 / -10,848 / -4,940** | **+60,763 / -10,848 / -4,940** | +26,305 / -4,254 / -3,697 | +64,296 / -7,219 / -7,219 |
| 200 | +419 / -17,043 / -6,990 | +11,627 / -17,043 / -6,990 | +48,678 / -17,043 / -6,990 | +22,605 / -5,748 / -4,754 | +59,316 / -7,219 / -7,219 |
| 250 | +1,159 / -16,303 / -7,490 | +17,252 / -20,279 / -7,490 | +54,303 / -20,279 / -7,490 | +18,595 / -9,758 / -6,834 | +55,306 / -9,758 / -7,219 |
| 300 | +1,114 / -16,348 / -7,490 | +36,865 / -16,348 / -7,490 | +73,915 / -16,348 / -7,490 | +18,550 / -9,803 / -5,964 | +55,261 / -9,803 / -7,219 |
The widening wins on every recent window at 150 (L3M +$11.9k, L6M +$13.3k, 2026 +$23.6k vs 120) and on drawdown; 200-300 give most of the net but a deeper DD in recents (-$16k to -$20k).
**Drift (no cap; per entry year): trades 98 / 111 / 114 / 170 (2023 / 2024 / 2025 / 2026 to Oct; 204 annualised); target hit rate 38% / 58% / 63% (65% at 150) / 81% (83% at 150); median adverse excursion 14.4 / 15.6 / 20.6 / 23.2 pt and the 90th percentile 50 / 49 / 95 / 98 pt; share of bell exits 62% / 41% / 30% / 11%.** So the later-half edge is BOTH more trades (+50% a year) and better trades (hit rate doubled), and the 120 stop only starts to matter in 2025-26 because the 90th-percentile excursion has risen from 50 to about 95-98 pt, right at the 120 stop: more trades are stopped on the way to a target they would reach (120: 6-9% stopped in 2025-26, 150: 2-5%). In 2023-24 the 90th percentile (50 pt) is far inside any stop, which is why the widths are identical there. **Reading: the width effect is conditional on the recent volatility regime (rising adverse excursions), not a 42-month property; if volatility reverts, 150 and 120 coincide, if it rises further 150 may be too tight (200-300 give more net but a $10k worst trade).**

## R6-3. Recents re-pick of the sleeve books' brackets (neighbours only; day cap; net / weekly DD / worst week)
NY09 (swing300 stop, neighbours by target; fixed-stop ladder alongside): swing300 T5 L3M +6.2k / L6M +11.9k / 2026 +26.0k / ALL +63.3k (DD -6.4k, ww -4.4k); **T6 (as coded) +7.8k / +14.6k / +31.5k / +73.8k (-7.5k, -4.3k); T7 +9.3k / +16.7k / +33.1k / +80.7k (-7.0k, -4.1k); T8 +10.9k / +19.4k / +38.6k / +90.4k (-7.9k, -5.6k)**; T10 L3M **-2.4k** / +8.4k / +21.3k / +84.9k (DD -16.8k). Fixed-stop NY09: 6/150 +7.8k / +14.6k; 8/150 +10.9k / +19.4k (ALL DD -13.2k); 10/150, 12/120, 12/150, 15/150 have NEGATIVE L3M (-$4.6k, -$0.9k, -$4.0k, -$0.1k); 20/120, 20/150, 25/150 are positive recently (+$9.3k / +7.4k / +11.4k L3M) but with ALL DD -$13.9k to -$23.5k and L6M worst week -$10.7k to -$14.3k. **Pick: swing300 7/150 (best DD and worst week on ALL and better than 6/150 on L3M, L6M, 2026); 8/150 is the recents-first alternative.**
NY06-D (4/150; 4/120 identical): T3 +2.6k / +5.0k / ALL +26.8k; **T5 +4.3k / +8.4k / +10.0k / ALL +48.7k (DD -3.9k, ww -3.3k)**; T6 +4.0k / +9.0k / ALL +49.0k but DD -8.2k. Pick 5/150 (net +$10k, DD and worst week unchanged).
AS02 (6/150): T4 L3M -0.7k / L6M -0.5k / ALL +17.6k; T5 +0.6k / +1.7k / +27.4k; **T6 (as coded) +0.7k / +3.9k / +12.1k / +38.7k (DD -5.5k)**; T8 +3.3k / +10.7k / +8.7k / +26.3k (DD -9.6k); 10/150 -3.3k / +8.2k / ALL +18.9k (DD -14.5k). Keep 6/150; **AS02 is the weakest book in recents (L3M about flat, worst week -$5.3k, 36 trades)**.
NP01 (6/150): T5 +2.6k / +4.5k / ALL +25.3k; **T6 +3.1k / +5.5k / +6.2k / +31.6k (DD -2.8k)**; T8 +0.4k / +3.4k / ALL +13.7k (DD -6.4k); T10 +1.4k / +5.2k / ALL +17.1k; 4/150 +2.2k / +3.7k / ALL +23.0k; 25/120 +5.3k / +15.0k / +16.7k / ALL +31.8k but DD -12.1k. Keep 6/150.
**Flag: no book at its recommended bracket has a negative last 3 months** (F006 25/120 did, -$5.3k); AS02 is flat; NP01 has only 13 trades in L3M.
**Sleeve joint with the picks (F006 25/150 + NY09 swing 7/150 + NY06-D 5/150; day cap): +$385.3k / DD -$6.6k / worst week -$5.7k (L3M +$25.9k / -$5.7k / -$5.7k; L6M +$71.6k; 2026 +$135.2k), all-day with the regular set $5,111,600 / -111,225 / -65,735 / -89,305 (+$57.9k over as coded, max DD $120 shallower, worst week $320 shallower, L6M DD $1.2k deeper).** With NY09 8/150: $5,121,414 / -111,145 / -65,707.
