# HF_NT8_ENTRY: limit entries and larger targets on the RV 12/8 swing-break template (order 1505Z item 5)

Written by EX-NT8. Research only. Code: code/hf/hf_nt8_entry.py (run), code/hf/hf_nt8_entry_report.py (tables). Tables: autopilot/HF_NT8_ENTRY.csv (564 rows: every config x window), HF_NT8_ENTRY_months.csv. Per-signal rows: /mnt/l2/l2vast/_hf/nt8e/.
Basis: NQ prints 2023-04 to 2026-11-13 (44 months, data end 13 Nov 2026), RV 12/8 tick bars, swing 7/15, VWAP on, vol regime on, cooldown 5, all hours (no session flatten; flat at the trading-day end), one position at a time. CAUSAL: signal known at the revealing print, order stamped +1 s, targets need 1 tick THROUGH, stops exit at the print -/+1 tick, fee \$4.84 = 0.242 pt. Market entry = first print + measured slip. The market row reproduces the earlier July result to the trade (1,094 trades, -0.298 gross, -0.540 net). Net columns include the fee; win rate = gross > 0; BE = break-even win rate from the realised average net win / loss (so it includes the slipped stop and the fee).

## ANSWER FIRST
1. **No entry style makes the template positive on the causal basis. A limit entry at the signal bar's close cuts the loss by about a third but it is still negative every window.** All history, 3.75 / 15, net per FILLED trade: market -0.86; limit at close, cancel 10 s -0.62; cancel 1 s -0.63. July 2026 (the anomalous month): market -0.54, limit -0.35 (N=10). Win rate of the filled limit trades is 78.5% against a break-even of 81.7%; market is 77.3% against 81.8%. So the limit fill is about 1.2 points of win rate and about 0.24 pt of gross better than the market entry, which is worth about 0.24 pt per trade, but the bracket needs 81.7% net and nothing gets there.
2. **Adverse selection is small here, not the killer.** The filled limit trades win 78.5% against 77.3% for market entries, i.e. no worse (the price that comes back to the close price is not the price that keeps running through it). What changes is the number of fills: a 1 s cancel fills 61% of signals, 3 s 74%, 5 s 79%, 10 s 84%, 30 s 90%, 60 s 92% (all history; July 59 / 73 / 79 / 84 / 89 / 92%). The unfilled signals are not losers or winners in a systematic way, so net per signal falls as fills rise: net per signal (unfilled = 0) is best at the shortest cancel only because it trades least: N=1 -0.39, N=3 -0.47, N=5 -0.51, N=10 -0.52, N=30 -0.55, N=60 -0.57, market -0.86 (all history, per signal).
3. **Best win rate x frequency product: the market entry** (win 77.3% x fill 100% = 0.77), then limit N=60 (0.724), N=30 (0.703), N=10 (0.658), N=5 (0.617), N=3 (0.580), N=1 (0.483). Among limit styles, the longest cancel (60 s) has the best product and market is better again, but it also has the worst net per fill; no style has a positive net. The limit offset of 1 tick better than the close fills less (N=10: 81% vs 84%) and does not help (net per fill -0.62 against -0.62).
4. **Larger targets with the same 15 pt stop do not rescue it on the causal basis over history.** Net per trade, market entry, all history, stop 15: t3.75 -0.86 (win 77.3% vs BE 81.8%), t5 -0.85 (72.6 vs 76.8), t7.5 -0.75 (65.1 vs 68.4), t10 -0.80 (58.5 vs 61.7), t15 -0.83 (48.9 vs 51.6). The win rate is always about 3 points under the break-even; the shortfall is roughly constant across target size (it is the fill friction, about 0.6 pt gross per trade, plus the 0.24 pt fee). The best cell in the whole grid is (t15, s30) at -0.70 and (t15, s22) -0.70 (all history), -0.64 / -0.68 in L6M. The 3.75 target is not special; it is only the smallest loss per win.
5. **July 2026 is an outlier month, not the rule.** Of the 44 months, the market 3.75 / 15 has a positive gross in 6 and a positive net in 1; the limit (N=5 / N=30) is net-positive in 4 / 6 months (best July 2023). In July 2026 alone the wide brackets are positive on the causal basis: market (t15, s30) gross +0.45, net +0.21; (t7.5, s30) net +0.08; limit N=10 t15 / s15 net +0.085 per fill (win 52.0% vs BE 51.7%). They are positive in July only and negative in the other months, L6M and L3M. Do not use July alone.
6. **Stacks:** EX-HF has not delivered finalist stack signal lists to me yet; the code takes any signal list (see the end). Run it on those as soon as they appear; the template result says to expect the same sign (limit entry about +0.24 pt better, still under break-even).

