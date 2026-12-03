# EX-GATE: new-book screen over ALL registry sets on v93 (order 1940Z)

Labels: exact engine 1-lot MF1 daily series of every TL3_HF_* registry set with >= 36 months (988 sets, all sessions, 2023-09..2026-10, Nov 2025 zeroed, fee $4.84, size-neutral); base v93 = AS84_F2 + LO + NP + TL3_EXF_R50_NY_F2D16_SN (weights-down row, NYC27 / NME03 / NMC10 off): +3,772k / DD 30.9k / ww -22.8k / score 122.2; cells added LINEARLY to the v93 daily series (an estimate: caps, stack rules and layers not re-run; EX-FIT's exact rows are the gate). In-sample. Code code/exit_refit/v93_screen.py, v93_stage2.py.

## Counts (screened / passing each condition, in order)
| Step | Rule as run | Sets |
|---|---|---|
| screened | all registry sets, all sessions | 988 |
| (a) knock-out | net > 0 in H0 (2026-04-30..10-30), H1 (2025-10-30..2026-04-29), H2 (2025-04-30..10-29) and H1, H2 >= 60% of H0 | 322 |
| (b) neighbours hold | PROXY: >= 3 passing sibling sets in the same name family and >= 25% of the family passes (a); the full perturbation gate is not run for registry sets without a gate-ready definition | 292 |
| (c) lowers DD or worst week | at >= 2 of lots 1..6: income >= 97% of v93 AND whole-book DD below 30.9k OR worst week better than -22.8k (any size gain) | 129 |
| (d1) exact-series luck | 'cell x k on v93: n of 30' >= 27 (rule +-3..31 step 2, zero-fill, strict) at an (c)-lot | 36 |
| (d2) material gain, dedupe | at a luck >= 27 lot: DD down by >= 0.5k or worst week better by >= 0.5k at income >= 97%; identical series merged | 33 |
| (d3) held-out >= 8/8 of 10 and nested score >= 7 of 10 | 10 splits (3 of 5 periods train / 2 test) | 15 |
Fades / counter-trend first: the registry has 28 FD_* (fade) sets: 9 pass (a), 7 pass (b), NONE pass (c) on v93. Other sets are not classified fade vs trend in the registry names; the survivors below are NOT separated by side logic (open: needs the trigger definitions).

## Survivors that pass (a)-(d3) (best lot per cell; v93 base WF over the same span 106.0 / DD 30.9k)
| Cell | Same series | H0 / H1 / H2 (k$, 1 lot) | Lots | Score / DD k / ww k / income pct | Luck | Held-out s/d | Nested s/d (no-pick) | WF score / DD (base WF 106.0) |
|---|---|---|---|---|---|---|---|---|
| V3C18d15 |  | 8.8 / 15.8 / 6.7 | x4 (luck>=27 at 1 2 3 4 5 6) | 141.0 / 28.4 / -22.5 / 105.9 | 30 | 9 / 8 | 8 / 7 (1) | 118.1 / 29.4 |
| V3C18d60 |  | 9.8 / 13.4 / 6.7 | x4 (luck>=27 at 1 2 3 4 5 6) | 139.5 / 28.5 / -22.5 / 105.4 | 30 | 9 / 8 | 8 / 7 (1) | 115.5 / 29.8 |
| V2L2_pnf_7_2 |  | 37.6 / 27.0 / 25.6 | x1 (luck>=27 at 1) | 136.9 / 28.5 / -21.1 / 103.4 | 30 | 10 / 10 | 9 / 6 (0) | 81.8 / 42.9 |
| V2_pnf_7_1 |  | 10.5 / 13.3 / 9.5 | x3 (luck>=27 at 1 2 3 4 5) | 136.7 / 28.7 / -20.3 / 104.0 | 30 | 10 / 9 | 10 / 6 (0) | 110.2 / 31.1 |
| V3B16 | V3B16d15 | 8.4 / 17.7 / 8.9 | x3 (luck>=27 at 1 2 3 4 5 6) | 136.6 / 28.8 / -18.7 / 104.2 | 30 | 10 / 8 | 10 / 6 (0) | 120.3 / 28.5 |
| V3C56 |  | 21.2 / 14.0 / 15.3 | x1 (luck>=27 at 1) | 134.9 / 28.6 / -24.3 / 102.1 | 30 | 8 / 8 | 7 / 4 (1) | 112.0 / 29.7 |
| BOTH7_vol_500 |  | 3.9 / 6.1 / 6.4 | x6 (luck>=27 at 1 2 3 4 5 6) | 134.3 / 28.5 / -27.7 / 101.3 | 30 | 9 / 10 | 9 / 10 (0) | 112.7 / 29.3 |
| RDO10 |  | 0.4 / 3.5 / 6.4 | x5 (luck>=27 at 1 2 3 4 5 6) | 133.9 / 28.2 / -16.9 / 100.2 | 30 | 9 / 10 | 8 / 10 (0) | 113.2 / 28.8 |
| MX49 |  | 1.7 / 2.8 / 4.0 | x3 (luck>=27 at 1 2 3 4 5 6) | 133.3 / 28.4 / -22.7 / 100.5 | 29 | 10 / 10 | 10 / 10 (0) | 109.1 / 29.8 |
| MX25 |  | 1.7 / 2.4 / 3.1 | x3 (luck>=27 at 1 2 3 4 5 6) | 133.2 / 28.4 / -22.7 / 100.4 | 29 | 10 / 10 | 10 / 10 (0) | 108.9 / 29.8 |
| V3C21 |  | 3.7 / 8.4 / 8.1 | x6 (luck>=27 at 4 5 6) | 132.1 / 29.6 / -25.1 / 103.6 | 29 | 10 / 10 | 10 / 10 (0) | 113.3 / 29.6 |
| MX32 |  | 1.7 / 2.2 / 3.5 | x2 (luck>=27 at 1 2 3) | 131.1 / 28.9 / -22.7 / 100.3 | 30 | 10 / 10 | 10 / 10 (0) | 109.1 / 29.8 |
| V3C126 |  | 7.1 / 8.9 / 11.9 | x1 (luck>=27 at 1 2 3) | 129.7 / 29.6 / -22.1 / 101.8 | 28 | 8 / 8 | 7 / 7 (1) | 96.6 / 34.2 |
| MX24 |  | 1.9 / 14.2 / 7.2 | x1 (luck>=27 at 1) | 129.2 / 29.5 / -19.7 / 101.2 | 28 | 8 / 8 | 7 / 7 (1) | 105.0 / 31.5 |
| MX07 |  | 2.9 / 10.7 / 5.1 | x1 (luck>=27 at 1) | 129.1 / 29.5 / -19.7 / 101.1 | 27 | 8 / 8 | 7 / 7 (1) | 105.2 / 31.5 |
Reading: the strongest linear adds are the Asia 60-minute / 15-minute delay V3 cells (V3C18d15 x4: +5.9% income, DD 28.4k, ww -22.5k; nested 8 / 7, WF 118.1 vs 106.0), V3B16 (ww -18.7k at x3, WF 120.3 / DD 28.5k), then small steady cells (MX25 / MX49 / MX32, V3C21, BOTH7_vol_500, RDO10) with DD -2.5k to -2.8k at income +0.3% to +3.6% and 10 / 10 held-out. NY AM cells that pass (a)-(c) (NYB17_pnf_10, NYB27_rng_40) fail nested (0 of 10 or lower on DD). The linear estimate is the weak link: exact rows are needed for each survivor before any is called validated, and the Asia V3 cells interact with the Asia stack caps (Asia is the biggest part of the book). Several survivors (MX25, MX49, MX32) are the same trades (one series, three set names).

## Income candidates (pass (a), (b), luck >= 27, score above v93 and income >= 103% but NOT a drawdown cut: DD within 15% of v93)
| Cell | Lots | Score | DD k | Income pct | Luck |
|---|---|---|---|---|---|
| NMC10 | x3 | 122.5 | 33.8 | 109.7 | 28 |
| NMC08 | x2 | 125.8 | 31.9 | 106.5 | 30 |
| LNC10 | x4 | 122.5 | 32.8 | 106.5 | 28 |
| LNE09 | x4 | 128.6 | 30.9 | 105.3 | 29 |
| V3C101 | x3 | 124.8 | 31.7 | 104.8 | 28 |
| NPD09 | x3 | 124.9 | 31.5 | 104.3 | 30 |
| LND10 | x2 | 122.2 | 32.1 | 104.0 | 28 |
| NK6 | x3 | 126.2 | 30.9 | 103.3 | 28 |
NMC10 (coded OFF) appears here: x3 +9.7% income, DD 33.8k.
