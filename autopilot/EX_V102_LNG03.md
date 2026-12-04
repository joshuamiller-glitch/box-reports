# EX_V102_LNG03: dossier on LNG03 x2 (cut5r25 / ext15tr50) on v102c (15:28Z, EX-GATE). Exact engine, size-neutral, 2023-09..2026-10, IN-SAMPLE. Forward caveat: one regime, 13 days.

**VERDICT: it does NOT survive the discipline screens. The "pass" is one episode plus selection noise.**

## 1. Definition
LNG03 = London HF cell, set TL3_HF_LNG03 (non-L2, tape-derived), row time_m_2 (2-minute bars), base LAD_tape_run_runv_fade_35511_both_WITH (FADE), variant ema100+B_heikin, cell e_t40_s30_T0_cd5 (stop 30 / target 40 points, exit at session end, 5-min cooldown). 830 events 2023-04-04..2026-11-13 (stored file /mnt/l2/l2vast/_major_f/ev/HF_LNG03.parquet), 1 lot per signal, add at x2 = 2 lots. London 1-lot rows are already in the London set (stack cap 21,600 x lots/14). Buildable by the relay: yes, signals use the tape run / run-volume feature + EMA100 + Heikin only (no L2); the live manager forms used here (cutat, tr + extended target) are the ones the live manager implements. L2 flag: noL2 (EX_FIT_KO92_cells_L2.csv).

## 2. Knock-out (own series, both boundaries 04-30 / 05-01; delta = own series for an add)
cut5r25: H0/H1/H2 = 9.2k / 10.0k / 9.7k (04-30) and 9.2k / 10.0k / 10.0k (05-01): PASS both. ext15tr50: 6.2k / 14.7k / 5.5k and 6.2k / 14.7k / 5.4k: PASS both (H2 = 89% of H0 after the 60% rule).

## 3. Plain rows (no key) and the key's contribution, v102c (base income 4,308k, DD 27.8k, ww -19.2k, WF 134.7)
| row | income | DD | ww | luck | held-out | WF |
|---|---|---|---|---|---|---|
| plain x1 | 100.7% | 26.8k (-1.0) | -19.3k | 24 | 10/9 | 140.3 |
| plain x2 | 101.0% | 26.6k (-1.2) | -19.9k | 25 | 10/9 | 141.9 |
| cut5r25 x2 | 100.8% | 26.2k (-1.6) | -19.0k | 28 | 10/10 | 143.9 |
| ext15tr50 x2 | 101.2% | 26.2k (-1.6) | -18.6k | 29 | 10/9 | 144.3 |
The keys add 0.4k of DD gain and +3 to +4 luck on top of a plain add that already gains 1.0-1.2k: the key is a small increment. Plain x3 / x4 rows (R483) queued, not landed at writing. Nested 10/10 and 10/9, no nested no-pick.

## 4. Placebo (random timing, selection included)
Pool = 215 candidates with a full exact series on v102c (145 KG3 forms + the R460C cells, NYC27 excluded). Bar = DD gain >= 1.6k at income >= 97% with held-out >= 8/8. REAL: 3 pool members pass (the two LNG03 forms and V2K0_L2 x2). PLACEBO: shifting each candidate's add by +-3..31 days (30 shifts) any pool member passes the bar in 21 of 30 shifted worlds (about 4-5 members per shifted world): a best-of-215 search reaches this bar by chance about 70% of the time. The bar is NOT discriminating at this search size.

## 5. Breadth
- 10 deepest base DD episodes: cut5r25 helps in 4 of 10 (+2.2k in the deepest, 2026-03-24..04-01, depth 27.8k; +1.8k 2025-12-09..11; +0.8k 2025-05-30..06-03; +0.3k 2024-09-30), hurts in 6 (-0.2k..-1.2k). The whole DD gain is the deepest episode.
- Excluded windows: removing the best 3 months of the add's income (delta 35.6k -> 18k) the DD is the BASE DD (27.8k); the 1.6k gain disappears.
- Week-block bootstrap (1,000 draws): median DD improvement -0.1k, P(improve) 0.45, 5th percentile -2.4k.
- Top 5 days of the add 13.9k (39% of +35.6k); 23 of 37 months positive.
- First-half fit forward: fit to 2025-04 (score 78.0 -> 78.3 with the add, no case to adopt it), second half 2025-05..2026-10: score 86.4 -> 92.8, delta +29k, DD 27.8k -> 26.2k.

## 6. Forward events 11-16..12-02
Builder (fwd_books, London session 1, row time_m_2): history pre-2025-11 555 / 558 events exact, Nov 5-13 7 / 7 exact. FORWARD EVENTS 11-16..12-02: ZERO, although bars exist to 12-02. The cell fires 17-29 times a month (about 9 expected in 13 days): zero is unusual; the tape-run feature table beyond 11-13 may not be covered by the forward feature root, so treat as UNVERIFIED (not as a flat forward). No forward add row built.

## 7. Base dependence
Luck on v102c 28 (plain x2 25), v96 24, v93 11. On the v93 base the add RAISES the DD (30.9k -> 31.9k): v93's drawdown episodes are not the ones LNG03 offsets; correlation of the delta with (v93 - v102c) base difference -0.02. The v102c gain is specific to the 2026-03/04 and 2025-12 episodes of this base.

## Conclusion
A modest, knock-out-clean London fade (+36k to +53k over 37 months at x2) with a DD gain that is one episode, vanishes without 3 months, is below bootstrap significance (P 0.45), and is matched by chance in 70% of placebo worlds. Not a build candidate on DD; as an income add it is neutral-positive and non-L2. No change to the book recommended.
