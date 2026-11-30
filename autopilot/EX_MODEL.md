# EX_MODEL - model-based triggers, filters and sizers, walk-forward only (agent EX-MODEL, 30 Nov 2026, order 1825Z item 4)

Labels: TAPE for the HF_NT8 cell and the standalone rows (EX-NT8 convention: causal +1 s market entry, aggressor-print book walk, stop through the print -/+1 tick, target 1 tick through, flat at Asia end, fee 4.84 USD = 0.242 pt; independent per-signal outcome, then one-position + cooldown-5-bars timeline replay). ENGINE (exact engine, `_exlive/bare_trades.parquet`, p484 net USD per lot) for the three live Asia books. IN-SAMPLE only where stated; every number below is out-of-sample from a walk-forward (no tuning on the test blocks). Machine: box 1 only (nice), server C read once for the rv_12_7 signal list; C/D untouched (HF search running there; no LightGBM installed on C).

## ANSWER FIRST
1. **Libraries on the box (no install done):** lightgbm 4.7, xgboost 3.4, sklearn 1.9 (HistGB, MLP), catboost 1.2, numpy, pandas, scipy, numba. **Missing: torch, tensorflow, jax, statsmodels, gpytorch, ruptures; no GPU.** So DeepLOB (CNN-LSTM on 10-level book) and the GP changepoint module are NOT trainable here (arm stopped, nothing installed). Cheap Oxford-line families were implemented fully in numpy: vol-scaled TSMOM (5 lookbacks 15..1440 min, sign average), Baz-style MACD trend signals (3 scales), changepoint-aware momentum (Gaussian mean-shift severity at 4 split points; slow trend damped by severity / fast reversion). Book-state information goes to the LightGBM models as 30 tape/book features (10-level book, cancels, signed prints), the closest trainable proxy of DeepLOB.
2. **Earlier model-as-entry tests (read, not repeated):** DS3_ALPHA (ridge/LightGBM/MLP average, 5-15 min horizon, IC +0.010 at 5 min, carried by thin-hour reversal, nothing at 30-120 min, D7 use inside placebo spread); DS3_METALABEL (LightGBM / logit take-or-not on D7 signals: 0 PASS of 2,660 configs, reversal after mid-2025); K4 daily LightGBM lead (CANDIDATES.md) and K82/K83 whipsaw skip (fails random-removal null). So learned models HAVE been used as entry filters / sizers on D7; they were not run on the HF base cells, the live Asia books' registry-state vector, or as standalone bar-close triggers until this page.
3. **RESULT: NOTHING PASSES the gate (58% of 14-day periods better than base).** Best leads, all labelled LEAD ONLY, none CONFIRMED: see table 1. In one sentence: a LightGBM tiered SIZER on the three live Asia books is positive in both halves and in L6M / LATE (+USD 17 per lot all, +28 L6M, +23 LATE, +10 EARLY, about +20% income at equal mean lots) and beats the within-block score shuffle (p 0.007) but only half of the 30 shifted-label nulls are clearly below it (p 0.03 all, 0.00 LATE, 0.07 L6M, 0.10 2026), better-than-base share of 14-day blocks is 53% (gate 58% FAILS), MF2 (AS-RSI) is negative in L6M and EARLY, pooled out-of-sample AUC is 0.526, and the feature importances are flat (top feature 2.2% of gain): there is no state that can be coded as a plain rule. The HF_NT8 cell gets WORSE under every model (filter, sizer, standalone).

