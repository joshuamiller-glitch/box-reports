# EX_V97F_BOOKS (EX-FIT, 4 Dec 2026): new books / exit-side forms aimed at the three v97F episodes

v97F = +4,347k / DD 26.0k / ww -17.6k / wd -25.8k (EX_V97F_NEXT.md). Episodes: #1 2025-01-17..21 (26.0k, two-way chop, ratio 0.63: NMC01, MX16, NMA06, NY-FIB), #2 2025-05-29..30 (25.8k, NP-DOW -13.6k on a high-range day, ratio 1.42), #3 2026-03-23..25 (25.4k, longs -31.2k after a +209-point overnight move: N0083, NP-DOW, NMD03, NY-FIB). Code code/ex_fit/r241_sets.py, r244_read.py (exact), r242_gap.py (replay), r243_chop.py (linear).
## 1. NP-DOW exit / loss side and a counter-trade hedge (EXACT TG rows, v97F NP set with the change on the DOW stream; sets TL3_EXF_R241_NPDOW_*_TG, TL3_EXF_R241_NPDOWfade_x{2,4}_TG)
```
v97F base +4347k DD 26.0k ww -17.6k wd -25.8k
| row | income | % v93 | DD | worst week | worst day | L13 DD / L26 DD | score | held-out score / DD | luck |
|---|---|---|---|---|---|---|---|---|---|
| NP-DOW cut at 10 min / -0.5R | +4339k | 99.8% | 26.0k | -17.6k | -25.8k | 21.9k / 23.5k | 167.0 | 2/10, 10/10 | 22/30 |
| NP-DOW cut 15 / -0.5R | +4332k | 99.6% | 26.0k | -17.6k | -25.8k | 21.9k / 21.9k | 166.8 | 2/10, 10/10 | 16/30 |
| NP-DOW cut 30 / -0.5R | +4300k | 98.9% | 26.0k | -17.6k | -25.8k | 21.9k / 21.9k | 165.5 | 0/10, 9/10 | 26/30 |
| NP-DOW cut 15 / -0.75R | +4342k | 99.9% | 26.0k | -17.6k | -25.8k | 21.9k / 21.9k | 167.1 | 3/10, 10/10 | 5/30 |
| NP-DOW cut 15 / -1.0R | +4347k | 100.0% | 26.0k | -17.6k | -25.8k | 21.9k / 21.9k | 167.4 | 0/10, 10/10 | 0/30 |
| NP-DOW max 1 full stop per day | +4315k | 99.3% | 28.1k | -23.6k | -25.8k | 21.9k / 21.9k | 153.7 | 2/10, 3/10 | 25/30 |
| NP-DOW max 2 full stops per day | +4348k | 100.0% | 26.0k | -17.6k | -25.8k | 21.9k / 21.9k | 167.4 | 4/10, 10/10 | 1/30 |
| NP-DOW day loss cap 1R | +4336k | 99.7% | 26.0k | -18.0k | -25.8k | 21.9k / 21.9k | 166.9 | 4/10, 10/10 | 11/30 |
| NP-DOW day loss cap 2R | +4347k | 100.0% | 26.0k | -17.6k | -25.8k | 21.9k / 21.9k | 167.4 | 0/10, 10/10 | 0/30 |
| NP-DOW day loss cap 3R | +4347k | 100.0% | 26.0k | -17.6k | -25.8k | 21.9k / 21.9k | 167.4 | 0/10, 10/10 | 0/30 |
| NP-DOW fade x2 (opposite side, own bracket) | +4184k | 96.2% | 29.9k | -17.1k | -27.8k | 23.6k / 23.6k | 140.1 | 1/10, 3/10 | 27/30 |
| NP-DOW fade x4 | +4009k | 92.2% | 35.8k | -19.1k | -31.8k | 25.3k / 25.3k | 112.1 | 0/10, 1/10 | 29/30 |
WF(a) equal-DD all / L26 / L13:
  NP-DOW cut at 10 min / -0.5R                   19% / 27% / 23%
  NP-DOW cut 15 / -0.5R                          37% / 27% / 23%
  NP-DOW cut 30 / -0.5R                          30% / 23% / 15%
  NP-DOW cut 15 / -0.75R                         9% / 8% / 0%
  NP-DOW cut 15 / -1.0R                          0% / 0% / 0%
  NP-DOW max 1 full stop per day                 21% / 27% / 23%
  NP-DOW max 2 full stops per day                6% / 12% / 23%
  NP-DOW day loss cap 1R                         7% / 8% / 15%
  NP-DOW day loss cap 2R                         0% / 0% / 0%
  NP-DOW day loss cap 3R                         0% / 0% / 0%
  NP-DOW fade x2 (opposite side, own bracket)    34% / 62% / 85%
  NP-DOW fade x4                                 27% / 46% / 77%
NESTED over the 12 exact NP-DOW variants: picked 0/10; test DD<=v97F 0, income>=97% 0, mean test DD +0.0%; picks [None, None, None, None, None, None, None, None, None, None]

```
RESULT: NOTHING passes. Every exit-side / cap form leaves DD at 26.0k (the limiting episode is Jan 2025, not NP-DOW): cuts at 10 / 15 / 30 minutes (0.5R to 1.0R) cost 0.1-1.1% income for no DD change (held-out 0-3/10 on score, WF 0-37%); the per-day cap of 2 full stops and the day-loss caps of 2R / 3R never bind (identical row); a cap of 1 full stop per day RAISES DD to 28.1k and the worst week to -23.6k; the day-loss cap 1R trims income 0.3% with WF 7%. The counter-trade fade on the NP-DOW trigger (opposite side, own bracket, x2 / x4) fails the income gate and the DD: +4,184k (96.2%) / 29.9k and +4,009k (92.2%) / 35.8k; worst week -17.1k at x2 (0.5k better) but WF 34% and held-out 1/10, 3/10: no hedge value on the DD day.
## 2. Long-side-after-gap (episode #3): gap-day side filters on every session (replay on the v97F trade lists: skip or halve a side when the move at entry vs the previous RTH close is beyond +-50 / 100 / 150 / 200 / 300 points; 250 variants over all sessions and per session; the live trade mean at entry in the episode: longs +209 points above the prior close, shorts +94)
```
episode #3 trades: mean overnight move at entry (entry px - prior RTH close): long 209 pts (n=47), short 94 pts (n=50)
v97F base +4347k DD 26.0k ww -17.6k
250 variants
1 lower DD at income >= 97%; gates:
AS | long skip when move >= +100 | half | n 522 | +4246k (97.7%) | DD 25.8k | ww -17.6k | held-out 4/10, 9/10 | luck 30/30 | WF 48% / 54% / 69%

```
RESULT: NOTHING passes: 1 of 250 variants lowers DD at income >= 97% (Asia longs halved when the move >= +100: 25.8k, held-out 4/10 and 9/10, WF 48%). The episode's longs were chasing an up-move, but the same filter removes more winners than losers elsewhere. A no-L2 gap-day FADE book was not found in the registry: the closest are the state-gated screens below.
## 3. Chop / low-range-day fade book (NY AM and Asia): the 988-set registry restricted to low-range days (ratio <= 0.75 or <= 0.9) as a linear gated add on v97F, 1-4 lots (additive)
```
v97F base DD 26.0k +4347k
0 (cell, gate, lots) combos lower DD by >= 0.3k at income >= 97% (linear, additive)
| cell | session | gate | lots | DD | ww | income | held-out s/d |
|---|---|---|---|---|---|---|---|

```
RESULT: NOTHING passes: no registry cell gated to the low-range days lowers DD by 0.3k at income >= 97% (best 25.8k: BOTH13_renko_40 / BOTH15_renko_10 x1, i.e. -0.2k); the high-range gate and every cell gated to all days are in the same table: the all-days screens show a handful of ungated cells that lower the v97F DD by about 1.1k in the linear screen (MX17 x1: 24.9k at 101.4% income; NT8_PL_BAR_rv_10_7 x2: 24.9k at 98.9%; NT8_PL_SW_L5R10 x2: 25.1k) which are LEADS for EX-GATE (they are not chop-day books and have not been through the exact / held-out gates).
## Conclusion
No new book or exit-side form for the three v97F episodes passes at income >= 97% on v97F: the NP-DOW-specific exits do not touch the real limiting episode (Jan 2025: NMC01 / MX16 / NMA06 / NY-FIB, two-way chop on a quiet day), the gap-day side filters and the low-range gated registry cells do not move DD beyond -0.2k, and the NP-DOW counter-trade is a loser. v97F's DD of 26.0k stays until a new candidate (the ungated registry leads above) passes the exact gates.
