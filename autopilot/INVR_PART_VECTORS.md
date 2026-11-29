# INVR_PART_VECTORS: half-lot cut `part` at -5 pt on IRR_NY09, exact engine (set TL3_DX_NY_IRR_NY09_irpm5_A__v1, 2 lots, alone, run-merged bars): three real trades (W-PLAN-AS)

Per-second trace = first print of each second after the fill (tape), open P&L in points in the trade direction from the average ENTRY price of the engine fill; the manager (th_ls/ir_mgr.py `part`) decides once per second at that print (skips the fill second): if open <= -f_R x risk0 (f_R = 5/150 = 0.0333, risk0 = 150 pt stop, inclusive) and not yet done and position >= 2 lots: market sell max(1, int(0.5 x pos)) = 1 lot; the other lot keeps the 150 pt stop and the 4 pt target (unchanged distances; they do not shrink); once per trade. `algo_log` in the trade row shows the decision second ("<s>:part:partcut:<R>").


## Vector 1: CUT THEN TARGET of the rest (the common case: 180 of 205 cut trades)
fill 2024-07-11 10:18:36 ET side short entry 20689.75 -> exit 2024-07-11 10:18:59 ET at average price 20691.500 (Target), 2 lots, gross -70 $, net -72 $; algo_log: 1:part:partcut:-0.04

| s since fill | first print | open pt | best pt | worst pt | key (-5.00 pt) | note |
|---|---|---|---|---|---|---|
| 0 | 20692.50 | -2.75 | -2.75 | -2.75 | -5.00 |  |
| 1 | 20696.50 | -6.75 | -2.75 | -6.75 | -5.00 | SELL HALF at market (first decision second with open <= -5.00 pt) |
| 2 | 20699.25 | -9.50 | -2.75 | -9.50 | -5.00 |  |
| 3 | 20692.75 | -3.00 | -2.75 | -9.50 | -5.00 |  |
| 4 | 20694.00 | -4.25 | -2.75 | -9.50 | -5.00 |  |
| 5 | 20694.50 | -4.75 | -2.75 | -9.50 | -5.00 |  |
| 21 | 20689.75 | -0.00 | 0.50 | -9.50 | -5.00 |  |
| 22 | 20688.00 | 1.75 | 1.75 | -9.50 | -5.00 |  |
| 23 | 20686.75 | 3.00 | 3.00 | -9.50 | -5.00 |  |
| 24 | 20687.25 | 2.50 | 3.00 | -9.50 | -5.00 |  |
| 25 | 20683.50 | 6.25 | 6.25 | -9.50 | -5.00 |  |

## Vector 2: CUT THEN STOP-OUT of the rest (6 trades)
fill 2023-08-04 09:37:32 ET side long entry 15577.88 -> exit 2023-08-04 10:02:28 ET at average price 15499.625 (Stop), 2 lots, gross -3130 $, net -3132 $; algo_log: 56:part:partcut:-0.05

| s since fill | first print | open pt | best pt | worst pt | key (-5.00 pt) | note |
|---|---|---|---|---|---|---|
| 0 | 15581.25 | 3.38 | 3.38 | 3.38 | -5.00 |  |
| 1 | 15579.00 | 1.12 | 3.38 | 1.12 | -5.00 |  |
| 2 | 15578.25 | 0.38 | 3.38 | 0.38 | -5.00 |  |
| 3 | 15578.25 | 0.38 | 3.38 | 0.38 | -5.00 |  |
| 4 | 15579.00 | 1.12 | 3.38 | 0.38 | -5.00 |  |
| 5 | 15578.00 | 0.12 | 3.38 | 0.12 | -5.00 |  |
| 56 | 15570.75 | -7.12 | 3.38 | -7.12 | -5.00 | SELL HALF at market (first decision second with open <= -5.00 pt) |
| 1494 | 15433.25 | -144.62 | 3.38 | -144.62 | -5.00 |  |
| 1495 | 15431.50 | -146.38 | 3.38 | -146.38 | -5.00 |  |
| 1496 | 15429.75 | -148.12 | 3.38 | -148.12 | -5.00 |  |
| 1497 | 15431.50 | -146.38 | 3.38 | -148.12 | -5.00 |  |
| 1498 | 15430.00 | -147.88 | 3.38 | -148.12 | -5.00 |  |

## Vector 3: NO CUT (open never <= -5.00 at a decision second; target)
fill 2024-11-27 09:30:32 ET side short entry 20905.50 -> exit 2024-11-27 09:30:32 ET at average price 20901.500 (Target), 2 lots, gross 160 $, net 158 $; algo_log: 

| s since fill | first print | open pt | best pt | worst pt | key (-5.00 pt) | note |
|---|---|---|---|---|---|---|
| 0 | 20901.00 | 4.50 | 4.50 | 4.50 | -5.00 |  |
| 1 | 20904.25 | 1.25 | 4.50 | 1.25 | -5.00 |  |