## Setup (identical for every row)
- Walk-forward: test blocks 14 days; train = trailing 365 days (live books) / 540 days (HF cell), exits at least 3 days before the block start (purge), min 250 / 150 training signals; model refit every block; threshold (keep share 50-100%) chosen on a 4-fold inner out-of-fold score of the training fold only. LightGBM fixed a priori: 150 trees, 4 leaves, depth 3, lr 0.03, min leaf 40, bagging 0.7, feature fraction 0.5, L2 10. Heads: clf (P(net>0)) and reg (net, winsorised 1/99). Test starts 2024-01 (live books, 3,652 test trades of 4,157) and 2025-04 (HF cell, 1,878 replayed trades).
- Features (all causal, at the signal second; directional ones oriented to the trade side): 62 bar-level oscillator / stretch / trend measures on the book's own bar row (RSI 5/14, StochK/D, StochRSI, WillR, CCI 20/50, MFI, CMO, TSI, UO, Bollinger %B / z / width pct, Keltner position, squeeze on / fired / momentum, MACD hist and slope, ADX level / slope / DI diff, efficiency ratio 10/30, variance ratio, ATR ratios 100/800 and percentile, range expansion, body, returns 3/10/30 bars in ATR, delta fraction, cumulative delta 10/50, volume ratio, run length, bar duration, session range position, 100-bar position, 20-bar break, Supertrend dir/dist, EMA 20/100/200/500 distance and slope, VWAP distance in ATR and session sd), 13 word bits + 146 registry-trigger agree states (live books only), 30 tape/book features from `_th_state/days` (rows strictly before the signal second: spread, imbalance 1/3/5/10, depth, microprice, far-level thinness, mid return 5/30/120 s, signed volume, big prints, event counts, cancels, realised vol), 21 cross-instrument returns (ES, RTY, YM, NKD, 6J, CL, GC at 5/30/120 minutes, completed minutes before the signal minute), 15 TSMOM/MACD/changepoint features, clock. 288 features on the live books, 132 on the HF cell. (EX-CAT's 774-feature matrix on rv_25_5 arrived at 19:55Z; not merged: it covers another row, to be added in a second pass.)
- Controls on every model row: shifted-label null (labels circularly shifted inside each training fold by a random offset >= 15%, features untouched, whole pipeline; 10-30 draws), same-count random skip per block (200-300 draws, timeline replay for the HF cell), score-shuffle within block for sizers, share of 14-day blocks better than base (gate 58%), halves EARLY 2023-04..2025-09 / LATE 2025-10..2026-10, L6M / L3M (live-book trade file ends before Aug 2026: L3M n = 447 only for the later rerun, see tables).
- Code: autopilot code dir `code/exmodel/` (em_common, em_wf, em_eval, em_buildA/B/S, em_runA/B/S, em_post, em_sizer). Data: `/mnt/l2/l2vast/_model/` (inputs 55 MB, outputs about 120 MB; box-1 /mnt/l2 writes small).

## 1. Live Asia books (AS-NR7 MF1 / AS-RSI MF2 / AS-PNF MF3), 4,157 exact-engine trades, trade-level surrogate (dropped trades, no replacement)
| row | window | n test | base net/lot USD | kept | uplift | same-count random skip | shifted-label null p | share blocks better (net/trade / total) |
|---|---|---|---|---|---|---|---|---|
| FILTER clf | ALL | 3652 | 78.6 | 94.8 | +16.2 | +12.1 +- 7.5 (z 0.55: same as removing trades at random) | 0.00 (12 draws; but z vs random 0.55 and blocks fail) | 40% / 31% (72 blocks) FAIL |
| FILTER clf | L6M / 2026 / LATE / EARLY | 1007 / 1551 / 1782 / 1870 | 137.6 / 118.0 / 107.8 / 50.7 | +5.6 / +12.0 / +9.1 / +14.3 | | +1.1 / +10.4 / +9.3 / +4.3 | 0.17 / 0.17 / 0.17 / 0.08 | |
| FILTER reg | ALL / L6M / LATE / EARLY | 3652 | 78.6 / 137.6 / 107.8 / 50.7 | +5.4 / -13.3 / +4.6 / +2.7 | | +4.1 / -13.7 / -0.4 / +5.2 | 0.17 / 0.83 / 0.33 / 0.33 | 36% / 25% FAIL |
| SIZER clf lots 0.5/1/2 (tiers q33 / q80 of OOF) | ALL | 3652 | 82.4 per lot | +17.1 per lot | | score-shuffle null -1.7 +- 7.0 (p 0.007) | 0.033 (30 draws) | 53% (72 blocks) FAIL |
| SIZER clf 0.5/2 | L6M / 2026 / LATE / EARLY | | | +27.8 / +16.8 / +22.6 / +9.8 | | | 0.067 / 0.10 / 0.00 / 0.13 | |
| SIZER clf lots 0/1/1.5 (skip bottom third, mean lots 0.72) | ALL / L6M / 2026 / LATE / EARLY | | | +20.3 / +36.6 / +24.5 / +27.7 / +10.1 | | | 0.00 / 0.10 / 0.10 / 0.07 / 0.20 | 54% FAIL |
Sizer per book (ALL / L6M / LATE / EARLY): MF1 +19.6 / +35.3 / +23.8 / +14.1; MF2 +11.8 / -11.0 / +26.9 / -10.7; MF3 +14.3 / +6.4 / +15.8 / +13.1. Dollars (sized vs bare, same trades): L6M 559k vs 443k, LATE 820k vs 671k, ALL 1.21M vs 1.02M. Pooled OOS AUC 0.526. The best-of-three sizer variants are listed here (clf 0.5/2, clf 0/1.5, reg killed for CPU): selection among 3 variants is not corrected. Gain importance (top, flat): m_tsmom_zret1440 2.2%, x_6J_ret5 1.8%, t_depth10 1.8%, cdelta50_frac 1.7%, x_GC_ret120 1.6%, x_NKD_ret120 1.6%; permutation (AUC drop, top): varratio10 0.004, bar_dur_s 0.003, t_imb10 0.003, x_CL_ret5 0.003, er10 0.003, di_diff 0.003. Nothing near the 0.02 AUC drop that a usable rule would need; no state worth hand-coding.
Verdict: LEAD ONLY (sizer), FAILS the 58% gate; not delivered as a spec. A first run of the filter rows excluded blocks in which the training fold chose keep-all (bug, void, rerun above).

