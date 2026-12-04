# EX_V103_NEWINCOME (EX-FIT, 4 Dec 2026): inventory of the other-instrument / other-structure book candidates already on disk (research only, no purchases, no new data)
Source: /mnt/l2/l2vast/instr2_trades/<instrument>/*.parquet = the per-trade lists of the earlier programmes (T-INSTR-2, T-FIND, T-CROSS, T-ALPHA / LRS, the RV pair books, the daily-horizon books): 6,363 books with trades inside 2023-09..2026-10 across 17 groups (ES, RTY, YM, GC, CL, ZN, ZB, 6E, 6J, NKD, BTC, MBT, NQ, RV pairs ES/RTY/YM/6E6J, DAILY). Every file carries entry / exit time, side, lots, risk and `net_usd_1lot` (the 1-minute-bar / tick-estimator P&L of 1 lot, fees in; NOT the NQ exact engine). Daily series = sum of net_1lot by exit day (ET + 7 h), Nov 2025 zeroed, added to v102 ($4,357k / DD 24.4k / score 178.4) at 1 lot. Code code/ex_fit/r403_inventory.py, r404_inv.py, r405_inv_placebo.py, r406_inv_placebo_both.py.
IMPORTANT LIMITS: (1) these are NOT exact-engine rows: the exact engine's event files are NQ tape entries; another instrument's event file would need that instrument's tape fills (not built), so every number is an ADDITIVE DAILY SERIES from the 1-minute estimator; (2) at 1 lot the books are tiny against v102 (a book netting +20k over three years moves the whole book 0.5%), so 'delta score' mostly reads the DD change; the designed size of each book is 'lots_mean' lots at $1,200 risk (ES about 7 lots, NQ 1-8): multiply the 1-lot columns by that for the designed-size effect; (3) the DAILY group holds multi-day positions closed on the exit day: the series has no mark-to-market, so its DD is understated and it is NOT ranked; (4) the earlier programmes concluded that 0 of the books clear their own gates (DS3_INSTR2_FINAL.md, DS3_FIND_FINAL.md: tolerant gate, family-corrected nulls, walk-forward).
## 1. By instrument
| instrument | books with an event file | net-positive at 1 lot | knock-out pass 05-01 | pass 04-30 | pass both and net>0 | best delta score at 1 lot |
|---|---|---|---|---|---|---|
| 6E | 15 | 3 | 0 | 0 | 0 | +5.58 |
| 6J | 29 | 0 | 0 | 0 | 0 | +0.10 |
| BTC | 25 | 6 | 1 | 0 | 0 | +6.69 |
| CL | 513 | 22 | 0 | 0 | 0 | +6.74 |
| DAILY | 39 | 25 | 1 | 1 | 1 | +7.11 |
| ES | 966 | 29 | 1 | 1 | 0 | +6.82 |
| GC | 729 | 147 | 24 | 26 | 19 | +5.52 |
| MBT | 30 | 7 | 1 | 1 | 0 | +3.93 |
| NKD | 16 | 0 | 0 | 0 | 0 | +1.43 |
| NQ | 231 | 37 | 0 | 0 | 0 | +5.53 |
| RTY | 635 | 77 | 1 | 1 | 1 | +2.30 |
| RV_6E6J | 546 | 0 | 0 | 0 | 0 | +3.36 |
| RV_ESRTY | 378 | 0 | 0 | 0 | 0 | -0.48 |
| RV_ESYM | 288 | 0 | 0 | 0 | 0 | +1.40 |
| RV_RTYYM | 342 | 6 | 0 | 0 | 0 | +0.23 |
| YM | 642 | 21 | 3 | 3 | 1 | +5.21 |
| ZB | 509 | 0 | 0 | 0 | 0 | -0.14 |
| ZN | 430 | 0 | 0 | 0 | 0 | -0.04 |
ZN, ZB, 6J, NKD and the pairs RV_6E6J / RV_ESRTY / RV_ESYM have NO net-positive book at 1 lot; RV_RTYYM has 6 net-positive books and none passes the knock-out. Instruments with the most net-positive books: GC (147, mostly the fade / failed-breakout / Donchian families), RTY (77), NQ (37), ES (29), CL (22), YM (21).
## 2. Top 10 by delta score on v102 + 1 lot (net-positive, non-DAILY; the series are additive daily P&L, no knock-out filter)
### top 10 by delta score
| instrument | book | session | trades | net 1 lot $k | H0..H4 $k (05-01) | KO 05-01 / 04-30 | P&L in the 5 deepest windows $k | worst 20 weeks $k | corr daily / in windows | dDD of v102 $k | delta score | data | new live route |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| BTC | FIND_BTC_ac_nypm_h5_k2.0_rev_atr4_1.5R_30 | nypm | 147 | +21.2 | +1.6 / +13.4 / +3.2 / +4.4 / -10.3 | PASS / FAIL | +9.16 | +14.60 | -0.08 / +0.03 | -0.77 | +6.69 | L2 / 1-s | second instrument route (BTC) |
| NQ | LRS/NQ/gp/h60/pre/q0.85/('atr',3.0)/None/s2 | pre | 295 | +53.0 | +20.1 / +36.5 / -0.2 / +4.8 / -8.7 | FAIL / FAIL | +1.00 | +10.71 | +0.09 / -0.57 | -0.45 | +5.53 | L2 / 1-s | none (NQ) |
| GC | T2F_GC/VR_london_30m/fade/z01.5_f1.0_tm2.0 | london | 869 | +2.9 | -15.7 / +21.1 / +3.4 / +7.4 / -4.4 | FAIL / FAIL | +0.16 | +11.15 | +0.04 / -0.28 | -0.67 | +5.12 | L2 / 1-s | second instrument route (GC) |
| GC | T2F_GC/AC_london_30m_all/fade/z01.5_f1.0_tm2.0 | london | 869 | +2.9 | -15.7 / +21.1 / +3.4 / +7.4 / -4.4 | FAIL / FAIL | +0.16 | +11.15 | +0.04 / -0.28 | -0.67 | +5.12 | L2 / 1-s | second instrument route (GC) |
| GC | T2F_GC/VR_pre_15m/fade/z02.0_f0.5_tm2.0 | pre | 138 | +10.3 | -2.5 / +7.2 / +2.5 / -1.3 / +0.3 | FAIL / FAIL | -0.28 | -2.48 | -0.04 / -0.06 | -0.58 | +4.73 | L2 / 1-s | second instrument route (GC) |
| NQ | T2F_NQ/1SLRS_pre_rev_h1800/seed2_1sfix | pre | 810 | +24.6 | -4.3 / +10.0 / -24.1 / +23.0 / +20.0 | FAIL / FAIL | +3.36 | +7.93 | +0.07 / -0.12 | -0.49 | +4.70 | L2 / 1-s | none (NQ) |
| GC | T2F_GC/VR_pre_15m/fade/z02.0_f1.0_tm2.0 | pre | 138 | +8.8 | -2.8 / +1.3 / +4.7 / -1.5 / +2.3 | FAIL / FAIL | -0.28 | -1.80 | +0.01 / -0.06 | -0.58 | +4.67 | L2 / 1-s | second instrument route (GC) |
| NQ | T2F_NQ/1SLRS_pre_rev_h1800/seed2 | pre | 810 | +24.9 | -3.5 / +5.0 / -21.0 / +24.4 / +20.0 | FAIL / FAIL | +3.76 | +7.17 | +0.04 / -0.16 | -0.46 | +4.45 | L2 / 1-s | none (NQ) |
| 6E | FIND_6E_ac_pre_h5_k2.0_rev_atr2_1R_30 | pre | 227 | +0.2 | +0.4 / -0.3 / +0.1 / +1.8 / -1.7 | FAIL / FAIL | +0.61 | -0.86 | -0.02 / -0.04 | -0.48 | +3.61 | L2 / 1-s | second instrument route (6E) |
| GC | 5ba0803702f7_donchian | nyam | 724 | +21.1 | +36.8 / +38.1 / -28.3 / -18.9 / -3.8 | FAIL / FAIL | +1.79 | +7.01 | +0.01 / -0.26 | -0.36 | +3.51 | L2 / 1-s | second instrument route (GC) |
## 3. Top 10 among the books that pass the knock-out on BOTH H0 boundaries (05-01 and 04-30) and are net-positive
### knock-out pass, both boundaries
| instrument | book | session | trades | net 1 lot $k | H0..H4 $k (05-01) | KO 05-01 / 04-30 | P&L in the 5 deepest windows $k | worst 20 weeks $k | corr daily / in windows | dDD of v102 $k | delta score | data | new live route |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| GC | T2F_GC/AC_nyam_5m_h11/fade/z02.0_f1.0_tm1.0 | nyam | 74 | +5.6 | +1.6 / +1.3 / +1.7 / +0.9 / -0.6 | PASS / PASS | +2.96 | +1.89 | -0.02 / -0.21 | -0.37 | +2.94 | L2 / 1-s | second instrument route (GC) |
| GC | T2F_GC/fb_IB_close/fbres/kA0.75_rr1.5_tstop120 | close | 126 | +15.1 | +1.4 / +7.0 / +7.5 / -0.7 / +0.7 | PASS / PASS | +3.36 | +2.73 | -0.02 / -0.20 | -0.31 | +2.89 | L2 / 1-s | second instrument route (GC) |
| GC | T2F_GC/fb_IB_close/fbres/kA0.5_rr1.0_tstop60 | close | 126 | +14.3 | +3.0 / +6.6 / +6.2 / -0.9 / +0.6 | PASS / PASS | +2.47 | +0.70 | -0.02 / -0.17 | -0.05 | +0.92 | L2 / 1-s | second instrument route (GC) |
| GC | T2F_GC/fb_IB_close/fbres/kA0.5_rr2.0_tstop60 | close | 126 | +12.0 | +1.1 / +6.0 / +6.0 / -0.5 / +0.5 | PASS / PASS | +3.10 | +1.33 | -0.04 / -0.17 | -0.05 | +0.82 | L2 / 1-s | second instrument route (GC) |
| GC | T2F_GC/fb_IB_close/fbres/kA0.75_rr1.5_tstop60 | close | 126 | +11.5 | +1.1 / +5.6 / +6.3 / -1.2 / +0.5 | PASS / PASS | +3.10 | +1.10 | -0.03 / -0.17 | -0.05 | +0.80 | L2 / 1-s | second instrument route (GC) |
| GC | T2F_GC/fb_IB_close/fbres/kA0.75_rr1.0_tstop60 | close | 126 | +11.1 | +2.5 / +4.4 / +6.2 / -1.4 / +0.4 | PASS / PASS | +3.30 | +1.30 | -0.03 / -0.17 | -0.05 | +0.79 | L2 / 1-s | second instrument route (GC) |
| GC | T2F_GC/fb_IB_close/fbres/kA0.5_rr1.5_tstop60 | close | 126 | +10.9 | +0.7 / +5.6 / +6.0 / -0.6 / +0.5 | PASS / PASS | +3.71 | +1.94 | -0.04 / -0.17 | -0.05 | +0.78 | L2 / 1-s | second instrument route (GC) |
| GC | T2F_GC/fb_IB_close/fbres/kA0.75_rr2.0_tstop60 | close | 126 | +10.2 | +1.0 / +4.5 / +6.3 / -1.2 / +0.5 | PASS / PASS | +3.10 | +1.10 | -0.03 / -0.17 | -0.05 | +0.75 | L2 / 1-s | second instrument route (GC) |
| GC | T2F_GC/fb_IB_close/fbres/kA1.0_rr1.0_tstop60 | close | 125 | +9.8 | +0.8 / +4.5 / +6.6 / -1.4 / +0.5 | PASS / PASS | +3.10 | +0.99 | -0.03 / -0.17 | -0.05 | +0.73 | L2 / 1-s | second instrument route (GC) |
| GC | T2F_GC/fb_IB_close/fbres/kA1.0_rr1.5_tstop60 | close | 125 | +9.4 | +1.0 / +4.0 / +6.4 / -1.4 / +0.5 | PASS / PASS | +3.10 | +0.99 | -0.03 / -0.17 | -0.05 | +0.72 | L2 / 1-s | second instrument route (GC) |
## 4. DAILY-horizon books (top 10 by delta score; multi-day holds, closed-trade series: DD understated, not ranked)
| book | trades | net 1 lot $k | H0..H4 $k | KO 05-01 / 04-30 | corr daily |
|---|---|---|---|---|---|
| GC_TSMOM_L126_vol | 14 | +173.6 | +200.1 / +0.0 / +0.0 / +0.0 / +0.0 | FAIL / FAIL | -0.00 |
| RTY_WKND_L | 161 | +13.8 | +5.9 / -1.5 / +12.3 / -3.7 / +0.6 | FAIL / FAIL | -0.03 |
| GC_MA_10_50 | 17 | +128.3 | +21.8 / +92.3 / +10.6 / +0.3 / +10.7 | FAIL / FAIL | +0.04 |
| YM_NIGHT_L | 808 | +14.6 | +25.6 / -7.0 / +10.4 / -25.6 / +7.7 | FAIL / FAIL | -0.01 |
| RTY_NIGHT_L | 808 | +32.9 | +12.5 / +0.2 / +14.5 / -11.6 / +14.7 | FAIL / FAIL | -0.00 |
| CL_DON_N20_SAR | 15 | +61.9 | +51.8 / +1.1 / -0.9 / -11.2 / +2.4 | FAIL / FAIL | -0.01 |
| ES_MR_k5_th1.5 | 55 | +39.3 | +11.4 / +17.3 / +12.2 / +2.7 / +11.1 | PASS / PASS | +0.09 |
| ZB_MA_10_50 | 19 | +16.6 | +4.0 / -3.2 / -5.6 / -1.5 / +4.8 | FAIL / FAIL | -0.01 |
| 6J_MA_10_50 | 17 | +15.1 | -2.4 / +3.7 / +0.7 / -1.4 / +8.7 | FAIL / FAIL | +0.01 |
| MBT_TSMOM_L126_vol | 15 | +11.4 | +4.9 / -0.7 / +5.7 / +0.0 / +2.4 | FAIL / FAIL | +0.00 |
## 5. First-pass verdict with the placebo discipline
Placebo (code r405 / r406; 150 draws): shuffle the daily series of ALL 6,363 books together, apply the same selection (net-positive, non-DAILY, knock-out pass, best delta score on v102 + 1 lot); within-block = shuffle days inside the half-year blocks (isolates the DD-timing benefit; knock-out eligibility unchanged), global = shuffle across all days (also counts the chance of passing the knock-out). Real best vs placebo best-of-N:
- knock-out pass on 05-01 only: real best delta score +6.69 (BTC futures NY-PM reversal book, 147 trades, +21k) vs placebo median 0.93 / p95 6.02 / p99 6.49 (within-block): p 0.013; global: median 2.21 / p95 6.67: p 0.060. It FAILS the 04-30 boundary (H0 +1.6k vs H2 +3.2k) and is one cluster of a 25-book BTC family (one micro-cap cell; BTC / MBT carry caps of 1.4 lots at about $50 per trade risk): a WATCH item, not a lead.
- knock-out pass on BOTH boundaries: real best +2.94 (GC NY-AM 5-minute fade, 74 trades, +5.6k) vs placebo median 0.87 / p95 5.98 / p99 6.49: p 0.185; global p 0.338. The GC IB-close failed-breakout family (126 trades, +10..15k, H0..H4 +1.4 / +7.0 / +7.5 / -0.7 / +0.7k, +2.5..3.7k inside the five deepest v102 windows, corr -0.02 to -0.04) passes both boundaries and is the cleanest diversifier by correlation, but its DD effect (-0.05 to -0.31k at 1 lot) is inside the placebo and it is a single-instrument cluster of near-duplicate cells (the same book at different brackets).
- Nothing else is distinguishable from noise: ES (966 books) best +6.82 (net-positive, KO fail), CL +6.74, YM +5.21, RTY +2.30; none passes the knock-out except ES_MR (DAILY, below), GC fb_IB_close / AC_nyam, one RTY, one YM trio, one MBT book (net 0.12k).
- Correlation: all books are essentially uncorrelated with v102 (daily |corr| <= 0.09; in the five deepest windows between -0.57 and +0.03, i.e. most are flat or slightly negative in the windows); that is why 1-lot adds shave 0.3-0.8k of DD, but the income they add is 0.1-1.2% of v102.
- DAILY group: ES_MR_k5_th1.5 (55 trades, +39k, H0..H4 +11.4 / +17.3 / +12.2 / +2.7 / +11.1k, passes both boundaries, corr +0.09, inside the windows -2.4k) is the only daily book with all five half-years positive; the CL Donchian-20 / GC time-series momentum rows are 3-17 trades dominated by one or two positions and the daily-bar closed-trade series cannot show their DD.
## 6. Which candidates need new live plumbing (the live strategy is NQ-only)
- Needs NO new instrument: the NQ books (231 on disk: T2F_NQ control, the genetic-programming LRS NQ books, the tick / 1-s books T2F1B_NQ and T2F_NQ|1SLRS, which also need the 1-second book feed = L2 data). Best NQ rows: LRS gp pre-market book (295 trades, +53k, H2 -0.2k: knock-out FAIL) and the 1SLRS pre reversal (810 trades, +25k, L2).
- Needs a second instrument route (new contract, data feed, fills model, margin, account rules; not coded in the live NQ engine): every ES, RTY, YM, GC, CL, ZN, ZB, 6E, 6J, NKD, BTC, MBT and RV (two-leg) book. The GC IB-close family would need the GC (gold) contract, a 1-minute bar feed and a separate fills model; BTC / MBT need the CME crypto contracts with their own caps.
- L2 flag: books named T2F1B / 1SLRS / FIND1S use the 1-second book (ES / RTY / NQ only on this box); all others are 1-minute bars (no L2).
## 7. Verdict (first pass)
No other-instrument or other-structure candidate on disk is a validated income source for v102: of 6,363 books, 22 pass the knock-out on 05-01 and 21 on both boundaries among the net-positive non-daily books, all but a handful are GC near-duplicates, and the best of them has a delta score inside the placebo (p 0.19 / 0.34). The earlier programmes reached the same answer on their own gates. The only items worth a forward watch are the GC IB-close failed-breakout family (correlation -0.02, positive inside the deepest windows) and the BTC NY-PM reversal book (placebo p 0.013 within-block but fails the second boundary): both need a second-instrument route that does not exist in the live strategy, and both are too small at 1 lot to change the whole-book income by more than about 1%.

---
# ADDENDUM (4 Dec 2026): MTM equity of the two clean-knock-out candidates, and the NQ-native books
## A. DAILY ES mean-reversion book (ES_MR_k5_th1.5): DD-understated flag RESOLVED (code code/ex_fit/r407_mtm.py)
Built the mark-to-market daily equity from the ES 1-minute bars already on disk (ds3_instr/ES_1m.npz, back-adjusted close at 15:55 ET each day the trade is open; the last day carries the recorded fill result; the MTM series sums to the closed-trade net exactly: +39.3k over the 55 in-sample trades, 239 trades since 2013). The trades are held 1-10 days (median 2), no stop, 1 ES lot.
| quantity | closed-trade series (as in section 4) | MTM series |
|---|---|---|
| own max DD (1 lot) | 18.0k | 26.1k |
| v102 + 1 lot: income / DD / ww / wd | +39.3k / 24.4k / -16.0k / -23.6k | +39.3k / 25.9k (v102 24.4k) / -16.0k / -23.6k |
| daily correlation with v102 | +0.086 | +0.083 |
| P&L in the five deepest v102 windows | Aug 2025 +1.06k, the others 0 | Jan 2025 -1.5k, Aug 2025 +1.06k, the others 0 |
Per-trade maximum adverse excursion (1 lot, $50 per point, 1-minute lows / highs): worst -30.5k, median -1.2k, 10th percentile -5.0k. Half-years (MTM) H0..H4 = +11.4 / +17.3 / +12.2 / +2.7 / +11.1k (knock-out PASS under both boundaries). Verdict: the book is real in income (all five half-years positive) but with no stop its real DD is 26.1k alone: adding 1 lot RAISES the whole-book DD by 1.5k (25.9k vs 24.4k) and loses 1.5k in the Jan 2025 window. NOT a diversifier for DD: the closed-trade series flattered it. It would also need an ES second-instrument route.
## B. BTC NY-PM reversal book (FIND_BTC_ac_nypm_h5_k2.0_rev_atr4_1.5R_30)
Trades last 30-34 minutes (time exit), so the closed-trade series is already intraday and no MTM gap exists (DD understatement does not apply). On the BTC 1-minute bars (adjusted high / low, $5 per point): per-trade MAE worst -7.65k, median -0.95k, 10th percentile -4.05k against a planned stop risk of median 3.7k per trade (the worst trades gap about 2x through the stop in the estimator); 147 in-sample trades (2023: 18, 2024: 53, 2025: 40, 2026: 36); own max DD 25.3k at 1 lot; v102 + 1 lot: DD 23.7k (-0.7k), correlation -0.08. Knock-out passes 05-01, fails 04-30 (H0 +1.6k < 60% of H2 +3.2k). Verdict: unchanged (WATCH): the DD benefit at 1 lot is real in the estimator but the book's own DD (25.3k at 1 BTC lot, $5 per point) is as large as v102's and the stop-gap risk is double the planned risk; it needs a CME BTC route.
## C. The 231 NQ-native books (instr2_trades/NQ) vs EX-GATE's 1,037-cell diversifier score
They are NOT in that score: EX-GATE scored the TL3_HF_* registry cells (1-lot exact), the NQ-native books here are the T2F_NQ / T2F1B_NQ / LRS NQ books from the T-FIND / T-INSTR-2 programmes (different registry; no name overlap). Scored here with EX-GATE's definition (net > 0; positive P&L in >= 2 of the 5 deepest windows; positive in >= 9 of the 20 worst weeks; correlation with the seven recurring books inside the windows < 0.30): of 231 books 37 are net-positive at 1 lot and only 4 pass the strict prefilter (all T2F1B_NQ 'b_PD_nyam_all_h30' passive prior-day-level continuation books on the tick scale = L2 data: window P&L +0.08..+0.14k, worst-20-weeks P&L -0.36..-0.02k, correlation with the seven -0.40..-0.41). A relaxed prefilter (net > 0, correlation < 0.30, AS / LO / NY / NP session) adds the LRS NQ NY-PM tree book (1,257 trades, +1.8k, window P&L -8.7k: it loses inside the deep windows). So there is no top 20: 6 de-duplicated candidates; 3 of them have no stop / target in the trade file (events cannot be built), leaving NQN01 (578 events, T2F1B NY AM passive, L2), NQN04 (578 events, same family), NQN06 (1,393 events, LRS NY PM). Event files (HF format: ts, side, stop_pts, tgt_pts, lots 1, exit_ts) are in /mnt/l2/l2vast/_gate/EX_FIT_NQNATIVE/ (index.csv); expected value is nil (the strongest of them earns +0.14k inside the five deepest windows); give them to EX-GATE only as controls.
