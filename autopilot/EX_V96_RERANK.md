# EX-GATE: re-rank on Josh's rules with neighbours as a LABEL only (order 2235Z); base v96

Rule change applied: neighbouring settings (trigger / row / bracket neighbours, plateau, island) no longer drop or demote a book; they are shown as a label. Gates applied (all kept): (a) knock-out rule by half-year (H0 2026-04-30..10-30, H1 2025-10-30..2026-04-29, H2 2025-04-30..10-29: all > 0 and H1, H2 >= 60% of H0); (c) whole-book DD lower or worst week better by >= 0.5k at income >= 97% of the base; (d) exact-series luck 'cell x k on base' >= 27 of 30 (rule +-3..31 step 2, zero-fill, strict); held-out (10 splits, 3 of 5 periods train / 2 test) score and DD >= 8 of 10; walk-forward (183-day lots pick in 0-6, 14-day step; a SWITCH form, not DD-matched; base WF 133.9 / DD 28.5k) must beat the base WF; nested (lots picked inside the 3 training periods) shown.
Labels: 'plateau(proxy)' = family-sibling proxy (>= 3 sibling sets pass the knock-out and >= 25% of the family); 'island(proxy)' otherwise. Tape tiers on file override in the text (V3B16, V3C18d15, pasl_20, dib_240, time_m_13: plateau; NPA02, V2_pnf_7_1: island on triggers).
Base v96 = v95 (TL3_EXF_R116_AS_A4_TG + TL3_EXS_SN1_LO_TG + TL3_EXF_R90_NY_f2d16n0_SN_TG + TL3_EXF_R99_NP_NPA02_x4_TG): exact +4,367k / DD 28.5k / ww -17.4k / score 153.2. Cells = exact 1-lot MF1 series (991 sets incl. TL3_HF_F2DIB240 / F2KAGI14 / F2PASL20 built from tape trade lists; exact 1-lot series), added LINEARLY to the base (caps and stack rules not re-run): estimates; exact rows via EX-FIT are the gate. In-sample. Code code/exit_refit/v96_rerank.py; CSVs session_proc/EX_V96_RERANK_rows.csv, _all.csv.

## Counts
screened 991 sets, all sessions | knock-out 323 | knock-out + lowers whole-book DD or worst week >= 0.5k at income >= 97% + luck >= 27 at that lot: 35 | of which held-out >= 8 / 8 and WF above base: 8.

