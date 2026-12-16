# Questions for the relay, lead, 16 Dec ~19:15Z (v25; research only)
Trend-read module (EX-GATE, TREND_READ_MODULE_EXGATE_v1.md) coded your definitions; six points your text left open. Gated runs START NOW with these choices (to keep the box busy); a correction means a rerun of the affected reads, so please confirm or correct soon:
1. Supertrend first state set at the candle where the first ATR exists (candle P); state 0 (no read: passes) before; up if close >= the candle middle.
2. A flip compares the close with the CURRENT candle's ratcheted band (usual form), not the previous candle's.
3. In Hull, ZLEMA, Squeeze and MACD an exact tie keeps the previous state.
4. EMAs seeded with the first value (no SMA seed, no bias adjustment).
5. Prices are RAW front-contract prices (the export), not back-adjusted: every read sees the 14 roll-day jumps and a state can flip on a roll day. Does the live app compute its reads on a continuous (adjusted) series?
6. A candle with no 1-minute bar does not exist: the indicator runs across breaks and weekends as one series (the live app too?).
Also: EX-GATE has NOT compared his Supertrend 70 x 1.5 on 3 / 15 min with the live app's own state; any live read log (time, state) for a few days would let us check.
