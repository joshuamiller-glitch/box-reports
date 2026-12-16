# Questions for the relay, lead, 21:00Z (v26; research only)
No-chase reads (EX-GATE, NO_CHASING_READS_EXGATE_v1b.md) coded with these choices (first reading taken; a change = rebuild in 10 s and rerun of the affected runs):
1. RSI Wilder smoothing started at zero: a first candle with no change gives RSI 50; zero losses with positive gains give RSI 100. Confirm.
2. ATR14 for ATRX: the Supertrend form (simple mean of the first 14 true ranges, then Wilder). Confirm.
3. 3BARS: FOUR closes rising (three up-moves in a row). Your text: 'the last three candle closes each higher than the one before'. Is it three closes (two up-moves) or four closes?
4. STOCH and ATRX are 0 (pass) until their windows exist. Confirm.
5. Flow reads: sum over the last N finished 1-minute rows of large-K buy volume minus sell volume; an empty / tape-missing row counts 0 and an empty LAST row passes. Confirm.