## 2. HF candidate cell TL3_HF_NT8_EMA_M (rv_12_7 Asia swing-break WITH L7/R15, 8/40 market): 4,449 bare signals (reproduces EX-NT8 list: all 2,479 listed signals contained), base = NT8 filter (EMA100 + bar delta + Supertrend), timeline replay, test 2025-04..2026-11
Base replayed net per trade (pt, tape): ALL +0.65 (1,878 trades), L6M +0.85, L3M +1.51, LATE +0.61, EARLY +0.85.
| row (universe / head) | ALL uplift | L6M | LATE | EARLY | random skip ALL | null p ALL | share blocks better |
|---|---|---|---|---|---|---|---|
| bare signals / clf (within NT8 base) | -0.15 | -0.37 | -0.31 | +0.78 (null p 0.00, EARLY only) | -0.12 +- 0.13 | 0.67 | 17% / 20% FAIL |
| NT8-filtered / clf | -0.09 | +0.02 | -0.14 | +0.11 | -0.07 +- 0.12 | 0.75 | 20% / 17% (41 blocks) FAIL |
| NT8-filtered / reg | -0.11 | -0.29 | -0.26 | +0.62 | -0.10 +- 0.13 | 0.75 | 20% / 22% FAIL |
| bare signals / reg (within NT8 base) | -0.16 | -0.30 | -0.25 | +0.23 | -0.14 +- 0.12 | 0.83 | 17% / 17% FAIL |
Sizer (post run): ALL uplift -0.17 (bare) / -0.13 (nt8) per lot, p 0.6 / 0.5; pooled AUC 0.495 / 0.485 (below chance). The models cannot improve or even reproduce the three NT8 filters (they only have 4,340 signals, 3,500 in the last 12 months). Verdict: NO PASS; keep the NT8 cell as is.

## 3. Standalone triggers on every Asia rv_12_7 bar close (252,856 bar x side rows, 8/40 market, timeline replay, same-count random-entry control = -0.9 pt/trade)
Rule rows (threshold from the training fold, 2025-04..2026-11 test): TSMOM sign average / z240 / z1440, MACD average / 80-240, changepoint momentum and mix, RSI14, CCI20, Bollinger %B, StochK, WillR, VWAP / KC distance, run length, supertrend distance, tape imbalance, signed volume, mid return, ES 30 min, NKD 120 min, each WITH and INV (50 rows): none positive per trade over the test period. Best: StochK14/WillR14 WITH -0.53 (n 8,441, random -0.91, z 1.4), tsmom_z240 INV -0.15 (n 480, null p 0.00, L6M +0.35, L3M +1.04 but ALL negative and share blocks 44%), cp_mix WITH 0.00 (n 794, L6M +0.55, L3M -3.15, blocks 44%). Best-of-50 with no row above the null once multiplicity is considered. LightGBM standalone (every bar close, top 0.5-5% by score): started, killed after 70 min of CPU starvation (box load 100); NOT completed, no number. Re-run available on request with 4 cores or on server C/D (needs lightgbm installed there: not done).

## 4. Heavy families, state
| family | trainable here? |
|---|---|
| DeepLOB CNN-LSTM on 10-level snapshots | NO: no torch / tensorflow / GPU. The 10-level data exist (`_th_state/days`, 947 days). NT8 needs no install for this; training needs a GPU box (not rented, no spend). |
| Momentum / trend networks (LSTM-Sharpe) | NO (torch). Inputs reproduced as features (TSMOM z, MACD signals): tested above through LightGBM and rules. |
| Vol-scaled TSMOM, MACD trend | YES, done (rule rows; features in all models). |
| Changepoint-aware momentum | Simple (Gaussian mean-shift severity) YES, done; GP changepoint NO (no gpytorch). |
| sklearn MLP on the same vector | possible, not run (T-ALPHA already ran MLP: nothing). |

