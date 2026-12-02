# EX_REGIME: regime rules that act before the loss, event days, hedge leg (EX-REGIME, 2 Dec 2026; research only)

VERDICT: NOTHING PASSES held-out + walk-forward (bar 58%). The best rule (chop/rotation detector on NY AM and Asia) lowers the whole-book max DD from 80.8k to 47-51k in-sample, but the gain is the 2026-03 episode only; it does not hold on the other periods, and the held-out read is 5 of 10 (mean DD +5.9% worse). Event-day rules and a hedge leg fail too.

## Method (state plainly)
* Base = whole book at build lots from the EXACT sets: Asia TL3_EXF_M6_W18b + London TL3_EXF_LAF_v4_F1 + NY AM TL3_EXF_NYX_fib_J1G + NY PM TL3_DX_NP_SBK2_F2, 37 common months, net = gross - 4.84 x lots, day = ET exit + 7 h. Identity (no rule): +3,976k / DD 80.8k / worst week -66.7k (w/e 2026-03-29) / worst day -42.9k (the earlier stand-in London row gave +4,001k / 79.1k; the F1 row is used here).
* Rules are a TRADE-LEVEL CLOSED-P&L REPLAY on the merged exact trades (net x m, m in {0, 0.5, 1}); NOT a single engine run: layers inside each set (SZW3, DLC, STK, BookLock) are not re-evaluated after a skip, no lot rounding. Hedge-leg books are TAPE (1m bar simulation of the injected event files, stop first when both touched, no trail/keys/layers), not exact.
* Features come from NQ 1m bars (ds3_instr/NQ_1m.npz) using only bars complete before the entry minute. Code: code/ex_regime/ (feats.py, feats2.py, rlib.py, g1.py, g2.py, g3.py, final.py, tapesim.py, hedge*.py).
* Held-out: pick on 3 of 5 periods (P0..P4) the lowest DD with income >= 97% of base, read on the other 2 (10 splits). Walk-forward: 14-day windows 2024-04..2026-10, share where DD lower (or equal and income higher) vs base.

## Feature definitions (code level; ATR = mean daily high-low of previous 20 trading days; px = close of last complete 1m bar)
* dM=(px-open of trading day)/ATR; sM=(px-open at session anchor AS18:00/LN03:00/AM09:30/PM12:00 ET)/ATR; vw=(px-day VWAP)/ATR (VWAP of (h+l+c)/3 x 1m volume from the day open); P=max((px-prior RTH high)/ATR,0)-max((prior RTH low-px)/ATR,0); on=(px-prior RTH close)/ATR; m3,m5=(prior RTH close - RTH close 3 / 5 days earlier)/ATR; imb=(sum vol of up bars - down bars)/total vol since day open (bar proxy, NOT true delta); rx=(day high-low so far)/ATR.
* CHOP: vwx = number of sign changes of (close - day VWAP) over the last 60 complete bars; er30 = |c[j]-c[j-30]| / sum|c[k]-c[k-1]| over the last 30 closes; r60, ovl (bar overlap) also computed. Detector A = (vwx>=3 AND er30<=0.15); B = (vwx>=3 AND er30<=0.20); D = (vwx>=5 AND er30<=0.20).
* State: ns_b / ns_s / ns_d = Stop exits already closed today in the same book / same session / whole book; ps_s = closed P&L of the session so far today.

