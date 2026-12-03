# EX-GATE: books that earn inside v95's deepest episodes (order of 3 Dec, from EX_V95_ANATOMY.md)

Labels: exact engine, 1-lot MF1 daily series of all 988 registry sets, size-neutral, 2023-09..2026-10, in-sample; v95 = TL3_EXF_R116_AS_A4_TG + LO_TG + R90_NY_f2d16n0_SN_TG + R99_NP_NPA02_x4_TG: +4,367k / DD 28.5k / ww -17.4k / score 153.2. Windows = the ten deepest v95 episodes (2025-05-14..16, 2025-01-17..21, 2024-03-15..04-01, 2024-05-06..15, 2024-06-21..25, 2024-09-27..30, 2024-12-09..19, 2026-03-23..25, 2024-01-26..02-07, 2026-06-25..26: 74 trading days, v95 -174k in them). Cells are added LINEARLY to the v95 daily series (caps and stack rules not re-run); luck = decided rule (+-3..31 step 2, zero-fill, strict, bar 27). Knock-out = half-years from 2026-10-30 (H0, H1, H2 > 0, H1, H2 >= 60% of H0). Plateau = family-sibling proxy (>= 3 sibling sets pass the knock-out and >= 25% of the family); the tape perturbation gate was not rerun here. Code code/exit_refit/v95_targeted.py; CSVs session_proc/EX_V95_TARGETED_all.csv (all 988: window net, windows positive, half-years, flags) and _rows.csv.

## Counts
| Step | Sets |
|---|---|
| screened | 988 |
| 1-lot net > 0 inside the ten windows | 319 |
| and positive in >= 6 of the 10 windows | 127 |
| and knock-out PASS | 39 |
| and plateau proxy | 29 |
| and lowers v95 DD or worst week by >= 0.5k at income >= 97% (some lots 1-6) AND luck >= 27 at that lot | 9 |
Top earners inside the windows on the whole registry (1 lot): FD_V50B_L6 (+29.1k, a 6-lot set), V2K4_L4 (+26.0k, fails knock-out), NMC10 (+23.9k, positive in 9 of 10 windows, knock-out PASS, but fails (c): no DD or ww gain on v95), LNG04 (+19.6k, fails knock-out), FD_M28N_L6, NPC04 (fails knock-out), LNE07 (+15.8k, fails knock-out).

## The 9 survivors (best lot; v95 base WF over the same span 133.9 / DD 28.5k)
| Cell | Net in windows (k$, 1 lot) / windows positive | Half-years H0 / H1 / H2 (k$) | Lots | Score / DD / ww / income | Luck | Held-out s / d | Nested s / d (no-pick) | WF score / DD |
|---|---|---|---|---|---|---|---|---|
| LND03 (London, cross-market against CL, fade class) | +8.3 / 8 | 13.5 / 24.2 / 9.6 | x2 | 166.2 / 27.1k / -18.1k / 103.1% | 29 | 8 / 7 | 6 / 5 (1) | 128.2 / 31.4k |
| LNJ05 (London) | +7.7 / 6 | 6.9 / 15.5 / 5.8 | x1 | 163.7 / 27.1k / -19.5k / 101.5% | 29 | 10 / 7 | 8 / 6 (0) | 134.2 / 29.0k |
| NYC12 (NY AM) | +6.1 / 7 | 9.6 / 6.4 / 7.5 | x3 | 162.6 / 27.3k / -19.4k / 101.8% | 30 | 8 / 8 | 6 / 6 (0) | 146.7 / 27.3k |
| LNJ18 (London) | +5.2 / 6 | 3.6 / 4.4 / 9.5 | x1 | 160.2 / 27.3k / -17.4k / 100.2% | 29 | 10 / 10 | 8 / 7 (0) | 137.2 / 28.0k |
| LNB07 (London, MACD hist turn WITH = trend) | +6.1 / 7 | 18.0 / 17.4 / 12.5 | x1 | 158.9 / 27.9k / -19.4k / 101.6% | 28 | 8 / 8 | 6 / 4 (1) | 126.0 / 30.8k |
| LNE09 (London) | +8.0 / 6 | 8.8 / 7.4 / 11.7 | x1 | 159.6 / 27.7k / -17.5k / 101.1% | 27 | 5 / 5 | 1 / 1 (4) | 135.1 / 29.4k |
| NYB27_rng_40 (NY AM) | +2.0 / 6 | 9.7 / 15.1 / 11.5 | x2 | 160.5 / 27.6k / -17.6k / 101.4% | 30 | 8 / 8 | 5 / 4 (1) | 143.5 / 27.7k |
| RDO10 / BOTH7_vol_500 (Asia, same trades, RSI momentum trend) | +2.0 / +1.9 | 0.4 / 3.5 / 6.4 ; 3.9 / 6.1 / 6.4 | x5 | 159.8 / 27.4k / -17.3k / 100.2% ; 160.9 / 27.4k / -17.3k / 100.9% | 30 | 6 / 8 ; 7 / 8 | 4 / 6 ; 6 / 8 | 134.0 / 28.5k ; 135.6 / 28.5k |

## Reading
- The registry has few cells that earn inside the deepest v95 episodes AND pass the knock-out AND show a plateau: 29 of 988 before the DD / luck step, 9 after. The best by robustness: LNJ18 x1 (held-out 10 / 10, nested 8 / 7, luck 29, DD 27.3k, worst week unchanged -17.4k, +0.2% income), NYC12 x3 (luck 30, WF 146.7 at DD 27.3k vs base 133.9 at 28.5k, held-out 8 / 8, nested 6 / 6) and LNJ05 x1 (10 / 7, nested 8 / 6).
- LND03 x2 is the biggest score and DD gain (166.2, DD 27.1k) but it already failed the exact stack tests earlier (EX-LONB: luck 30 / held-out 9 / 3 at x5) and its WF is poor (128.2 at DD 31.4k); it is a cross-market fade (against crude).
- DD gain from any single survivor is 0.6k to 1.4k (28.5k to 27.1-27.9k) and the worst week gets deeper for several (-19.4k to -19.5k vs -17.4k): nothing here protects against the reversal day by itself.
- The classes are not recoverable from the registry names except LND03 (fade, cross-market) and LNB07 (trend): this table does not separate morning-reversal fades or chop-day range fades; the fade search of the previous pages (pasl_20 fib60_false_break, dib_240 vwap_reject, time_m_13 opens_false_break) is the better route for those; their exact 1-lot sets (F2PASL20, F2DIB240) are queued.
- Caveats: linear add; family-sibling plateau proxy; in-sample.