## 5. What is NOT done (plain)
Other base cells (lbk_3_4 trend-INV, rv_5_12 ADX, EX-HF survivors, NY AM / London / NY PM); LightGBM standalone; sizer on the HF cell with a longer history; pooling across cells; EX-CAT feature merge; deterministic scoring spec (nothing passes, so none is written; the model is 150 trees x 288 features, refit every 14 days: would need a NT8 C# port of lightgbm text model, feasible if a row passes).

## ADDENDUM 22:50Z (coordinator order: items 1-4) - live Asia sizer stress, EX-CAT merge
Same walk-forward, 3-tier / 2-tier lots from training-fold OOF quantiles (q33 / q80); uplift = equal-exposure per-lot net vs bare, USD; control = score shuffle inside block (200 draws) and shifted-label null (30 draws, whole pipeline). 20 model x tier variants tried (multiplicity NOT corrected below).
| model | blocks | tiers | ALL / L6M / LATE / EARLY | share of blocks better (control mean) | p uplift (shuffle) |
|---|---|---|---|---|---|
| all features (288) | 14 d | 0.5/1/2 | +17.1 / +27.8 / +22.6 / +9.8 | 53% (49%) | 0.015 |
| all | 14 d | 0.5/1 (2-tier) | +5.2 / +11.3 / +7.7 / +1.9 | 60% (51%), p 0.07 | 0.17 |
| all | 14 d | 0/1/1.5 | +20.3 / +36.6 / +27.7 / +10.1 | 54% | 0.06 |
| all | 28 d | 0.5/1/2 | +18.4 / +32.4 / +22.3 / +12.2 | 58% | 0.02 |
| all | 28 d | 0.5/1 | +7.9 / +10.8 / +7.6 / +7.2 | 72% (50%) | 0.045 |
| all | 28 d | 0/1/1.5 | +25.8 / +38.8 / +27.2 / +21.1 | 69% (50%) | 0.005 |
| (a) per-book models | 14 d | all tiers | +4.7..+18.3 | 44-53% | 0.11-0.27: WORSE, fails |
| (b) top-15 features, monotone constraints (selection inside fold) | 14 d | 0.5/1/2 | +12.0 / +27.6 / +16.5 / +4.4 | 56% | 0.045 |
| (b) same | 28 d | 0.5/1/2 | +20.2 / +29.2 / +18.3 / +19.3 | 67% (49%) | 0.005 |
| (b) same | 28 d | 0/1/1.5 | +24.0 / +34.7 / +16.7 / +28.0 | 61% | 0.04 |
| EX-CAT-extended (+1,548 columns: 774 raw + 774 side-signed, rows time_m_4 / vol_2600 / pnf_7) all features | 14 d | 0.5/1/2 | +13.0 / +33.9 / +15.3 / +8.7 | 58% (49%), p 0.07 | 0.11 (not better than without) |
| EX-CAT-extended | 28 d | 0/1/1.5 | +12.4 / +29.7 / +6.0 / +16.5 | 64% | 0.195 |
Shifted-label null (30 draws), all-features 28-day model: 0/1/1.5 real +25.8 vs null mean -0.5 +- 11.0, p(ALL) 0.000, p(share 69%) 0.033, p(LATE) 0.033, p(EARLY) 0.067; 2-tier 0.5/1 real +7.9, p(ALL) 0.033, p(share 72%) 0.000; 0.5/1/2 real +18.4, p(ALL) 0.000, p(share 58%) 0.133.
Answers: (a) per-book sizers: no (worse, 44-53%). (b) monotone top-15: not better at 14 d; at 28 d comparable to the all-feature model (67% / 61%), not better. (c) 2-tier 0.5/1 vs 3-tier: 2-tier has the highest block share (72% at 28 d) but one-third of the dollars (+7.9 vs +25.8; it only cuts exposure to 0.82x); 3-tier 0/1/1.5 gives the most per lot. (d) 28-day blocks: YES, this is what lifts the share of blocks better from 53-54% to 69-72% (14 d fails the 58% gate, 28 d clears it with random-score control mean 50% and shifted-label p 0.03). EX-CAT's matrices (775 own-row oscillator / stretch columns incl. side-signed copies) do NOT improve the sizer (more noise: ALL +12..+13, p 0.11-0.2).
Status: LEAD (upgraded from LEAD ONLY): 28-day-refit sizer on AS-NR7 / AS-RSI / AS-PNF clears the 58% gate and the shifted-label null on the live-book trade file, positive in both halves (EARLY +21, LATE +27 per lot at 0/1/1.5), but (1) the 28-day choice was made after the 14-day version failed (selection among 20 variants and two block lengths, not corrected: expect shrinkage), (2) AS-RSI (MF2) was negative in L6M and EARLY at 14 d, (3) pooled AUC 0.526 and flat importances (no plain rule; a deterministic NT8 spec would be a LightGBM text model of 150 trees refit every 28 days: not written until the lead survives a forward / holdout check), (4) trade file ends before Aug 2026 (L3M not testable), (5) not tested in the exact engine with real layer interaction (trade-level surrogate: dropped trades, lots scaled in place, linear in lots; the engine lot-size calibration says x4-lots runs are NOT linear). Recommended next: exact-engine run of the 0/1/1.5 and 0.5/1/2 lot tables from the frozen training-fold scores, and forward register from 1 Dec.
Item 3 (LightGBM standalone, 4 threads, nice 19, regression on next-10-bar move + classifier on the 8/40 outcome, top 0.5-10% by score, shifted-label null 5 draws): launched; the box (load 70-110) starves niced jobs, no row finished yet; log /mnt/l2/l2vast/_model/out/runS_lgbm2.log, results in S_lgbm.json when done. Item 4 (other HF survivor cells, NY AM / London / NY PM): not started, waits for the catalogue rows; the pipeline (em_buildB-style signal builder + em_runB + em_sizer2) takes a row name and a signal generator.


## ADDENDUM 2 (item 2 multiplicity, item 3 forward register DRAFT, item 1 exact-engine status)
### Multiplicity (item 2)
Sizer variants tried and looked at: first round 3 (clf 0.5/2, clf 0/1.5 at 14 d, reg 0.5/2 killed) + stress round 20 (5 models x 4 tier schemes; models: all-features 14 d / 28 d, monotone top-15 14 d / 28 d, per-book 14 d) + EX-CAT-extended 8 (2 models x 4) = 31 sizer variants; plus the earlier filter rows (2 heads x A, 4 x B) = 37 model rows on the live-book and HF data, and 50 standalone rule rows (separate family, none positive). Block lengths tried: 2 (14 d, 28 d); tier schemes 4.
Family-level null for the finalist family (all-feature 28-day model, the three tier schemes 0/1/1.5, 0.5/1, 0.5/1/2; 30 shifted-label draws, whole pipeline): P(null: ANY of the three schemes has share of blocks better >= 58%) = 40% (per scheme 23% / 27% / 13%): the 58% gate alone is NOT discriminating (chance clears it in 2 of 5 draws for some scheme). P(null max share >= the real 72% / 69% / 58%) = 0/30 / 0/30 / 7/30; P(null max uplift across the three schemes >= +25.8) = 0/30. So the observed pair (share >= 69% AND uplift >= +25 USD per lot) was reached by 0 of 30 nulls for this model; with 7 model/block-length families searched (all 14 d, all 28 d, mono 14 d, mono 28 d, per-book, extended 14 d, extended 28 d) a Sidak bound with p < 1/31 per family gives family-level p <= 1 - (1 - 1/31)^7 = 0.20 (30 draws cannot resolve below 1/31). Read: the lead is not explained by selection among model families at the 5% level but also not shown at the 5% level; it needs the exact-engine check and the forward register. Not corrected for the earlier filter/standalone rows (a different hypothesis).
### Forward register spec (item 3; DRAFT, NOT an NT8 build spec until the exact check passes)
- Scope: paper only from 1 Dec 2026, Asia session, the three live books AS-NR7 (MF1, time_m_4), AS-RSI (MF2, vol_2600), AS-PNF (MF3, pnf_7). At each live entry event the model produces a score; lots multiplier by tier is LOGGED, not applied.
- Model: LightGBM binary classifier (objective binary; 150 trees, num_leaves 4, max_depth 3, learning_rate 0.03, min_child_samples 40, subsample 0.7 every tree, colsample_bytree 0.5, lambda_l2 10, random_state 7); label = (engine net per lot > 0); training rows = exact-engine trades of the three books in the trailing 365 days with exit >= 3 days before the fit date. Frozen fit on 1630 trades (trades through trading day 20261030), text model `/mnt/l2/l2vast/_model/out/FWD_sizer_model.txt`, meta `FWD_sizer_meta.json` (288 feature names in order, thresholds), 10 worked vectors `FWD_sizer_vectors.json` (full feature vectors).
- Thresholds: OOF 4-fold (contiguous, 2-day purge) scores of the training fold: thr_lo = 33rd percentile = 0.4827, thr_hi = 80th percentile = 0.5943. Tier 0: score < thr_lo; tier 1: thr_lo <= score < thr_hi; tier 2: score >= thr_hi. Lots multiplier schemes (order 6 base lots x): T1 0 / 1 / 1.5 (mean 0.64 over scored events); T2 0.5 / 1 / 2 (0.91); T3 0.5 / 1 / 1 (0.79).
- Refit: every 28 days (first 28 Dec 2026, then every 4 weeks), same recipe, thresholds recomputed from the new OOF; new model files versioned; scoring in between uses the last fit.
- Features (all known at the signal second; trade-oriented where directional): 62 bar-level oscillator / stretch / trend measures of the book's own bar row (EMA 20/100/200/500 distance in ATR, VWAP distance in ATR and in session sd, RSI 5/14, stochastic K/D, StochRSI, Williams %R, CCI 20/50, MFI, CMO, TSI, UO, Bollinger %B/z/width pct, Keltner position, squeeze, MACD hist and slope, ADX/DI, efficiency ratio, variance ratio, ATR ratios, range expansion, returns in ATR, delta fractions, run length, bar duration, session range position, Supertrend dir/dist, clock) [code/exmodel/em_common.py bar_feats]; 13 word bits (VWAP side, EMA 100/200/500, lookback breaks, vol regimes, delta) and the agree states of 146 registry trigger modules (EX-LIVE states files; side-signed); 30 tape/book features from the per-second 10-level state (rows STRICTLY BEFORE the signal second: spread, imbalance 1/3/5/10, depth, microprice, far-level thinness, mid return 5/30/120 s, signed volume, big prints, event counts, cancel differences, realised vol 60 s); 21 cross-instrument returns (ES, RTY, YM, NKD, 6J, CL, GC over 5 / 30 / 120 completed minutes); 15 TSMOM / MACD-trend / changepoint features from the NQ 1-minute series; book_id. NaN allowed (LightGBM native).
- NT8 would need: (1) the per-second 10-level book and signed-print state and cancel counts for NQ in the same definitions (the box state tape), (2) 1-minute bars of NQ, ES, RTY, YM, NKD, 6J, CL, GC, (3) the 146 trigger-state functions of the registry (21 have real state functions, the rest = side of the last signal carried 20 bars) and the 13 word bits, (4) a LightGBM text-model evaluator (C# port of tree traversal; NaN default direction as in the text file) and the meta thresholds. Practical alternative if (3) is too heavy: re-fit on the 5 groups that carry the lead after the exact check.
- Daily job (paper): for every live event append to a register: UTC time, book, side, feature vector hash, score, tier, then fill the realised engine net per lot when the trade closes; weekly report: per-lot net by tier, sized vs bare per-lot uplift (equal exposure), share of weeks better, versus the shuffled-tier control. Gate to promote: 8 weeks, uplift positive, share of weeks >= 58%, no tier-ordering inversion.
### 10 worked scored events (frozen model, trades near the end of the file; score, tier)
| book | sig_ns | side | score | tier | lots multiplier by scheme |
|---|---|---|---|---|---|
| MF3 | 1786407862000000000 | +1 | 0.4869 | 1 | x1 |
| MF2 | 1787277805000000000 | +1 | 0.5633 | 1 | x1 |
| MF2 | 1788137969000000000 | -1 | 0.6739 | 2 | x1.5 (T1) / x2 (T2) / x1 (T3) |
| MF3 | 1788926487000000000 | -1 | 0.5178 | 1 | x1 |
| MF3 | 1789703884000000000 | +1 | 0.5759 | 1 | x1 |
| MF2 | 1790650360000000000 | -1 | 0.6927 | 2 | x1.5 (T1) / x2 (T2) / x1 (T3) |
| MF3 | 1791507071000000000 | +1 | 0.4996 | 1 | x1 |
| MF2 | 1792122567000000000 | +1 | 0.6677 | 2 | x1.5 (T1) / x2 (T2) / x1 (T3) |
| MF3 | 1792967873000000000 | +1 | 0.4404 | 0 | lots x0 (T1) / x0.5 (T2,T3) |
| MF1 | 1793337362000000000 | -1 | 0.5065 | 1 | x1 |
(full 288-value vectors in FWD_sizer_vectors.json; scores reproduce with `lightgbm.Booster(model_file=FWD_sizer_model.txt).predict(vector)`.)
### Exact-engine check (item 1): status
Queued 23:40Z, see MORNING; results table follows below when the 340 set-months land.

### EXACT ENGINE RESULT (item 1; landed 23:30Z): TL3_DX_AS_LATE_off keys, only the event lots column changed, 33 months 2024-01..2026-10 (Nov 2025 absent), p484 net = gross - 4.84 x lots, day = ET exit + 7 h, weeks Mon-Sun, windows E 2024-01..2025-09, L 2025-10..2026-10, IN-SAMPLE for the model design (walk-forward scores, but the tier schemes were chosen after looking at the trade-level surrogate)
Identity: BARE (LATE_off) reproduces EX-LIVE: 2026 $596,551, L6M $443,443, L3M $82,420, DD L3M -$31,290. Sets: SZ_T1 = lots x 0 / 1 / 1.5 (mean multiplier 0.64), SZ_T2 = x 0.5 / 1 / 2 (0.91), SZ_T3 = x 0.5 / 1 (0.79); FL4 / FL5 = flat 4 / 5 lots of 6 (0.67 / 0.83 same exposure as T1 / T3); RN_* = the same tier counts shuffled at random inside each 28-day block (two draws for T1, T2, one for T3).
INCOME (USD):
| set | E | L | L6M | L3M | 2026 | ALL |
|---|---|---|---|---|---|---|
| BARE | 351314 | 671465 | 443443 | 82420 | 596551 | 1022779 |
| FL4 | 244850 | 430932 | 292046 | 52751 | 374248 | 675782 |
| FL5 | 338877 | 636062 | 428471 | 85028 | 574905 | 974939 |
| SZ_T1 | 332378 | 632952 | 455952 | 109511 | 533337 | 965329 |
| SZ_T2 | 399642 | 775961 | 545068 | 124137 | 670581 | 1175603 |
| SZ_T3 | 341156 | 609758 | 417591 | 78699 | 539020 | 950913 |
| RN_T1a | 180976 | 591321 | 367174 | 70544 | 532600 | 772298 |
| RN_T1b | 305002 | 549972 | 463047 | 168146 | 496510 | 854974 |
| RN_T2a | 299729 | 605961 | 443283 | 59946 | 542212 | 905690 |
| RN_T2b | 305646 | 656383 | 553411 | 121375 | 638162 | 962029 |
| RN_T3a | 257711 | 585573 | 394100 | 75817 | 517648 | 843284 |

MAX DD (daily cumulative, USD):
| set | E | L | L6M | L3M | 2026 | ALL |
|---|---|---|---|---|---|---|
| BARE | -50104 | -40812 | -31290 | -31290 | -40812 | -50104 |
| FL4 | -33488 | -30057 | -19340 | -19340 | -30057 | -33488 |
| FL5 | -44466 | -40854 | -27132 | -27132 | -40854 | -44466 |
| SZ_T1 | -62675 | -67137 | -37926 | -37926 | -67137 | -67137 |
| SZ_T2 | -64716 | -53833 | -53833 | -53833 | -53833 | -64716 |
| SZ_T3 | -43188 | -38512 | -30214 | -30214 | -38512 | -43188 |
| RN_T1a | -123134 | -59905 | -59905 | -59905 | -59905 | -123134 |
| RN_T1b | -58984 | -80317 | -39770 | -21426 | -80317 | -80317 |
| RN_T2a | -73055 | -59724 | -58477 | -58477 | -59724 | -73055 |
| RN_T2b | -59740 | -49871 | -49871 | -33522 | -49871 | -59740 |
| RN_T3a | -58542 | -40781 | -27566 | -27566 | -40781 | -58542 |

WORST WEEK (USD):
| set | E | L | L6M | L3M | 2026 | ALL |
|---|---|---|---|---|---|---|
| BARE | -36512 | -33461 | -14177 | -14177 | -33461 | -36512 |
| FL4 | -21323 | -25008 | -6164 | -6164 | -25008 | -25008 |
| FL5 | -30231 | -34072 | -12720 | -12720 | -34072 | -34072 |
| SZ_T1 | -45319 | -31490 | -24259 | -24259 | -31490 | -45319 |
| SZ_T2 | -34779 | -34860 | -21042 | -21042 | -34860 | -34860 |
| SZ_T3 | -28138 | -30272 | -15770 | -15770 | -30272 | -30272 |
| RN_T1a | -30083 | -28472 | -28472 | -28472 | -28472 | -30083 |
| RN_T1b | -36032 | -24278 | -15934 | -15934 | -19221 | -36032 |
| RN_T2a | -29281 | -28688 | -28688 | -28688 | -28688 | -29281 |
| RN_T2b | -36406 | -30423 | -12626 | -10261 | -30423 | -36406 |
| RN_T3a | -27893 | -28855 | -14929 | -14929 | -28855 | -28855 |

NET PER LOT (USD per lot traded):
| set | E | L | L6M | L3M | 2026 | ALL |
|---|---|---|---|---|---|---|
| BARE | 55.1 | 111.1 | 129.2 | 54.3 | 113.0 | 82.4 |
| FL4 | 59.1 | 107.6 | 128.7 | 52.3 | 106.9 | 82.9 |
| FL5 | 56.3 | 110.7 | 131.3 | 58.8 | 114.5 | 82.9 |
| SZ_T1 | 61.7 | 116.8 | 145.0 | 79.9 | 113.5 | 89.3 |
| SZ_T2 | 64.8 | 124.5 | 153.2 | 81.7 | 124.3 | 94.8 |
| SZ_T3 | 62.9 | 114.2 | 138.1 | 59.7 | 116.0 | 88.4 |
| RN_T1a | 33.7 | 109.4 | 116.0 | 52.1 | 112.2 | 71.7 |
| RN_T1b | 58.0 | 99.8 | 143.2 | 116.7 | 102.9 | 79.4 |
| RN_T2a | 51.8 | 102.5 | 125.8 | 40.3 | 104.5 | 77.4 |
| RN_T2b | 52.5 | 109.4 | 155.1 | 78.5 | 120.7 | 81.4 |
| RN_T3a | 49.2 | 112.7 | 131.5 | 58.3 | 114.3 | 80.8 |

Reading (exact engine, size-dependent fills in): 
1. **Income per lot is confirmed, drawdown is NOT.** SZ_T2 (0.5/1/2): income ALL $1,175,603 vs bare $1,022,779 (+15%), E +14%, L +16%, L6M +23%, L3M +51%, 2026 +12%; per lot $94.8 vs $82.4; vs its random-tier controls (RN_T2a $905,690 / RN_T2b $962,029) +30% / +22%, and vs flat 5 lots (same-ish exposure) $974,939 +21%. But max DD ALL -$64,716 vs bare -$50,104 (29% WORSE), L6M -$53,833 vs -$31,290 (72% worse), worst week L6M -$21,042 vs -$14,177 (48% worse). Income / max DD: bare 20.4, SZ_T2 18.2, FL5 21.9 (ALL); L6M bare 14.2, SZ_T2 10.1.
2. SZ_T1 (0/1/1.5, exposure 0.64): income -6% vs bare with 36% fewer lots, 43% above flat 4 ($676k) and above both random draws ($772k, $855k): the per-lot edge is real; but DD -$67,137 (34% worse than bare and 2x flat 4's -$33,488): the skipped tier-0 events were not the drawdown events, and the 1.5x tier-2 trades land in the drawdown weeks. Income / DD 14.4 vs bare 20.4 and FL4 20.2: FAILS drawdown-first.
3. SZ_T3 (0.5/1, 0.79): income $950,913 vs FL5 $974,939 (no gain over flat at the same exposure); DD -$43,188 vs FL5 -$44,466 (same); income/DD 22.0 vs 21.9: no value.
4. The trade-level surrogate (+17 to +26 USD per lot, share of blocks 69-72%) over-states: in the engine the per-lot lift is about +12.4 (T2: 94.8 vs 82.4) and +7 (T1: 89.3 vs 82.4), and the sized books do not improve the drawdown; random tier shuffles reach $0.77M to $0.96M, i.e. the position-level noise of re-sizing a three-layer book is about +-$100k income and +-$25k DD (so most of the T2 income gain over bare, +$153k, is inside two random draws' spread, RN_T2b $962k).
Verdict per the drawdown-first rule: **NOT delivered as a pick; the sizer is a per-lot income lead only (E and L both better than bare and than flat, random-tier controls below), with worse drawdown and worst week in every sized set but SZ_T3.** Forward register (paper) stays as drafted; no NT8 spec.
