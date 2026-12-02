# EX_NYPM_ROUND2: lowering the whole-book max drawdown at equal income (Josh 1845Z; EX-NYPM round 2; closed-P&L replay on the exact trades of the v4-F1 book at build lots; IN-SAMPLE unless HELD-OUT / WALK-FORWARD; research only)

Book = Asia v1 (TL3_EXF_M6_W18b) + London v4-F1 (TL3_EXF_LAF_v4_F1) + NY AM Josh's row (TL3_EXF_NYX_fib_J1G) + NY PM live (TL3_DX_NP_SBK2_F2), 37 common months. Replay = decisions from CLOSED P&L at each entry (book_adapter.py), linear scaling, no open-trade MTM, skipped trades do not free signals the book would have taken later; lot-dependent layers inside the session sets are NOT reproduced, so the changed-lot sets need an exact re-run (owed).

## 0. Result first
* PASS (held-out 10 of 10 and walk-forward 66%, bar 58%): INVERSE-BOOK-DRAWDOWN RISK PARITY at equal income + a one-full-stop-per-day cap on the 120-point-stop books.
  base +3,976k / DD 80.8k / worst week -66.7k / worst day -42.9k  ->  +4,109k / DD 46.7k (-42%) / worst week -30.8k (-54%) / worst day -28.0k (-35%) at rounded whole lots; HELD-OUT (weights AND scale fitted on 3 of 5 periods): DD -24.6%, DD <= base in 10 of 10, worst week better in 9 of 10, income +1.1%; WALK-FORWARD (weights and scale re-fitted on prior data only): better in 66% of 67 two-week windows.
* The whole-day dollar layers of round 1 (day / week stop, carry-over, sizer) do NOT hold out at EQUAL income (>= 95%): held-out DD +4.9%, DD <= base 5 of 10, walk-forward 27-40%. Book bench, session streak and time-of-week rules do not help (section 3).

## 1. Where the drawdown is: see EX_NYPM_A1A2_FACTS.md (NY-FIB 60% of the ten worst weeks' loss, 42% of the max-DD episode; 461 NY-FIB full stops = 71% of its losses, up to 6 a day on chop / rotational NY AM sessions; Asia stops 1-4 per book per night in rotational weeks).

## 2. The recommended setting and its table
Rule: book weight = clip(median book maxDD / book maxDD, 0.5, 1.5) x k, k = 1.30 (smallest scale with income >= base); STOPCAP: a book with a stop >= 100 pts that already took ONE full stop today is done for the day.

| book | as-built lots | weight | lots (linear) | whole lots (rounded) |
|---|---|---|---|---|
| AS:MX02_x5 | 5 | 0.83 | 4.1 | 4 |
| AS:MX16_x3 | 3 | 0.96 | 2.9 | 3 |
| AS:V3A02_x3 | 3 | 1.50 | 4.5 | 4 |
| AS:V3A21_x7 | 7 | 1.18 | 8.3 | 8 |
| LO:LNA03_x3 | 3 | 1.33 | 4.0 | 4 |
| LO:LNB04 | 1 | 1.95 | 2.0 | 2 |
| LO:LNB07_x2 | 2 | 1.73 | 3.5 | 3 |
| LO:LNB09 | 1 | 1.95 | 2.0 | 2 |
| LO:LNC08 | 1 | 1.74 | 1.7 | 2 |
| LO:LNH07 | 1 | 1.16 | 1.2 | 1 |
| NY:NMA04_x2 | 2 | 0.67 | 1.3 | 1 |
| NY:NMA06_x4 | 4 | 1.30 | 5.2 | 5 |
| NY:NMC01_x2 | 2 | 1.95 | 3.9 | 4 |
| NY:NMD03_x4 | 4 | 1.95 | 7.8 | 8 |
| NY:NP-BOND | 6 | 0.65 | 3.9 | 4 |
| NY:NP-DOW | 6 | 1.04 | 6.3 | 6 |
| NY:NY-FIB | 6 | 0.65 | 3.9 | 4 |

