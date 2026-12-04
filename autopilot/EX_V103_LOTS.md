# EX_V103_LOTS (EX-FIT, 4 Dec 2026): equal-DD lots allocation on v102: marginal income per DD, fitted allocations, second-half judgement, nested, placebo, exact check
v102 = +4,357k / DD 24.4k (first half to 2025-04-29 24.4k, second half 23.6k) / ww -15.9k / wd -23.6k / score 178.4. Method: replay on the exact trade lists of the 22 books (per-trade lots scaled by new / configured lots with half-up rounding, min 1; replay with the configured lots reproduces v102 to 1e-11); moves = +-1 lot per book (+-2 for NMD03, 16 lots); increases are allowed ONLY for books that pass Josh's knock-out on their own series (MX02, MX16, N0083, V3B16, V3C18d15, LNB09, LNB07, LNB04, NY-FIB, NMD03, NPA02); decreases for all; greedy marginal search: reduce DD by the best DD-per-income move until DD <= cap, then add the largest income move that keeps DD <= cap. Caps 22k / 24.4k / 27k (a first-half fit uses the cap x first-half v102 DD). Exact check: the allocations rebuilt as exact sets (event lots rescaled per book, stream and stack caps rescaled by lots): TL3_EXF_R401_LOTS_* (10 sets, 370 rows). Code code/ex_fit/r399_lots.py, r400_lots_nested.py, r401_sets.py, r402_read.py.

