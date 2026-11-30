# HF_NT8_RECONCILE: Josh's NinjaTrader July 2026 template against the box, one assumption at a time

Written by EX-NT8. Research only. Code: code/hf/hf_nt8.py (self-contained: own RV builder, own tick walker; no calibration). Raw output: autopilot/HF_NT8_stages.csv, autopilot/HF_NT8_variants.csv, trade lists /mnt/l2/l2vast/_hf/nt8/. Data: NQ prints (every trade print of the 09-26 contract, _bars/trades), trading days 1 to 31 July 2026 (day label = ET + 6 h, so the first day starts Tue 30 Jun 18:00 ET), signals July only, ATR / VWAP / pivots warmed on 12 to 30 June.

## ANSWER FIRST
1. **Under the most generous reading (a) the template is NOT negative. It is positive: 1,101 trades, win rate 82.6%, +0.44 gross pt per trade, +$9,615 per lot over July, no commission.** The break-even win rate for the 3.75 / 15 bracket (loss 15.25 pt with the stop slipped a tick) is 80.3%, so 82.6% clears it. This is the same sign as what he saw in NinjaTrader, and the box's own July row (touch fills +0.06) agrees in direction. So the box and NT8 do not disagree about the signal; they disagree about the fills.
2. **The single step that turns it negative is (c), the 1-tick market-entry slippage that is in his own template (Slippage 1):** +0.25 (b, through-fill) to -0.12 gross per trade, win 79.7% against 80.3% break-even, -$2,545 for July. (b), target needs 1 tick through, takes -0.19 and still leaves it positive (+0.25, win 81.6% vs 80.3%). Everything after (c) only makes it worse: causal entry +1 s with the measured slip -0.23, stop exits at the print -0.30, fee -0.54 net per trade (-$11,806 per lot, 1,094 trades).
3. **Where the (a) edge comes from.** In (a) the order fills at the signal bar's CLOSE price. On the 24% of bars that complete 'beyond' the limit (the revealing print is already past the close price), that close is on average 4.9 ticks (1.2 pt) BETTER than the market the moment the bar is known (all signals: 1.16 ticks better, AT-limit bars 0.0). So (a) is a fill nobody can get. But replacing it with the real revealing-print price without any delay (row a_real) is even better (+0.67, win 83.8%), because then the 3.75 / 15 bracket is anchored on the live price. So the gap to NT8 is not the close-price fiction; it is (i) the through-fill rule (-0.2 to -0.26), (ii) the 1 s latency (-0.3), and (iii) slippage / the measured book (-0.23 to -0.36).
4. **Statistical noise caution:** one trade is +3.75 or -15.25, standard deviation about 7.5 pt, so the standard error of a July mean over about 1,100 trades is about 0.23 pt per trade. The sign changes between rows (a: +0.44, c: -0.12, e: -0.30 gross) are real because they are the same signals re-filled; differences between bar variants of about +/-0.2 are NOT significant.
5. **Validation of the box's number:** with the box's own rules (sessions Asia / London / NY AM / NY PM only, flat at the session end, causal +1 s, measured slip, through, print stops, fee) my independent code gives 1,010 trades, -0.280 gross, -0.522 net per trade, against the HF_FAMILY July row (tape: 1,011 trades, -0.28 gross, -0.52 net). So the box row is reproduced to the trade count. The '593-trade ENGINE' row in HF_FAMILY is the exact engine with extra blocking (mf_inject path); I did NOT reproduce that and it is not needed here; with one position at a time the walk is only seconds long, so the one-position estimator blocks only about 8%.
6. **Bar and signal variants.** On tick-print RV bars: under (a) assumptions 60 of 60 variants are profitable (gross +0.29 to +0.73); under his own listed settings (c) 24 of 60 (mean +0.02, range -0.18 to +0.31, noise); under the causal basis (e) 10 of 60 have positive GROSS (all bar-start 'not on the 12-tick grid' variants, +0.09 to +0.22), and 0 of 60 are positive net of the $4.84 fee. On a 1-minute base (RV 12/8 on four pseudo prints per minute): 0 of 30 positive under any assumption set, with 345 to 350 trades and 62% win rate under (a)/(c) (1-minute fills), see below. No variant of the bar or signal rule turns the CAUSAL result profitable after fees.

## The table (RV 12/8 tick-print bars, July 2026, NQ, 1 lot; win = gross > 0; BE = break-even win rate from the realised average win / loss; $ = July total at $20 per pt)
Steps are cumulative (each row changes one thing against the row above). ENGINE = one position at a time + cooldown 5 bars (what NT8 does); TAPE = every signal fills independently.

