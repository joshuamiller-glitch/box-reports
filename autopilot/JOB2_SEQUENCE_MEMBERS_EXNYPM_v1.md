# JOB2_SEQUENCE_MEMBERS_EXNYPM_v1: the GRU sequence member through the like-with-like fire replay against the live early-cut sets, four sessions (EX-NYPM, 15 Dec 2026; relay order 2220Z JOB 2 (a); counts and shares only)

Member: GRU (48 hidden units) reading the last 24 steps x 5 s = the last 120 s of the per-second inputs of the cut tables (NY: the live path inputs + desk-state / range inputs, 33 columns; Asia / London: the 35 per-second inputs of EX-LON's secin tables, without the stored V_* model outputs), standardised by training mean / sd, trained on the stop-within-300 s label (NY: h300; Asia / London: ybest) on 5 month folds (out-of-fold: every second of a month is scored by a model that never saw that month), predicted EVERY second. Fire: K = 5 consecutive seconds, once per trade, at the live set's own first-fire rate (NY AM 10.1, NY PM 15.3, Asia h300s LOW 33.7, London 15.6 per 100 trades), cutoff found by bisection on the member's own scores. Rows: the GRU member, the live set (NY: stored out-of-fold committee scores; Asia / London: STAND-IN = mean of the two stored out-of-fold members, the committee stack was not rebuilt for London, so the live row is approximate there), and a random second. Right = the cut is right when the trade ends at or below the cut price: NY = EX-GATE's cut_right; Asia / London = proxy: the trade's final result in R <= the open result at the fire second (this proxy is NOT cut_right and runs higher). Target trades touched = fired trades that end at the target; full stops cut = fired trades that end at the original stop. Asia / London trades from 2026-01-01 only (the per-second tables for those sessions are the 2026 day files).

| session | scope | row | acts per 100 | n right | right | median fire second | target trades touched | full-stop trades cut |
|---|---|---|---|---|---|---|---|---|
| NY AM | last six months | GRU member (24 x 5 s window, OOF month folds) | 14.3 | 143 | 0.769 | 191 | 16 | 98 |
| NY AM | last six months | live set (stored OOF) | 13.6 | 143 | 0.790 | 135 | 11 | 96 |
| NY AM | last six months | random second | 8.4 | 81 | 0.469 | 268 | 23 | 24 |
| NY AM | all months | GRU member (24 x 5 s window, OOF month folds) | 10.1 | 425 | 0.774 | 281 | 50 | 314 |
| NY AM | all months | live set (stored OOF) | 10.1 | 453 | 0.812 | 196 | 37 | 349 |
| NY AM | all months | random second | 10.1 | 406 | 0.527 | 349 | 96 | 113 |
| NY PM | last six months | GRU member (24 x 5 s window, OOF month folds) | 21.3 | 113 | 0.699 | 136 | 20 | 57 |
| NY PM | last six months | live set (stored OOF) | 20.8 | 115 | 0.678 | 130 | 23 | 57 |
| NY PM | last six months | random second | 14.1 | 74 | 0.473 | 362 | 18 | 15 |
| NY PM | all months | GRU member (24 x 5 s window, OOF month folds) | 15.3 | 411 | 0.737 | 222 | 68 | 264 |
| NY PM | all months | live set (stored OOF) | 15.3 | 434 | 0.710 | 152 | 84 | 283 |
| NY PM | all months | random second | 15.3 | 409 | 0.531 | 509 | 72 | 72 |
| Asia | last six months | GRU member (24 x 5 s, month folds) | 37.2 | 625 | 0.672 | 225 | 22 | 416 |
| Asia | last six months | live set stand-in (mean of the two stored members) | 36.7 | 617 | 0.676 | 227 | 19 | 409 |
| Asia | last six months | random second | 29.9 | 502 | 0.526 | 714 | 44 | 259 |
| Asia | 2026 all (Jan-Dec) | GRU member (24 x 5 s, month folds) | 33.7 | 1022 | 0.665 | 264 | 30 | 666 |
| Asia | 2026 all (Jan-Dec) | live set stand-in (mean of the two stored members) | 33.7 | 1022 | 0.667 | 252 | 27 | 669 |
| Asia | 2026 all (Jan-Dec) | random second | 33.7 | 1022 | 0.493 | 826 | 74 | 512 |
| London | last six months | GRU member (24 x 5 s, month folds) | 15.2 | 104 | 0.567 | 1225 | 6 | 30 |
| London | last six months | live set stand-in (mean of the two stored members) | 15.6 | 107 | 0.570 | 2261 | 2 | 20 |
| London | last six months | random second | 14.2 | 97 | 0.536 | 961 | 5 | 34 |
| London | 2026 all (Jan-Dec) | GRU member (24 x 5 s, month folds) | 15.5 | 221 | 0.579 | 1429 | 10 | 53 |
| London | 2026 all (Jan-Dec) | live set stand-in (mean of the two stored members) | 15.5 | 221 | 0.548 | 2427 | 4 | 36 |
| London | 2026 all (Jan-Dec) | random second | 15.5 | 221 | 0.484 | 1090 | 14 | 73 |

## Verdict (one gate: better right AND no more target trades AND not later, in the last six months and overall)

NY AM: the GRU member is NOT better (right 0.774 / 0.769 vs live 0.812 / 0.790; fires later: median 281 / 191 s vs 196 / 135 s; more target trades touched 50 vs 37 overall). NY PM: right 0.737 / 0.699 vs live 0.710 / 0.678 (+0.03 / +0.02), fewer target trades touched (68 vs 84 overall; 20 vs 23 last six months) but fires later (222 / 136 s vs 152 / 131 s): a small gain on two columns and a loss on the third: not a pass. Asia: equal to the live set (0.665 / 0.672 vs 0.667 / 0.676, same fire second, 30 vs 27 target trades). London: GRU 0.579 / 0.567 vs the stand-in live row 0.548 / 0.570 (approximate row; fires about 1,000 s earlier than the stand-in, median 1,429 vs 2,427 s, with 10 vs 4 target trades touched): no clear gain. All four sit far above the random second (0.47-0.53). So a sequence member is as good as the live trees + anchor committee, not better, in all four sessions: no set to ship on the one gate. (Per-second AUC on the label: NY AM 0.90, NY PM 0.91, as on the earlier page.)

## What the relay must add to run a sequence member in the sidecar (if one is wanted)
- INPUTS WINDOW: the member reads the last 24 samples taken every 5 s (t, t-5, ..., t-115) of the same per-second inputs the V1 early-cut set already computes each second (NY 33 inputs, Asia / London 35), standardised with the stored training mean and sd, clipped at +-6: a ring buffer of 24 rows per open trade; for the first 120 s of a trade the missing early rows repeat the first row.
- MODEL: GRU with 48 hidden units (3 gates) + a head (Linear 48 + inputs -> 48, ReLU, Linear 48 -> 1) and a sigmoid, about 16,000 weights (about 65 KB as float32, about 200 KB as JSON); trained once per session; the vote then takes the member's probability next to the committee's (the member scores the same label).
- RUNTIME: one forward pass per open trade per second: about 0.3 million multiply-adds (24 steps x 3 gates x 48 x (inputs + 48)); numpy under 1 ms, plain python about 30-60 ms; standard library only needs a hand-written GRU cell (a new 'gru_odds' member type in the bundle form: weights, stored mean / sd, window length and step); today's bundle kinds (trees_odds, linear_odds, state, knn) do not include it, so W-OPS would have to add the type and a parity check.
- NO GAIN SEEN: on the one gate above, not needed before the table / entry items.