## Limit entry at the signal bar's close, 3.75 / 15, causal (limit placed +1 s, fills when a print trades THROUGH it by 1 tick, fill at the limit; if the market is already through at placement the fill is the first print)
All history (17,000 to 17,700 signals; one position at a time):
| entry | cancel N s | fill rate | win of filled | BE win | gross / filled | net / filled | net / signal (unfilled = 0) | win x fill | fills per day |
|---|---|---|---|---|---|---|---|---|---|
| market (causal, measured slip) | none | 100% | 77.3% | 81.8% | -0.616 | -0.858 | -0.858 | 0.773 | 18.5 |
| limit at close | 1 | 61.5% | 78.4% | 81.7% | -0.384 | -0.626 | -0.386 | 0.483 | 11.8 |
| limit at close | 3 | 73.9% | 78.4% | 81.7% | -0.387 | -0.629 | -0.465 | 0.580 | 14.0 |
| limit at close | 5 | 78.8% | 78.3% | 81.7% | -0.404 | -0.646 | -0.509 | 0.617 | 14.9 |
| limit at close | 10 | 83.8% | 78.5% | 81.7% | -0.376 | -0.618 | -0.518 | 0.658 | 15.7 |
| limit at close | 30 | 89.6% | 78.5% | 81.7% | -0.375 | -0.617 | -0.553 | 0.703 | 16.6 |
| limit at close | 60 | 92.3% | 78.5% | 81.7% | -0.373 | -0.615 | -0.567 | 0.724 | 17.0 |
| limit 1 tick better | 1 / 10 / 60 | 57% / 81% / 91% | 78.4 / 78.5 / 78.5% | 81.7% | -0.390 / -0.379 / -0.376 | -0.632 / -0.621 / -0.618 | -0.361 / -0.504 / -0.563 | 0.448 / 0.637 / 0.715 | 11.0 / 15.2 / 16.8 |
| limit at close, TOUCH fill (label) | 1 / 10 / 60 | 66% / 86% / 93% | 78.6 / 78.5 / 78.5% | 81.7% | -0.353 / -0.373 / -0.370 | -0.595 / -0.615 / -0.612 | -0.392 / -0.529 / -0.571 | | |

Windows (3.75 / 15, net per FILLED trade, market | limit N=10 | limit N=1, fill rate for N=10; win of filled limit N=10 in brackets):
| window | market | limit N=10 | limit N=1 | N=10 fill rate | N=10 win (BE) |
|---|---|---|---|---|---|
| July 2026 | -0.540 | -0.346 | -0.309 | 83.5% | 80.0% (81.8%) |
| earlier half (before 2025-10) | -0.902 | -0.656 | -0.702 | 84.0% | 78.2% (81.7%) |
| later half (2025-10 on) | -0.816 | -0.581 | -0.553 | 83.7% | 78.7% (81.7%) |
| L6M (to 13 Nov) | -0.858 | -0.656 | -0.565 | 83.8% | 78.4% (81.8%) |
| L3M | -0.779 | -0.698 | -0.582 | 83.8% | 78.1% (81.8%) |
| all | -0.858 | -0.618 | -0.626 | 83.8% | 78.5% (81.7%) |
Net per signal (unfilled = 0), same windows, market | N=10 | N=1: July -0.540 | -0.289 | -0.181; later half -0.816 | -0.486 | -0.335; L6M -0.858 | -0.550 | -0.338; L3M -0.779 | -0.584 | -0.359; all -0.858 | -0.518 | -0.386. Every cell negative. All 44 months in HF_NT8_ENTRY_months.csv.

