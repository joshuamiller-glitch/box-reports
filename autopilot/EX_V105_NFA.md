# EX_V105_NFA - what NFA x1 is, and the discipline screens (best-of-80 add on v102c)

**Definition found** (code/gate/ny_cells_run.py line 7; set builder code/exit_refit/build_ny_new.py, EX-FIT add-stream R344_NY_NFA_w1.parquet): NFA = early-open NY AM cell. Row `frenko_28` (renko bricks, scale-fix row /mnt/l2/l2vast/_scalefix/eval/frenko_28); trigger `trig_momentum_mvote|v3of5|{scale 1.0, thr 0.25}|both`, **INVERTED (inv = True: the trade side is the opposite of the module side = a fade / mean-reversion of the momentum vote)**; filter set `B_hma_turn`; bracket `e_t120_s120_T0_cd5` (target 120 / stop 120 points, no time exit, cooldown 5); entry window 09:30-10:30 ET only (tod 570-630; events: 785 at 09:xx, 271 at 10:xx, earliest 10:00:11 ET on stored events); 1 lot; 1,056 events 2023-04-03..2026-11-13 (17-43 per month in 2026); tape-built (renko from prints), L2: NO (no L2 filter in the filter set; B_hma_turn is a price filter). Not in the KO pack list (no KO_PACK page) which is why EX-GATE could not find a cell definition; the code above is the definition and the event file is /mnt/l2/l2vast/_major_f/ev/HF_NFA.parquet (R344_NY_NFA_w1.parquet = lots 1 copy). Not a long-only trend book: none of the book-type labels cover a fade, so the live NY AM layers (chop (a) halves entries opposite to a full stop) interact with it.

## Row (exact): R396_DIV_NY_NFA_x1 with the corrected NY-FIB (R443C clone), whole book
v102c + NFA x1: +110k income (+2.6%), DD 24.65k (v102c 27.82k, -3.2k), ww -17.16k (-19.20k). On v102 (old NY-FIB): DD 24.65k vs 24.42k = +0.2k WORSE (income +110k): the DD gain exists only because v102c's NY-FIB episodes are deeper; the NFA add does not lower DD on v102.

## Discipline screens (code r447_nfa.py)
| screen | result |
|---|---|
| (1) 10 deepest v102c episodes | 9 better / 1 worse (-4.0, -2.3, -10.8, -3.7, 0.0, +2.1, -2.0, -2.4, -0.5, -0.1k); deepest episode total +13.3k, largest day 36% share |
| knock-out on the delta series (both H0 boundaries) | H0 from 05-01: H0..H4 = 22 / 5 / 21 / 37 / 12k (H1 = 23% of H0): FAIL; H0 from 04-30: 22 / 7 / 21 / 35 / 14 (H1 32%): FAIL |
| (2) windows excluded | DD v102c 27.8 -> 24.6; excluding deepest 1: 26.0 -> 24.6; deepest 2: 25.1 -> 24.6 (gain 0.5k remains) |
| (2) bootstrap P(DD lower) | 65% |
| (3) first-half fit (2023-09..2025-04-29) | picks NONE (the add is not chosen on the first half) |
| (3) nested over 10 splits | NFA picked 5 of 10; mean test DD ratio 1.029 (no out-of-sample gain) |
| (4) placebo against the best of the 80 R443C candidates (shuffle each candidate's daily delta within half-year blocks, 300 draws, take the best of 80 under income >= 97% and ww not worse by > 0.5k) | observed best gain 3.17k (NFA x1); placebo best-of-80: median 1.79k, p90 2.56k, p99 3.24k, max 3.76k; P(placebo best >= 3.17k) = 0.02 |
| (5) luck (shifted copies) | v102c 30 of 30, v102 30 of 30, v96 30 of 30 |
| held-out on v102c | 8 / 6 |

## Verdict
NFA x1: the best of 80 adds on v102c, and the one that survives the best-of-80 placebo (P 0.02) and luck (30 / 30 on all three bases), but it FAILS Josh's knock-out on its delta series (H1 = 5-7k against H0 22k, both boundaries), the first half does not pick it, nested gain is nil (ratio 1.029), and on the v102 base it is not a DD cut (+0.2k). Reading: NFA x1 is a diversifier that offsets the 2025-12..2026-03 NY AM episodes (the three deepest episodes sit there), not a stable edge; NOT validated, NOT recommended for the live build. The 80-candidate table is EX_V105_R443C_TABLE.csv.
