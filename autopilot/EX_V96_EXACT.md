# EX_V96_EXACT (EX-FIT, 3 Dec 2026): exact TG rows on v96 for EX-GATE's re-rank survivors

v96 (EX_V96_BASE.md) +4,368k / DD 28.5k / ww -17.4k / wd -24.8k / L13 DD 21.9k / L26 DD 23.0k / 153.2. All rows exact, TG, caps lots-scaled; % column in the first tables is vs v96 income (header text says v93, read it as v96). Adds: London = London set + plain LS bracket stream MF30 (stack cap 21,600 x (14 + lots) / 14); NY PM = the v96 NP set + MF31 (stack profit cap 11,200 x (10 + 4 + lots) / 10, stream cap [84,000, 25,200] x lots / 6); NY AM = v93 NY set + extra cell (caps x L / 22). Set names: TL3_EXF_R170_LO_{LND01_x4, LNC07_x1, LNC07_x2, LNC07_x4, LNJ18_x1}_TG, TL3_EXF_R170_NP_NPA10_x2_TG, TL3_EXF_R170_NY_{NMU10_x1, NYC12_x3, OOS17_tick_300_x2, NYB27_rng_40_x1, NYB27_rng_40_x2, NYB27_rng_40_x4}_SN_TG; ladder sets TL3_EXF_R173_{LNC07, NPA10}_L{2,3,5}_TG. Code code/ex_fit/r170_sets.py, r171_read.py, r172_combo.py, r173_sets.py.
## Singles, combinations, nested, WF
```
v96 base +4368k DD 28.5k ww -17.4k wd -24.8k L13 +482k DD 21.9k L26 +931k DD 23.0k score 153.2
| row | income | % v93 | DD | worst week | worst day | L13 DD / L26 DD | score | held-out score / DD | luck |
|---|---|---|---|---|---|---|---|---|---|
| LND01 x4 | +4438k | 101.6% | 27.1k | -18.7k | -24.8k | 21.9k / 24.2k | 163.8 | 10/10, 9/10 | 30/30 |
| LNC07 x1 | +4404k | 100.8% | 27.5k | -18.8k | -25.8k | 21.2k / 21.2k | 159.9 | 8/10, 8/10 | 30/30 |
| LNC07 x2 | +4405k | 100.9% | 27.5k | -18.8k | -25.8k | 21.2k / 21.2k | 160.0 | 8/10, 8/10 | 30/30 |
| LNC07 x4 | +4443k | 101.7% | 31.9k | -20.7k | -26.8k | 20.6k / 24.6k | 139.2 | 4/10, 3/10 | 23/30 |
| LNJ18 x1 | +4375k | 100.2% | 27.3k | -17.4k | -24.8k | 21.9k / 23.0k | 160.1 | 10/10, 10/10 | 29/30 |
| NPA10 x2 | +4415k | 101.1% | 27.1k | -18.0k | -24.8k | 22.8k / 23.0k | 163.0 | 7/10, 7/10 | 30/30 |
| NMU10 x1 | +4502k | 103.1% | 27.7k | -19.0k | -26.0k | 23.1k / 23.1k | 162.8 | 9/10, 7/10 | 30/30 |
| NYC12 x3 | +4451k | 101.9% | 27.6k | -17.9k | -26.3k | 24.0k / 24.0k | 161.4 | 7/10, 7/10 | 30/30 |
| OOS17_tick_300 x2 | +4443k | 101.7% | 27.8k | -17.3k | -24.2k | 21.6k / 22.0k | 159.7 | 8/10, 8/10 | 24/30 |
| NYB27_rng_40 x1 | +4405k | 100.8% | 28.1k | -17.3k | -24.4k | 21.1k / 23.5k | 157.0 | 7/10, 7/10 | 28/30 |
| NYB27_rng_40 x2 | +4428k | 101.4% | 28.1k | -16.8k | -24.4k | 21.1k / 24.3k | 157.3 | 6/10, 6/10 | 28/30 |
| NYB27_rng_40 x4 | +4488k | 102.7% | 38.4k | -16.6k | -24.4k | 20.4k / 27.3k | 116.8 | 5/10, 4/10 | 6/30 |
NESTED over the 12 single adds: picked 10/10; test DD<=v96 9, income>=97% 10, mean test DD -1.7%; picks ['LND01 x4', 'LNC07 x1', 'LNJ18 x1', 'LND01 x4', 'LND01 x4', 'LNC07 x1', 'LND01 x4', 'LND01 x4', 'LNC07 x1', 'LND01 x4']


| row | income | % v93 | DD | worst week | worst day | L13 DD / L26 DD | score | held-out score / DD | luck |
|---|---|---|---|---|---|---|---|---|---|
| LNC07x1 + NPA10x2 | +4451k | 101.9% | 26.3k | -18.3k | -25.8k | 21.2k / 21.2k | 169.4 | 8/10, 8/10 | 30/30 |
| LNC07x1 + NPA10x2 + OOS17x2 | +4526k | 103.6% | 26.3k | -18.0k | -25.1k | 21.0k / 23.9k | 172.3 | 8/10, 8/10 | 30/30 |
| LNC07x1 + NPA10x2 + NYB27x1 | +4487k | 102.7% | 26.6k | -18.7k | -25.3k | 20.5k / 20.6k | 168.7 | 8/10, 7/10 | 29/30 |
| NPA10x2 + NYB27x1 | +4452k | 101.9% | 26.9k | -16.8k | -24.4k | 21.8k / 23.0k | 165.8 | 6/10, 6/10 | 30/30 |
| LND01x4 + NPA10x2 + NYB27x1 | +4522k | 103.5% | 26.9k | -17.7k | -24.4k | 21.1k / 24.2k | 168.4 | 7/10, 6/10 | 30/30 |
| LNJ18x1 + NPA10x2 + NYB27x1 | +4459k | 102.1% | 26.9k | -16.3k | -24.4k | 21.8k / 23.0k | 166.0 | 8/10, 6/10 | 30/30 |
| LND01x4 + NYB27x1 | +4475k | 102.4% | 26.9k | -17.1k | -24.4k | 21.1k / 25.7k | 166.5 | 7/10, 7/10 | 30/30 |
| NPA10x2 | +4415k | 101.1% | 27.1k | -18.0k | -24.8k | 22.8k / 23.0k | 163.0 | 7/10, 7/10 | 30/30 |
| NPA10x2 + OOS17x2 | +4490k | 102.8% | 27.1k | -16.2k | -24.1k | 21.6k / 22.0k | 165.7 | 9/10, 8/10 | 27/30 |
| LND01x4 | +4438k | 101.6% | 27.1k | -18.7k | -24.8k | 21.9k / 24.2k | 163.8 | 10/10, 9/10 | 30/30 |
| LND01x4 + NYC12x3 | +4521k | 103.5% | 27.1k | -18.4k | -26.0k | 24.0k / 24.0k | 166.9 | 7/10, 7/10 | 30/30 |
| LND01x4 + OOS17x2 | +4513k | 103.3% | 27.1k | -20.0k | -24.1k | 21.6k / 23.2k | 166.6 | 8/10, 7/10 | 29/30 |
| LND01x4 + NPA10x2 | +4485k | 102.7% | 27.1k | -19.3k | -24.8k | 21.9k / 24.2k | 165.6 | 9/10, 6/10 | 29/30 |
| LND01x4 + NPA10x2 + OOS17x2 | +4560k | 104.4% | 27.1k | -20.5k | -24.1k | 21.6k / 24.1k | 168.3 | 8/10, 7/10 | 29/30 |

number of combos 39 ; correlation of the add increments (daily, vs v96):
         NMU10x1  NYC12x3  OOS17x2  NYB27x1  NPA10x2  LND01x4  LNJ18x1  LNC07x1
NMU10x1     1.00     0.03     0.05     0.09     0.02     0.03     0.05     0.01
NYC12x3     0.03     1.00     0.02     0.10    -0.02     0.02    -0.01    -0.03
OOS17x2     0.05     0.02     1.00     0.04    -0.02     0.01     0.05     0.03
NYB27x1     0.09     0.10     0.04     1.00    -0.01     0.02    -0.01     0.03
NPA10x2     0.02    -0.02    -0.02    -0.01     1.00    -0.03    -0.01     0.03
LND01x4     0.03     0.02     0.01     0.02    -0.03     1.00     0.08     0.06
LNJ18x1     0.05    -0.01     0.05    -0.01    -0.01     0.08     1.00     0.16
LNC07x1     0.01    -0.03     0.03     0.03     0.03     0.06     0.16     1.00
NESTED over the 39 combos: picked 10/10; test DD<=v96 8, income>=97% 10, mean test DD -1.6%; picks ['LND01x4 + NPA10x2 + NYC12x3', 'LNC07x1 + NYB27x1', 'LNJ18x1', 'LNC07x1 + NPA10x2', 'LND01x4 + OOS17x2', 'LNC07x1 + NYB27x1', 'LNC07x1 + NPA10x2', 'LND01x4 + OOS17x2', 'LNC07x1 + NYB27x1', 'LNC07x1 + NPA10x2']

WF(a) equal-DD all / L26 / L13 for singles and the top combos:
LNC07x1 + NPA10x2 75% / 81% / 85%
LNC07x1 + NPA10x2 + OOS17x2 75% / 73% / 77%
LNC07x1 + NPA10x2 + NYB27x1 75% / 81% / 69%
NPA10x2 + NYB27x1 67% / 58% / 46%
LND01x4 + NPA10x2 + NYB27x1 61% / 50% / 38%
LNJ18x1 + NPA10x2 + NYB27x1 67% / 58% / 46%
LND01x4 + NYB27x1 61% / 38% / 23%
NPA10x2 73% / 77% / 85%
single LND01x4 63% / 46% / 46%
single LNJ18x1 57% / 69% / 92%
single LNC07x1 58% / 77% / 85%
single NPA10x2 73% / 77% / 85%
single NMU10x1 58% / 42% / 38%
single NYC12x3 60% / 54% / 38%
single OOS17x2 67% / 69% / 100%
single NYB27x1 54% / 31% / 0%

```
## Ladder of the best combination (all four sessions x k)
```
v96 base x1 +4368k DD 28.5k (x1.00) ww -17.4k wd -24.8k score 153.2
v96 base x2 +8455k DD 57.6k (x2.02) ww -34.1k wd -48.0k score 146.8
v96 base x3 +12857k DD 86.1k (x3.02) ww -50.9k wd -72.2k score 149.3
v96 base x5 +21291k DD 143.7k (x5.04) ww -84.8k wd -120.3k score 148.2
v96 + LNC07 x1 + NPA10 x2 x1 +4451k DD 26.3k (x1.00) ww -18.3k wd -25.8k score 169.4
v96 + LNC07 x1 + NPA10 x2 x2 +8601k DD 54.9k (x2.09) ww -33.2k wd -47.8k score 156.7
v96 + LNC07 x1 + NPA10 x2 x3 +13036k DD 81.1k (x3.09) ww -51.6k wd -73.6k score 160.8
v96 + LNC07 x1 + NPA10 x2 x5 +21636k DD 135.9k (x5.17) ww -84.8k wd -121.3k score 159.3

```
## Reading
* Every re-rank survivor holds as an exact whole-book add at its re-rank lots (DD 27.1-28.1k vs 28.5k, income +0.2% to +3.1%): LND01 x4 27.1k (held-out 10/10, 9/10, luck 30), LNJ18 x1 27.3k (10/10, 10/10, luck 29; ww unchanged -17.4k), NPA10 x2 27.1k (7/10, 7/10, luck 30, WF 73%), LNC07 x1 / x2 27.5k (8/8, luck 30, WF 58% / L13 85%), NMU10 x1 27.7k (+3.1% income, 9/7), NYC12 x3 27.6k (7/7), OOS17_tick_300 x2 27.8k (8/8 but luck 24, WF 67% / L13 100%), NYB27 x1 / x2 28.1k (7/7, 6/6, ww best -17.3k / -16.8k but DD barely moves; x4 FAILS: DD 38.4k, luck 6). The unstable lots are confirmed: LNC07 x4 FAILS (31.9k, 4/3, luck 23) while x1 and x2 are identical (27.5k); NYB27 x4 fails.
* Correlation of the add increments is near zero (max 0.16 LNJ18 / LNC07, both London; 0.09-0.10 NYB27 with NMU10 / NYC12): the DD cuts are additive across sessions.
* BEST COMBINATION (one per session): LNC07 x1 + NPA10 x2: +4,451k (101.9%) / DD 26.3k (-7.7% vs v96) / ww -18.3k / wd -25.8k / L13 DD 21.2k / L26 21.2k / score 169.4; held-out 8/10 and 8/10; luck 30/30; WF 75% all / 81% L26 / 85% L13; ladder DD x2.09 / x3.09 / x5.17, scores 157 / 161 / 159 (v96 ladder 147-149). Adding OOS17_tick_300 x2 gives +4,526k / 26.3k / ww -18.0k / 172.3 (WF 75% / 73% / 77%, luck 30, held-out 8/8): income +1.7% more at the same DD. London-only (LND01 x4 or LNJ18 x1) combos reach 26.9-27.1k. Nested over the 39 combos (one per session): picked 10/10, test DD <= v96 in 8, income >= 97% 10, mean test DD -1.6% (picks scatter across LND01 / LNC07 / LNJ18 + NPA10 / NYB27 / OOS17: the individual choice is not stable, the family cuts DD about 1.5-2k on test).
* Worst week stays about -17.4k to -18.3k (the adds do not fix it); worst day about -25k.
