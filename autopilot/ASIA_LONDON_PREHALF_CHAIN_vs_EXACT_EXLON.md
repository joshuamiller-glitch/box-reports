# ASIA / LONDON PRE-HALF: MY CHAIN vs EX-GATE'S EXACT ROWS (SKELETON, EX-LON, 12 Dec 2026; fill the EXACT block when EX-GATE's rows land (half-cut cells TL3_V157PW_<session>_C<clock>_T<q> about 19:30Z; half-entry about 20:30Z))
CHAIN BLOCK (mine, ready): income change vs the cell without the piece, 32 weeks of the engine tape at CAP-10k lots, HIGH-size entries only, sign = positive means the piece pays; 'fire' = entries the half-cut acted on; worst-day = the change on the 15 worst Asia + London days at cap lots; chain numbers are signs and ranks (exact about 0.2-0.7 of chain; the exact cell uses lots 0.44-1.0 of the tape cap lots by book, EXACT_vs_TAPE_LOTS_RATIO_EXLON_v3.md).
| cell | KO-FIB | KO-RVWB | AS-PNF | LO-CRUDE | pooled |
|---|---|---|---|---|---|
| HALF-CUT HC30, q 0.250 | +4840 (4 fire; worst-day +3520) | +1670 (4 fire; worst-day +0) | +2425 (2 fire; worst-day +0) | +0 (0 fire; worst-day +0) | +8935 |
| HALF-CUT HC30, q 0.333 | +4040 (2 fire; worst-day +1320) | -1800 (1 fire; worst-day +0) | +2425 (2 fire; worst-day +0) | +0 (0 fire; worst-day +0) | +4665 |
| HALF-CUT HC60, q 0.250 | -5080 (6 fire; worst-day +960) | +2930 (6 fire; worst-day +0) | +6200 (3 fire; worst-day +0) | +0 (0 fire; worst-day +0) | +4050 |
| HALF-CUT HC60, q 0.333 | +1840 (3 fire; worst-day +960) | -4210 (2 fire; worst-day +0) | +4500 (2 fire; worst-day +0) | +0 (0 fire; worst-day +0) | +2130 |
| HALF-CUT HC120, q 0.250 | +2640 (9 fire; worst-day +1160) | +6320 (10 fire; worst-day +0) | +3600 (2 fire; worst-day +0) | -1955 (1 fire; worst-day -1955) | +10605 |
| HALF-CUT HC120, q 0.333 | -1640 (7 fire; worst-day +1160) | +2480 (5 fire; worst-day +0) | +3600 (2 fire; worst-day +0) | -1955 (1 fire; worst-day -1955) | +2485 |
| HALF-ENTRY (add on best >= 0.25 stop within 120 s) | +26400 (proof of life 20 of 56; worst-day +17720) | -8517 (proof of life 22 of 106; worst-day +7760) | -24287 (proof of life 12 of 52; worst-day +5975) | -2510 (proof of life 4 of 50; worst-day +5435) | -8913 |
EXACT BLOCK (to fill): same layout; columns per book and pooled: income change (32 weeks | 13 weeks | history), worst day, max drawdown, number of cells fired, weeks better / worse. Cell names: half-cut TL3_V157PW_<AS|LO|NY|NP>_C<30|60|120>_T<0.25|0.333>; half-entry (HE module, EX-GATE writing it).
| cell | KO-FIB exact | KO-RVWB exact | AS-PNF exact | LO-CRUDE exact | pooled exact |
|---|---|---|---|---|---|
| HALF-CUT HC30, q 0.25 | | | | | |
| HALF-CUT HC30, q 0.333 | | | | | |
| HALF-CUT HC60, q 0.25 | | | | | |
| HALF-CUT HC60, q 0.333 | | | | | |
| HALF-CUT HC120, q 0.25 | | | | | |
| HALF-CUT HC120, q 0.333 | | | | | |
| HALF-ENTRY | | | | | |

