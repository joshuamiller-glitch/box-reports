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