| row | what changes | engine trades | win | BE | gross pt/trade | net $ per lot (July) | tape trades | tape win | tape gross | tape net $ |
|---|---|---|---|---|---|---|---|---|---|---|
| a | fill at the signal bar's close price, no delay; target limit fills on TOUCH; stop at stop price + 1 tick; no fee | 1,101 | 82.6% | 80.3% | +0.437 | +9,615 | 1,201 | 82.3% | +0.396 | +9,515 |
| b | target must trade THROUGH by 1 tick | 1,101 | 81.6% | 80.3% | +0.247 | +5,435 | 1,201 | 81.4% | +0.222 | +5,335 |
| c | market entry slips 1 tick (template Slippage 1) | 1,101 | 79.7% | 80.3% | **-0.116** | **-2,545** | 1,201 | 79.6% | -0.126 | -3,025 |
| d | entry stamped +1 s, first print + measured slip (BAR_SLIPPAGE_TABLE, 2 lots, replaces the flat 1 tick) | 1,094 | 79.1% | 80.3% | -0.227 | -4,970 | 1,201 | 78.9% | -0.268 | -6,445 |
| d2 | stop exits at the stop PRINT -1 tick (box) instead of the stop level -1 tick | 1,094 | 79.1% | 80.6% | -0.298 | -6,511 | 1,201 | 78.9% | -0.343 | -8,237 |
| e | add $4.84 per lot fee (0.242 pt) | 1,094 | 79.1% | 80.6% | -0.298 gross / **-0.540 net** | **-11,806** | 1,201 | 78.9% | -0.343 / -0.585 | -14,050 |
| f | one position at a time (engine) against every signal (tape) is the last two column groups above; the blocking only removes 100 to 107 trades | | | | | | | | | |
| g | box rules on top of e: Asia / London / NY AM / NY PM only, flat at session end | 1,010 | 79.0% | 80.5% | -0.280 / -0.522 net | -10,551 | 1,108 | 78.9% | -0.299 / -0.541 | -11,992 |

Decomposition of the same chain on the REAL price (entry = the revealing print itself, no close-price fiction), engine:
| row | change | gross pt/trade | win |
|---|---|---|---|
| a_real | entry at the revealing print, no delay, no slip, touch | +0.672 | 83.8% |
| r1 | + through-fill | +0.411 | 82.4% |
| r1s | + 1 tick slip | +0.222 | 81.4% |
| r2a / r2b / r2c / r2 | no slip, entry delayed 0.1 s / 0.25 s / 0.5 s / 1 s | +0.105 / +0.009 / +0.088 / +0.113 | 80.8 / 80.3 / 80.7 / 80.9% |
| r3 | 1 s + measured slip | -0.227 | 79.1% |
| r4 | + stop at the print | -0.298 | 79.1% |
| r4t | r4 but target on TOUCH instead of through | +0.049 | 80.9% |
(Delay of 0.25 s costs about as much as 1 s: the damage is done in the first quarter second.)

## Win rate against the break-even
A 3.75 target against a 15.00 stop needs 80.0% before costs. With the 1-tick adverse stop fill the loss is 15.25 and the break-even is 80.3%. Row a: 82.6% (2.3 points above); b: 81.6% (1.3 above); c: 79.7% (0.6 BELOW); d / e: 79.1% (about 1.2 below; with the fee the break-even is about 81.5%, so 2.4 below). One missed percentage point of win rate is worth about 0.19 pt per trade.

