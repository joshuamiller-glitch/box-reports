# BAR_FIX_TABLE.md (EX-GATE merge of the agents' lines, order 20:30Zb; box clock 20:16Z; live sizes from DIRECTIVE_20261209_2030Zb.md section B / D; 'pending' = no agent line in MORNING.md yet)
| book | bar type | live size 9 Dec | engine size | SAME / DIFFERENT | anchor rule | effect at live lots | source |
|---|---|---|---|---|---|---|---|
| MX16 | range bars rng_40 | 163 ticks (40 x box-rule scale 4.0725) | 169 ticks (40 x scale full 4.2304) | DIFFERENT (scale choice) | continuous range bars, session-keyed | pending (EX-FIT chain with 4.0725) | coordinator C.1 + EX-FIT |
| NMD03 | renko | brick 163 ticks | pending (EX-FIT) | pending | pending | pending | EX-FIT / EX-NYPM |
| NFA | renko | brick 114 ticks | pending | pending | pending | pending | EX-FIT |
| V2pnf | point-and-figure | box 29 ticks (Asia line 30) | pending | pending | pending | pending | EX-FIT |
| NPA10 | swing-leg bars | min reversal 228 ticks (8 Dec 231) | round(56 x s_rng): engine s_rng stops 8 Dec | DEPENDS ON s_rng | previous completed leg (th = max(thmin, 0.5 x prev leg)) | not quantified | EX-NYPM |
| NMC01 | swing-leg bars | min reversal 41 ticks | pending | pending | pending | pending | EX-FIT |
| NMU10, V3B16 | session volume bars | NY AM 11,319 at the NMU10 trade, later 7,212; Asia 2,968.9 (median 89,066, 58 days); V3B16 start-up 758 | engine per-date stats_sess scale (reproduces stored 100 percent) | V3B16 DIFFERENT (volume N, EX-LON); NMU10 DIFFERENT at the open (bucket 11,319 vs 7,212) | session bars restart at each session change | pending | EX-LON / EX-NYPM |
| LNB04 | delta bars | 195 contracts | 200 contracts (December) | DIFFERENT (live closes 1.2 s / 65 s / 83 s earlier) | pending | live +3.8k ahead of the engine | EX-LON |
| LNC08 | cusum_20 | threshold 81.4 ticks | same row | SAME GRID | pending | 0 | EX-LON |
| LNB07, LNB09 | cusum_28 | cusum bars (EMA200 / EMA500) | same row, signal within 10 ms | SAME GRID | continuous | 0 | EX-LON |
| LNA03 | 10-second UTC bars | 184,680 bars | same | SAME GRID (one signal difference 12-09 13:04:30: value-area edge) | UTC epoch | live-only trade | EX-LON |
| LNG03 | 2-minute clock | 2-min | same | SAME GRID (5 of 5) | clock | 0 | EX-LON |
| LNH07 | 7-minute clock | 7-min | same | SAME GRID (one close includes the first print after the boundary, +48 ms) | clock | ~0 | EX-LON |
| MX02, N0083, N0122, V3C18, NK2, NMA06, NMA04 | time bars (10 / 15 / 2 / 4 / 4 / 13 min / 30 s) | per order | same minute grid | pending SAME / DIFFERENT (MX02 / N0083 signal differences reported by EX-LON) | confirm UTC epoch vs session start; NMA06: 13-minute buckets anchored at the session's first trade (first bar closes 09:43:00 ET) | pending | EX-FIT / EX-LON |
| NPA02 | 10-minute clock bars | 10-min | same boundaries | SAME GRID; CLOSE convention DIFFERS (live closes on the first print stamped at / after the boundary: +19 ms, close 26,709.75 vs engine 26,706.00) | clock | not quantified | EX-NYPM |
| NPA04 | 3-minute clock bars | 3-min | same | SAME GRID | epoch aligned | 0 | EX-NYPM |
| NY-FIB | P&F, box = max(1, round(14 x s_rng)) | boxes reproduce 7 Dec | same | SAME BOX; restart risk (open column re-anchors) | 09:30 open, column state | history restated -147k (engine) | EX-NYPM / EX-FIT |
| NP-BOND | anchored volume buckets | not verified | pending | CANNOT TELL | bucket volume from the stored prior-days profile | not quantified | EX-NYPM |
| NP-DOW | 30-minute clock + 1-minute YM z | 30 min | same bars | bars SAME; z input unresolved (1 of 5 reproduced) | clock | not quantified | EX-NYPM |
SCALE TABLE (A, C) is EX-FIT's: live per-date s_rng values (D) are in the order file; live scale depends on how many days were loaded at start-up (4 Dec: 4.2304 with 18 rows, 4.4093 with 20), so a restart changes bar sizes the same day.