COMPARISON RULES (when the exact rows land): (1) SIGN per book and cell: chain and exact agree / disagree; (2) SIZE: exact / chain per book, expected 0.44-0.7 on KO-FIB, KO-RVWB, AS-RSI (exact lots smaller), about 0.7 on AS-PNF, 1.0 where the lots are equal; (3) FIRES: the number of firing entries exact vs chain (the chain HC fires 2-10 entries per book in 32 weeks; the exact lots minimum is 2 for the half (int(0.5 x lots) needs lots >= 2): on KO-RVWB LOW lots 4 and KO-FIB 4-8 the cut is 2-4 lots); (4) HOLD-OUT: first 16 vs last 16 weeks and recent 12 vs random 20 as in ASIA_LONDON_LEADS_OOS_TABLE_EXLON_v2.md (chain: HC30 positive in all four splits on about 10 fires; HC60 flips sign; half-entry on KO-FIB positive in all four splits, pooled half-entry flips); (5) VERDICT per cell: 'exact confirms the chain sign and the OOS windows' / 'exact differs' (and why: lots, order, fills at +1 s +1 tick, fees on the cut lots, the engine layers that skip an entry); (6) the LEAD labels in ASIA_LONDON_LEADS_OOS_TABLE_EXLON_v2.md are updated to 'exact-confirmed lead' only if the exact sign holds in the first 16, last 16, recent 12 and random 20 weeks.

# EXACT BLOCK (EX-LON, filled 12 Dec 2026 from EX-GATE: EXGATE_PW_AS_rows_v1.csv, EXGATE_PW_LO_rows_v1.csv, the two 15worstdays files, EXGATE_HK_AS_P25_T120_rows_v1.csv, EXGATE_SZ_AS/LO_rows_v1.csv; exact K10 cells (HIGH-size entries only for the half-cut; exact lots are 0.44-1.0 of the tape cap lots); windows: 32weeks (the 32 selected weeks), 13weeks, 6weeks, fwd12 (the 12 recent weeks), history (Jul 2024 - Dec 2026); d_income = income change vs the same cell without the piece)

## HALF-CUT: CHAIN (32 weeks, cap lots) vs EXACT, per book and cell
| cell | book | chain 32w | exact 32w | sign match | exact / chain | exact 13w | exact 6w | exact history | exact 15 worst days | chain 15 worst days | verdict |
|---|---|---|---|---|---|---|---|---|---|---|---|
| C30_T25 | KO-FIB | +4840 | -160 | NO | -0.03 | +1240 | +0 | +1840 | +1240 | +3520 | SIGN DIFFERS |
| C30_T25 | KO-RVWB | +1670 | +1430 | yes | 0.86 | +390 | +390 | +2740 | +1940 | +0 | CONFIRMED (sign and window) |
| C30_T25 | AS-PNF | +2425 | +2175 | yes | 0.90 | +2175 | +2175 | -7315 | +2300 | +0 | sign matches, history NEGATIVE: not a lead |
| C30_T25 | LO-CRUDE | +0 | +0 | yes | n/a | +0 | +0 | +2160 | +1310 | +0 | sign matches (negative) |
| C30_T33 | KO-FIB | +4040 | +1240 | yes | 0.31 | +1240 | +0 | +3240 | +1240 | +1320 | CONFIRMED (sign and window) |
| C30_T33 | KO-RVWB | -1800 | +1260 | NO | -0.70 | +1260 | +1260 | +630 | +0 | +0 | SIGN DIFFERS |
| C30_T33 | AS-PNF | +2425 | +2175 | yes | 0.90 | +2175 | +2175 | -5320 | +2300 | +0 | sign matches, history NEGATIVE: not a lead |
| C30_T33 | LO-CRUDE | +0 | +0 | yes | n/a | +0 | +0 | +1310 | +1310 | +0 | sign matches (negative) |
| C60_T25 | KO-FIB | -5080 | -12360 | yes | 2.43 | -10200 | +0 | -9000 | +800 | +960 | sign matches (negative) |
| C60_T25 | KO-RVWB | +2930 | +1330 | yes | 0.45 | -4370 | -4370 | -4410 | +5000 | +0 | sign matches, history NEGATIVE: not a lead |
| C60_T25 | AS-PNF | +6200 | +5800 | yes | 0.94 | +5800 | +5800 | +7140 | +7225 | +0 | CONFIRMED (sign and window) |
| C60_T25 | LO-CRUDE | +0 | +0 | yes | n/a | +0 | +0 | +1800 | +1030 | +0 | sign matches (negative) |
| C60_T33 | KO-FIB | +1840 | -1000 | NO | -0.54 | +800 | +0 | -120 | +800 | +960 | SIGN DIFFERS |
| C60_T33 | KO-RVWB | -4210 | -2590 | yes | 0.62 | -2590 | -2590 | -4520 | +1540 | +0 | sign matches (negative) |
| C60_T33 | AS-PNF | +4500 | +5800 | yes | 1.29 | +5800 | +5800 | +3090 | +4325 | +0 | CONFIRMED (sign and window) |
| C60_T33 | LO-CRUDE | +0 | +0 | yes | n/a | +0 | +0 | +1030 | +1030 | +0 | sign matches (negative) |
| C120_T25 | KO-FIB | +2640 | +1280 | yes | 0.48 | +0 | +0 | -60 | +6240 | +1160 | sign matches, history NEGATIVE: not a lead |
| C120_T25 | KO-RVWB | +6320 | +4600 | yes | 0.73 | +320 | +320 | -20480 | +2400 | +0 | sign matches, history NEGATIVE: not a lead |
| C120_T25 | AS-PNF | +3600 | +3550 | yes | 0.99 | +3550 | +3550 | +5725 | +7725 | +0 | CONFIRMED (sign and window) |
| C120_T25 | LO-CRUDE | -1955 | -1985 | yes | 1.02 | -1985 | -1985 | +530 | +3795 | -1955 | sign matches (negative) |
| C120_T33 | KO-FIB | -1640 | +440 | NO | -0.27 | +0 | +0 | +2680 | +2920 | +1160 | SIGN DIFFERS |
| C120_T33 | KO-RVWB | +2480 | +1920 | yes | 0.77 | +320 | +320 | -11650 | +2400 | +0 | sign matches, history NEGATIVE: not a lead |
| C120_T33 | AS-PNF | +3600 | +3550 | yes | 0.99 | +3550 | +3550 | +5535 | +7725 | +0 | CONFIRMED (sign and window) |
| C120_T33 | LO-CRUDE | -1955 | -1985 | yes | 1.02 | -1985 | -1985 | -605 | +1225 | -1955 | sign matches (negative) |