## The 8 books that pass Josh's gates AND lower whole-book DD or worst week on v96
| Cell | Neighbour label | H0 / H1 / H2 (k$, 1 lot) | Lots | Score / DD / worst week / income % | Luck | Held-out s / d | Nested s / d (no pick) | WF score / DD (base WF 133.9 / 28.5k) |
|---|---|---|---|---|---|---|---|---|
| LND01 | plateau(proxy) | 0.2 6.2 6.5 | x4 (luck>=27 at 1 2 3 4 5) | 164.7 / 27.1k / -18.7k / 102.2% | 30 | 8 / 8 | 8 / 6 (0) | 142.0 / 27.5k |
| NPA10 | island(proxy) | 4.4 5.4 8.9 | x2 (luck>=27 at 1 2 3) | 164.3 / 27.1k / -18.6k / 101.9% | 30 | 8 / 8 | 7 / 7 (1) | 143.4 / 27.6k |
| NMU10 | plateau(proxy) | 24.5 23.2 19.0 | x1 (luck>=27 at 1) | 162.9 / 27.7k / -19.0k / 103.1% | 30 | 10 / 10 | 8 / 7 (0) | 134.5 / 30.8k |
| NYC12 | plateau(proxy) | 9.6 6.4 7.5 | x3 (luck>=27 at 2 3 4) | 162.6 / 27.3k / -19.4k / 101.8% | 30 | 8 / 8 | 6 / 6 (0) | 146.7 / 27.3k |
| OOS17_tick_300 | island(proxy) | 9.9 6.2 15.0 | x2 (luck>=27 at 2) | 162.0 / 27.6k / -17.7k / 102.3% | 29 | 8 / 8 | 7 / 6 (1) | 145.9 / 27.1k |
| NYB27_rng_40 | plateau(proxy) | 9.7 15.1 11.5 | x2 (luck>=27 at 2) | 160.5 / 27.6k / -17.6k / 101.4% | 30 | 8 / 8 | 5 / 4 (1) | 143.5 / 27.7k |
| LNC07 | plateau(proxy) | 6.8 10.3 12.3 | x1 (luck>=27 at 1) | 160.3 / 27.4k / -18.8k / 100.6% | 30 | 8 / 8 | 4 / 4 (1) | 141.5 / 27.3k |
| LNJ18 | plateau(proxy) | 3.6 4.4 9.5 | x1 (luck>=27 at 1) | 160.2 / 27.3k / -17.4k / 100.2% | 29 | 10 / 10 | 8 / 7 (0) | 137.2 / 28.0k |
Reading: LND01 x4 (London) and NPA10 x2 (NY PM, island) have the best WF (142.0 / 143.4 at DD 27.5k / 27.6k) with held-out 8 / 8; NYC12 x3 (NY AM) the best WF (146.7 at DD 27.3k); LNJ18 x1 and NMU10 x1 hold out 10 / 10; OOS17_tick_300 x2 and NYB27_rng_40 x2 (NY AM) and LNC07 x1 round it out. Each lowers the whole-book DD by 1.0k to 1.4k (28.5k to 27.1-27.7k); worst week changes from -17.4k to between -17.4k (LNJ18) and -19.4k. Sessions: London LND01, LNC07, LNJ18; NY AM NYC12, NYB27, OOS17, NMU10; NY PM NPA10. None is Asia. Nested over lots (inside training) reads 4-8 of 10 on score, so the lot choice is not stable for LNC07 and NYB27.

