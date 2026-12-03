# EX-GATE: full gates on the fade stack adds (order 2015Z item 1-2; v93 TG base +3,832k / DD 30.9k / ww -22.8k / score 124.1)

Labels: tape estimator for grid / neighbours / drift (5-minute-class bars of each row, 1 lot, $4.84, in-sample); exact engine, 1-lot MF1 daily series for the knock-out rule and for rows. Half-years back from 2026-10-30 (H0 2026-04-30..10-30, H1 2025-10-30..2026-04-29, H2 2025-04-30..10-29, H3, H4 earlier).

## Josh's knock-out rule by half-year (exact 1-lot, k$): net > 0 in H0, H1, H2 and H1, H2 >= 60% of H0
| Book | H0 / H1 / H2 / H3 / H4 | keep H1 / H2 | Rule |
|---|---|---|---|
| V2_pnf_7_1 (fade, inverted Donchian) | 10.5 / 13.3 / 9.5 / 10.1 / 7.1 | 1.27 / 0.90 | PASS, all 5 half-years positive |
| NPA02 (fade, anchored VWAP) | 6.3 / 9.6 / 8.9 / 7.6 / 2.3 | 1.53 / 1.42 | PASS, all 5 positive |
| V3B16 (VWAP-band break, trend side) | 8.4 / 17.7 / 8.9 / 5.1 / 7.3 | 2.10 / 1.06 | PASS, all 5 positive |
| V3C18d15 (ATR-channel break, trend) | 8.8 / 15.8 / 6.7 / 1.5 / 15.5 | 1.79 / 0.76 | PASS, all 5 positive |
| LNA10 (fib reject, needs L2) | 17.3 / 7.4 / 11.8 / 6.3 / 4.7 | 0.43 / 0.68 | FAIL (H1 only 43% of H0) |

## Trigger / row neighbours, 72-bracket plateau, drift (tape)
| Book | Own bracket rank / % of best / plateau (brackets with >= 4 of 5 periods positive) | Bracket neighbours (net k$, periods pos) | Trigger neighbours | Row neighbours | Drift pct A / B / C |
|---|---|---|---|---|---|
| V3B16 (trigger LAD_bands_vwap_break_90887: minbars 20, k 1.0; ema100 + vr100_1.2 + B_psar; vsess_30; e_t60_s60_T0; 15-min delay) | rank 3 of 72, 83% of best (best e_t120_s60_T0 +63.3k), 50 brackets | e_t40_s60 +41.9k 5/5; e_t120_s60 +63.3k 5/5; e_t60_s120 +40.6k 4/5; e_t60_s30 +26.4k 4/5 | minbars 10: 5/5 (+41.7k); minbars 30: 3/5 (+10.5k) | vsess_50 4/5 (+49.1k); vsess_80 4/5 (+58.2k) | 100 / 100 / 100 |
| V3C18d15 | rank 10 of 72, 70% of best, 61 brackets | e_t60_s15 +53.9k 5/5; e_t120_s30 +76.1k 5/5 | n 10 k 4: 5/5; n 40 k 4: 4/5 | time_m_3 5/5; time_m_5 2/5 | 100 / 100 / 100 |
| NPA02 (earlier gate, nobook) | rank 14 of 72, 44% of best | | 1 of 3 | | 100 / 100 |
| V2_pnf_7_1 | NOT GATEABLE: the base trigger parameters are not in any registry key; 20 donchian keys x INV / not x filter / bare were tried on the pnf_7 bars and none reproduces the exact per-period nets (best distance 25.9k vs target 10.8 / 13.1 / 10.3 / 10.3 / 6.0k) | | | | |
V3B16 and V3C18d15 pass the full gate (plateau 50 / 61 brackets, trigger / row / bracket neighbours mostly 4-5 of 5, drift 100). NPA02 is the weakest of the gated (trigger 1 / 3). V2_pnf_7_1 needs the HF cell generator (code/hf/cat/cat_catalogue.py) to rebuild its neighbours: not done.

## Managed-exit and own-bracket search, judged on whole-book DD on v93 TG
Exact rows (sets): EX-FIT's TL3_EXF_R112_AS_{V2_pnf_7_1_x3, V3B16_x3, V3C18d15_x4}_<form> and R112_NP_NPA02_x4_<form> with forms plain, G50_75 (give-back keep 75% arm 50%), G50_67, G30_75, C15_50, C30_50, G50_75C15_50, T60, T120 (time exits); and mine TL3_EXG_FG_<cell>_<form>_TG with forms kG75_30 (keep 75% arm 30%), kTR50_1, kTR75_1, kCUT15_50, b50 (stop and target x0.5), b75 (x0.75), sT50 (target x0.5), tx60 (time exit 60 min) = 32 sets, 1,304 rows queued (class -4 / -3) on the base sets TL3_EXF_R98_AS_* / R99_NP_NPA02_x4_TG. Status at this writing: R112 rows landing (G50_75 and plain first), my FG rows queued behind them; nothing is read yet. Reader: code/exit_refit/fade_exit_read.py (whole-book income %, DD, ww, score, luck, held-out per set, base DD 30.9k). The unmanaged form to beat per book: plain 120 / 120 for V2_pnf_7_1 (exact plain row +3,954k / DD 28.3k / ww -20.3k), 25 / 25 for NPA02 (DD 29.2k), 60 / 60 for V3B16 (29.7k, ww -18.7k), 120 / 15 for V3C18d15 (29.4k).
Result table to follow when the sets land (hand-over names for EX-FIT: the managed forms that hold on whole-book DD at income >= 97%).