## 5a. Trend-day / one-sided / gap / VWAP / prior-day / overnight / multi-day rules (2,606 settings: 8 measures x thresholds x f in {0, 0.5} x range-expansion gate x 15 session masks; trades that FADE the move are cut/halved)
Best in-sample: 5-day trend >= 1.0 ATR, fading trades in NY PM off: income -2.9%, DD 67.9k (-16%), worst week -53.6k. HELD-OUT: DD <= base 2 of 10, mean DD +14.7% (floor 97%); WF 42%. NOTHING PASSES. Trend-day detection alone does not catch the loss (the lead's fact: bad days are rotational, not one-way).

## 5b. Chop / rotation detectors and after-the-first-stop state rules (1,990 single settings, then a JOINT per-session grid of 50,625 combos, 4 sessions x {off, 7 conditions x f 0/0.5})
Whole-book table (replay; in-sample unless HELD-OUT):
| rule | income | max DD | worst week | worst day | worst month | weekly mean | weekly median | last 26 wk net / DD / worst wk | last 13 wk net / DD / worst wk | trades affected | WF share |
|---|---|---|---|---|---|---|---|---|---|---|---|
| OFF | +3976k | 80.8k | -66.7k | -42.9k | -8.4k | 24.5k | 22.1k | +956k / 38.7k / -18.7k | +355k / 33.0k / -18.7k | 0 | - |
| R1 AM:A/0 | +3913k | 50.9k | -38.9k | -33.9k | 0.4k | 24.2k | 20.7k | +929k / 36.3k / -29.1k | +329k / 31.8k / -29.1k | 860 | 55% of 67 |
| R2 AM:A/0 + AS:B/0.5 | +3857k | 47.2k | -35.3k | -33.9k | -2.1k | 23.8k | 20.8k | +923k / 37.2k / -31.2k | +332k / 31.2k / -31.2k | 1338 | 57% of 67 |
| R3 AM:A/0 + AS:D/0.5 + PM:D/0.5 | +3855k | 47.3k | -35.9k | -37.3k | -1.7k | 23.8k | 20.5k | +920k / 41.7k / -32.9k | +329k / 32.9k / -32.9k | 1282 | 58% of 67 |
| R4 all:A/0.5 | +3820k | 58.2k | -46.2k | -38.7k | -7.6k | 23.6k | 22.3k | +904k / 39.8k / -30.6k | +329k / 31.6k / -30.6k | 1763 | 52% of 67 |
| R5 AM:A/0.5 | +3945k | 64.7k | -52.8k | -36.3k | -4.0k | 24.3k | 22.4k | +942k / 37.5k / -23.9k | +342k / 32.4k / -23.9k | 860 | 55% of 67 |
| R6 AM:A/0 AS:A/0 | +3828k | 51.2k | -36.7k | -33.9k | -2.8k | 23.6k | 20.5k | +894k / 38.0k / -35.3k | +326k / 35.3k / -35.3k | 1167 | 55% of 67 |

By period (net / DD / worst week, k):
| rule | P0 | P1 | P2 | P3 | P4 |
|---|---|---|---|---|---|
| OFF | +896 / 38.7 / -18.7 | +708 / 80.8 / -66.7 | +537 / 46.2 / -34.7 | +794 / 35.4 / -10.6 | +533 / 43.8 / -29.6 |
| R1 AM:A/0 | +890 / 36.3 / -29.1 | +731 / 50.9 / -38.9 | +537 / 41.7 / -36.3 | +716 / 34.6 / -7.8 | +538 / 46.0 / -21.0 |
| R2 AM:A/0 + AS:B/0.5 | +886 / 37.2 / -31.2 | +719 / 47.2 / -35.3 | +526 / 40.9 / -35.3 | +704 / 34.6 / -7.7 | +527 / 44.7 / -20.8 |
| R3 AM:A/0 + AS:D/0.5 + PM:D/0.5 | +879 / 41.7 / -32.9 | +732 / 44.0 / -32.0 | +530 / 41.3 / -35.9 | +710 / 34.4 / -8.5 | +510 / 47.3 / -21.4 |
| R4 all:A/0.5 | +859 / 39.8 / -30.6 | +702 / 58.2 / -46.2 | +522 / 45.0 / -34.6 | +743 / 34.0 / -8.7 | +508 / 50.7 / -28.3 |
| R5 AM:A/0.5 | +893 / 37.5 / -23.9 | +720 / 64.7 / -52.8 | +537 / 43.9 / -35.5 | +755 / 35.0 / -9.0 | +536 / 44.9 / -25.3 |
| R6 AM:A/0 AS:A/0 | +864 / 38.0 / -35.3 | +724 / 43.6 / -31.6 | +512 / 42.7 / -36.7 | +716 / 34.6 / -5.9 | +524 / 51.2 / -20.7 |

HELD-OUT, 7-rule family (pick on 3 periods = lowest DD with income >= 97% of base, read on the other 2):
| read periods | picked | income vs base | DD | base DD | worst week | base worst week |
|---|---|---|---|---|---|---|
| P3+P4 | R6 AM:A/0 AS:A/0 | -87k | 51.2k | 43.8k | -20.7k | -29.6k |
| P2+P4 | R1 AM:A/0 | +5k | 47.8k | 46.5k | -36.3k | -34.7k |
| P2+P3 | R2 AM:A/0 + AS:B/0.5 | -101k | 57.8k | 48.5k | -35.3k | -34.7k |
| P1+P4 | OFF | +0k | 80.8k | 80.8k | -66.7k | -66.7k |
| P1+P3 | OFF | +0k | 80.8k | 80.8k | -66.7k | -66.7k |
| P1+P2 | OFF | +0k | 80.8k | 80.8k | -66.7k | -66.7k |
| P0+P4 | R1 AM:A/0 | -1k | 46.0k | 43.8k | -29.1k | -29.6k |
| P0+P3 | R2 AM:A/0 + AS:B/0.5 | -101k | 48.4k | 38.7k | -31.2k | -18.7k |
| P0+P2 | R1 AM:A/0 | -6k | 41.7k | 46.2k | -36.3k | -34.7k |
| P0+P1 | OFF | +0k | 80.8k | 80.8k | -66.7k | -66.7k |
DD <= base in 5 of 10; worst week >= base in 6 of 10; mean DD +5.9%
Joint grid best in-sample (income >= 97%): AS G/0.5 | LN G/0 | AM A/0 | PM D/0.5: income 3,862k, DD 47.1k, worst week -35.7k. Joint held-out (50k-combo family, 10 splits): DD <= base 6 of 10, worst week >= base 7 of 10, mean DD -5.7%, income -77k per 2-period window; walk-forward of the best combo 57% (below the 58% bar). Because the 50k family is picked on 3 periods each split, the 7-rule table above (5 of 10, +5.9% DD) is the stricter read.
Why it fails: the detector removes NY AM trades in 860 chop minutes (619 are Stops, win rate of the removed set 66%, net of removed trades +62k: it removes profitable trades too, mostly NY-FIB and NMC01 / NMA06 winners); it helps in P1 (DD 80.8k to 44-51k, worst week -66.7k to -32..-39k) but P0 worst week gets WORSE (-18.7k to -29..-33k), P2 flat, P4 DD worse. State rules (ns_b>=1 etc.) cut 20-50% of income for the same DD gain: not equal income.
Neighbourhood: DD 50.9k at vwx>=3/er30<=0.15; 57.5k at <=0.20; 74.4k at <=0.10: sensitive to the threshold.

## 5c. Event days (calendar files /mnt/l2/l2vast/_calendar: events.csv + event_flags.csv, 2024-10..; 519 days overlap)
High-impact days: NY AM mean +3.86k/day vs +2.68k on other days; Asia +1.77k vs +1.38k; London -0.03k vs +0.78k (64 days); NY PM +1.13k vs +0.93k. Only FOMC (17 days: NY AM -4k, London -13k) and AUC days in London are negative, each tiny against the 79k drawdown. No event-day de-risking rule lowers DD at equal income; the book earns MORE on event days. NOTHING.

## 6. Hedge leg (judged in the mix, equal income = base DD x income ratio as comparator; TAPE)
1,078 injected-event books (all HF_* / HFX / CT / R cells in _major_f/ev) simulated standalone; 4,064 (book, k lots) mixes. In-sample best: HF_LND07 x4: mix DD 57.4k (ddeq 0.61 of the income-matched base), worst week -38.5k, but income +16% (an income add, tape, no trail). Trend cells as such (NMA/NMC/NME/LNB/NPB) did not rank. HELD-OUT pick-on-3-read-on-2: equal-income DD ratio < 1 in 3 of 10 splits (mean 1.50), worst week ratio < 1 in 4 of 10; WF of the best 45%. NOTHING PASSES. Note: the TL3_HF_* exact sets in runs_rf are whole lineups (18k trades each), not stand-alone cells, so they are not usable as a hedge leg; an exact hedge run would need the cell as an extra stream through the NY/London adapters.

## Recommendation
No regime rule set is recommended for the build. The honest candidate if Josh wants the in-sample lead tracked: R2 (NY AM trades skipped when detector A is true; Asia trades half size when detector B is true; code above) as a SHADOW line only, re-read at the next refit; it needs an exact engine implementation (to capture layer interaction) before any build.

# ROUND 3 (2 Dec, later): wide item-8 search, R2 variants, expanding-window WF, identity (replay on merged exact trades; in-sample unless stated)
Identity: all rules OFF reproduces the exact sum of the four sets to $0.0000 (max abs daily difference); every grid row is net x m of those trades. No engine re-run, layers inside sets not re-evaluated.
## A. Wide search (63 conditions x f {0, 0.5} x 4 sessions; code/ex_regime/feats3.py, conds.py, g4.py)
Conditions: carry (prior Asia / London / all earlier sessions closed P&L <= -3k/7k/12k), N-th trade of session (>=3..12) and of book (>=2,3,5), entry hour (24 one-hour benches), day of week, month-end, opex, quad witching, holiday-adjacent, half days, inside prior-day range / near a prior-day extreme (<0.1 ATR) / both / outside, volume quality (last 30 bars vs the day's rate, <=0.7/0.9/1.2, >=3/5), same side as earlier sessions' net signed lots, opposite. Spread is not in the bars (not tested). Same-direction stacking ACROSS sessions cannot occur: sessions never overlap in time (same_dir = 0 for all 17,032 trades).
Best singles in-sample at income >= 97%: NY AM trades half size when Asia closed <= -$7,000 that day: DD 59.5k (-26%), worst week -52.8k, income +0.2% (435 trades); same on NY AM + NY PM: DD 53.8k, worst week -46.2k, income +0.2%; (skip instead of half: DD 59.8k, worst week -55.4k). Entry-hour, day-of-week, calendar, inside/near, volume-quality and N-th-trade rules gain 2-9% DD only and are scattered (noise-like).
Smoothness of the carry rule (NY AM, half size): threshold -3k DD 63.3k income -5.1%; -5k 67.2k, -2.5%; -7k 59.5k, +0.2%; -10k 84.3k (no effect). NOT smooth: the -7k setting sits on a few Asia loss days.
Greedy joint over sessions (50-condition-per-session choice, income >= 97%): in-sample DD 46.5k, worst week -34.4k, income -2.4%, but HELD-OUT (pick on 3, read on 2, 10 splits): DD <= base 7 of 10, worst week >= base 7 of 10, mean DD +4.0% (big misses), income -99k per window; walk-forward 55%. NOTHING PASSES.
## B. R2 variants and carry, small principled family (216 settings: carry thresholds x f x scope; chop (vwx, er30) 7 threshold pairs x f {0,0.5} x 5 scopes; carry + chop-half combos)
Chop kept to the books that lose most (NY-FIB MF1 of the NY AM set + Asia MF1 (MX02) and MF3 (N0122/V3A02)), skip, vwx>=3 and er30<=0.15: 496 trades, income -1.7%, DD 48.0k, worst week -35.9k. Half-size versions: DD 61-64k (-22..-25%) at income -0.8%. Chop on NY-FIB only: 51.5k / -39.5k at -0.9%.
Smoothness: vwx 3->4: 48.0k same; 3->2 FIB only 51.5k same; er 0.15->0.20 54.6k; er 0.10 74-80k, er 0.25 61k (half): so thresholds 0.15-0.25 and vwx 2-4 are neighbours that also help in-sample; er<=0.10 and vwx>=5 are weaker.
HELD-OUT on that family (10 splits, floor 97%): DD <= base 4 of 10, worst week >= base 7 of 10, mean DD -0.5%, income -60k per window (floor 99%: 2 of 10, mean +7%). Per-window walk-forward 52-58% for the best chop settings, 24-27% for carry (it fires rarely, so the 14-day share is low by construction).
Time-ordered EXPANDING-WINDOW walk-forward (3-month blocks 2024-07..2026-10, rule re-picked on all prior data from the family at income >= 97%): better in 7 of 10 blocks; concatenated out-of-sample: income +3,295k vs base +3,386k (-2.7%), DD 75.1k vs 80.8k, worst week -63.1k vs -66.7k. Picks were carry (prior closed <= -5k, NY AM skip) in early blocks and chop on NY-FIB later. This is the first positive out-of-time read (7/10 blocks, DD -7%, worst week -5%), but it costs 2.7% of income and the DD gain is small: NOT a pass of the equal-income bar, and the 10-split held-out and the 58% window walk-forward are still not met.
## C. Exact hedge test: requested from EX-FIT (SendMessage): HF_LND07 x4, HF_LNA04 x4, HF_LNE04 x8, HF_NMC04 x4, HF_NMA07 x2 as extra streams through ln_adapter / ny_adapter; result will be read at equal income when the sets exist. Not done yet. Tape result stays: held-out fails.
## Round 3 verdict
Nothing passes the full bar (10-split held-out + window WF >= 58% + equal income). Leads kept as SHADOW lines for the next refit: (1) NY AM + PM half size when Asia closed <= -$7k that day; (2) chop A skip on NY-FIB + Asia MF1/MF3; both need an exact engine run.

# ROUND 4: EXACT ENGINE implementations of the two leads (order 1930Z item 5; exact sets, 37 months, in-sample unless HELD-OUT)
Method: PRE-FILTERED EVENT FILES (every book is an injected event-file stream; no engine hook). Built by code/ex_regime/build_rules.py and build_combo.py; read by read_rgx.py / read_combo.py. Sets TL3_EXF_RGX_{AS,NY}_CH*, TL3_EXF_RGX_{NY,NP}_CAR*, TL3_EXF_RGX_NY_CH*_CAR*. Whole book = Asia M6_W18b + London c6 TL3_EXF_LAF_c6_F1 + NY AM NYX_fib_J1G + NY PM TL3_DX_NP_SBK2_F2. Layers, keys, sizers run exactly on the changed event files. Signal-time features: chop computed at the event ts (not the later fill); Asia closed P&L from the exact Asia set trades with exit <= event ts; carry halves event lots as ceil(lots/2) (1-lot streams keep 1 lot).
BASE exact: +4,024k / DD 93.0k / worst week -67.7k / worst day -45.4k (c6 raises DD vs v4-F1's 80.8k). Per period net/DD/WW (k): P0 +895/35.9/-14.4, P1 +708/93.0/-67.7, P2 +551/46.8/-42.3, P3 +818/39.5/-13.7, P4 +551/54.7/-20.7.
| rule (exact) | income | max DD | worst week | worst day | L26 net/DD | L13 net/DD | window WF |
|---|---|---|---|---|---|---|---|
| CHOP (3,0.15) skip NY-FIB + Asia MX02/N0122 | +4,070k (+1.1%) | 59.9k | -44.4k | -33.4k | +949k/34.7k | +325k/29.6k | 55% |
| CHOP (2,0.15) | -2.3% | 60.3k | -43.8k | -33.6k | | | 48% |
| CHOP (4,0.15) | -0.6% | 59.9k | -44.4k | -35.4k | | | 46% |
| CHOP (3,0.20) | +0.2% | 70.4k | -47.5k | -35.0k | | | 52% |
| CHOP (3,0.25) | -2.9% | 81.3k | -44.1k | -34.7k | | | 46% |
| CARRY T=5k half NY AM+PM | -3.3% | 85.0k | -52.6k | -33.6k | | | 34% |
| CARRY T=6k | -1.1% | 76.0k | -50.8k | -33.6k | +927k/36.4k | +316k/34.0k | 31% |
| CARRY T=7k | -0.2% | 76.0k | -50.8k | -33.6k | +946k/36.4k | +325k/34.0k | 21% |
| CARRY T=8k | -0.4% | 76.1k | -50.8k | -35.9k | | | 12% |
| CARRY T=10k | -0.6% | 101.7k (worse) | -76.4k | -45.4k | | | 3% |
| CHOP(3,.15)+CARRY 6k | -0.8% (+3,992k) | 55.7k | -44.1k | -31.3k | +909k/31.8k | +285k/29.6k | 61% |
| CHOP(3,.15)+CARRY 7k | -0.1% (+4,022k) | 59.9k | -44.4k | -31.3k | +920k/29.9k | +292k/29.6k | 58% |
| CHOP(3,.15)+CARRY 8k | +0.8% (+4,058k) | 59.9k | -44.4k | -31.3k | +917k/29.9k | +292k/29.6k | 58% |
| CHOP(4,.15)+CARRY 7k | -0.7% | 59.9k | -44.4k | -31.3k | | | 51% |
Smoothness: chop is smooth in vwx 2-4 (DD 59.9-60.3k) and degrades as er30 widens (0.20 -> 70.4k, 0.25 -> 81.3k); carry is flat 6-8k (DD 76.0-76.1k), weaker at 5k, and has a cliff above 8k (10k is worse than base). Combined, 6/7/8k give the same 55.7-59.9k.
Per period of CHOP(3,.15)+CARRY 7k (net/DD/WW k): P0 +868/29.9/-25.2 (base 35.9 / -14.4: DD better, worst week WORSE), P1 +808/37.9/-26.9 (base 93.0/-67.7), P2 +566/43.3/-38.9 (46.8/-42.3), P3 +772/33.8/-7.9 (39.5/-13.7), P4 +534/59.9/-22.8 (54.7/-20.7: slightly worse). So 3 periods better on DD and WW, P0 worst week and P4 DD/WW slightly worse.
HELD-OUT (10 splits, pick on 3 periods at income >= 97%, read on 2): chop family 7/10 DD, 7/10 WW (mean DD -0.7%); carry family 9/10 DD, 9/10 WW (mean DD -6.0%, income +3k per window); combo family 7/10, 7/10, mean DD -4.7%; all 14 exact rules 7/10, 7/10, mean DD -10.2%, income -11k per window. Expanding-window WF (3-month blocks, re-picked on prior data): better in 5 of 10 blocks; out-of-sample income +3,431k vs +3,456k (-0.7%), DD 76.0k vs 93.0k, worst week -50.8k vs -67.7k.
VERDICT: the combined rule CHOP(3,.15)+CARRY 7k is the first set that is equal income (-0.1%), cuts max DD 36% (93.0k to 59.9k), worst week 34%, worst day 31% in the exact engine, passes the 58% window walk-forward (58-61%) and is smooth across neighbours. It does NOT clear held-out cleanly: 7 of 10 splits (not 10 of 10), the carry component alone is 9 of 10, and P0 worst week / P4 DD get slightly worse; the largest gain is still the 2026-03 episode (P1: 93.0k to 37.9k). Recommended as a SHADOW then build candidate; Josh's call on whether 7/10 is enough.

# ROUND 5: chop + carry on the v82 d1 row (order 2012Z; EXACT engine, 37 months; code/ex_regime/build_d1.py, read_d1.py; sets TL3_EXF_RGD_*)
Base d1 exact = TL3_EXF_R2_AS + R2_LO_cap + R2_NY_cap + R2_NPd (day cap inside the sets): +3,804k / DD 45.1k / worst week -28.9k / worst day -27.0k (reproduces EX-NYPM / v82 exactly). Same event-file method as round 4 (chop drops events at signal time on NY-FIB and Asia MX02 / N0122; carry halves lots ceil(lots/2) on NY AM + NY PM streams when the Asia set's closed P&L that day <= -T; carry uses the BASE Asia P&L; when chop is also on, Asia changes slightly, not fed back).
Carry T in R of the Asia set: R = median(stop x $20 x lots) over MX02 4 lots x 60 pt = 4,800; MX16 3 x 30 = 1,800; N0122 4 x 60 = 4,800; N0083 8 x 30 = 4,800 = $4,800; Asia stack cap 6R = $28.8k. T=0.75R..2.5R. (The round-4 T=7k at the old Asia lots was about 1.8R.)
| rule on d1 | income | max DD | worst week | worst day | L26 net/DD/WW | L13 net/DD/WW | window WF |
|---|---|---|---|---|---|---|---|
| d1 base | +3,804k | 45.1k | -28.9k | -27.0k | +846k/33.2k/-15.4k | +374k/33.2k/-15.4k | - |
| chop (3,.15) | +3,756k (-1.3%) | 39.1k | -27.2k | -27.0k | +818k/39.1k/-14.3k | +349k/30.8k/-14.3k | 49% |
| chop (2,.15) / (4,.15) / (3,.20) | -2.5% / -1.5% / -1.2% | 39.1k / 39.1k / 47.0k | -27.2k / -27.2k / -29.1k | | | | 51 / 40 / 54% |
| carry 0.75R / 1.0R / 1.25R | -3.8% / -1.4% / -1.0% | 45.2k each | -34.7k (worse) | -22.0k | | | 43 / 39 / 30% |
| carry 1.5R (7.2k) / 1.75R / 2.0R / 2.5R | -0.5% / -0.4% / -0.2% / 0.0% | 42.3k / 42.3k / 40.5k / 45.1k | -30.3k / -30.3k / -29.8k / -28.9k | -27.0k | | | 16 / 6 / 3 / 1% |
| chop + carry 1.0R / 1.25R | -3.3% / -2.9% | 39.1k | -33.0k (worse) | -24.4k | +807k/39.1k/-13.0k | +330k/26.1k/-13.0k | 55 / 57% |
| chop + carry 1.5R / 1.75R | -2.1% (+3,724k) / -1.9% | 39.1k | -28.6k | -27.0k | +805k/39.1k/-13.0k | +330k/30.8k/-13.0k | 51 / 49% |
Base per period net/DD/WW (k): P0 +782/33.2/-15.4, P1 +704/45.1/-26.9, P2 +576/39.4/-28.9, P3 +749/36.7/-15.0, P4 +510/28.6/-14.1. The v82 day cap already took the 2026-03 episode from 93k to 45k, so the rule's main gain is gone; P0 DD gets WORSE with chop (39.1k vs 33.2k, the L26 DD is 39.1k vs 33.2k).
Smoothness: carry is NOT smooth on d1 (worst week -34.7k at 0.75-1.25R, DD 42.3k at 1.5-1.75R, no gain at 2.5R); chop is smooth in vwx 2-4 (39.1k) but fails at er30 <= 0.20 (47.0k).
HELD-OUT (10 splits, floor 97%): chop family DD<=base 5/10, WW 7/10, mean DD -1.7%, income -34k/window; carry family 7/10, 6/10, mean DD +0.1%; combo family 8/10, 7/10, mean DD -9.5%, income -27k/window; all 6/10, 7/10. Window WF best: 57% (chop + carry 1.25R), chop alone 49%. Expanding-window WF: better in 4 of 10 blocks, OOS DD 40.8k vs 45.1k but worst week -30.3k vs -28.9k.
SLIPPED (code/ex_fit/r7_cost.py book): d1 base +3,198k / DD 55.8k / worst week -33.0k / worst day -28.0k; with chop + carry 1.5R +3,153k / 43.9k / -31.8k / -28.0k (DD -21%, income -1.4%).
OVERLAP with the day cap (chop(3,.15)+carry 1.5R): on the NO-cap row (d2) the rule takes DD 59.7k to 40.2k (-19.5k) and worst week -44.1k to -32.6k (+11.5k); on top of d1 it takes DD 45.1k to 39.1k (-6.0k) and worst week -28.9k to -28.6k (+0.3k). So the cap already removes about 70% of the rule's DD gain and about 97% of its worst-week gain. Trade level, NY AM: the rule skips 496 trades on the no-cap row (net -4k); the cap removes 1,141 trades; 182 of the rule's skips are also cap-blocked trades (net -10k).
VERDICT: SHADOW ONLY (do not build as a switch). On the d1 row the rule's incremental gain is DD -6k (-13%, slipped -21%) and ~0 worst week at -1.3..-2.1% income, with window WF 49-57% and expanding-window 4/10; carry adds nothing on d1. Chop alone is the only part with a case.

# ROUND 6: joint re-fit with slippage inside the score (order 2045Z; EXACT trade lists of 3,232 TL3_EXF_* sets, 37 months; code/ex_regime/slipscan.py, slipfit.py, slipho.py, sliptab.py)
Method: every TL3_EXF_* exact set (3,232; classified Asia 1,761 / London 636 / NY AM 677 / NY PM 158 by entry time of day, >= 90% in one session) was re-scored with the EX-SLIP per-trade cost (entry walk + stop gap at each trade's own lots from slip_by_size.csv via r7_cost.tk; Target exits 0; other exits market-exit cost) and with no cost. Candidate = replace ONE session of the d1 row (R2_AS, R2_LO_cap, R2_NY_cap, R2_NPd) with a set of that session, the other three at d1; pick = lowest max DD with income >= 97% of d1 under each score. This re-scores the key / bracket / lot variants that exist as exact sets; no new exact runs were needed because nothing new was a hold-out winner. Key/bracket cells that were never run as sets are not covered. d1 slipped reproduced: +3,223k / DD 55.8k / worst week -33.0k / worst day -28.0k.
In-sample pick vs unslipped pick: Asia SAME top (M7_C_eq18: slipped DD 40.3k, income +6.7%, but worst week -40.3k vs -33.0k); NY AM SAME (d1 R2_NY_cap stays; only my RGX rule sets rank above it); NY PM SAME (R2_NPd / NPcap); London CHANGES (unslipped PVAX_vlp2 -> slipped LA_bare_v6, LA_bare_v3, LA_lay_v3: the unslipped pick pays 1.9-2.3k more DD once slipped). The d1 Asia / London sets rank 32 of 907 / 12 of 129 under the slipped score.
HELD-OUT (pick on 3 of 5 periods under the score named, read on 2 periods on SLIPPED, 10 splits; DD <= d1 / WW >= d1 / mean DD vs d1): Asia unslipped-fit 3/3 of 10, +16.8%; Asia slipped-fit 5/5, +6.7%; London unslipped-fit 3/4, +15.8%; London slipped-fit 0/1, +20.7%; NY AM both fits keep d1 (9/9 and 7/7 of 10); NY PM both keep d1 (6/9-10, +7%). Nothing beats d1 held-out under either score.
Table (SLIPPED, d1 as base; recent windows first; data to 2026-10-30):
| row | L13 net/DD/WW | L26 net/DD/WW | full income | max DD | worst week | worst day | window WF |
|---|---|---|---|---|---|---|---|
| d1 (base) | +318k/37.3k/-20.2k | +718k/37.3k/-20.2k | +3,223k | 55.8k | -33.0k | -28.0k | - |
| Asia -> M7_C_eq18 | +337k/31.4k/-15.4k | +789k/31.4k/-15.4k | +3,440k | 40.3k | -40.3k | -31.4k | 58% |
| London -> LA_bare_v6 | +326k/38.8k/-21.9k | +722k/45.5k/-21.9k | +3,260k | 47.8k | -33.8k | -31.3k | 46% |
| both swapped | +345k/31.7k/-15.5k | +792k/37.6k/-15.5k | +3,477k | 42.4k | -42.4k | -25.3k | 66% |
ONE LINE: putting slippage in the score changes the London pick (in-sample) and nothing else (Asia, NY AM, NY PM keep their picks); no re-fitted pick passes held-out, so d1 stays. M7_C_eq18 for Asia is the one lead (slipped DD 40.3k at +6.7% income) but its worst week is worse (-40.3k) and the pick procedure fails held-out (5 of 10); it is from a different fit lineage (not on the d1 lots / caps) and would need an exact d1-lots re-run before any use.

# ROUND 7 (2142Z c + 2150Z item 3; ENGINE numbers, unslipped, 37 months; d1 base +3,804k / DD 45.1k / WW -28.9k / WD -27.0k)
## 7a. Asia row: M7 lineage exact at d1 lots (new exact sets TL3_EXF_RGA_*; code/ex_regime/build_asia.py, read_asia.py)
M7_C_eq18 = Asia MX02 4, MX16 2, V3A02(N0122) 2, V3A21(N0083) 5 PLUS V3B14 x3 and V3B12 x2, stack cap 19.8k. Re-built at the d1 lots (MX16 3, N0122 4, N0083 8) with and without the two added books, stack cap 28.8k (6R) or 19.8k:
| Asia row (whole book, others at d1) | L13 net/DD/WW | L26 net/DD/WW | income | max DD | worst week | worst day | equal-income DD / WW ratio | window WF |
|---|---|---|---|---|---|---|---|---|
| d1 | +374k/33.2k/-15.4k | +846k/33.2k/-15.4k | +3,804k | 45.1k | -28.9k | -27.0k | 1 / 1 | - |
| M7_C_eq18 (as built) | +387k/30.0k/-11.9k | +904k/30.0k/-11.9k | +3,976k (+4.5%) | 36.4k | -35.7k | -30.0k | 0.77 / 1.18 | 57% |
| d1 lots + V3B14 x3 + V3B12 x2 (cap 28.8k = 19.8k) | +411k/27.7k/-12.3k | +968k/27.7k/-12.3k | +4,257k (+11.9%) | 43.3k | -36.4k | -27.5k | 0.86 / 1.12 | 49% |
| d1 lots + V3B14 x3 only (cap 28.8k) | +389k/27.3k/-13.4k | +901k/27.3k/-13.4k | +4,037k (+6.1%) | 42.8k | -27.9k | -25.4k | 0.89 / 0.91 | 52% |
| d1 lots + V3B12 x2 only (cap 28.8k) | +397k/33.5k/-18.1k | +912k/33.5k/-18.1k | +4,024k (+5.8%) | 39.9k | -35.4k | -26.9k | 0.83 / 1.16 | 39% |
Per period net/DD/WW of d1 + V3B14 x3: P0 +838/27.3/-13.4, P1 +776/37.0/-27.9, P2 +601/42.8/-26.9, P3 +782/36.0/-21.9, P4 +535/33.2/-17.6 (d1: P0 782/33.2/-15.4, P1 704/45.1/-26.9, P2 576/39.4/-28.9, P3 749/36.7/-15.0, P4 510/28.6/-14.1): DD better in P0, P1; worse in P2, P3, P4 slightly; this row adds an extra Asia book so income rises 6%.
HELD-OUT (10 splits, pick on 3 periods, lowest DD with income >= 97%, read on 2) over {d1, M7_C_eq18, the five RGA rows}: DD <= d1 in 10 of 10, worst week >= d1 in 6 of 10, mean DD -10.8%, income +74k per window. Window WF 39-57%.
Verdict (a): the Asia M7 lineage genuinely lowers engine max DD at higher income (the DD lead holds held-out 10/10), but the worst week is worse for the rows that include V3B12 (it stacks into the 2026-03 week). Best balanced row: d1 + V3B14 x3 at d1 lots, cap 28.8k: +6.1% income, DD 42.8k (-5%), worst week -27.9k (better), equal-income DD ratio 0.89 and worst-week ratio 0.91; window WF 52% (below 58%). M7_C_eq18 as built has the lowest DD (36.4k) but a worse worst week (-35.7k). Not a pass on the 58% bar; flag for Josh.
## 7b. Other ideas on d1 (replay; SHADOW = the d1 trades, thresholds in R)
Item (3) of 2142Z (time-of-week, session / day streak, prior-day carry, same-session prior-day loss, N-th trade, chop, carry, hour benches, joint greedy over sessions): held-out 3/10 DD, 1/10 worst week, mean DD +5.1% worse. Nothing.
## 7c. Book bench / equity rules (order 2150Z item 3; code/ex_regime/g7.py, g7ho.py; replay on the d1 merged exact trades; shadow = the d1 trade series of each book, so a benched book keeps its paper P&L and re-arms when the paper window recovers; NOT run as exact: no rule passed held-out)
R: Asia 4,800, London 3,600, NY AM 6,000, NY PM 9,600 (median stop x $20 x lots of the session's books); whole book R = 4,800; book R = its own stop x $20 x lots.
Rules tested (single settings, each f in {0, 0.5}): (a1) book rolling N-day loss (N 3/5/10) <= -X R (1/2/3/5R), (a2) book k consecutive losing days (2-5), re-arm on the first shadow winning day, (a3) last N trades (5/10/20) <= -X R, (b) whole-book week loss <= -1..6 R and own-session week loss <= -0.75..4 R_sess, (d) day gain >= 0.5..3 R and week gain >= 2..9 R lock, (c) volatility-targeted lots (yesterday / 5-day range vs 60-day range, p 0.5/1, clips 0.5-1.25), (e) equity below its 10/20/40-day MA, drawdown governor (DD >= 1.5..8 R, re-arm at 50% recovery). Whole-book and profit-lock rules in R units fire almost never on d1 (max DD is only about 9 R) or do nothing; day gain and week gain locks: no DD change at any threshold.
Best singles in-sample at income >= 97%: session week governor (own-session week loss <= -2 R_sess, half size) DD 38.3k (-15%), WW -26.0k, income -1.2%, L13 DD 27.5k / L26 30.2k; a1 N=5d X=2R: DD 41.3k at -2.3%; a2 k=5 losing days: DD 41.9k at -2.8%; vol-target yesterday p=0.5 clip[0.5,1.25]: DD 44.1k at +0.7%.
Joint greedy (3 classes max): session week governor + 5-losing-days bench: income -2.4%, DD 36.9k, WW -27.0k, L13 DD 27.5k, window WF 37%; HELD-OUT joint 4/10 DD, 3/10 WW, mean DD +11.4% worse; single-rule family 4/10, +11.0%. NOTHING PASSES. Verdict: no bench / equity rule is worth building on d1.

# ROUND 8 (engine, unslipped; d1 base +3,804k / 45.1k / -28.9k / -27.0k; code/ex_regime/build_b14.py, build_asia_x.py, read_asia2.py, g8.py)
## 8a. V3B14 size sweep on d1 Asia lots, stack cap 28.8k (exact sets TL3_EXF_RGB_*, RGA_d1lots_B14_c288)
| V3B14 lots (MX16) | L13 net/DD/WW | L26 net/DD/WW | income | max DD | worst week | worst day | eq-income DD / WW ratio | window WF |
|---|---|---|---|---|---|---|---|---|
| d1 (none) | +374k/33.2k/-15.4k | +846k/33.2k/-15.4k | +3,804k | 45.1k | -28.9k | -27.0k | 1 / 1 | - |
| x1 (3) | +381k/30.6k/-13.0k | +870k/30.6k/-13.0k | +3,901k (+2.5%) | 39.9k | -27.3k | -26.2k | 0.86 / 0.92 | 54% |
| x2 (3) | +382k/30.0k/-13.0k | +877k/30.0k/-13.0k | +3,944k (+3.7%) | 42.3k | -28.5k | -26.2k | 0.91 / 0.95 | 52% |
| x3 (3) | +389k/27.3k/-13.4k | +901k/27.3k/-13.4k | +4,037k (+6.1%) | 42.8k | -27.9k | -25.4k | 0.89 / 0.91 | 52% |
| x4 (3) | +391k/26.8k/-13.4k | +908k/26.8k/-13.4k | +4,080k (+7.2%) | 45.3k | -29.1k | -25.4k | 0.94 / 0.94 | 51% |
| x5 (3) | +397k/26.3k/-13.8k | +933k/26.3k/-13.8k | +4,163k (+9.4%) | 45.8k | -29.1k | -24.6k | 0.93 / 0.92 | 46% |
| x2 + MX16 2 lots | +367k/29.2k/-16.2k | +845k/29.2k/-16.2k | +3,825k (+0.5%) | 41.3k | -26.3k | -25.1k | 0.91 / 0.91 | 61% |
| x3 + MX16 2 lots | +373k/26.6k/-16.7k | +869k/26.6k/-16.7k | +3,918k (+3.0%) | 41.8k | -26.2k | -24.3k | 0.90 / 0.88 | 52% |
Smoothness: every size from x1 to x5 lowers the recent-window DD (26-31k vs 33.2k) and the equal-income DD ratio stays 0.86-0.94; full-history DD is lowest at x1 (39.9k) and drifts back to d1 by x4-x5. The row that clears the 58% window walk-forward and is at equal income is x2 + MX16 2 lots: +3,825k (+0.5%), DD 41.3k (-8%), worst week -26.3k (-9%), worst day -25.1k, WF 61%. Per period DD/WW vs d1: P0 29.2/-16.2 vs 33.2/-15.4; P1 37.9/-26.3 vs 45.1/-26.9; P2 41.3/-26.2 vs 39.4/-28.9; P3 37.9/-16.9 vs 36.7/-15.0; P4 30.9/-13.0 vs 28.6/-14.1 (DD better in 2 of 5, worst week better in 3 of 5). Held-out over the B14 family (10 splits): DD <= d1 in 4, worst week >= d1 in 6, mean DD +3.2% (the pick moves between sizes), so no size passes a clean held-out.
V3B14 first minutes after the 18:00 ET open (x3 row, 1,040 trades, +233k): 0-15 min 14% of entries, +22.2k net, 61% winners; 15-30 min +17.6k; 30-60 +11.7k; 60-120 +50.4k; 120-240 +71.3k; 240-600 +60.1k. The open minutes are profitable, not a loss source.
## 8b. EX-SLIP Mar-2026 cells added to d1 Asia (extra stream, d1 lots; rr from the cell's own target/stop)
MX03 x2: +3,804k (0.0%), DD 42.6k, WW -28.3k, WF 55%; MX48 x2: +3,878k (+2.0%), DD 39.8k, WW -27.8k but L13 DD 39.8k, WF 45%; V2K1_L2 x2: +3,888k, DD 41.8k, WW -29.6k, WF 31%; V3C13 x2: +4,010k (+5.4%), DD 39.9k, WW -37.1k (worse), WF 42%. BOTH14_cusum_28 x3, V3C18 x4, MX22 x4 and BOTH14 + B14 sets were still finishing when this was written (read_asia2.py reads them).
Held-out over all Asia rows (incl. these): DD <= d1 5 of 10, worst week 4 of 10, mean DD +1.2%.
## 8c. Shadow-confirmation entries on NY-FIB / MX02 / V3A02 (replay on d1 trades, shadow = the book's own d1 trades closed before entry; CONF = take only if the shadow won its last N signals, BAN = skip if it lost its last N)
At income >= 97%: best MX02 BAN N=2 f=0: income -0.6%, DD 41.9k, WW -26.9k, WF 25%; CONF MX02 N=2 half: -2.6%, 42.2k, WF 46%. Joint CONF on all three books N=2 half: income -7.8%, DD 39.3k, WW -26.0k, WF 57% (not equal income). HELD-OUT: floor 97% DD <= base 6/10, WW 4/10, mean DD -2.5%; floor 90% 10/10 DD (mean -8.9%) but at -8..-10% income. Verdict: does not pass at equal income.

# ROUND 9 (order 2210Z): Asia leads in the new score = income per unit of max DD, on the v83 base (d1 + Asia entry delay 15 min); engine numbers, no slippage
Status: the exact delayed sets (TL3_EXF_DLY_*; v83 rule coded as pre-filtered events: Asia events with ET clock in [18:00:00,18:15:00) dropped, incl. the added cells' own streams; MX16 loses 433 of 1,970 events, V3A02 28, V3B14 168 of 1,213, BOTH14 257 of 1,628, V3C18 56, MX22 27; MX02 and N0083 none) are queued (296 rows) and were still running when this was written; reader = code/ex_regime/read_dly.py. The table below is a REPLAY (closed-P&L: Asia trades with entry in [18:00,18:15) removed from each existing exact set, layers not re-run), to be replaced by the exact rows.
Base (replay): v82 d1 +3,804k / 45.1k / -28.9k; v83 base +3,753k / DD 38.6k / WW -27.7k / WD -29.4k (income / DD 97.1; income / |WW| 136).
| Asia row + delay (replay) | L13 net/DD | L26 net/DD | income | max DD | WW | income/DD | income/|WW| | income at DD = base (linear) / extra | window WF |
|---|---|---|---|---|---|---|---|---|---|
| base v83 | +363k/29.8k | +831k/29.8k | +3,753k | 38.6k | -27.7k | 97.1 | 136 | - | - |
| V3B14 x1 | +368k/28.0k | +852k/29.4k | +3,838k (+2.3%) | 39.7k | -26.1k | 96.6 | 147 | -18k | 58% |
| V3B14 x2 + MX16 2 | +360k/28.3k | +833k/28.3k | +3,790k (+1.0%) | 41.0k | -25.9k | 92.5 | 146 | -179k | 63% |
| V3B14 x3 | +374k/25.6k | +880k/29.4k | +3,964k (+5.6%) | 42.6k | -25.7k | 93.0 | 154 | -161k | 57% |
| BOTH14_cusum_28 x3 | +376k/33.7k | +857k/33.7k | +3,813k (+1.6%) | 38.3k | -23.9k | 99.5 | 160 | +91k | 78% |
| V3C18 x4 | +364k/34.3k | +858k/34.3k | +3,924k (+4.6%) | 37.6k | -20.5k | 104.3 | 191 | +277k | 40% |
| MX22 x4 | +368k/29.7k | +834k/30.6k | +3,756k (+0.1%) | 38.9k | -26.8k | 96.6 | 140 | -21k | 64% |
| V3B14 x3 + BOTH14 x3 | +387k/34.6k | +906k/34.6k | +4,024k (+7.2%) | 41.1k | -25.0k | 98.0 | 161 | +32k | 55% |
Reading: with the delay in the base, the V3B14 rows no longer improve income per DD (the delay already removes the early-open DD: base DD falls 45.1k to 38.6k), while BOTH14 x3 and V3C18 x4 still do (income/DD 99.5 and 104.3, extra income at equal DD +91k and +277k; worst week -23.9k and -20.5k vs -27.7k). The delay removes 14-16% of V3B14 / BOTH14 entries; BOTH14 keeps its edge (walk-forward 78%), V3C18 has better income/DD but walk-forward 40%.
HELD-OUT on income/DD (pick on 3 periods the row with the highest income/DD, read on 2): the picked row beats the v83 base in 9 of 10 splits (mean income/DD 38.7 vs 35.3); picks were V3B14 x3, V3B14 x3 + BOTH14 x3, V3C18 x4. Per-period income/DD base: P0 25.6, P1 18.5, P2 15.3, P3 19.0, P4 18.3; BOTH14 x3: 23.3, 21.2, 18.1, 19.4, 18.7 (better in 4 of 5); V3C18: 23.1, 22.4, 18.1, 19.9, 18.6 (better in 4 of 5).
Caveats: replay (not exact) until the DLY sets land; the equal-DD size is the linear scale-up of the series (the layers re-run at scaled lots and the DD-vs-lots non-linearity of item 3 belong to the scaling-ladder work, not done here).
