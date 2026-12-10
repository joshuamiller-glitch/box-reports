# BUG_SWEEP_LIST.md: THE SINGLE LIST (EX-GATE; box clock 20:33Z). Status: FIXED IN v119 / OPEN / NOT A DEFECT / ENGINE-SIDE (fixed in engine / events). Dollars = exact engine x4 honest v116, 37 months unless stated. SWEEP COMPLETE: NOT YET (per-book lines from EX-FIT / EX-LON / EX-NYPM still arriving for the 7-9 Dec log).
| # | difference live vs tested spec | status | dollars / evidence |
|---|---|---|---|
| 1 | per-trade exit keys (give-back, trail, cut, BE, TSP, stuck, and time stops / timed cuts) never acted on Asia / London KO books (created outside the session layers); NY AM / NY PM keys alive | FIXED IN v119 (switch; v118 runs them) | SUPERSEDED by the 3-year row: keys ON 17,481k / DD 105.7k vs as live ran (keys OFF) 17,190k / DD 119.9k (exact engine x4, 37 months) |
| 2 | entry timing: engine = event ts + 1 s (clock bars close + 2 s, event bars known + 1 s); spec KO + 1 s, older +2 s | OPEN (switch exists, off) | engine 1 s later than spec for clock books, 1 s earlier for NY-FIB / BOND; spec wait whole book -161k income, DD +16k; NY-FIB at spec -104k, DD +36k; at once worse for clock books (-371k) except N0083 +90k |
| 3 | broker position-limit rejection N0083 9 Dec 00:00Z | NOT A DEFECT of strategy (risk limit) | engine keeps the trade |
| 4 | vr800 seed from loaded days vs continuous | NMA06 case RETRACTED by relay; other vr books OPEN | not measured |
| 5 | bar delta NinjaTrader tick vs tape delta | OPEN | LNB04 +3.8k live ahead |
| 6 | renko / brick sequence NFA, NMD03 | ENGINE-SIDE FIXED (A_m2ms renko anchor = live rule: NMD03 4 of 4, NFA 3 of 3 live brick closes) | pending EX-FIT |
| 7 | NY PM stack stop definition (engine flat 6,000 blocks 7 Dec 15:20 NPA02; live 6,000 x smallest book lots) | ENGINE-SIDE FIXED (engine base_qty = 1: stack Y is flat USD; live = 6,000 x smallest lots = 48,000) | whole book x4: 17,645k vs 17,481k (+164k), DD unchanged; stack off 17,657k |
| 8 | NMD03 / NMU10 9:30 open signal 8 s / 19 s late; NMU10 bucket 11,319 vs 7,212 | OPEN (grid) | pending |
| 9 | LNC08 adx/DI 12-04 10:54 | OPEN | pending EX-LON |
| 10 | N0083 cooldown 75 min vs engine 5 bars | OPEN | pending |
| 11 | LNA03 live-only 13:04:30 (value-area edge) | NOT A DEFECT of the engine: live hole (LNA03 13:04 live-only; the engine has no event there) | -2.4k |
| 12 | V3B16 / LNB04 earlier live entries 9 Dec; LNB04 delta N 195 vs engine 200 | OPEN (grid DIFFERENT) | LNB04 live +3.8k |
| 13 | Asia open delay: stored streams applied delay as post-filter; live drops the signal first | ENGINE-SIDE FIXED (re-chained MX16 / N0122 / V3C18) | MX16 chain d5 vs d15: whole book +151k, DD -14.4k at delay 5 (gates weak) |
| 14 | restarts: bar size / scale depends on rows loaded at start-up (V3B16 758 vs 2,969; scale 4.2304 vs 4.4093 same day) | OPEN, v119 hard-codes table A by date | not quantified |
| 15 | live fill vs engine fill (NMA06 8-10 point gaps) | NOT A DEFECT (market moves; matched entry gap mean +0.9 pt) | n/a |
| 16 | NMA06 7 Dec stop 60 + 1.7 slip vs engine ratcheted 53.75 | RETRACTED (NMA06 pieces: relay retracted the delta-sign difference; 6 of 6 matched) | -3.0k that trade |
| 17 | size / sweep cost: engine fills at first print price | OPEN (modelling) | -1,165k income, DD +19k (16,293k / 125.0k row) |
| 18 | NY-FIB stored stream on piece-rule scale / live per-day boxes | ENGINE-SIDE FIXED (ROWSLIVE) | -147k, DD +3.8k, worst week -19.1k |
| 19 | LNG03 first London restate used plain 40/30 form | ENGINE-SIDE FIXED (LNGX_TR) | +23k |
| 20 | late-entry halving pools (BOND 110.3 / DOW 30.0 min) | OPEN (pool seed) | live-spec NY PM +105k, DD -5.6k vs stored halving |
| 21 | csv best_points unreliable (0 for 17 of 40 winners) | NOT A DEFECT of books (logger) | n/a |
| 22 | NP-DOW low-range half / signal (z input: 1 of 5 live entries reproduced) | OPEN | pending EX-NYPM |
| 23 | LNB04 quiet-London skip details | NOT A DEFECT (differs on 1 of 709 events) | ~0 |
| 24 | ZN / YM lag and missing-minute rules (BOND / DOW) | OPEN | untested |
| 25 | MX16 live vs re-chained signals (9 engine-only -79.6k vs 13 live-only +42.6k, 12-01..12-08) | OPEN | see 19:45Z note |
| 26 | day-file duplicated prints 11-23 / 24 / 25 / 27, 12-01 (gaps 11-25, 11-05) | ENGINE-SIDE FIXED (store3: block duplicates removed 23 / 24 Nov, 7 / 8 Dec; 24 Nov 17Z and 25 Nov 14Z replaced from provider) | all 530 hours 2 Nov-9 Dec 20Z match provider within 37 contracts; day table moves <= 14k |
| 27 | London rows used full scale (LNC08 / LNB07 / LNB09 / V2PNF) vs live piece scale 4.0725 | ENGINE-SIDE, being rebuilt | pending EX-LON files |
| 28 | NPA02 / NPA04 / LNH07 time-bar close convention (receive clock: first print at / after boundary, +19 / +48 ms) | NOT A DEFECT / CLOSED (agreed close = last print at or before the boundary = stored events) | no change to the history base |
| 29 | engine forward sets carry no NPA04 December events; NPA02 / NPA10 events stop 12-07 / 12-08 | ENGINE-SIDE OPEN | coverage |
| 30 | live NPA10 not live before v114; builds v106 -> v114 -> v116 (lots doubled at v114) | NOT A DEFECT (build history); other v114 changes OPEN | n/a |
| 31 | MX16 delay: v114 delay 15 (7-8 Dec), v116 delay 5 | NOT A DEFECT (build) | day table uses d15 for those days |
| 32 | NY-FIB wide-stop day cap (live: books with stop >= 100 pts except NME03, NMC10, NYC27, V2PNF, NPA10, NFA, NK2, NMU10) | NOT A DEFECT in history (priced) | -12k over 37 months, 7 trades on 1 day
| 33 | per-book 3-full-stops halt live only on new Asia / London books, none on NY | NOT A DEFECT (priced) | removing it +34k, DD unchanged; on all four sessions +183k |
| 34 | time stops dead on Asia / London (only LNA03 60-min exit exists) | FIXED IN v119 behind the key switch (see #1) | LNA03 alone 488k keys on vs -148k off |
| 35 | my forward store: day-file duplicates 23 / 24 Nov, 7 / 8 Dec; hole 25 Nov 14Z; 9 Dec L2 ended 10:00Z | ENGINE-SIDE FIXED (store3; 9 Dec real mbp-10 to 16:19Z, provider-verified hourly) | 9 Dec after 16:19Z UNTESTABLE on the exact engine (provider mbp-10 ends 16:19:29Z; 6 live trades +18.5k: NMA04 16:49, DOW 17:00 / 19:30, NPA02 18:20 / 19:40, NPA10 19:32: EX-NYPM tape-level) |
| 36 | same-entry exit differences (NMA06, NFA, LNH07, NMD03, NMA04, NMU10) | NOT A DEFECT of exit rules: entry fill price differs by 1 to 30 pts on fast entries (see #15) | exits agree on the matched trades |
| 37 | forward event files not built by EX-FIT: NY-FIB (ends 7 Dec 16:59Z), BOND, DOW, NPA04, LNG03 | OPEN (EX-NYPM / EX-LON) | engine rows 0 or short; live had BOND +2.5k, DOW +10.7k, LNG03 -13.0k, NPA04 +2.5k |
| 38 | 9 Dec NY AM / London engine-vs-live per book (exact engine, corrected tape, to 16:19Z) | NOT A DEFECT: same entries, same exits within entry-fill differences (NMA06 -24.5k vs -23.6k, NFA -4.8k vs -4.7k, NK2 +3.2k vs +3.2k, MX16 +13.7k vs +15.4k) | exceptions: NMU10 live -4.8k vs engine +9.6k and NMD03 -12.1k vs -8.6k (entry fill price), LNA03 13:04 live-only +2.6k (#11 value-area edge), N0083 live 1 vs engine 2 (cooldown / broker rejection, #3 / #10), NY-FIB / BOND / DOW / LNG03 / NPA04 engine 0 (no forward events: #37) |
