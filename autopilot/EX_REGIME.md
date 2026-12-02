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
