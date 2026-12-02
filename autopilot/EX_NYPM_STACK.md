# EX_NYPM_STACK: the NY PM trio (NPB05 urenko_28 fade, NPB01 pnf_5, NPA04 tm180) INSIDE the live NY PM run TL3_DX_NP_SBK2_F2 (EX-NYPM 2 Dec 2026; exact engine, 37 live months 2023-09..2026-10 minus Nov 2025; p484; stored range rule; IN-SAMPLE unless HELD-OUT; research only)

## Answer first
* Adapter: code/nypm/np_adapter.py (mirrors ny_adapter / ln_adapter). Live NY PM = dx_algo MF2 (L8e0bf58c BRS8U) + MF3 (L4bdd521a BRF80_40) with its own as-built layers (wnt shave, zone half, stack profit cap 11.2k, book halt X=3, stack halt 6k, ER sizer 0.40 x0.5). The trio are MF4 / MF5 / MF6 (LS manager sess NP, fixed bracket, no key: no key passed, see EX_NYPM_KEYS.md).
* Variants (79 sets, 2,923 exact set-months): plain = trio outside the NP layers; ext = as-built NP layers extended to the trio (stack cap, day halts, sizer); full = ext + Asia-style DLC N=3 (halt after 3 consecutive full stops) + STK -6R; SZW3 NOT added (the as-built NP sizer is the same ER 0.40 rule; adding it would apply it twice). Lots grid {0, 2, 4} per book (ceiling 4: the 1.5x and 2x rows sit on the grid edge, so they are NOT DD-bound).
* Live as built: +847k / DD 54.6k / worst week 31.2k (peak concurrent lots 12). Live + DLC N=3 + STK -6R alone: +857k / DD 65.2k / ww 31.2k (the Asia-style layers do not help the live books).
* Layers matter. Trio outside the layers (plain) does NOT hold out: held-out DD +16% to +18% worse than live, worst week -18k. With the as-built layers extended to the trio (ext) and with ext + DLC N=3 + STK -6R (full) the held-out DD is lower than live: full 4/4/4 held-out DD -12.2%, income +125k per window, DD <= live in 8 of 10, worst week -5.0k (>= live in 4 of 10). Not free: the worst week is 4-7k worse than live in the large rows (ww 35.5k vs 31.2k), and the lots are at the grid ceiling.
* Plain-language caveat (unchanged): NY PM has no excess over the shifted-signal null; the three cells are 3 of 28 exact-tested gate cells picked with all five periods, so the held-out columns are NOT independent.

## Resize table (exact, layers ON as stated; lots NPB05 / NPB01 / NPA04; cap = max DD <= 1x / 1.5x / 2x of live as built 54.6k, worst week <= live at 1x; HELD-OUT = combo chosen on 3 of 5 periods under the same rule, read on the other 2, 10 splits, deltas vs live as built)

| variant | cap (x live DD) | best combo lots NPB05 / NPB01 / NPA04 | ALL | max DD | worst week | worst day-sum n/a | peak concurrent lots (live alone 12) | HELD-OUT picked (of 10) | income | DD | worst week | DD<=live | ww>=live |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| plain | 1.0x | 2/0/0 | +953k | 45.9k | 30.6k | - | 14 | 10 | +60k | +16.1% | -18.1k | 6 | 4 |
| plain | 1.5x | 4/0/4 | +1099k | 80.6k | 61.7k | - | 16 | 10 | +85k | +18.1% | -19.1k | 6 | 4 |
| plain | 2.0x | 4/4/4 | +1157k | 86.2k | 68.2k | - | 16 | 10 | +108k | +17.4% | -19.1k | 6 | 4 |
| ext | 1.0x | 2/4/0 | +893k | 54.5k | 29.9k | - | 16 | 9 | +29k | +1.3% | -4.0k | 6 | 5 |
| ext | 1.5x | 4/4/4 | +1096k | 49.9k | 38.4k | - | 16 | 10 | +87k | -9.4% | -5.2k | 9 | 4 |
| ext | 2.0x | 4/4/4 | +1096k | 49.9k | 38.4k | - | 16 | 10 | +87k | -9.4% | -5.2k | 9 | 4 |
| full | 1.0x | 4/0/0 | +1062k | 49.0k | 30.0k | - | 16 | 9 | +85k | -5.0% | -6.3k | 8 | 4 |
| full | 1.5x | 4/4/4 | +1199k | 53.4k | 35.5k | - | 16 | 10 | +125k | -12.2% | -5.0k | 8 | 4 |
| full | 2.0x | 4/4/4 | +1199k | 53.4k | 35.5k | - | 16 | 10 | +125k | -12.2% | -5.0k | 8 | 4 |
Reading: (1) at 1x (equal DD, worst week kept) the best layered row is NPB05 alone at 4 lots (full: +1,062k / DD 49.0k / ww 30.0k; held-out DD -5.0%, 8 of 10 at or below live, income +85k). (2) At 1.5x / 2x the grid ceiling 4/4/4 wins on every layered variant: ext +1,096k / DD 49.9k / ww 38.4k; full +1,199k / DD 53.4k / ww 35.5k; the DD cap is not binding, the lots are. (3) Bare vs layered: plain (new books outside the layers) earns more in-sample (+1,157k at 4/4/4) but at DD 86.2k / ww 68.2k and fails held-out; the layered rows are the ones that hold. Recommendation if Josh decides to code the trio OFF-by-default and test: layered as built (ext) at NPB05 4 + NPB01 4 + NPA04 4 lots or the 1x row (NPB05 4 lots only) as the cautious first step; keep the live books exactly as built.

## Peak lot / concurrency (item 4)
Live alone: peak 12 concurrent lots (MF2 + MF3 as built). With the trio at 4 / 4 / 4: peak 16 concurrent lots in ext and full (+4: the trio rarely overlaps the live books or each other), so about 16 NQ contracts at the peak against 12 live. Each trio cell is one position at a time (one-position rule).

## Full-date range-rule robustness (item 5; TAPE, gate engine, stored vs full trading-date range, robustness column only)
| cell | stored rule (gate base, k) P0..P4 | full-date rule P0..P4 (k) | perturbations failing a period under the full rule |
|---|---|---|---|
| NPB05 urenko_28 | +11.2 / +12.1 / +12.0 / +5.9 / +16.3 | +18.5 / +8.3 / +5.6 / +15.8 / +20.7 | 2 of 5 |
| NPB01 pnf_5 | +5.0 / +8.8 / +7.2 / +5.4 / +4.0 | +8.2 / +4.6 / +2.3 / +5.0 / +2.2 | 2 of 5 |
Both stay positive in all five periods under the full-date rule (the numbers move, NPB01 P2 +2.3k is thin); the NT8 build rule is the stored rule.

## Caveats
Linear lots only at the grid points shown; keys not in the stack rows (no key passed); the full variant uses DLC N=3 / STK -6R from the Asia factor table (R = 4,800 here, STK loss cap 28.8k replaces the as-built profit cap 11.2k); grid ceiling 4 lots per book; in-sample except the HELD-OUT columns, which are not independent of the selection of the three cells.