| row | income | max DD | worst week | worst day | worst month | weekly mean / median | winning weeks | last 26 weeks mean / winning | last 13 weeks mean / winning |
|---|---|---|---|---|---|---|---|---|---|
| BASE (as built) | +3976k (+0.0%) | 80.8k | -66.7k | -42.9k | -8.4k | +24.5k / +22.1k | 78% | +36.8k / 88% | +27.3k / 85% |
| weights x k only | +4163k (+4.7%) | 62.8k | -47.9k | -36.2k | 0.0k | +25.7k / +24.2k | 83% | +37.4k / 88% | +29.2k / 85% |
| weights x k + STOPCAP 1 big | +4129k (+3.9%) | 47.8k | -32.1k | -28.2k | 0.0k | +25.5k / +23.8k | 82% | +35.2k / 85% | +30.3k / 77% |
| same, ROUNDED whole lots | +4109k (+3.3%) | 46.7k | -30.8k | -28.0k | 0.0k | +25.4k / +24.3k | 83% | +35.0k / 85% | +30.2k / 77% |
| STOPCAP 1 big only (no weights) | +3951k (-0.6%) | 70.3k | -39.7k | -31.5k | 0.0k | +24.4k / +22.4k | 80% | +33.8k / 85% | +29.1k / 77% |

HELD-OUT (10 splits: weights AND k fitted on 3 of 5 periods, read on the other 2): income +7k per window (+1.1%), DD -24.6%, worst week +19.3k, worst day +11.2k; DD <= base in 10 of 10, worst week >= base in 9 of 10; mean k 1.30

WALK-FORWARD (weights and k re-fitted on prior data only, 14-day windows 2024-04..2026-10): better share 66% of 67 windows (bar 58%); metric = window DD lower, or equal DD and higher net

Peak concurrent lots per session (as built -> rounded weights): ASIA 18 -> 19, LONDON 8 -> 13, NYAM 16 -> 18, NYPM 12 -> 10

## 3. What did not work (same replay, income and DD vs base)
* Book bench (a book that lost N traded days in a row sits out until its shadow day would have won): N 2: income -22%, DD 102.9k; N 3: -9%, DD 86.7k; N 4: -4%, DD 95.8k: WORSE drawdown at every N (the benched book misses the recovery day).
* Session streak (a session that lost its last n days trades at x0.5): n 2: income -10%, DD 81.5k; n 3: -5%, DD 81.9k: no gain.
* Time of week: weekday P&L by session flips between the first and second half of the sample (NY AM Monday -26k then +312k; NY PM Thursday +107k then +18k): no stable weekday rule; not applied.
* Full-stop cap only (1 stop for books with stop >= 100 pts): income -0.6%, DD 70.3k, worst week -39.7k (held at equal income, in-sample); 2 stops: income +0.4%, DD 73.2k, worst week -45.0k.
* Joint round-1 layers with income >= 95%: best in-sample row DD 54.3k (week stop $40k + carry-over at 1R, income -3.5%), but held-out DD +4.9% (5 of 10) and walk-forward 36-40%: FAIL.
* Inverse-vol weights (clip 0.5-1.5, equal income): in-sample DD 61.8k, held-out -12.4% (9 of 10): passes held-out but weaker than inverse-DD; inverse-DD with 0.33-2.0 clip: DD 56.2k, held-out -24.4% (10 of 10).

## 4. Code-level definitions
* Book weight w_b = clip(median over books of maxDD / maxDD_b, 0.5, 1.5) x k. maxDD_b = peak-to-trough of the book's own daily closed P&L over the fitting data (all data for the table; the 3 training periods only in the held-out; data before the window only in the walk-forward). k = smallest multiple in steps of 0.05 (1.00..2.00) for which the weighted book's income on the fitting data is >= the as-built income. Lots_b = round(as-built stream lots x w_b), minimum 1. Effect: books with big drawdowns per dollar (NY-FIB, NP-BOND, MX02) go to 0.65-0.83, books with small ones (NMC01, NMD03, LNB04, LNB09, V3A02) go to 1.5-1.95.
* STOPCAP: for books whose bracket stop is >= 100 points (NY-FIB, NMC01, LNC08, LNB04, LNA03, NP-BOND): a FULL STOP = exit by the stop with loss >= 90% of the stop distance (not a ratcheted give-back stop). Per trading date (17:00 ET to 17:00 ET), once the book has closed ONE full stop, it takes no further entry that day; the book resumes the next trading date. State per book per day: count of closed full stops.
* Weights are static between refits; refit monthly or quarterly from the book's own daily closed P&L (the walk-forward refits every 14 days).

## 5. Caveats
Replay on closed P&L at linear lots; rounded lots change peak concurrent lots per session (Asia 18 -> 19, London 8 -> 13, NY AM 16 -> 18, NY PM 12 -> 10), so the London and NY AM capacity needs a check; no exact engine run at the new lots yet (the session layers, SZW3 / DLC / stack caps, depend on lots); full-sample weights use the same 37 months the table is judged on (the held-out and walk-forward do not). NY PM has no excess over null; London v4-F1 is a stand-in for the final London row only if EX-FIT changes it.