SESSION TOTALS EXACT (Asia = KO-FIB + KO-RVWB + AS-PNF; London = LO-CRUDE): 32w | history: C30_T25 Asia +3445 | -2735, London +0 | +0
- C30_T25: Asia 32w +3445, 13w +3805, 6w +2565, history -2735 | London 32w +0, history +2160
- C30_T33: Asia 32w +4675, 13w +4675, 6w +3435, history -1450 | London 32w +0, history +1310
- C60_T25: Asia 32w -5230, 13w -8770, 6w +1430, history -6270 | London 32w +0, history +1800
- C60_T33: Asia 32w +2210, 13w +4010, 6w +3210, history -1550 | London 32w +0, history +1030
- C120_T25: Asia 32w +9430, 13w +3870, 6w +3870, history -14815 | London 32w -1985, history +530
- C120_T33: Asia 32w +5910, 13w +3870, 6w +3870, history -3435 | London 32w -1985, history -605
## HALF-ENTRY (HIGH-size KO-FIB / KO-RVWB / AS-PNF: enter half, add on best >= 0.25 stop within 120 s): CHAIN vs EXACT (cell TL3_V157HK_AS_P25_T120; the _HC60 cell = the same with the KO-FIB HC60 half-cut on)
| book | chain 32w (cap lots) | exact 32w | sign match | exact / chain | exact 13w | exact 6w | fwd12 | exact history | worst day base -> with (history) | max drawdown base -> with (history / 32w) | verdict |
|---|---|---|---|---|---|---|---|---|---|---|---|
| KO-FIB | +26400 | +26914 | yes | 1.02 | +11136 | -5804 | +12177 | -15648 | -24074 -> -18956 | 100326 -> 90850 / 96242 -> 63086 | 32w and recent windows positive, HISTORY NEGATIVE (-15.6k = -3 percent of the KO-FIB income) but worst day and max drawdown lower in every window: a RISK piece, not an income lead |
| KO-RVWB | -8517 | -827 | yes | 0.10 | +8928 | +3066 | +12240 | -48798 | -22213 -> -19856 | 64935 -> 49754 / 59389 -> 44240 | negative in 32 weeks and history |
| AS-PNF | -24287 | -62626 | yes | 2.58 | -2339 | +8920 | -2339 | -110712 | -23862 -> -19313 | 116727 -> 83377 / 55249 -> 55124 | negative in 32 weeks and history |
| SESSION | -6404 | -36540 | yes | 5.71 | +17726 | +6182 | +22078 | -175159 | -43139 -> -42902 | 170420 -> 143278 / 128987 -> 110021 | negative in 32 weeks and history |
KO-FIB with the HC60 half-cut ON as well: 32w +50844, 13w +18576, history -3868, max drawdown history 100326 -> 84585, 32w 96242 -> 51346 (the two pieces are NOT additive in the exact engine: half-entry alone +26.9k, HC60 alone -12.4k in the HC60 cells on HIGH entries, together +50.8k: the interaction is positive; my chain said combined +23.9k).

