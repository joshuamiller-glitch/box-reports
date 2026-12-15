# ASIA_ENTRY_SELLER_AUDIT_EXGATE_v1 (EX-GATE; the 65-versus-83 seller-flag audit of every aggressor-based input of the 79; research only)
ONE LINE: the per-second arrays are RIGHT (sellers = tape flag 65, buyers = 66, measured); ONLY S6_flow30, S7_flow60 and S8_flow300 are wrong 'as trained' (they count sellers as 83, which never occurs). Nothing else needs a changed formula.
## Measured
- buy_vol / sell_vol per-second arrays (behind tape30_signed, tape60_signed, tape300_signed): compared with the tape, per second, for 2025-03, 2026-02 and 2026-09: buy_vol equals the sum of sizes with flag 66 and sell_vol equals the sum with flag 65 in 100.0% of the seconds that have such prints (sum difference <= 14 contracts in 2.1M), at array label = tape second + 1 (the bin-end stamp: array label L holds the second ending at L; no 83 flag exists in any month). So these arrays count sellers right.
- swp_n_buy / swp_n_sell (behind tape300_sweep_adv, tape300_sweep_fav): direction checked against price: over 30-second windows (5 days of 2025-03 and of 2026-09), corr(price change, swp_n_buy - swp_n_sell) = +0.71 and +0.61: buy sweeps go with rising price, so the buy / sell labels are right. (They are NOT the event rows of tables/NQ/sweeps, whose side_pend counts do not reproduce them: A + B counts differ about 4x; the arrays come from the 1-second tables' own sweep counters; their exact event definition is not in the repository copy: unknown.)
## The 79 inputs that use an aggressor side, and their status
| input | source | status |
|---|---|---|
| tape30_signed, tape60_signed, tape300_signed | per-second buy_vol (66) / sell_vol (65), labels <= sig_s - 1 | RIGHT as the recipe states: side * (b - s) / (b + s) |
| tape300_sweep_adv, tape300_sweep_fav | swp_n_sell / swp_n_buy counts | RIGHT as the recipe states (adv = sell sweeps for a long) |
| S6_flow30, S7_flow60, S8_flow300 | exact print tape, flag test | WRONG as trained: se counted only flag 83 (absent), so value = side if any 66 print in the window else 0.0 (trained everywhere; 0.0 after 2026-10-11 for the entries whose tape the table build missed) |
| S9_volrate, tape300_vol, tape300_nprints, tape300_big20_share, tape_volrate_60_1800 | side-agnostic sizes and counts | not affected by the seller code (S9 is 0.0 after 2026-10-11 in the stored table: the missed tape files) |
No other input of the 79 uses an aggressor flag (book, mid, cross-market, levels, range, clock, desk-state, trail and move inputs are quote, price or clock based).
## Parity cases
The parity v2c cases carry S6-S8 as trained (the stored value; recipe v2c states the formula) and the other inputs as the arrays give them; the six October cases carry stored 0.0 for S6-S9 with S6_S9_table_build_artifact.csv.
## Formulas for the relay (as trained)
S6_flow30 / S7_flow60 / S8_flow300 = side if any buyer-aggressor (flag 66) print of the NQ tape has ts in (sig_ns - 30 / 60 / 300 s, sig_ns), else 0.0. (True signed flow gives nearly the same odds: ASIA_ENTRY_S6S9_DROPONE_EXGATE_v1.md.)
