# AUD_FSETS: audit of IRX_F001 F024 F028 F030 F031 and ladder cells IRL_N9_20_100, IRL_NP_20_150, IRL_N6_25_200, IRL_A6_15_200 (agent AUD, 29 Nov 2026)

Same kit as AUD_ROUND2.md. Research only.

## TABLE FIRST (plain words)

| set | verdict | numbers (engine, 2 lots, 42 months) and the one thing to know |
|---|---|---|
| IRX_F001 (NY, vsess_30 mvote 25/90) | STANDS, DECAYING | 2,353 trades, $311.9k, weekly DD $25.6k (trade DD $26.7k), 327 stops. Tape re-score 1 lot x2 = $298k (agrees). Beats date shifts (best +$11k vs real $149k) and random-side (best $99k vs $149k). But per year: 2023 $88.7k, 2024 $100.4k, 2025 $92.1k, 2026 (10 months) $30.7k: the edge has fallen to about a third in 2026. |
| IRX_F030 (Asia, same cell, 12/60) | LEAD | 2,517 trades, $130.4k, weekly DD $19.0k (trade DD $25.0k), 253 stops. Tape x2 = $92k (70% of engine). Beats both nulls. 2025 only $12.4k (2023 $32.5k, 2024 $43.6k, 2026 $42.0k): uneven. 30 of 42 months positive. |
| IRX_F028 (NY, dib_70000 fib60 false break 25/90) | LEAD (weak) | 1,612 trades, $244.8k, weekly DD $17.1k (trade DD $20.1k). Tape x2 = $85k = only 35% of engine net. Beats date shifts (best +$31.7k vs real $42.7k) but NOT every random-side draw (best $71.8k above real, p 0.095). Engine net looks too generous; treat as unproven. |
| IRX_F024 (NY, vsess_80 ER trend_z 25/90) | STANDS | 1,368 trades, $188.2k, weekly DD $24.2k (trade DD $30.1k), 180 stops. Tape x2 = $202k (agrees). Beats both nulls. Years $34k / $45k / $53k / $57k (steady). |
| IRX_F031 (Asia, vsess_30 ma_ema cross 25/150) | LEAD | 389 trades, $46.9k, weekly DD $13.8k (trade DD $16.7k), 12 stops. Tape x2 = $43k (agrees). Date shifts beaten but random-side not (best $47k, p 0.14). 146 of 389 exits are bell exits; 3 best months = 42% of net. |
| IRL_N9_20_100 (NY, IRR_NY09 events, 20/100) | STANDS | 562 trades, $149.2k, weekly DD $10.3k (trade DD $11.9k), 39 stops at -98.8 pt. Tape x2 = $113k (75%). Beats both nulls. Years $41.8k / $37.5k / $40.0k / $29.9k (steady, slightly fading). 34 of 42 months positive. |
| IRL_A6_15_200 (Asia, IRX_AS11 events, 15/200) | STANDS | 768 trades, $98.2k, weekly DD $16.8k (trade DD $20.7k), 9 stops at -198 pt. Tape x2 = $78k (80%). Beats both nulls. Years $14.8k / $17.4k / $40.1k / $25.8k. |
| IRL_N6_25_200 (NY, IRX_N6G2 events, 25/200) | STANDS as LEAD | 307 trades, $83.2k, weekly DD $13.2k (trade DD $14.9k), only 3 stops (-196 pt). Tape x2 = $62.5k (75%). Beats both nulls (p 0.048). 2026 = $35.3k of $83.2k (42%); 30 of 42 months positive. Few trades: low confidence. |
| IRL_NP_20_150 (NY PM, IRX_NP01 events, 20/150) | LEAD (weak) | 158 trades, $27.3k, weekly DD $12.6k, 6 stops. 2026 alone is $17.9k (66%); 2023 $1.3k, 2025 $0.8k; only 25 of 41 months positive; top 3 months 50%. Date shift p 0.048 but random-side p 0.19. Too thin to stand. |

## Checks done on every set (all clean)

- Engine trade files: no overlapping trades; no duplicate entry second or signal second; gross = lots x side x (exit - entry) x $20 on every trade (0 exceptions); net = gross - $2.36 fee; stops charged at stop level plus slippage (88.4 pt on a 90 pt stop, 98.8 on 100, 148-149 on 150, 196-198 on 200); largest winners all exactly the target; largest losers all stops; weekly DD uses exit date ET + 7 h (reproduces the pages' convention).
- Look-ahead (prefix invariance of the real trigger on the stored bar row cut at 30 / 60 / 85%): 0 differences in F001 35,079 signals, F024 15,880, F028 12,762, F031 4,542. F030 is the same cell as F001 (same code, different session). Ladder cells reuse the event files of IRR_NY09 (med_dltor keltner), IRX_N6G2, IRX_AS11, IRX_NP01 with new brackets: their trigger prefix test was not repeated (UNCHECKED here; the kernels passed the earlier bar gate and IRR_NY09 events were recounted in AUD_ADDENDUM_D / AUD_NUMBERS_AFTER_BUG).
- Trades in the first seconds of the session: 0 on every set except 1 each in N9 and A6 ($798 and $598): no reopen-fill risk of the H011 kind.
- Tick-tape re-score at 1 lot (IR2 tape, market entry +1 s, bell exit, $4.84 per lot): see the net column; F028 is the only set where the tape is far below the engine (35%).
- Nulls on the tape: 20 date shifts +-1..10 days, 20 random-side draws; minimum p 0.048. Table above.

## Overlap and correlation (matters for the ten)

- Daily P&L correlation is low everywhere (NY: -0.01 to 0.17; Asia: -0.02 to 0.20); F030 and F031 share 44 entry seconds (small). So F-sets are not the same stream, unlike H011 / H012.
- The four ladder cells are bracket variants on events of IRR_NY09, IRX_NP01, IRX_N6G2 and IRX_AS11; do not take two brackets of the same event file in one ten (their events are the same).

## Owners

IRJ_ (the ten): flag F028, F031, IRL_NP_20_150 as LEAD, F001 as decaying (2026 about a third of earlier years), use trade-level DD beside weekly DD; IRX_ to reconcile F028 engine vs tape and to run the trigger prefix test on the ladder event cells if wanted. Nothing found that needs a code fix.