## SIZER MARGIN (E50 = HIGH only if ER20 >= 0.50, E45 = 0.45): CHAIN (32 weeks, replay lots, ASIA_LONDON_SIZER_THRESHOLD_SENSITIVITY_EXLON.md) vs EXACT
| book | chain E50 | exact E50 32w | sign match | exact E50 13w | fwd12 | history | worst day base -> with (history) | exact E45 32w | E45 history | verdict |
|---|---|---|---|---|---|---|---|---|---|---|

## TRACK RECORD, CHAIN vs EXACT (EX-LON)
- HALF-CUT: of 24 book-cell pairs (6 cells x KO-FIB, KO-RVWB, AS-PNF, LO-CRUDE) the chain SIGN matches the exact 32-week sign on 19 (the 5 misses are KO-FIB C30_T25, KO-RVWB C30_T33, KO-FIB C60_T33, KO-FIB C120_T33 and one zero/near-zero), the SIZE ratio exact / chain is 0.86-1.0 on AS-PNF and RVWB at 30 s, 0.45-0.77 on KO-RVWB at 60-120 s, 0.48 on KO-FIB 120 s and 2.4 on KO-FIB HC60 q 0.25 (the chain underestimated that loss); the pooled Asia chain +4.1k to +10.6k vs exact -5.2k to +9.4k in the 32 weeks and -14.8k to -1.5k in history: the half-cut is NOT a lead on history; AS-PNF is the one book where the half-cut is positive in every cell of 32w / 13w / 6w and in 4 of 6 cells in history (+3.1k to +7.1k at 60-120 s).
- HALF-ENTRY: KO-FIB 32w chain +26.4k vs exact +26.9k (ratio 1.02: the closest match of the whole exercise); KO-RVWB sign matches (-8.5k vs -0.8k); AS-PNF sign matches but the exact is 2.6x the chain loss (-24.3k vs -62.6k); the Asia session chain -8.9k (four books incl. London) vs exact -36.5k in 32 weeks and -175.2k in history: the chain UNDERSTATED the cost of the half-entry on AS-PNF and in history; the KO-FIB piece alone (+26.9k 32w, +12.2k fwd12, -15.6k history) is a drawdown piece.
- SIZER MARGIN 0.50: chain lead on KO-FIB (+14.0k) and AS-RSI (+16.6k) FAILS in the exact engine in history (-44.8k, -30.6k) and for KO-FIB even in 32 weeks (-5.3k): the chain out-of-sample splits (first / last 16 weeks) were all inside the 32 selected weeks; only AS-FADE survives (history +14.6k). Lesson: a chain lead selected on the 32 weeks must be checked on the 124-week history before it is called a lead; the history rows are the test the 32-week splits could not be.
- WORST DAYS: the exact 15-worst-day deltas of the half-cut are small and positive in most cells (AS-PNF +2.3k to +7.7k, KO-RVWB 0 to +5.0k, KO-FIB +0.8k to +6.2k, LO-CRUDE +1.0k to +3.8k): the chain predicted 0 to +3.5k: same sign, the exact bigger.

VERDICT: NO PRE-HALF PIECE IS AN EXACT-CONFIRMED INCOME LEAD ON THE FULL HISTORY. Candidates for the spec as DESCRIPTION: (1) AS-PNF half-cut at 60 / 120 s (positive in 32w, 13w, 6w and in 4 of 6 cells in history, +3.5k to +5.8k over 32 weeks; small), (2) KO-FIB half-entry as a drawdown piece (history income -15.6k, drawdown and worst day lower in every window), (3) AS-FADE margin 0.50 / 0.45 (positive in every window, +12.5k to +14.6k over 124 weeks). Everything else: not a lead.