## Passed luck and the DD / worst-week test but fail held-out or WF (27 books)
| Cell | Neighbour label | H0 / H1 / H2 (k$, 1 lot) | Lots | Score / DD / worst week / income % | Luck | Held-out s / d | Nested s / d (no pick) | WF score / DD (base WF 133.9 / 28.5k) |
|---|---|---|---|---|---|---|---|---|
| LNG07 | island(proxy) | 30.6 42.5 21.1 | x1 (luck>=27 at 1) | 168.7 / 26.4k / -19.2k / 101.9% | 30 | 7 / 7 | 6 / 6 (1) | 130.0 / 30.5k |
| LND03 | plateau(proxy) | 13.5 24.2 9.6 | x2 (luck>=27 at 1 2 3) | 166.2 / 27.1k / -18.1k / 103.1% | 29 | 8 / 7 | 6 / 5 (1) | 128.2 / 31.4k |
| LNC10 | plateau(proxy) | 11.4 24.7 12.0 | x2 (luck>=27 at 1 2) | 166.1 / 27.0k / -20.6k / 102.8% | 30 | 8 / 7 | 7 / 6 (1) | 138.5 / 28.0k |
| NFA | island(proxy) | 14.9 9.5 24.9 | x1 (luck>=27 at 1) | 165.6 / 26.9k / -20.5k / 102.1% | 30 | 8 / 8 | 5 / 5 (1) | 125.7 / 31.7k |
| LNC10_fr | plateau(proxy) | 11.0 18.4 12.4 | x2 (luck>=27 at 1 2) | 164.6 / 27.1k / -20.6k / 102.1% | 30 | 8 / 7 | 7 / 6 (1) | 131.5 / 29.3k |
| MX13 | plateau(proxy) | 6.0 10.4 6.3 | x2 (luck>=27 at 2) | 163.8 / 27.2k / -20.1k / 101.9% | 28 | 8 / 7 | 5 / 4 (1) | 144.2 / 27.1k |
| LNJ05 | plateau(proxy) | 6.9 15.5 5.8 | x1 (luck>=27 at 1) | 163.7 / 27.1k / -19.5k / 101.5% | 29 | 10 / 7 | 8 / 6 (0) | 134.2 / 29.0k |
| NYB8_rng_20 | plateau(proxy) | 9.8 17.2 13.1 | x2 (luck>=27 at 1 2) | 163.7 / 27.1k / -22.3k / 101.6% | 30 | 7 / 8 | 4 / 4 (1) | 136.6 / 28.5k |
| LND10 | plateau(proxy) | 13.8 21.5 21.2 | x2 (luck>=27 at 1 2) | 163.4 / 27.7k / -20.6k / 103.5% | 30 | 6 / 5 | 5 / 4 (1) | 133.1 / 28.9k |
| V3C00 | plateau(proxy) | 5.8 4.5 4.0 | x4 (luck>=27 at 2 3 4) | 162.2 / 27.4k / -20.3k / 101.7% | 30 | 7 / 7 | 4 / 4 (1) | 143.0 / 27.1k |
| LNF05 | plateau(proxy) | 10.0 7.7 6.6 | x2 (luck>=27 at 1 2) | 161.8 / 27.6k / -20.6k / 102.2% | 29 | 7 / 5 | 6 / 4 (1) | 142.6 / 27.0k |
| NPB03 | plateau(proxy) | 4.7 13.0 7.9 | x2 (luck>=27 at 1 2) | 161.8 / 27.5k / -20.5k / 101.8% | 28 | 6 / 5 | 4 / 2 (2) | 143.1 / 27.7k |
| V3A21 | plateau(proxy) | 10.8 6.7 11.6 | x2 (luck>=27 at 2) | 161.8 / 27.7k / -18.5k / 102.7% | 30 | 8 / 7 | 5 / 4 (1) | 127.1 / 31.1k |
| LNA09 | island(proxy) | 11.1 8.9 11.3 | x1 (luck>=27 at 1) | 161.5 / 27.3k / -19.2k / 100.9% | 30 | 7 / 7 | 6 / 5 (1) | 132.8 / 29.5k |
| LNA05 | island(proxy) | 6.3 16.6 6.1 | x1 (luck>=27 at 1) | 161.2 / 27.3k / -18.8k / 100.7% | 30 | 7 / 7 | 6 / 5 (1) | 150.1 / 26.0k |
| LNJ07 | plateau(proxy) | 6.2 11.0 7.1 | x1 (luck>=27 at 1) | 161.1 / 27.3k / -16.8k / 100.8% | 28 | 8 / 5 | 4 / 4 (1) | 135.0 / 28.5k |
| BOTH7_vol_500 | plateau(proxy) | 3.9 6.1 6.4 | x5 (luck>=27 at 3 4 5 6) | 160.9 / 27.4k / -17.3k / 100.9% | 30 | 7 / 8 | 6 / 8 (0) | 135.6 / 28.5k |
| OOS24_vol_500 | island(proxy) | 3.9 6.1 6.4 | x5 (luck>=27 at 3 4 5 6) | 160.9 / 27.4k / -17.3k / 100.9% | 30 | 7 / 8 | 6 / 8 (0) | 135.6 / 28.5k |
| RDO10 | plateau(proxy) | 0.4 3.5 6.4 | x5 (luck>=27 at 3 4 5 6) | 159.8 / 27.4k / -17.3k / 100.2% | 30 | 6 / 8 | 4 / 6 (1) | 134.0 / 28.5k |
| LNE09 | plateau(proxy) | 8.8 7.4 11.7 | x1 (luck>=27 at 1) | 159.6 / 27.7k / -17.5k / 101.1% | 27 | 5 / 5 | 1 / 1 (4) | 135.1 / 29.4k |
| LNC02 | plateau(proxy) | 2.7 3.1 5.7 | x2 (luck>=27 at 2) | 159.0 / 27.7k / -23.5k / 101.0% | 30 | 7 / 6 | 6 / 5 (1) | 125.6 / 30.9k |
| LNB07 | plateau(proxy) | 18.0 17.4 12.5 | x1 (luck>=27 at 1) | 158.9 / 27.9k / -19.4k / 101.6% | 28 | 8 / 8 | 6 / 4 (1) | 126.0 / 30.8k |
| V3C19 | plateau(proxy) | 14.9 19.0 15.8 | x1 (luck>=27 at 1) | 158.3 / 28.1k / -16.7k / 101.7% | 28 | 8 / 7 | 5 / 5 (1) | 136.2 / 29.0k |
| NMC03 | plateau(proxy) | 2.9 2.2 3.1 | x2 (luck>=27 at 2) | 158.2 / 27.9k / -20.3k / 101.2% | 28 | 5 / 4 | 1 / 0 (4) | 128.2 / 29.9k |
| V3B09 | plateau(proxy) | 13.0 19.2 12.3 | x1 (luck>=27 at 1) | 158.2 / 28.1k / -16.7k / 101.6% | 27 | 8 / 7 | 5 / 5 (1) | 130.3 / 30.1k |
| V3C37 | plateau(proxy) | 6.4 5.1 5.3 | x3 (luck>=27 at 3) | 157.2 / 28.5k / -16.3k / 102.6% | 27 | 5 / 4 | 2 / 1 (3) | 124.0 / 31.6k |
| NPC05 | island(proxy) | 4.4 4.9 13.5 | x2 (luck>=27 at 1 2) | 156.9 / 27.8k / -17.4k / 100.0% | 29 | 4 / 4 | 0 / 0 (4) | 135.5 / 28.5k |
The larger score gains in this group (LNG07 x1 168.7, LND03 x1 166.2, LNC10 x1 166.1, NFA x1 165.6) fail held-out 7 / 7 or 8 / 7 or WF (LNG07 130.0, LND03 128.2, NFA 125.7 below the base 133.9), or are in-sample picks; LNJ05 holds out 10 / 7 (DD side fails). Books whose neighbours failed earlier but would now be admitted on the label rule: NFA (island, passes luck 30, held-out 8 / 8, but WF 125.7 and DD 26.9k); NPA10 is the only island in the pass list.

