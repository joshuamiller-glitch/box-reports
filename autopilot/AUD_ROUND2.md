# AUD_ROUND2: audit of IRX round-two sets (H002 H003 H011 H012 H016 H017 H019, F005 F006 F018 F019), 29 Nov 2026

Research only. Exact-engine trade files read directly; checks below. Scratch scripts not kept on this page.

## TABLE FIRST (plain words)

| set | verdict | one line |
|---|---|---|
| IRX_H011 (Asia wrenko_20 fib15 25/90) | STANDS as a bookkeeping-clean LEAD; LEVEL NOT CONFIRMED | No artefact found. But (1) it is the same book as H012, (2) a tick-tape re-score gives only about half the engine net, (3) weekly DD $14.3k is a weekly-sum number: the trade-by-trade DD is $24.5k. |
| IRX_H012 (trend_20 fib15 25/90) | WITHDRAWN as a separate book | 2,863 of its 2,881 entries are H011's entries (same signal seconds, same net within 3%). Count H011 + H012 once. |
| IRX_H002 (mom_20 vwap 25/150) | STANDS (clean), weak recent | Clean; weekly DD $49.5k (trade DD $56.2k); 2026 much weaker than 2025. |
| IRX_H003 (vsess_200 profile_va 25/150) | STANDS (clean) | Clean; weekly DD $22.1k (trade DD $32.1k); beats nulls on the tape; tape re-score about half of engine net. |
| IRX_H016, H017, H019 | STANDS (clean), nulls UNCHECKED | Bookkeeping and look-ahead tests clean; H017 DD $35k weekly, 232 stops. |
| IRX_F005, F006, F018 | STANDS (clean), nulls UNCHECKED | Same tests, all clean. |
| IRX_F019 (NY, dlt_70 mvote 20/60) | STANDS (clean), nulls UNCHECKED | 8,679 trades, $598k, 1,770 stops at 20/60; same tests clean; very high frequency, so fill quality dominates (not tested). |

## What was tested (all eleven sets unless noted)

1. Trade bookkeeping from the engine trade files: no overlapping trades; no duplicate entry second or signal second (0 on all); every trade gross = lots x side x (exit - entry) x $20 (0 exceptions); net = gross - $2.36 fee on every trade; stop trades charged at the stop level plus slippage (H011 mean -88.6 pt, worst -93.0 on a 90 pt stop; 25/150 sets -148.4 / -151.9; F019 -58.7 on 60); largest 20 winners are all exactly the target ($1,003); largest 20 losers of H011 are 20 stops (-$72.9k together).
2. Same event not counted twice across months or segments: no repeated signal second. The weekly DD figures on the results page are reproduced exactly (H011 $14,285, H002 $49,473, H003 $22,133, H016 $21,781, H017 $35,215, H019 $12,801).
3. Look-ahead (prefix invariance): for each cell I re-ran the real trigger on the stored bar row cut at 30%, 60% and 85% of the bars and compared with the full run restricted to the same bars: 0 differences over 102,507 (H011), 102,450 (H012), 111,157 (H002), 89,829 (H003), 12,967 (H016), 110,281 (H017), 10,282 (H019), 16,482 (F005), 8,711 (F006), 15,614 (F018), 129,044 (F019) signals. The wick-renko and trend-renko bar kernels themselves passed the earlier truncation gate (BAR_LOOKAHEAD_GATE.md). The box size uses a 20-day trailing median of the daily range with the current day excluded (one constant, the first-60-day median, enters the normaliser: it scales every box equally and is a negligible look-ahead in the first months only). The fib15 lines come from fractal pivots confirmed 2 bars later; no repainting found.
4. Entry price against the tape (500 random trades each, H011 and H003, IR2 tape): 93% / 88% of entries lie inside the printed range of the entry second +-2 s (+-0.5 pt). The misses are of two kinds: about 20 of 500 are 0.6-1 pt worse than any print (book walk on 2 lots, as designed) and about 20 are 240-330 pt off, which is the quarterly contract spread (the IR2 tape holds one contract per month; the engine can be in the other contract in roll weeks): a tape-file artefact, not an engine one. Target exits reached on the tape in 98% of the sample; stop exits reached in 98-100%; a handful of trades show a 91+ pt excursion before a non-stop exit (the same roll weeks).
5. Nulls on the tick tape (1 lot, market entry at +1 s, 0 delay, exit at the bell, 20 date shifts of 1-10 days and 20 random-side draws, this is the IR2 simulator, not the engine): H011 real +$91.2k vs date-shift median -$60.2k / best +$4.5k and random-side best -$20.1k (p 0.048, the minimum possible); H003 real +$57.3k vs best shift +$25.4k, random-side best +$55.3k (real still highest, p 0.048); H002 +$108.3k vs best shift +$64.6k and random-side best +$19.5k. The edge is not an accident of the engine; it beats shuffled timing and shuffled side.

## Why the size is not an artefact, and what is still wrong with it

- H011 trades 2,880 times with 72% winners at 25 pt and 307 stops: 678 bell exits lose $406.6k in total (191 winners among them), 1,888 targets win $1.89M, 307 stops lose about $1.1M. 33 of 42 months positive, three best months 33% of net. Entry trade count rises each year (282, 535, 792, 1,271) and 2026 holds 52% of net ($200.8k of $385.0k) and 185 of 307 stops.
- **Engine vs tape gap (unexplained):** the tape re-score gives $91.2k at 1 lot (so about $182k at 2 lots, after $4.84 per lot fees and slippage) against $385.0k in the engine (fee $2.36 per 2-lot trade, about $21k of the difference at $4.84 per lot). H003 the same way (about $115k vs $213k); H002 about equal ($217k vs $238k). Part is fee and slippage convention; I could not account for the rest. Until reconciled, treat the engine net as an upper estimate and size packs from the tape number.
- **DD definition:** the page's "weekly DD $14.3k" is the max drawdown of weekly sums. H011 closed-trade DD is $24.5k, daily $20.8k, worst day $13.1k.
- **Opening-print trades:** 829 of 2,880 entries are in the 18:00 ET hour, and 139 in the first three seconds of the session (net -$14.7k): fill-model risk at the reopen.
- H011 = H012 (same trade stream); H011 and H012 are not independent confirmations. Round-two selection is weak (p <= 0.35 at both cuts) and the best of 19 cells on a high-frequency row is picked.

## Owners

- IRJ_TEN.md / IRJ (ten-book mix): count H011 and H012 once; use trade-level DD alongside weekly DD; flag H011's net as engine-only until the tape gap is explained.
- IRX_: reconcile engine vs tape for H011 / H003 (fee convention $2.36 vs $4.84 per lot, slippage, reopen fills) and re-run the shuffled null on the engine for H011 if wanted. Nothing found that needs a code fix.