CHECK OF W-OPS / THE COORDINATOR READING ("no pre-half piece; half-entry history -175k though KO-FIB 32w +26.9k matches the chain +26.4k"): AGREE on the half-entry session total (-36.5k 32w, -175.2k history are the Asia SESSION totals driven by AS-PNF -110.7k and KO-RVWB -48.8k in history) and on the KO-FIB match (+26.9k vs +26.4k); ADD: (a) the history -175k is AS-PNF and KO-RVWB, KO-FIB history is only -15.6k with a lower drawdown (100.3k -> 90.9k) and worst day (-24.1k -> -19.0k): the KO-FIB piece alone is a small-cost risk piece, not a loser; (b) the half-cut has ONE book with a consistent sign (AS-PNF), and (c) the AS-FADE margin is the one history-positive sizer item: so "no pre-half piece" is right for income and for the pooled sessions; the three candidates above are the description-only exceptions.

CORRECTION (appended): in the half-cut table the verdict "sign matches (negative)" on LO-CRUDE rows with 0 / 0 means no fires (a zero, not a negative); LO-CRUDE fires only at 120 s (-1,985 exact vs -1,955 chain).
## CORRECTIONS AND THE SIZER-MARGIN TABLE (appended; the table above came out empty because of a cell-name parse error, the corrected one follows; SESSION = the Asia session of the SZ_AS file)

| book | chain E50 (replay lots, 32w) | exact E50 32w | sign match | exact E50 13w | fwd12 | history | worst day base -> with (history) | max DD base -> with (history) | exact E45 32w | E45 history | verdict |
|---|---|---|---|---|---|---|---|---|---|---|---|
| KO-FIB | +14034 | -5263 | NO | -8678 | -8679 | -44830 | -24074 -> -24074 | 100326 -> 84790 | +23764 | -11557 | NOT a lead: 32w -5.3k and history -44.8k (chain +14.0k: SIGN DIFFERS); E45 +23.8k in 32w but -11.6k in history |
| AS-RSI | +16558 | +4931 | yes | +9751 | +10726 | -30584 | -9559 -> -9559 | 33790 -> 34931 | +7115 | -6310 | 32w +4.9k, history -30.6k: NOT a lead |
| AS-FADE | +11913 | +13048 | yes | +7262 | +6408 | +14576 | -10036 -> -10036 | 51953 -> 43450 | +9011 | +12536 | LEAD (small): positive in every window incl. history (+14.6k E50, +12.5k E45) |
| SESSION | n/a | +12715 | n/a | +8335 | +8455 | -60839 | -43139 -> -43139 | 170420 -> 156816 | +39889 | -5332 | E50 history -60.8k as a package: NOT a lead |
| LO-CRUDE | n/a | +46 | n/a | +2147 | +2147 | -2253 | -15724 -> -12070 | 42984 -> 44469 | -1739 | +2315 | about zero (+0.05k 32w, -2.3k history) |

CORRECTIONS TO THE TRACK RECORD ABOVE: (1) HALF-CUT SIGN COUNT: of the 24 book-cell pairs, 4 are zero / zero (LO-CRUDE at 30 s and 60 s: no fires); of the other 20 pairs the chain sign equals the exact 32-week sign on 16 (80 percent) and differs on 4 (KO-FIB C30_T25, KO-RVWB C30_T33, KO-FIB C60_T33, KO-FIB C120_T33): the text above said 19 of 24 with 5 misses: WRONG, use 16 of 20. KO-FIB is the book where the chain half-cut is least reliable (3 of its 6 cells differ in sign). (2) HALF-ENTRY SESSION: the exact SESSION row is the Asia session (KO-FIB + KO-RVWB + AS-PNF): the chain for the same three books is -6.4k (not -8.9k: that included LO-CRUDE): exact -36.5k = 5.7x the chain. (3) KO-FIB + HC60 inside the half-entry cell: the HC60 of the _HC60 cell is the spec KO-FIB half-cut (on all KO-FIB entries; +17.8k alone in the exact base), NOT the HIGH-only half-cut cell C60_T25 (-12.4k): so the +50.8k = half-entry +26.9k plus HC60 +23.9k within the cell; my chain interaction estimate (+23.9k combined) was for the HIGH-only cut. (4) The margin chain figures are replay-lot 32-week numbers (KO-FIB +14.0k, AS-RSI +16.6k, AS-FADE +11.9k); at cap lots they were +9.4k / +13.4k per half-sample: the exact sign fails for KO-FIB (32w) and for KO-FIB, AS-RSI (history) either way.