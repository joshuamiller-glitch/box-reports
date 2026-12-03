# EX-GATE: stop-out reversal books on the v90 base (order 1448Z item 3 + cross-session target)

Labels: v90 = Asia TL3_EXS_SN1_AS84_F2 + London TL3_EXS_SN1_LO + NY PM TL3_EXS_SN1_NP + NY AM TL3_EXF_R61_NY_f2d16_c3_SN (NY-FIB 2, NMC01 4, NMA04 1, NMA06 5, NMD03 16, NYC27 3), exact, size-neutral, 37 months, in-sample (EX-FIT: +3,974k / DD 29.9k / ww -21.4k / score 133.1). Tape estimator (time_m_5 bars, 1 lot, $4.84) for the first screens; exact rows are the gate. Events come from v90's OWN trades (losing 'Stop' exits), not v84's.

## Tape screen (stop-out reversal, reverse side at the next 5-min bar close, 72-bracket grid; entries inside the same session)
NY AM (stops 09:30-11:00, entries 09:35-12:00; v90 books MF1 NY-FIB, MF6 NMC01, MF7 NMA04, MF8 NMA06, MF11 NMD03, MF20 NYC27: 1,012 stops on 533 days):
| Variant | Best bracket | Tape net P0..P4 sum | periods positive | brackets pos >= 4 of 72 |
|---|---|---|---|---|
| S1 all stops | e_t20_s60_T60 | +19.6k | 5 | 3 |
| S2 first of day | e_t20_s60_T60 | +13.1k | 4 | 2 |
| S1x all except NMA04 | e_t20_s60_T60 | +18.1k | 4 | 6 |
| S2x first of day except NMA04 | e_t20_s60_T60 (best cell e_t60_s60_T0 +20.3k) | +14.3k | 4 | 9 |
With NY-FIB at 2 (and NYC27 in) the NY AM reversal edge is about the same tape size (+18 to +20k) but its plateau shrank (3 brackets pos >= 4 vs 9 on v84), so it is thinner.
Other sessions (stops of the session's own books; Asia = AS84_F2 books MF1..MF4, London = MF5/7/9/13/14, NY PM = MF3 NP-DOW; 148 NY PM stop-outs; NP-BOND MF2 exits are not 'Stop' exits):
| Variant | n signals | Best bracket with >= 4 periods positive | Net (P0..P4, $) | brackets pos >= 4 |
|---|---|---|---|---|
| Asia, all stops | 892 | c_t8_s100 | +12.8k (+8.5 +3.1 -4.7 +0.4 +5.6k) | 1 |
| Asia, MF1-book stops only | 186 | e_t60_s60_T60 | +21.1k (+16.7 0.0 -0.7 +4.7 +0.3k) | 22 (one period carries it) |
| Asia first of day / MF2 / MF4 | 449 / 481 / 200 | various | +4.8k / +1.7k / +1.8k | 1 |
| London, all stops | 1,042 | none (best -2.6k) | | 0 |
| London first of day / MF9 / MF14 / MF7 | 469 / 553 / 283 / 195 | weak | +6.6k (P4 -14k) / none / none / +4.4k | 1 / 0 / 0 / 2 |
| NY PM, all stops (NP-DOW) | 143 | e_t120_s120_T60 | +26.8k (+13.0 +5.6 +0.7 +6.5 +1.1k), all 5 positive | 6 |
| NY PM, first of day | 129 | e_t120_s120_T60 | +19.7k (+12.5 +0.6 +0.7 +6.3 -0.4k) | 4 |
Reading: only the NY PM reversal after NP-DOW stop-outs is a candidate outside NY AM (all five periods positive, 6 plateau brackets); Asia and London stop-out reversals do not form a plateau (London none), so they are not carried forward.

## Exact rows queued (class -4)
NY AM on v90: TL3_EXG_SO3_{S1, S2, S1x, S2x}_x{1,2} (bracket e_t20_s60_T60) and TL3_EXG_SO3_S1x_T0_x{1,2} (e_t20_s60_T0): new stream MF30 on the v90 NY set, NY stack loss cap x (31 + w) / 31 (as built: 28,800 x L / 22), dl_joint stack scaled; 370 rows.
NY PM: TL3_EXG_SO4_NP_all_x{1,2,3} and NP_first_x2 (reverse side of NP-DOW stop-outs, e_t120_s120_T60) as a new stream on TL3_EXS_SN1_NP (profit stack cap and dl_joint stack x (10 + w) / 10); 148 rows. Caveat: the new stream uses the plain bracket manager (clone of the NY LS manager with sess NP), not the NP IR manager.
Results (luck on the delta vs v90, nested over variant x lots, WF, without-NMA04) follow when the rows land.

## EXACT results on the v90 base (rows landed 3 Dec ~17:30Z; exact, size-neutral, 37 months, in-sample)
v90 = +3,974k / DD 29.9k / ww -21.4k / score 133.1. Luck = decided rule on the exact whole-book delta vs v90 (27 of 30); held-out = 10 splits (score / DD); dP = delta by period P4..P0 (k$). Reader code/exit_refit/v90_read.py; CSV session_proc/EX_OFS_V90_exact.csv.
| Row | Income | DD | Worst week | Worst day | Score | Luck | Held-out s / d | L26 / L13 | delta P4..P0 (k$) |
|---|---|---|---|---|---|---|---|---|---|
| NY AM S1 x1 (all stop-outs) | 3,997k (100.6%) | 29.3k | -20.7k | -25.1k | 136.4 | 17 | 4 / 4 | +959k / +473k | +2 +9 +3 +1 +10 |
| NY AM S1 x2 | 4,004k (100.8%) | 29.3k | -19.9k | -25.1k | 136.6 | 19 | 4 / 4 | +962k / +475k | +2 +17 -1 +4 +13 |
| NY AM S2 x1 / x2 (first of day) | 3,990k / 3,994k | 29.7k | -20.6k / -19.8k | -24.5k | 134.3 / 134.5 | 20 / 24 | 5 / 5 | +953k / +955k | +4 +7 +3 0 +5 ; +5 +12 -1 0 +6 |
| NY AM S1x x1 / x2 (without NMA04 stops) | 3,993k / 3,996k | 29.9k | -21.0k / -20.6k | -25.1k | 133.6 / 133.8 | 12 / 15 | 7 / 3 , 6 / 3 | +959k / +963k | +2 +7 +3 0 +11 ; +5 +14 -3 -1 +17 |
| NY AM S1x, T0 bracket x1 / x2 | 3,992k / 3,994k | 29.9k | -21.0k / -20.6k | -25.1k | 133.6 / 133.7 | 11 / 17 | 7 / 3 , 6 / 3 | +959k / +963k | similar |
| NY AM S2x x1 / x2 | 3,989k | 29.9k | -21.0k / -20.6k | -24.3k | 133.5 | 13 / 16 | 9 / 4 | +955k / +958k | +4 +9 +1 -3 +8 ; +8 +14 -5 -5 +12 |
| NY PM reversal after NP-DOW stops x1 | 3,926k (98.8%) | 29.6k | -25.9k | -24.7k | 132.6 | 30 | 4 / 6 | +921k / +471k | -10 -36 +9 +8 -21 |
| NY PM x2 / x3 | 4,028k / 4,067k | 31.6k / 34.1k | -27.9k / -32.0k | -25.7k / -28.1k | 127.4 / 119.1 | 8 / 16 | 2 / 2 | +965k / +975k | mixed |
| NY PM first-of-day x2 | 4,019k | 31.6k | -27.9k | -25.7k | 127.1 | 8 | 2 / 2 | +965k | mixed |
Nested over the selection (variant x lots chosen inside 3 training periods, read on the other 2): NY AM family score 4 / DD 0 of 10 (picks S1 x2 in 6 splits); NY PM family score 0 / DD 1 of 10 (no pick in 7 of 10 splits). Equal-lots switch WF (183-day pick among rows or none, 14 days; span 2024-05-13..: v90 115.7 / DD 29.9k): NY AM family 122.2 / DD 28.6k, NY PM family 120.6 / DD 29.1k.

PLAIN ANSWER: with NY-FIB at 2 the NY AM stop-out reversal no longer clears the bar. Its best rows (S1 x1 / x2) cut DD by 0.6k (29.9k to 29.3k) and the worst week by 0.7k to 1.5k (to -20.7k / -19.9k) at income +0.6% to +0.8%, but exact luck is only 17-19 of 30 (bar 27), held-out 4 / 4 of 10, nested 4 / 0: this is inside noise, unlike v84 where the same book cut DD 38.2k to 35.3k at luck 30 and held-out 8 / 8. The cause is visible in the period deltas: P3 (the 2025-11..2026-05 window) is -1 to +1k on v90 against the whole gain on v84, since the weights-down row already removed most of the first-hour stop-out cost. Excluding NMA04 stops makes it worse (S1x 133.6, luck 12-17), so NMA04 stops are not a bad trigger on v90. The NY PM reversal at x1 has luck 30 and DD 29.6k but costs 1.2% of income, worsens the worst week (-25.9k vs -21.4k) and holds out 4 / 6; at x2-x3 it raises DD. Cross-session (Asia, London) reversals had no tape plateau. RECOMMENDATION: do not add an OFS book to v90; keep OFS1 as an option only if the build runs v84 weights.

Build spec (for the v84-weights case or a future v90 re-test): triggers = losing 'Stop' exits 09:30-11:00 ET of every NY AM book in the final row (v90: NY-FIB x2 MF1, NMC01 MF6, NMA04 MF7, NMA06 MF8, NMD03 MF11, NYC27 MF20; the event list must be regenerated from that row's own trades.parquet with the same filter, since a resized book changes which trades the caps / BookLock allow), reverse side at the next 5-minute bar close, entry one second later, window 09:35-12:00, bracket e_t20_s60_T60 or T0, 1-2 lots fixed (not proportional to the stopped lots), cap = stack loss cap x (L + w) / L.