## 1. Marginal table (replay, whole sample, one book changed at a time; sorted by income per DD of the +1 step)
| book | cfg lots | KO pass | -1 step: dIncome / dDD | +1 step: dIncome / dDD | +1 step income per DD |
|---|---|---|---|---|---|
| NMD03 | 16 (step 2) | yes | -72.4k / +0.0k | +71.5k / +0.0k | 715 |
| NPA10 | 2 (step 1) | no | -0.8k / +0.0k | +68.5k / +0.0k | 685 |
| Asia V3C18d15 | 4 (step 1) | yes | -20.1k / +0.0k | +65.4k / +0.0k | 654 |
| Asia N0083 | 8 (step 1) | yes | -17.5k / +0.0k | +59.8k / +0.0k | 598 |
| Asia V2_pnf_7_1 | 3 (step 1) | no | -47.5k / +0.0k | +47.5k / +0.0k | 475 |
| Asia V3B16 | 3 (step 1) | yes | -54.2k / +0.3k | +54.2k / -0.3k | 159 |
| Asia MX02 | 2 (step 1) | yes | -39.4k / +0.0k | +101.4k / +0.7k | 149 |
| Lon LNA03 | 4 (step 1) | no | -10.9k / +0.0k | +44.6k / -0.4k | 105 |
| Lon LNC08 | 2 (step 1) | no | -12.9k / -0.8k | +91.6k / +0.9k | 100 |
| NY-FIB | 2 (step 1) | yes | -116.4k / +0.4k | +250.0k / +3.3k | 75 |
| Lon LNB07 | 3 (step 1) | yes | -58.3k / +1.3k | +58.3k / +1.0k | 60 |
| Asia MX16 | 6 (step 1) | yes | -22.1k / +0.0k | +108.4k / +1.8k | 60 |
| NMA06 | 5 (step 1) | no | -65.5k / -0.8k | +65.5k / +1.2k | 55 |
| Asia N0122 | 2 (step 1) | no | -19.7k / +0.0k | +74.7k / +1.4k | 53 |
| Lon LNB09 | 2 (step 1) | yes | -14.8k / +0.0k | +81.0k / +1.6k | 49 |
| NPA02 | 4 (step 1) | yes | -2.0k / +0.0k | +45.1k / +0.9k | 48 |
| NP-DOW | 6 (step 1) | no | -27.0k / +0.0k | +96.3k / +2.3k | 42 |
| NP-BOND | 4 (step 1) | no | -27.8k / +0.0k | +105.9k / +2.7k | 40 |
| NMC01 | 4 (step 1) | no | -47.3k / -0.2k | +116.8k / +3.0k | 39 |
| NMA04 | 1 (step 1) | no | n/a (1 lot) | +51.1k / +1.5k | 34 |
| Lon LNH07 | 1 (step 1) | no | n/a (1 lot) | +43.1k / +1.7k | 25 |
| Lon LNB04 | 2 (step 1) | yes | -5.7k / -0.8k | +67.6k / +3.1k | 22 |Reading (replay): +1 lot on N0083, V3C18d15, NMD03 (+2), V2_pnf_7_1 and NPA10 adds +48-72k of income with DD unchanged (the deepest episode, Jan 2025, does not involve them); the books whose +1 lot costs DD most per income are NMC01 (+3.0k DD for +117k), NY-FIB (+3.3k for +250k), LNB04 (+3.1k for +68k), NP-BOND and NP-DOW (+2.7k / +2.3k). Cuts: NPA10 -1 (-0.8k income, DD 0) and NPA02 -1 (-2.0k, DD 0) cost almost nothing; NMA06 -1 (-65k, DD -0.8k), LNC08 -1 (-13k, DD -0.8k), LNB04 -1 (-5.7k, DD -0.8k) lower DD by 0.8k; cutting NY-FIB, NMD03, LNB07, V3B16 loses 54-116k each.
## 2. Fitted allocations (replay) and the second half
| cap | fit on | lots changed | whole sample: income / DD | first half: DD / income | second half: DD (v102 23.6k) / income / ww |
|---|---|---|---|---|---|
| 22.0k | all | V3B16 3->4, V3C18d15 4->5, NMA06 5->4, NMD03 16->14, NP-DOW 6->5, NPA02 4->3 | 98.9% / 22.9k | 22.9k / 97.8% | 22.5k / 99.8% / -11.1k |
| 22.0k | first half | MX16 6->5, N0083 8->10, N0122 2->1, V3B16 3->4, V3C18d15 4->5, LNB04 2->1, LNC08 2->1, NMC01 4->3 | 102.0% / 26.3k | 21.9k / 103.0% | 26.3k / 101.3% / -17.5k (worse than v102) |
| 24.4k | all | V3B16 3->4, V3C18d15 4->5, NMD03 16->18 | 104.4% / 24.3k | 24.1k / 103.9% | 24.3k / 104.8% / -11.7k |
| 24.4k | first half | N0083 8->10, V3B16 3->4, NMD03 16->20 | 106.3% / 26.7k | 24.3k / 106.5% | 26.7k / 106.2% / -9.9k (DD +3.1k, income +6.2%) |
| 27.0k | all | MX02 2->3, MX16 6->7, LNB09 2->3, NMD03 16->20 | 110.0% / 26.9k | 26.9k / 109.3% | 26.8k / 110.5% / -8.5k |
| 27.0k | first half | MX02 2->3, MX16 6->7, N0083 8->12, V3C18d15 4->8, LNB07 3->4, LNB09 2->3, NMD03 16->18 | 117.1% / 29.2k | 26.9k / 116.2% | 29.2k / 117.9% / -11.7k |
First-half fit, second half judged: at the same cap rule the DD of the second half RISES (26.3k, 26.7k, 29.2k vs 23.6k) for +1% to +18% income: the equal-DD gain in the fit period does not carry (the second-half score falls: 24.4k first-half fit: income +6.2% for DD +13%).
## 3. Nested (fit on 3 of the 5 half-year blocks at the v102 DD of those blocks, judge on the other 2; 10 splits)
Mean test income 105.4% of v102, mean test DD ratio 1.101 (the DD cap that held in training does not hold on the unseen blocks: DD higher in 8 of 10 splits), mean test score ratio 0.959; test DD <= v102 in 2 of 10, test score > v102 in 3 of 10. The picks differ by split (NMD03 up in 8, N0083 up in 6, V3C18d15 up in 5, NPA10 down in 4, LNB09 / LNB07 up in 4): no stable allocation. FAIL.
## 4. Placebo: random allocations of the same size (3,000 draws, same number of +-1 lot moves, random books and directions, increases restricted to the knock-out-pass books)
- 24.4k fit on all (3 moves): random allocations feasible (DD <= cap) in 17%; the share of feasible random allocations whose income gain is >= the real fit's: 0.004 (the fit beats random in the SAME sample, as an optimiser must); second-half score ratio (alloc / v102): real 1.021, random feasible median 0.984 / p95 1.028, share of random feasible >= real 0.071.
- 24.4k fit on the first half (8 moves): first-half income beats every feasible random allocation; second-half score ratio real 0.996 vs random feasible median 0.915, p95 0.998 (p 0.053): better than random, but still below v102 (0.996): no forward gain, only less loss than random reallocations.
## 5. Exact check (the allocations as exact sets, whole book)
| allocation (replay prediction) | exact income | exact DD (first / second half) | ww / wd | score (v102 178.4) | second half: income / DD (v102 23.6k) / score (v102 104.0) | held-out | luck | WF |
|---|---|---|---|---|---|---|---|---|
| A24 = 24.4k fit all: V3B16 +1, V3C18d15 +1, NMD03 +2 (replay 104.4% / 24.3k) | +265k (106.1%) | 30.2k (28.0 / 30.2) | -19.9k / -23.9k | 152.9 | 106.6% / 30.2k / 86.8 | 1/0 | 26 | 33/27/23 |
| B24h = 24.4k first-half fit: N0083 +2, V3B16 +1, NMD03 +4 (replay 106.3% / 26.7k) | +378k (108.7%) | 33.6k (29.4 / 33.6) | -20.0k / -23.2k | 141.1 | 108.8% / 33.6k / 79.7 | 1/1 | 21 | 28/23/23 |
| C22 = 22k fit all: V3B16 +1, V3C18d15 +1, NMA06 -1, NMD03 -2, NP-DOW -1, NPA02 -1 (replay 98.9% / 22.9k) | -33k (99.2%) | 25.1k (25.1 / 24.6) | -17.6k / -23.2k | 172.5 | 100.0% / 24.6k / 99.8 | 2/2 | 30 | 42/31/23 |
| D27 = 27k fit all: MX02 +1, MX16 +1, LNB09 +1, NMD03 +4 (replay 110.0% / 26.9k) | +435k (110.0%) | 26.9k (26.9 / 26.8) | -19.7k / -25.1k | 178.1 | 110.5% / 26.8k / 101.4 | 1/0 | 10 | 33/31/38 |
The replay is NOT reliable for Asia / small lots changes: A24 and B24h (Asia V3B16 / V3C18d15 / N0083 lots up) come out at DD 30.2k / 33.6k instead of 24.3k / 26.7k (stack caps, the ER sizer and the consec halts re-time with lots; the replay assumes a constant per-lot P&L). D27 (MX02 / MX16 / LNB09 / NMD03) reproduces the replay exactly (+435k, 26.9k). C22 cannot reach 22k in the exact engine (25.1k).
## 6. Verdict
- There is no equal-DD lots gain on v102: the exact rows at the 24.4k and 22k caps land ABOVE the cap (30.2k, 33.6k, 25.1k), the only exact row near its cap (D27: DD 26.9k) buys +10.0% income for +10.2% DD (score 178.1 vs 178.4, luck 10): a pure scale-up, the same income per DD as v102. Nested replay: test DD +10%, score 0.96; first-half-fit second-half DD +3.1k at +6.2% income.
- Candidates to scale (highest replay income per DD at +1 lot, increases allowed only where the knock-out passes): NMD03, N0083, V3C18d15, V3B16 (all pass the knock-out; the Asia ones fail the exact check when raised together), NY-FIB (+250k / +3.3k DD: per DD the best of the large books but DD-costly); candidates to cut (lowest income per DD): NMC01 (+3.0k DD per +117k income), LNB04 (+3.1k per +68k), NP-BOND / NP-DOW (+2.7k / +2.3k per ~100k): but cutting NMC01 / NP-DOW / NP-BOND is what the exact swap and leave-one-out tests found to RAISE DD (EX_V102_KO.md, EX-GATE leave-one-out: without DOW75 DD +1.1k).
- Knock-out constraint: 11 of 22 books pass on their own series; raising N0122 / V2 / LNC08 / LNA03 / LNH07 / NMC01 / NMA04 / NMA06 / NP-BOND / NP-DOW / NPA10 is excluded from the search (their replay marginals at +1 lot would add 48-116k each).
- To scale higher, the exact engine says the book scales at constant income per DD (x2 / x3 / x5 ladder DD x1.88 / 2.90 / 4.78) and no reallocation of lots buys a better ratio out of sample; more income at the same DD needs a new source, not a different lots table.