## Larger targets, stop 15 (and neighbours), causal market entry: win rate against break-even, net per trade
All history (net per trade after fee; win | BE in brackets):
| target | stop 8 | stop 15 | stop 22 | stop 30 |
|---|---|---|---|---|
| 2 | -0.873 (75.1 | 83.4) | -0.875 (85.0 | 90.0) | -0.885 (89.2 | 92.8) | -0.899 (91.7 | 94.5) |
| 3.75 | -0.853 (64.5 | 71.5) | -0.858 (77.3 | 81.8) | -0.935 (83.0 | 86.6) | -0.938 (86.9 | 89.6) |
| 5 | -0.844 (58.6 | 64.9) | -0.849 (72.6 | 76.8) | -0.907 (79.3 | 82.6) | -0.921 (83.8 | 86.5) |
| 7.5 | -0.793 (49.8 | 54.7) | -0.751 (65.1 | 68.4) | -0.795 (73.0 | 75.7) | -0.861 (78.4 | 80.7) |
| 8 | -0.810 (48.2 | 53.1) | -0.784 (63.6 | 67.0) | -0.814 (71.8 | 74.5) | -0.853 (77.4 | 79.7) |
| 10 | -0.874 (42.6 | 47.3) | -0.804 (58.5 | 61.7) | -0.760 (67.5 | 69.8) | -0.800 (73.7 | 75.7) |
| 15 | -0.897 (33.5 | 37.3) | -0.829 (48.9 | 51.6) | -0.701 (58.7 | 60.5) | -0.698 (65.8 | 67.3) |
Gross per trade is -0.46 to -0.70 in every cell. The break-even column is for the stop-slip + fee version of each bracket (stop loss includes 1 tick + the print overshoot); the gap win minus BE is -2 to -9 points everywhere, narrowest for the widest brackets (15 / 22: -1.8; 15 / 30: -1.5). Wider brackets lose less per trade only because the fixed 0.6 pt friction is spread over a larger payoff, which is the usual 'costs are smaller against a bigger target' effect; none reaches break-even. L6M is the same pattern (best cell t15 / s30 -0.643, t15 / s22 -0.677). July 2026 alone: (t15, s30) +0.208, (t7.5, s30) +0.079, (t8, s30) +0.083, (t15, s22) +0.088, (t10, s22) +0.052 net; the 3.75 / 15 is -0.540.
Same stop 15 with a limit entry (N=10) - net per FILLED trade all history | L6M | July: t3.75 -0.618 | -0.656 | -0.346; t5 -0.597 | -0.639 | -0.314; t7.5 -0.573 | -0.553 | -0.031; t10 -0.532 | -0.634 | -0.095; t15 -0.640 | -0.514 | +0.085. Win vs BE: t7.5 65.8 vs 68.3, t10 59.5 vs 61.6, t15 49.4 vs 51.5 (all history).

## Interface for the stacks
code/hf/hf_nt8_entry.py: run_all(st, B, bi, sd) takes (a) the print stream st {ts, px, sz, td, mm}, (b) a bar dict B {R: revealing print index, E, c: bar close in ticks, td, code} and (c) signal bar indices + sides, and returns one row per signal x config (market grid, limit offset 0 / 1 x N 1..60 x bracket). For EX-HF's finalist lists I need per signal: revealing-print timestamp (ns), side, bar close (ticks), bar index (for the 5-bar cooldown). Not yet run on stacks: none had been delivered when this ran (2026-11-30 15:30Z).

## Caveats
- Limit fills use the print tape only (no queue position): a print AT the limit is not a fill (through mode); touch mode is the labelled optimistic variant; real passive fills sit between the two, behind the queue.
- A pending limit does not block later signals while unfilled; a filled position blocks (same as the market engine). If the limit was filled the walk starts at the next print.
- Unfilled orders count as 0 (no opportunity cost). The unfilled signals are not scored, so net per signal understates nothing but also says nothing about what those signals would have earned.
- All-hours trading with no session flatten (NT8 style), different from the HF box (sessions + flatten); all-history net per trade here is -0.86 market against the box -0.83, the same.
