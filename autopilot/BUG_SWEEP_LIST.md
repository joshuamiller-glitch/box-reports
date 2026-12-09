# BUG_SWEEP_LIST.md: THE SINGLE LIST (EX-GATE; box clock 20:33Z). Status: FIXED IN v119 / OPEN / NOT A DEFECT / ENGINE-SIDE (fixed in engine / events). Dollars = exact engine x4 honest v116, 37 months unless stated. SWEEP COMPLETE: NOT YET (per-book lines from EX-FIT / EX-LON / EX-NYPM still arriving for the 7-9 Dec log).
| # | difference live vs tested spec | status | dollars / evidence |
|---|---|---|---|
| 1 | per-trade exit keys (give-back, trail, cut, BE, TSP, stuck, and time stops / timed cuts) never acted on Asia / London KO books (created outside the session layers); NY AM / NY PM keys alive | FIXED IN v119 (switch; v118 runs them) | all Asia + London keys off: +346k income, DD +17.6k (123.3k vs 105.7k), last 6m -195k, last 3m -154k; MX16 alone +115k DD (lock), MX16 10 of 10 live exits = plain bracket. LNA03 60-minute time stop (the only Asia / London event file with a time stop): row with it removed is running (b2) |
| 2 | entry timing: engine = event ts + 1 s (clock bars close + 2 s, event bars known + 1 s); spec KO + 1 s, older +2 s | OPEN (switch exists, off) | engine 1 s later than spec for clock books, 1 s earlier for NY-FIB / BOND; spec wait whole book -161k income, DD +16k; NY-FIB at spec -104k, DD +36k; at once worse for clock books (-371k) except N0083 +90k |
| 3 | broker position-limit rejection N0083 9 Dec 00:00Z | NOT A DEFECT of strategy (risk limit) | engine keeps the trade |
| 4 | vr800 seed from loaded days vs continuous | NMA06 case RETRACTED by relay; other vr books OPEN | not measured |
| 5 | bar delta NinjaTrader tick vs tape delta | OPEN | LNB04 +3.8k live ahead |
| 6 | renko / brick sequence NFA, NMD03 | OPEN | pending EX-FIT |
| 7 | NY PM stack stop definition (engine flat 6,000 blocks 7 Dec 15:20 NPA02; live 6,000 x smallest book lots) | OPEN | one trade (NPA02 15:20, -4.1k live) |
| 8 | NMD03 / NMU10 9:30 open signal 8 s / 19 s late; NMU10 bucket 11,319 vs 7,212 | OPEN (grid) | pending |
| 9 | LNC08 adx/DI 12-04 10:54 | OPEN | pending EX-LON |
| 10 | N0083 cooldown 75 min vs engine 5 bars | OPEN | pending |
| 11 | LNA03 live-only 13:04:30 (value-area edge) | OPEN | -2.4k |
| 12 | V3B16 / LNB04 earlier live entries 9 Dec; LNB04 delta N 195 vs engine 200 | OPEN (grid DIFFERENT) | LNB04 live +3.8k |
| 13 | Asia open delay: stored streams applied delay as post-filter; live drops the signal first | ENGINE-SIDE FIXED (re-chained MX16 / N0122 / V3C18) | MX16 chain d5 vs d15: whole book +151k, DD -14.4k at delay 5 (gates weak) |
| 14 | restarts: bar size / scale depends on rows loaded at start-up (V3B16 758 vs 2,969; scale 4.2304 vs 4.4093 same day) | OPEN, v119 hard-codes table A by date | not quantified |
| 15 | live fill vs engine fill (NMA06 8-10 point gaps) | NOT A DEFECT (market moves; matched entry gap mean +0.9 pt) | n/a |
| 16 | NMA06 7 Dec stop 60 + 1.7 slip vs engine ratcheted 53.75 | OPEN | -3.0k that trade |
| 17 | size / sweep cost: engine fills at first print price | OPEN (modelling) | -1,165k income, DD +19k (16,293k / 125.0k row) |
| 18 | NY-FIB stored stream on piece-rule scale / live per-day boxes | ENGINE-SIDE FIXED (ROWSLIVE) | -147k, DD +3.8k, worst week -19.1k |
| 19 | LNG03 first London restate used plain 40/30 form | ENGINE-SIDE FIXED (LNGX_TR) | +23k |
| 20 | late-entry halving pools (BOND 110.3 / DOW 30.0 min) | OPEN (pool seed) | live-spec NY PM +105k, DD -5.6k vs stored halving |
| 21 | csv best_points unreliable (0 for 17 of 40 winners) | NOT A DEFECT of books (logger) | n/a |
| 22 | NP-DOW low-range half / signal (z input: 1 of 5 live entries reproduced) | OPEN | pending EX-NYPM |
| 23 | LNB04 quiet-London skip details | NOT A DEFECT (differs on 1 of 709 events) | ~0 |
| 24 | ZN / YM lag and missing-minute rules (BOND / DOW) | OPEN | untested |
| 25 | MX16 live vs re-chained signals (9 engine-only -79.6k vs 13 live-only +42.6k, 12-01..12-08) | OPEN | see 19:45Z note |
| 26 | day-file duplicated prints 11-23 / 24 / 25 / 27, 12-01 (gaps 11-25, 11-05) | ENGINE-SIDE FIXED 20:20Z | day table unchanged after rebuild |
| 27 | London rows used full scale (LNC08 / LNB07 / LNB09 / V2PNF) vs live piece scale 4.0725 | ENGINE-SIDE, being rebuilt | pending EX-LON files |
| 28 | NPA02 / NPA04 / LNH07 time-bar close convention (receive clock: first print at / after boundary, +19 / +48 ms) | OPEN, engine test running (GC1 / GC20 rows) | pending |
| 29 | engine forward sets carry no NPA04 December events; NPA02 / NPA10 events stop 12-07 / 12-08 | ENGINE-SIDE OPEN | coverage |
| 30 | live NPA10 not live before v114; builds v106 -> v114 -> v116 (lots doubled at v114) | NOT A DEFECT (build history); other v114 changes OPEN | n/a |
| 31 | MX16 delay: v114 delay 15 (7-8 Dec), v116 delay 5 | NOT A DEFECT (build) | day table uses d15 for those days |