## Exact-set checks on the fade cells of the last pages (neighbours now only a label)
Exact 1-lot half-years (k$; TL3_HF_F2*): dib_240 vwap_reject F2DIB240: 29.5 / 23.9 / 16.4 (H2 = 56% of H0: knock-out FAIL on the exact series); pasl_20 fib60_false_break F2PASL20: 25.7 / 11.5 / 31.3 (H1 = 45% of H0: FAIL); kagi_14 trendline_reject F2KAGI14: 18.1 / 15.9 / 13.7 (PASS, island by the proxy, but it does not pass the DD / luck test on v96). time_m_13 opens_false_break is the exact set NMB10 (luck 9 on v93, fails). So none of the three fade cells that held the tape gate is added by the re-rank: the exact series disagree with the tape on their half-year records.
Fades in the pass list (from the trigger names where known): LND03 / LNB10 family = cross-market against crude (fade class) fail held-out / WF; LNJ18, LNC07, LND01, NYC12, NYB27, OOS17, NMU10, NPA10 classes are not recoverable from the registry names. Asia has no cell that passes all gates on v96 (RDO10 / BOTH7 pass luck and the DD test but fail held-out / WF).

## What EX-FIT should build (exact rows on v96, caps scaled, one row per book at the shown lots)
LND01 x4, NPA10 x2, NYC12 x3, LNJ18 x1, NMU10 x1, OOS17_tick_300 x2, NYB27_rng_40 x2, LNC07 x1 (session sets: London LO_TG, NY PM NP_TG with NPA02 x4, NY AM R90_NY_f2d16n0_SN_TG). Linear estimates here; the exact joint rows decide.