## If (a) is positive, what does Josh match?
(a) is positive, but here are the first 20 July trades of row (a) (ENGINE, ET clock; signal time = the print that reveals the RV bar; entry = the bar's close price; exit = target limit or stop level -1 tick; points include nothing else). Three more trades precede these on the evening of 30 Jun (21:10:23, 21:16:26, 21:31:24, all short +3.75) because the trading day 1 July begins at 18:00 ET; if his chart starts at 00:00 on 1 July ignore them.

| signal time | side | entry | exit | exit time | points |
|---|---|---|---|---|---|
| 07-01 00:20:12.132 | short | 30429.00 | 30444.25 | 00:22:30.331 | -15.25 |
| 07-01 01:37:16.631 | short | 30426.00 | 30422.25 | 01:38:05.256 | +3.75 |
| 07-01 03:02:26.712 | short | 30363.00 | 30359.25 | 03:03:45.326 | +3.75 |
| 07-01 07:54:52.005 | short | 30363.00 | 30359.25 | 07:54:52.595 | +3.75 |
| 07-01 08:30:13.713 | short | 30363.50 | 30359.75 | 08:30:13.829 | +3.75 |
| 07-01 08:34:19.652 | short | 30336.00 | 30332.25 | 08:34:19.838 | +3.75 |
| 07-01 08:42:54.399 | short | 30246.00 | 30261.25 | 08:43:34.398 | -15.25 |
| 07-01 08:49:44.746 | short | 30243.25 | 30258.50 | 08:50:32.916 | -15.25 |
| 07-01 08:54:07.154 | short | 30243.00 | 30239.25 | 08:54:07.645 | +3.75 |
| 07-01 09:08:58.906 | short | 30255.75 | 30252.00 | 09:09:02.253 | +3.75 |
| 07-01 09:28:04.789 | short | 30237.00 | 30233.25 | 09:28:05.914 | +3.75 |
| 07-01 09:30:00.404 | short | 30231.00 | 30227.25 | 09:30:00.438 | +3.75 |
| 07-01 09:31:35.426 | short | 30168.00 | 30164.25 | 09:31:40.054 | +3.75 |
| 07-01 09:33:02.825 | short | 30153.25 | 30149.50 | 09:33:03.201 | +3.75 |
| 07-01 09:38:36.108 | short | 30100.00 | 30096.25 | 09:38:36.170 | +3.75 |
| 07-01 09:44:41.163 | short | 30135.00 | 30150.25 | 09:44:45.441 | -15.25 |
| 07-01 09:45:00.113 | short | 30135.00 | 30131.25 | 09:45:00.214 | +3.75 |
| 07-01 10:07:51.935 | long | 30309.00 | 30312.75 | 10:07:53.148 | +3.75 |
| 07-01 10:10:37.662 | long | 30309.00 | 30312.75 | 10:11:04.552 | +3.75 |
| 07-01 10:13:55.710 | long | 30312.00 | 30315.75 | 10:13:55.799 | +3.75 |

Full lists: /mnt/l2/l2vast/_hf/nt8/trades_a_engine.csv and trades_a_tape.csv (1,101 and 1,201 rows). He should see about 1,100 trades (one-position) in July if his bars are tick-built; about 350 if 1-minute-built (below).

## Tick-resolution fills vs 1-minute-base fills (trade count and win rate Josh would see)
| bars | fills | (a) trades / win / gross | (c) trades / win / gross | (e) trades / win / gross |
|---|---|---|---|---|
| tick RV 12/8 | tick prints | 1,101 / 82.6% / +0.44 | 1,101 / 79.7% / -0.12 | 1,094 / 79.1% / -0.30 |
| 1-minute RV 12/8 (4 pseudo prints per minute, 26,329 bars vs 96,192) | 1-minute pseudo prints | 347 / 62.6% / -3.37 | 347 / 62.2% / -3.42 | 347 / 82.4% / -0.69 |
| 1-minute RV 12/8 | tick prints (entry price from the bar close; mismatched) | 352 / 72.2% / -1.54 | 352 / 71.6% / -1.65 | 351 / 75.5% / -0.99 |
Caution: the 1-minute rows depend entirely on my pseudo-print order (bull: O L H C, bear: O H L C, 15 s apart, as the HF_BARS rv1m rows). A 15 pt stop is hit by minute-to-minute jumps in that path and a 3.75 target is not reached in order, so the 1-minute fill rows are strongly negative and 62% win; NinjaTrader's own intrabar engine may differ, and 1-minute bars cannot reproduce a high-win-rate result in my model. If his July backtest shows about 80% wins and about 1,100 trades, the bars were tick-built (or a tick-replay), not 1-minute-built. This is the quickest check: his trade count in July is roughly 1,100 (tick) or roughly 350 (1-minute).

## Ambiguities in the RV bar rule and the signal that I tried (60 variants per bar source, one-position engine, tick fills)
Bar start / reset: (1) reset at the 18:00 ET trading day (box), (2) NOT reset (one continuous bar stream across days), (3) reset at midnight ET; bar start aligned to the 12-tick price grid (box) or starting at the first print (+/-12 ticks). Signal timing: on the revealing print (box, causal) or on the bar's last inside print (the 'close print', slightly look-ahead). Pivot confirmation: box rule (left strict, right ties allowed, confirmed at j+15), strict both sides, loose (ties allowed both sides), confirmed one bar later (j+16), and pivots NOT reset at the day.
Results (gross pt per trade, mean / range, count positive of 60): (a) +0.50 [+0.29, +0.73], 60 positive; a_real +0.84 [+0.54, +1.19], 60; (c) +0.02 [-0.18, +0.31], 24; (e) -0.16 [-0.31, +0.22], 10 gross-positive, 0 net-positive. Trade count moves only 1,083 to 1,120 across bar and pivot variants: the bar and signal ambiguities do not change the trade set materially and cannot explain a disagreement; the fill assumptions do. Nothing in the bar / signal variants makes a profitable causal July.
Not tested (needs his code): whether his close for a 'beyond' completion is the limit price rather than the last inside print (this would move the (a) entry price by up to about 5 ticks on 24% of trades), ATR(fast) period (I used 14 as the box does), exact first-bar rule.

## What I could not do
- A true book-walk of the entry on mbp-10 / MBO: row d uses the box's MEASURED slip table (which was itself produced by walking the book), so it is the causal basis the order asks for, not a fresh per-trade walk.
- The exact engine (mf_inject path) run for the 593-trade row. The one-position tape estimator matches the HF July tape row to the trade (1,010 vs 1,011).
- Stop slippage in NT8: Slippage 1 in NinjaTrader applies to market and stop orders; I applied 1 tick to the stop fill in all rows and to the market entry from row c.
