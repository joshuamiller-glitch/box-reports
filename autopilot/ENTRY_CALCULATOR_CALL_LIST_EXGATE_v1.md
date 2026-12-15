# ENTRY_CALCULATOR_CALL_LIST_EXGATE_v1 (EX-GATE; the one place that lists every call the strategy must make into the entry input calculator, and what to restore after a restart; research only)
Code: outputs/code/live_input_calc.py (the Python twin; the C# LiveInputCalc.cs is its line-for-line translation, posted next). Times are UTC .NET ticks (long, 100 ns since 0001-01-01) for every call.
## Calls
| call | when | arguments (types) | notes |
|---|---|---|---|
| OnNqPrint(ticks, price, size, aggressor) | on EVERY NQ trade print, in arrival order | long, double (points), int (contracts), int +1 = buyer-aggressor (lifted the ask) / -1 = seller-aggressor (hit the bid) | aggressor = the exchange side flag of the print (NOT the tick rule); a print with unknown side: send -1 or skip it and tell me (the tape inputs read the side) |
| OnNqQuote(ticks, bidPrice, bidSize, askPrice, askSize) | on every change of the NQ best bid or ask (price or size) | long, double, int, double, int | top of book; sets depth level 0 sizes |
| OnNqDepth(ticks, side, level, price, size) | on every change of one depth level (levels 0..9; level 0 = best) | long, int side 0 = bid 1 = ask, int level 0..9, double price, int size | the size at that level AFTER the change (not the delta); a level that disappears: size 0. The book sums use sizes of levels 0..4 and 0..9; if the platform gives fewer levels, the missing sizes stay 0 and bk_imb5 / bk_imb10 are wrong: tell me |
| OnOtherPrint(market, ticks, price) | on every ES and every RTY trade print | string 'ES' or 'RTY', long, double | last-trade price (training used the quote mid of the 1-second table: the distance is small, see the NY AM page) |
| OnTradeOpened(session, book, side, entryTicks) | when the strategy sends / fills an entry (any book of the session), including entries that were skipped or halved by a flag if you want them counted as the bare replay does | string 'NY_AM' / 'ASIA', string book name as in the trade log, int +1 / -1, long | EXTENSION to the agreed interface: the desk-state inputs count trades that are still open |
| OnTradeClosed(session, book, side, entryTicks, exitTicks, lots, stopPts, realisedUsd) | when a trade is closed | as above, int lots, double original stop in points, double realised USD | stopped = realised points per lot <= -0.95 x stopPts; R = points / stopPts (training used the bare replay result; live managed exits differ: DS_* can only be approximated) |
| Inputs(signalTicks, book, side, riskPts, targetR) | once, at the signal second (the second the book decides to enter), before the order | long (the signal second, whole second), string, int +1 / -1, double (original stop distance in points), double (target / stop; double.NaN if no target) | returns double[] in the pack's order; Names gives the same order |
## Rules
- ORDER of events with the same timestamp: any order is fine for prints, quotes, depth and ES / RTY (the calculator only reads the state at whole-second labels); but an event must be delivered with its own exchange time (not the arrival time), and events must not go backwards by more than a few ms.
- LABELS: a print or quote at time t belongs to the second label ceil(t); the state at label L = all events with time <= L. Inputs(signalTicks) reads the labels <= signal second - 1 for the tape, mid, book, cross and levels groups, the mid at the label = signal second for the trail and move inputs, the clock at signal + 1 s.
- Call Inputs after every event with time <= the signal second has been delivered. Events with time > signal second may already have arrived: harmless.
- The calculator never reads files, the clock or the network; it is deterministic.
## What must be restored after a restart (replay these BEFORE the first signal; the same calls, in time order)
| group | replay window | why |
|---|---|---|
| tape (tape*, S6-S9, tape_volrate) | NQ prints of the last 65 minutes (1,801 s are read for volrate; 300 s for the rest; the extra minutes cover the 1-hour windows below) | exact print times |
| mid, moves (mid_ret*, mid_range300, mid_sd, mv_sp5/15/60) | quotes of the last 65 minutes (mv_sp60 reads the mid 3,600 s back) | per-second mid |
| book (bk_*) | the last 65 minutes of quotes and depth changes (bk_pull5 reads 5 s back; the staleness rule needs the last update) | state age |
| cross-market (xm_*) | ES and RTY prints of the last 65 minutes (the 1-hour sigma reads 3,601 labels; xm_nq_z30 reads NQ mid for 3,601 labels) | sigma window |
| trails, SMA, ATR (avg_*, atr_rel, with_trail_*, dist_*, flip_*, agree_n) | per-second mid back to the LAST gap of at least 3 hours, and at least 18 hours so the 15-minute ATR has 70 bars (and 10 hours for the 200-bar 3-minute SMA; 50 hours for the 15-minute SMA, not used by an input); in practice replay from the previous trading day's start (the Sunday open for a Monday) | the trail state is path dependent: it needs all bars since the last reset |
| S1_er20, S2_range2R | NQ prints of the last 150 minutes (21 five-minute closes + 2 minutes) | 1-minute trade bars |
| levels (lv_d_*) | NQ prints from the start of the prior RTH session (09:30 ET of the previous trading day) through now: at least 48 hours back, i.e. the Globex day since 18:00 ET and the prior day's RTH 09:30-16:00 ET | prior-day high / low / close, overnight high / low, VWAP, RTH high / low |
| desk state (DS_*) | every OnTradeOpened / OnTradeClosed of the current trading day (ET date of entry + 6 h) of the session, with their open / closed state | counters |
Contract rolls: the levels are not adjusted for a roll; on the roll day the levels are inconsistent with training (those days were flagged and excluded); replay only the front contract's prints.
