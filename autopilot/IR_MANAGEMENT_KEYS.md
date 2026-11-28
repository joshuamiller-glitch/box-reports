# IR_MANAGEMENT_KEYS (W-SUNDAY-LS, inverted-R track, orders 1908Z + 1911Z): the management-of-the-loser layer, ONE value per key, written down before any scoring

Design goal (1911Z): the far stop is only the safety backstop; a book's management set is picked by FEWEST FULL STOPS first (full stops per 100 trades and per month; aim < 1 per 100), then max DD, then income. Manager code: code/th_ls/ir_mgr.py (class IR, on the dx_algo hook), entry-side gates code/th_ls/dx_algo_ir.py, builder code/th_ls/ir_build.py. Every loser leaves under a NAME (exit_name): ExAlgoAll_<key> or the far stop `Stop` (= FULL STOP when the loss >= 0.75 x the stop).

| key | value (fixed) | definition |
|---|---|---|
| ts | 30 min | time scratch: 30 min after the fill and not at target: in profit / flat -> stop to entry; under water -> leave at market when price is back at entry or better |
| tstop | 60 min | hard time stop: still open 60 min after the fill -> leave at market |
| spd | 60 s, 0.25 R | adverse-speed cut: price moved >= 0.25 x the stop against the trade within the last 60 s and the trade is under water -> leave at market |
| scr | worst -0.4 R, back to -0.1 R | scratch after an adverse move |
| struct | buf 1.0 pt | structure break: price beyond the extreme of the 5 one-minute bars before the signal (low for a long, high for a short) by > 1 pt against -> leave at market |
| xs | k 1.5 sigma | screens: under water by >= 0.1 R and ES, RTY (YM) each >= 1.5 sigma against since entry (2 valid) -> leave at market (xi family starts 2023-09) |
| part | -0.33 R, half the lots | partial cut: at open <= -0.33 x the stop sell half the lots at market (needs >= 2 lots) |
| stuck | 30 min, best < 0.25 R | existing key |
| cutat | 15 min, open <= -0.5 R | existing key |
| cool | 15 min | no entry (any side) within 15 min after a full stop |
| kmax | 2 | no entry after 2 managed losses in the session (ET day from 18:00) |
| dcap | 1 | no entry after 1 full stop that day |
| L1 | part + struct + tstop | layered defence, exits |
| L2 | L1 + xs + cool + kmax + dcap | layered defence + entry-side prevention |
| L3 | L2 + ts + spd | all |
Still to add when the candidate cells exist (W-PLAN-AS): entry-side trend (no fade against a trend day: signed move since the day open >= 0.5 x the session's forecast range) and vol (no entry above 1.5 x the book's causal median volatility) as events filters.
Rows: books that are already inverted-R in the live mix: NY-NODE 90/30, LO-CRUDE 90/30, NP-MACD 90/30, NP-YM 80/40, LO-ZB 120/60; sets TL3_DX_<S>_<tag>_ir_<code>_M (the book's stream on its own bracket, live Trade Health as live) vs the live mix as run; 42 months (xs, L2, L3 from 2023-09).
