# EX_MIX: Asia lineup search over the WHOLE passer list, not only the top 30 (EX-MIX under LEAD, 1 Dec 2026; research only; no addresses; tables first, caveats last)

LABELS. Engine = TAPE estimator (corrected-scale bars, hf_bulk2 pipeline, Asia session 0) for T1-T9; EXACT engine only in T10 and for the two live rows. 1 lot, fee $4.84/lot in, day = ET exit + 7 h, weeks Mon-Sun, 42 months 2023-04..2026-10, Nov 2025 zeroed in every series, P0..P4 = six-month periods back from 2026-11-08 (P0 only to 2026-10-30 in exact runs; tape runs to 11-08). Lineup = 1-lot series x whole-contract lots, 18 lots total, >= 1 lot per cell, lots SEARCHED. Mix rank = max DD, then worst week, then worst period, then income, at an income floor (a pure min-DD ranking would pick a near-zero-income mix); every mix is positive in all five periods. All of T2-T4, T8 are IN-SAMPLE; T5 is out of sample (walk-forward); T6 are controls.

## 1. Answer first
* The 'five results from Asia' were the top 30 of ~2,330 balanced pass-60 cells. I tape-ran ALL of them (after removing identical streams: 1,968 cells, 899 correlation clusters) plus a long/short-only pool (598 cells, 190 clusters), and searched 3 / 4 / 5 / 6 / 8-cell mixes with searched weights at 18 lots.
* RANK 31+: the best mixes are almost all rank 31+: 125 of 136 cells (92%) in the top-20 whole-list mixes (T4) and 230 of 260 cells (88%) in the 50 best mixes of T2 are outside the old RDO1..30; the top-20 mixes use 83 distinct cells in 72 clusters, only 10 clusters contain an RDO cell.
* IN-SAMPLE DD vs the 14-cell pool (same search, same N, same income floor, fade cell forced; T3): the best whole-list mix has a LOWER max DD in all 20 (N, floor) cells: median -32% (range -6% to -60%). Plainly, at the same 18 lots and income: N=6, income about +$1.56M: $44.2k vs $66.7k = 34% lower (worst week -$31.4k vs -$40.6k); N=6 at +$1.0M: $32.2k vs $44.7k = 28% lower; N=8 at +$1.3M: $32.7k vs $53.4k = 39% lower. Against the current real-size re-pick lineup (RDO4 x2, RDO5 x4, RDO6 x2, RDO18 x6, RDO25 x4; tape: +$1,568k, DD $99.6k, worst week -$62.7k, worst period +$180k) the whole-list N=6 mix at the same income has DD $44.2k (-56%), worst week -$31.4k. Live rows (EXACT engine): BARE trio +$1,918k / DD $116.1k / worst week -$76.0k; AS BUILT +$1,070k / $51.1k / -$36.5k: the whole-list N=6 mix at +$1.0M (DD $32.2k, worst week -$19.4k, worst period +$147k) is below AS BUILT on DD at equal income, but that is a tape in-sample row against an exact row.
* IT IS NOT A TIMING EDGE (T6). The same search on week-permuted or day-shifted copies of the cells finds the same DD ($28-39k at N=6, +$1.0M); the best of 4,000 random whole-list mixes at that income has DD $68k (median $147k). The lower DD is diversification of positive-drift, weakly correlated cells.
* OUT OF SAMPLE (T5, 3 half-year cuts, pick on data before the cut): the UNFILTERED whole-list picks do NOT hold: OOS DD $41-122k per half-year (in-sample $14-39k), OOS net $413-498k over 18 months vs $927k for the fixed re-pick lineup and $766-918k for the 14-pool picks, and they are no better than random mixes from the same list (R/DD percentile 15-85%). With a per-cell consistency filter (5P list: cell positive in every pre-cut block, 650 cells / 308 clusters) the picks beat random mixes (N=6: 98% / 99% / 85%) and N=6 has OOS DD $21k / $32k / $79k per half-year vs 14-pool picks $63k / $63k / $48k, re-pick $51k / $100k / $52k, live AS BUILT $40k / $41k / $31k; OOS net $139k / $201k / $218k (the floor is 70% of the re-pick income by construction). So: the 15-cell pool is NOT a ceiling on DD in-sample, the out-of-sample support for replacing it is partial and only for consistent cells; the latest half-year (2026-05..11) is the weak one (5P N=6 DD $79k).
* FADE (T7, T9, EX_MIX_fade_passers.csv): 407 fade/inverse passers (180 inverse), 57 positive in all five tape periods, 13 both-sided pure-bar ones. Forcing a fade cell into the mix costs DD in 5 of 12 (floor, N) cells, saves in 6, ties in 1 (T7); the differences are small (-3.5k to +5.9k). The forced fade is usually a small cell (rng_20 structure-breakout INV, DD $7k, positive in 3 of 5 periods, or RDO5, which needs depth), not a strong edge. Reproducible on a live NT8 bar feed without depth: pure-bar fades only (T9): vsess_50 VWAP-reject (RDO22 and brackets; volume-session bars, bar convention pending EX-RM), dchg_10 stack-reject (delta-change bars + dlt filter), urenko_20 VWAP-bands reject, time_m_2 VWAP-break INV, cusum_80 profile false-break. RDO5 is NOT live-reproducible (depth, phase-fragile, EX_WALL).
* EXACT STAGE: tranche 1 (10 time / price-bar cells MX01-MX10) and tranche 2 (MX11-MX20) queued at class -3 (840 rows); partly finished (T10). First exact reads: time_m_10 (MX02) agrees with tape (exact +$64k vs tape +$54k on the same 21 months); pasl_40 (MX01, the most used cell) is weaker on exact (exact +$13k vs tape +$35k on the same 20 months, P0 -$7.0k). Re-pick on exact numbers is not final until the sets reach 42 months; no cell has been chosen for the fit or packs yet.


### T1. Reference rows (same windows; P0..P4 net, worst week, max DD)
| mix | P0 | P1 | P2 | P3 | P4 | worst period | worst week | ALL max DD | ALL net | cells outside RDO1..30 |
|---|---|---|---|---|---|---|---|---|---|---|
| current re-pick RDO4 x2, RDO5 x4, RDO6 x2, RDO18 x6, RDO25 x4 (TAPE basis, 1-lot scaled) | +397k | +320k | +210k | +180k | +262k | +180k | -63k | 99.6k | +1568k |  |
| LIVE trio BARE (exact engine, 6+6+6 lots) | +837k | +293k | +181k | +185k | +195k | +181k | -76k | 116.1k | +1918k |  |
| LIVE trio AS BUILT (exact engine, lots as built) | +455k | +166k | +131k | +79k | +77k | +77k | -37k | 51.1k | +1070k |  |

### T2. Best mix per N and income floor, TAPE basis, 18 lots, searched weights, IN-SAMPLE (rank: max DD, worst week, worst period, income). "whole" = all 1,968 both-sided balanced cells; "5P" = the 650 of them positive on their own in all five periods; pool = the 14 cells of EX_LINEUP2; fade cell forced.

#### income floor +$700k (tape, 18 lots)
| mix | P0 | P1 | P2 | P3 | P4 | worst period | worst week | ALL max DD | ALL net | cells outside RDO1..30 |
|---|---|---|---|---|---|---|---|---|---|---|
| whole N=3: tm30 bands_vwap_break e_t120_s60_T0_cd5 x3; renko_10 levels_gaps_break_native d_x25_T35_cd1 x7; rng_20 structure_breakout_brk INV d_x15_T20_cd1 [F] x8 | +197k | +156k | +203k | +38k | +93k | +38k | -31k | 35.9k | +758k | 3 of 3 |
| whole N=3 NO fade forced: dchg_10 levels_stack_reject c_t12_s60_cd1 [F] x4; cusum_28 levels_vwap_break d_x25_T35_cd1 x11; time_m_10 bands_vwap_walk_native e_t40_s60_T0_cd5 x3 | +120k | +135k | +147k | +205k | +79k | +79k | -23k | 39.0k | +715k | 3 of 3 |
| pool14 N=3: RDO6 x2; RDO9 x6; RDO17 x10 | +319k | +202k | +171k | +15k | +52k | +15k | -37k | 57.3k | +719k | 0 of 3 |
| whole N=4: cusum_28 trend_heikin_run_native c_t12_s150_cd1 x4; time_m_7 bands_bollinger_walk e_t120_s30_T0_cd5 x2; time_m_7 pullback_ema_depth_native e_t60_s60_T0_cd5 x3; rng_20 structure_breakout_brk INV d_x15_T60_cd1 [F] x9 | +176k | +147k | +167k | +114k | +60k | +60k | -25k | 32.9k | +789k | 4 of 4 |
| whole N=4 NO fade forced: RDO18 vol_2600 levels_vwap_break e_t40_s15_T0_cd5 x5; cdr_100 levels_vwap_break e_t60_s120_T0_cd5 x2; vol_350 momentum_mvote_v3of5 d_x25_T35_cd1 x4; rng_20 structure_breakout_brk INV d_x15_T60_cd1 [F] x7 | +123k | +170k | +152k | +99k | +141k | +99k | -18k | 30.3k | +793k | 3 of 4 |
| pool14 N=4: RDO6 x2; RDO9 x6; RDO17 x8; RDO25 x2 | +316k | +201k | +170k | +40k | +77k | +40k | -37k | 48.8k | +794k | 0 of 4 |
| whole N=5: pasl_40 levels_profile_nodes_break_native e_t20_s120_T0_cd5 x2; frenko_28 levels_vwap_break_native e_t20_s120_T60_cd5 x2; dchg_28 tape_exhaust_fade_native c_t12_s100_cd1 [F] x5; vol_350 momentum_mvote_v3of5 d_x25_T60_cd1 x5; rng_20 structure_breakout_brk INV d_x15_T20_cd1 [F] x4 | +147k | +187k | +183k | +96k | +60k | +60k | -22k | 28.4k | +710k | 5 of 5 |
| whole N=5 NO fade forced: RDO19 pasl_10 bands_envelope_break_sma c_t12_s40_cd1 x5; mrenko_14 levels_book_walls_loose_break c_t12_s60_cd1 x1; pasl_14 manual_cci_go c_t12_s60_cd1 x3; time_m_4 bands_vwap_break d_x25_T60_cd1 x4; cusum_80 levels_profile_nodes_false_break_native e_t60_s15_T60_cd5 [F] x5 | +143k | +198k | +111k | +85k | +65k | +65k | -18k | 27.0k | +717k | 4 of 5 |
| pool14 N=5: RDO4 x1; RDO9 x8; RDO17 x6; RDO21 x1; RDO30 x2 | +332k | +250k | +195k | +34k | +103k | +34k | -41k | 44.5k | +925k | 0 of 5 |
| whole N=6: tm30 bands_vwap_break e_t120_s60_T0_cd5 x2; pnf_7 levels_fib15_break_native c_t6_s150_cd1 x2; renko_28 momentum_rsi_mom e_t20_s60_T0_cd5 x1; renko_10 levels_gaps_break_native d_x25_T35_cd1 x4; vol_350 momentum_mvote_v3of5 d_x25_T35_cd1 x2; rng_20 structure_breakout_brk INV d_x15_T35_cd1 [F] x7 | +157k | +145k | +163k | +89k | +75k | +75k | -13k | 20.9k | +700k | 6 of 6 |
| whole N=6 NO fade forced: tm30 bands_vwap_break e_t120_s60_T0_cd5 x2; RDO13 cusum_28 levels_vwap_break_native d_x25_T60_cd1 x5; dchg_10 bands_vwap_walk c_t12_s150_cd1 x1; swing_pct_8 levels_vwap_break_native INV e_t40_s120_T60_cd5 [F] x1; vol_350 momentum_mvote_v3of5 d_x25_T35_cd1 x2; rng_20 structure_breakout_brk INV d_x15_T60_cd1 [F] x7 | +164k | +137k | +154k | +109k | +70k | +70k | -17k | 23.0k | +710k | 5 of 6 |
| pool14 N=6: RDO4 x1; RDO6 x1; RDO9 x6; RDO17 x8; RDO18 x1; RDO30 x1 | +325k | +235k | +184k | +31k | +99k | +31k | -36k | 43.6k | +878k | 0 of 6 |
| whole N=8: pasl_40 levels_profile_nodes_break_native e_t20_s120_T0_cd5 x2; wrenko_10 levels_vwap_bands_break_native e_t120_s60_T0_cd5 x1; cusum_28 trend_heikin_run_native c_t12_s150_cd1 x2; time_m_45 levels_fib15_break_native c_t12_s150_cd1 x1; renko_10 levels_gaps_break_native d_x25_T60_cd1 x2; vol_350 momentum_mvote_v3of5 d_x25_T35_cd1 x3; vsess_80 levels_vwap_retest_native INV c_t12_s150_cd1 [F] x1; rng_20 structure_breakout_brk INV d_x15_T35_cd1 [F] x6 | +162k | +159k | +140k | +81k | +108k | +81k | -9k | 16.9k | +707k | 8 of 8 |
| whole N=8 NO fade forced: pasl_40 levels_profile_nodes_break_native e_t20_s120_T0_cd5 x2; dchg_10 levels_stack_reject c_t8_s60_cd1 [F] x3; cusum_28 trend_heikin_run_native c_t12_s150_cd1 x3; urenko_20 levels_vwap_bands_reject e_t60_s60_T0_cd5 [F] x1; dlt_45 momentum_willr_break_native e_t120_s120_T60_cd5 x1; time_m_4 bands_vwap_break d_x25_T60_cd1 x3; tick_300 momentum_mvote_v3of5 e_t40_s30_T0_cd5 x1; rng_20 structure_breakout_brk INV d_x15_T20_cd1 [F] x4 | +137k | +158k | +148k | +152k | +74k | +74k | -10k | 19.3k | +776k | 8 of 8 |
| pool14 N=8: RDO4 x1; RDO6 x1; RDO9 x5; RDO12 x1; RDO17 x7; RDO18 x1; RDO25 x1; RDO30 x1 | +336k | +260k | +184k | +46k | +112k | +46k | -34k | 42.7k | +966k | 0 of 8 |

#### income floor +$1000k (tape, 18 lots)
| mix | P0 | P1 | P2 | P3 | P4 | worst period | worst week | ALL max DD | ALL net | cells outside RDO1..30 |
|---|---|---|---|---|---|---|---|---|---|---|
| whole N=3: RDO5 tm15 levels_book_walls_loose_break_native INV e_t120_s30_T0_cd5 [F] x4; pasl_40 levels_profile_nodes_break_native e_t20_s120_T0_cd5 x5; tib_6000 momentum_mvote_v5of5_native d_x20_T60_cd1 x9 | +253k | +252k | +121k | +172k | +112k | +112k | -36k | 44.5k | +1009k | 2 of 3 |
| whole N=3 NO fade forced: RDO5 tm15 levels_book_walls_loose_break_native INV e_t120_s30_T0_cd5 [F] x4; pasl_40 levels_profile_nodes_break_native e_t20_s120_T0_cd5 x5; tib_6000 momentum_mvote_v5of5_native d_x20_T60_cd1 x9 | +253k | +252k | +121k | +172k | +112k | +112k | -36k | 44.5k | +1009k | 2 of 3 |
| pool14 N=3: RDO4 x4; RDO17 x8; RDO18 x6 | +331k | +305k | +219k | +60k | +207k | +60k | -51k | 62.6k | +1196k | 0 of 3 |
| whole N=4: pasl_10 bands_envelope_break_sma c_t12_s40_cd1 x6; time_m_10 bands_vwap_walk_native e_t40_s60_T0_cd5 x5; vol_350 momentum_mvote_v3of5 d_x25_T35_cd1 x4; cusum_80 levels_profile_nodes_false_break_native e_t60_s15_T60_cd5 [F] x3 | +192k | +273k | +152k | +154k | +131k | +131k | -22k | 38.6k | +1001k | 4 of 4 |
| whole N=4 NO fade forced: pasl_40 levels_profile_nodes_break_native e_t20_s120_T0_cd5 x3; pnf_7 levels_fib15_break_native c_t12_s150_cd1 x4; RDO21 time_m_7 barnative_delta_run e_t120_s30_T0_cd5 x3; time_m_4 bands_vwap_break d_x25_T60_cd1 x8 | +261k | +259k | +162k | +186k | +59k | +59k | -23k | 34.6k | +1055k | 3 of 4 |
| pool14 N=4: RDO5 x4; RDO6 x2; RDO9 x5; RDO17 x7 | +380k | +239k | +183k | +73k | +87k | +73k | -39k | 56.1k | +1006k | 0 of 4 |
| whole N=5: RDO5 tm15 levels_book_walls_loose_break_native INV e_t120_s30_T0_cd5 [F] x4; dchg_10 levels_stack_reject c_t12_s60_cd1 [F] x4; time_m_3 momentum_er_trend_native c_t8_s40_cd1 x3; pasl_14 manual_cci_go c_t12_s100_cd1 x3; tick_500 levels_prior_day_break e_t40_s15_T0_cd5 x4 | +174k | +231k | +106k | +137k | +166k | +106k | -23k | 36.1k | +1020k | 4 of 5 |
| whole N=5 NO fade forced: lbrk_3_10 levels_round_break_native e_t40_s120_T0_cd5 x1; RDO21 time_m_7 barnative_delta_run e_t120_s30_T0_cd5 x4; renko_10 levels_gaps_break_native d_x25_T35_cd1 x3; pasl_14 manual_cci_go c_t12_s60_cd1 x6; cusum_80 levels_profile_nodes_false_break_native e_t60_s15_T60_cd5 [F] x4 | +235k | +266k | +191k | +124k | +106k | +106k | -29k | 36.3k | +1030k | 4 of 5 |
| pool14 N=5: RDO4 x1; RDO9 x7; RDO17 x6; RDO21 x2; RDO30 x2 | +350k | +269k | +209k | +39k | +107k | +39k | -33k | 47.6k | +1001k | 0 of 5 |
| whole N=6: RDO4 tm30 bands_vwap_break e_t120_s60_T0_cd5 x2; pasl_40 levels_profile_nodes_break_native e_t20_s120_T0_cd5 x2; swing_pct_8 levels_vwap_break_native INV e_t40_s120_T60_cd5 [F] x1; vol_350 momentum_mvote_v3of5 d_x25_T35_cd1 x5; pasl_14 manual_cci_go c_t12_s60_cd1 x6; vsess_80 levels_gaps_break INV e_t40_s120_T0_cd5 [F] x2 | +201k | +222k | +166k | +147k | +182k | +147k | -19k | 32.2k | +1012k | 5 of 6 |
| whole N=6 NO fade forced: tm30 bands_vwap_break e_t120_s60_T0_cd5 x2; renko_10 levels_gaps_break_native d_x25_T35_cd1 x4; time_m_4 bands_vwap_break c_t8_s40_cd1 x2; vol_350 momentum_mvote_v3of5 d_x25_T35_cd1 x4; pasl_14 manual_cci_go c_t12_s60_cd1 x4; vsess_80 levels_vwap_retest_native e_t20_s120_T0_cd5 x2 | +217k | +206k | +166k | +151k | +158k | +151k | -19k | 29.9k | +1005k | 6 of 6 |
| pool14 N=6: RDO4 x2; RDO6 x1; RDO9 x4; RDO17 x6; RDO18 x3; RDO25 x2 | +319k | +251k | +194k | +64k | +157k | +64k | -31k | 44.7k | +1026k | 0 of 6 |
| whole N=8: pasl_10 bands_envelope_break_sma c_t12_s40_cd1 x3; pasl_40 levels_profile_nodes_break_native e_t20_s120_T0_cd5 x3; wrenko_10 levels_vwap_bands_break_native e_t120_s60_T0_cd5 x1; time_m_10 bands_vwap_walk_native e_t40_s60_T0_cd5 x3; dib_240 levels_vwap_reject e_t40_s120_T0_cd5 [F] x1; renko_10 levels_gaps_break_native d_x25_T35_cd1 x4; vsess_80 levels_vwap_retest_native e_t20_s120_T0_cd5 x2; dchg_28 tape_exhaust_fade_native e_t40_s120_T60_cd5 [F] x1 | +224k | +299k | +186k | +160k | +122k | +122k | -20k | 25.7k | +1067k | 8 of 8 |
| whole N=8 NO fade forced: pasl_40 levels_profile_nodes_break_native e_t20_s120_T0_cd5 x2; wrenko_10 levels_vwap_bands_break_native e_t120_s60_T0_cd5 x2; dchg_10 xmarket_es_confirm c_t12_s40_cd1 x1; time_m_10 bands_vwap_walk_native e_t40_s60_T0_cd5 x3; rng_40 levels_fib15_break_native e_t120_s30_T0_cd5 x1; vol_350 momentum_rsi_mom_native INV e_t120_s30_T0_cd5 [F] x1; renko_20 levels_vwap_break_native e_t40_s120_T0_cd5 x1; vol_750 structure_breakout_brk INV d_x20_T10_cd1 [F] x7 | +207k | +244k | +120k | +240k | +111k | +111k | -18k | 26.7k | +1011k | 8 of 8 |
| pool14 N=8: RDO2 x1; RDO4 x1; RDO6 x1; RDO9 x5; RDO17 x6; RDO18 x2; RDO21 x1; RDO30 x1 | +360k | +278k | +203k | +50k | +119k | +50k | -29k | 43.3k | +1041k | 0 of 8 |

#### income floor +$1300k (tape, 18 lots)
| mix | P0 | P1 | P2 | P3 | P4 | worst period | worst week | ALL max DD | ALL net | cells outside RDO1..30 |
|---|---|---|---|---|---|---|---|---|---|---|
| whole N=3: tm30 bands_vwap_break e_t120_s60_T0_cd5 x3; dchg_10 levels_stack_reject c_t12_s60_cd1 [F] x8; RDO12 dlt_100 barnative_delta_run e_t120_s15_T0_cd5 x7 | +346k | +393k | +177k | +131k | +162k | +131k | -40k | 64.0k | +1329k | 2 of 3 |
| whole N=3 NO fade forced: tm30 bands_vwap_break e_t120_s60_T0_cd5 x4; RDO29 renko_40 levels_profile_nodes_break e_t120_s15_T0_cd5 x3; vol_350 momentum_mvote_v3of5 d_x25_T35_cd1 x11 | +354k | +259k | +190k | +137k | +241k | +137k | -43k | 55.8k | +1347k | 2 of 3 |
| pool14 N=3: RDO4 x5; RDO17 x5; RDO18 x8 | +340k | +338k | +236k | +82k | +263k | +82k | -51k | 68.1k | +1365k | 0 of 3 |
| whole N=4: tm30 bands_vwap_break e_t120_s60_T0_cd5 x5; RDO24 time_m_7 bands_bollinger_walk e_t120_s15_T0_cd5 x1; renko_10 levels_gaps_break_native d_x25_T35_cd1 x10; vsess_50 levels_vwap_reject e_t40_s30_T0_cd5 [F] x2 | +322k | +290k | +264k | +101k | +209k | +101k | -51k | 51.8k | +1308k | 3 of 4 |
| whole N=4 NO fade forced: tm30 bands_vwap_break e_t120_s60_T0_cd5 x3; pasl_40 levels_profile_nodes_break_native e_t20_s120_T0_cd5 x7; time_m_4 bands_vwap_break d_x25_T60_cd1 x5; cusum_40 levels_fib15_break_native d_x25_T35_cd1 x3 | +310k | +283k | +183k | +177k | +177k | +177k | -45k | 45.9k | +1307k | 4 of 4 |
| pool14 N=4: RDO4 x4; RDO17 x4; RDO18 x8; RDO25 x2 | +319k | +312k | +215k | +102k | +257k | +102k | -37k | 62.2k | +1314k | 0 of 4 |
| whole N=5: pasl_40 levels_profile_nodes_break_native e_t20_s120_T0_cd5 x3; RDO21 time_m_7 barnative_delta_run e_t120_s30_T0_cd5 x5; RDO22 vsess_50 levels_vwap_reject e_t60_s30_T0_cd5 [F] x4; pasl_14 manual_cci_go c_t12_s60_cd1 x2; vsess_80 levels_vwap_retest_native INV c_t12_s150_cd1 [F] x4 | +343k | +362k | +241k | +105k | +170k | +105k | -27k | 41.0k | +1300k | 3 of 5 |
| whole N=5 NO fade forced: tm30 bands_vwap_break e_t120_s60_T0_cd5 x3; wrenko_10 levels_vwap_bands_break_native e_t120_s60_T0_cd5 x1; vol_350 momentum_mvote_v3of5 d_x25_T35_cd1 x7; pasl_14 manual_cci_go c_t12_s60_cd1 x3; vsess_80 levels_vwap_retest_native e_t20_s120_T0_cd5 x4 | +282k | +266k | +194k | +188k | +221k | +188k | -32k | 41.5k | +1321k | 5 of 5 |
| pool14 N=5: RDO4 x2; RDO5 x3; RDO17 x5; RDO18 x5; RDO21 x3 | +389k | +331k | +233k | +106k | +183k | +106k | -35k | 60.1k | +1342k | 0 of 5 |
| whole N=6: pasl_10 bands_envelope_break_sma c_t12_s40_cd1 x3; pasl_40 levels_profile_nodes_break_native e_t20_s120_T0_cd5 x4; wrenko_10 levels_vwap_bands_break_native e_t120_s60_T0_cd5 x2; time_m_10 bands_vwap_walk_native e_t40_s60_T0_cd5 x5; frenko_28 levels_trendline_break e_t40_s30_T0_cd5 x2; vsess_80 levels_vwap_retest_native INV c_t12_s150_cd1 [F] x2 | +244k | +340k | +175k | +228k | +190k | +175k | -30k | 36.6k | +1339k | 6 of 6 |
| whole N=6 NO fade forced: tm30 bands_vwap_break e_t120_s60_T0_cd5 x2; cusum_28 trend_heikin_run_native c_t12_s150_cd1 x4; wrenko_10 levels_vwap_bands_break_native c_t12_s60_cd1 x2; RDO12 dlt_100 barnative_delta_run e_t120_s15_T0_cd5 x5; time_m_7 pullback_ema_depth_native e_t120_s60_T0_cd5 x2; vsess_80 levels_vwap_retest_native e_t20_s120_T0_cd5 x3 | +316k | +403k | +185k | +202k | +138k | +138k | -26k | 38.0k | +1348k | 5 of 6 |
| pool14 N=6: RDO2 x1; RDO4 x2; RDO5 x2; RDO17 x5; RDO18 x5; RDO21 x3 | +395k | +341k | +236k | +96k | +176k | +96k | -37k | 58.6k | +1337k | 0 of 6 |
| whole N=8: pasl_40 levels_profile_nodes_break_native e_t20_s120_T0_cd5 x2; dchg_10 levels_stack_reject c_t8_s60_cd1 [F] x3; time_m_10 bands_vwap_walk_native e_t40_s60_T0_cd5 x5; renko_28 momentum_rsi_mom e_t20_s120_T0_cd5 x1; RDO24 time_m_7 bands_bollinger_walk e_t120_s15_T0_cd5 x3; pasl_14 manual_cci_go c_t12_s100_cd1 x1; renko_20 levels_vwap_break_native e_t40_s60_T0_cd5 x2; rng_20 levels_prior_day_break_native e_t120_s30_T60_cd5 x1 | +229k | +287k | +209k | +221k | +158k | +158k | -26k | 32.7k | +1316k | 7 of 8 |
| whole N=8 NO fade forced: tm30 bands_vwap_break e_t120_s60_T0_cd5 x3; renko_28 momentum_rsi_mom e_t20_s120_T0_cd5 x2; frenko_28 levels_trendline_break e_t40_s30_T0_cd5 x2; swing_pct_8 levels_vwap_break_native INV e_t40_s120_T60_cd5 [F] x2; wrenko_10 trend_libstack_ema_stack e_t60_s60_T0_cd5 x1; vol_350 momentum_mvote_v3of5 d_x25_T35_cd1 x5; rng_40 levels_fib15_break_native e_t120_s30_T0_cd5 x1; pasl_14 manual_cci_go c_t12_s60_cd1 x2 | +248k | +296k | +193k | +143k | +244k | +143k | -33k | 33.0k | +1301k | 8 of 8 |
| pool14 N=8: RDO4 x2; RDO5 x2; RDO9 x3; RDO17 x4; RDO18 x3; RDO21 x2; RDO22 x1; RDO30 x1 | +388k | +321k | +234k | +91k | +193k | +91k | -32k | 53.4k | +1320k | 0 of 8 |

#### income floor +$1560k (tape, 18 lots)
| mix | P0 | P1 | P2 | P3 | P4 | worst period | worst week | ALL max DD | ALL net | cells outside RDO1..30 |
|---|---|---|---|---|---|---|---|---|---|---|
| whole N=3: RDO5 tm15 levels_book_walls_loose_break_native INV e_t120_s30_T0_cd5 [F] x7; RDO21 time_m_7 barnative_delta_run e_t120_s30_T0_cd5 x6; pasl_14 manual_cci_go c_t12_s60_cd1 x5 | +434k | +351k | +256k | +240k | +175k | +175k | -53k | 70.2k | +1671k | 1 of 3 |
| whole N=3 NO fade forced: tm30 bands_vwap_break e_t120_s60_T0_cd5 x5; vol_350 momentum_mvote_v3of5 d_x25_T35_cd1 x9; vsess_80 bands_atrchan_break_ema_native e_t120_s60_T0_cd5 x4 | +337k | +348k | +174k | +143k | +316k | +143k | -39k | 57.8k | +1623k | 3 of 3 |
| pool14 N=3: RDO5 x7; RDO18 x5; RDO21 x6 | +457k | +370k | +249k | +175k | +180k | +175k | -44k | 81.4k | +1579k | 0 of 3 |
| whole N=4: RDO5 tm15 levels_book_walls_loose_break_native INV e_t120_s30_T0_cd5 [F] x6; pasl_40 levels_profile_nodes_break_native e_t20_s120_T0_cd5 x4; RDO21 time_m_7 barnative_delta_run e_t120_s30_T0_cd5 x5; pasl_14 manual_cci_go c_t12_s100_cd1 x3 | +419k | +364k | +232k | +185k | +149k | +149k | -39k | 56.5k | +1565k | 2 of 4 |
| whole N=4 NO fade forced: tm30 bands_vwap_break e_t120_s60_T0_cd5 x4; pasl_40 levels_profile_nodes_break_native e_t20_s120_T0_cd5 x3; RDO15 vol_500 barnative_avwap_break e_t120_s30_T0_cd5 x4; vol_350 momentum_mvote_v3of5 d_x25_T35_cd1 x7 | +408k | +333k | +237k | +168k | +226k | +168k | -42k | 54.7k | +1579k | 3 of 4 |
| pool14 N=4: RDO5 x5; RDO18 x7; RDO21 x3; RDO30 x3 | +424k | +367k | +213k | +182k | +219k | +182k | -55k | 73.4k | +1597k | 0 of 4 |
| whole N=5: RDO5 tm15 levels_book_walls_loose_break_native INV e_t120_s30_T0_cd5 [F] x4; pasl_40 levels_profile_nodes_break_native e_t20_s120_T0_cd5 x3; RDO21 time_m_7 barnative_delta_run e_t120_s30_T0_cd5 x5; pasl_14 manual_cci_go c_t12_s60_cd1 x4; tick_300 momentum_mvote_v3of5 e_t40_s30_T0_cd5 x2 | +362k | +353k | +222k | +220k | +184k | +184k | -36k | 51.8k | +1575k | 3 of 5 |
| whole N=5 NO fade forced: RDO4 tm30 bands_vwap_break e_t120_s60_T0_cd5 x3; time_m_10 bands_vwap_walk_native e_t40_s60_T0_cd5 x5; vol_350 momentum_rsi_mom_native e_t120_s60_T60_cd5 x2; tib_15000 structure_libpattern_rangeexp INV e_t40_s15_T60_cd5 [F] x4; renko_20 levels_vwap_break_native e_t40_s60_T0_cd5 x4 | +298k | +383k | +267k | +212k | +258k | +212k | -55k | 55.3k | +1588k | 4 of 5 |
| pool14 N=5: RDO4 x2; RDO5 x3; RDO12 x3; RDO18 x6; RDO21 x4 | +431k | +422k | +249k | +129k | +211k | +129k | -46k | 66.5k | +1565k | 0 of 5 |
| whole N=6: tm30 bands_vwap_break e_t120_s60_T0_cd5 x4; pasl_40 levels_profile_nodes_break_native e_t20_s120_T0_cd5 x4; wrenko_10 levels_vwap_bands_break_native e_t120_s60_T0_cd5 x2; dchg_28 tape_exhaust_fade_native e_t60_s60_T0_cd5 [F] x2; tib_15000 structure_libpattern_rangeexp INV e_t40_s15_T60_cd5 [F] x2; vsess_80 levels_vwap_retest_native e_t20_s120_T0_cd5 x4 | +357k | +331k | +251k | +198k | +249k | +198k | -31k | 44.2k | +1588k | 6 of 6 |
| whole N=6 NO fade forced: tm30 bands_vwap_break e_t120_s60_T0_cd5 x4; pasl_40 levels_profile_nodes_break_native e_t20_s120_T0_cd5 x4; trend_20 barnative_delta_run c_t12_s150_cd1 x2; RDO22 vsess_50 levels_vwap_reject e_t60_s30_T0_cd5 [F] x3; vol_350 tape_speed_follow_native e_t60_s120_T0_cd5 x1; vsess_80 levels_vwap_retest_native e_t20_s120_T0_cd5 x4 | +365k | +331k | +236k | +177k | +266k | +177k | -31k | 42.6k | +1565k | 5 of 6 |
| pool14 N=6: RDO4 x3; RDO5 x3; RDO17 x2; RDO18 x6; RDO21 x3; RDO22 x1 | +413k | +370k | +261k | +128k | +253k | +128k | -41k | 66.7k | +1561k | 0 of 6 |
| whole N=8: tm30 bands_vwap_break e_t120_s60_T0_cd5 x4; cdr_100 levels_vwap_break e_t60_s120_T0_cd5 x1; swing_pct_8 levels_vwap_break_native INV e_t40_s120_T60_cd5 [F] x2; RDO12 dlt_100 barnative_delta_run e_t120_s15_T0_cd5 x2; RDO22 vsess_50 levels_vwap_reject e_t60_s30_T0_cd5 [F] x3; pasl_14 manual_cci_go c_t12_s100_cd1 x2; vsess_80 levels_vwap_retest_native e_t20_s120_T0_cd5 x2; tick_500 levels_prior_day_break e_t40_s15_T0_cd5 x2 | +323k | +365k | +242k | +201k | +230k | +201k | -36k | 36.6k | +1566k | 6 of 8 |
| whole N=8 NO fade forced: tm30 bands_vwap_break e_t120_s60_T0_cd5 x4; cdr_100 levels_vwap_break e_t60_s120_T0_cd5 x1; swing_pct_8 levels_vwap_break_native INV e_t40_s120_T60_cd5 [F] x2; RDO12 dlt_100 barnative_delta_run e_t120_s15_T0_cd5 x2; RDO22 vsess_50 levels_vwap_reject e_t60_s30_T0_cd5 [F] x3; pasl_14 manual_cci_go c_t12_s100_cd1 x2; vsess_80 levels_vwap_retest_native e_t20_s120_T0_cd5 x2; tick_500 levels_prior_day_break e_t40_s15_T0_cd5 x2 | +323k | +365k | +242k | +201k | +230k | +201k | -36k | 36.6k | +1566k | 6 of 8 |
| pool14 N=8: RDO4 x2; RDO5 x3; RDO12 x1; RDO17 x2; RDO18 x5; RDO21 x3; RDO22 x1; RDO30 x1 | +427k | +384k | +249k | +130k | +230k | +130k | -44k | 64.0k | +1565k | 0 of 8 |

### T3. DD of the best whole-list mix vs the 14-cell pool mix at the same N and income floor (fade forced both)
| floor | N | whole DD | 5P-list DD | pool DD | whole vs pool | 5P vs pool | whole income | pool income |
|---|---|---|---|---|---|---|---|---|
| 700k | 3 | 35.9k | 40.7k | 57.3k | -37% | -29% | +758k | +719k |
| 700k | 4 | 32.9k | 34.2k | 48.8k | -33% | -30% | +789k | +794k |
| 700k | 5 | 28.4k | 25.3k | 44.5k | -36% | -43% | +710k | +925k |
| 700k | 6 | 20.9k | 22.1k | 43.6k | -52% | -49% | +700k | +878k |
| 700k | 8 | 16.9k | 21.4k | 42.7k | -60% | -50% | +707k | +966k |
| 1000k | 3 | 44.5k | 49.8k | 62.6k | -29% | -20% | +1009k | +1196k |
| 1000k | 4 | 38.6k | 37.4k | 56.1k | -31% | -33% | +1001k | +1006k |
| 1000k | 5 | 36.1k | 31.5k | 47.6k | -24% | -34% | +1020k | +1001k |
| 1000k | 6 | 32.2k | 29.0k | 44.7k | -28% | -35% | +1012k | +1026k |
| 1000k | 8 | 25.7k | 23.9k | 43.3k | -41% | -45% | +1067k | +1041k |
| 1300k | 3 | 64.0k | 62.7k | 68.1k | -6% | -8% | +1329k | +1365k |
| 1300k | 4 | 51.8k | 46.0k | 62.2k | -17% | -26% | +1308k | +1314k |
| 1300k | 5 | 41.0k | 43.5k | 60.1k | -32% | -28% | +1300k | +1342k |
| 1300k | 6 | 36.6k | 37.9k | 58.6k | -38% | -35% | +1339k | +1337k |
| 1300k | 8 | 32.7k | 33.7k | 53.4k | -39% | -37% | +1316k | +1320k |
| 1560k | 3 | 70.2k | 61.9k | 81.4k | -14% | -24% | +1671k | +1579k |
| 1560k | 4 | 56.5k | 56.5k | 73.4k | -23% | -23% | +1565k | +1597k |
| 1560k | 5 | 51.8k | 53.5k | 66.5k | -22% | -19% | +1575k | +1565k |
| 1560k | 6 | 44.2k | 44.5k | 66.7k | -34% | -33% | +1588k | +1561k |
| 1560k | 8 | 36.6k | 42.2k | 64.0k | -43% | -34% | +1566k | +1565k |

### T4. Top-20 distinct whole-list mixes (income >= $990k tape, all five periods positive, fade forced; ranked max DD, worst week, worst period, income). These go to the exact stage.
| mix | P0 | P1 | P2 | P3 | P4 | worst period | worst week | ALL max DD | ALL net | cells outside RDO1..30 |
|---|---|---|---|---|---|---|---|---|---|---|
| #1 N=8: pasl_10 bands_envelope_break_sma c_t12_s40_cd1 x3; pasl_40 levels_profile_nodes_break_native e_t20_s120_T0_cd5 x3; wrenko_10 levels_vwap_bands_break_native e_t120_s60_T0_cd5 x1; time_m_10 bands_vwap_walk_native e_t40_s60_T0_cd5 x3; dib_240 levels_vwap_reject e_t40_s120_T0_cd5 [F] x1; renko_10 levels_gaps_break_native d_x25_T35_cd1 x4; vsess_80 levels_vwap_retest_native e_t20_s120_T0_cd5 x2; dchg_28 tape_exhaust_fade_native e_t40_s120_T60_cd5 [F] x1 | +224k | +299k | +186k | +160k | +122k | +122k | -20k | 25.7k | +1067k | 8 of 8 |
| #2 N=8: pasl_40 levels_profile_nodes_break_native e_t20_s120_T0_cd5 x2; wrenko_10 levels_vwap_bands_break_native e_t120_s60_T0_cd5 x2; dchg_10 xmarket_es_confirm c_t12_s40_cd1 x1; time_m_10 bands_vwap_walk_native e_t40_s60_T0_cd5 x3; rng_40 levels_fib15_break_native e_t120_s30_T0_cd5 x1; vol_350 momentum_rsi_mom_native INV e_t120_s30_T0_cd5 [F] x1; renko_20 levels_vwap_break_native e_t40_s120_T0_cd5 x1; vol_750 structure_breakout_brk INV d_x20_T10_cd1 [F] x7 | +207k | +244k | +120k | +240k | +111k | +111k | -18k | 26.7k | +1011k | 8 of 8 |
| #3 N=8: pasl_40 levels_profile_nodes_break_native e_t20_s120_T0_cd5 x4; RDO15 vol_500 barnative_avwap_break e_t120_s30_T0_cd5 x3; vol_350 momentum_mvote_v3of5 d_x25_T60_cd1 x3; pasl_14 manual_cci_go c_t12_s100_cd1 x1; vsess_80 levels_vwap_retest_native INV c_t12_s150_cd1 [F] x1; time_m_4 bands_vwap_break c_t12_s150_cd1 x3; vsess_80 levels_vwap_retest_native e_t20_s120_T0_cd5 x2; vol_350 tape_speed_follow_native e_t120_s60_T0_cd5 x1 | +211k | +246k | +182k | +132k | +97k | +97k | -22k | 27.0k | +1000k | 7 of 8 |
| #4 N=8: wrenko_10 levels_vwap_bands_break_native e_t120_s60_T0_cd5 x2; time_m_45 levels_fib15_break_native c_t12_s60_cd1 x1; swing_pct_8 levels_vwap_break_native INV e_t40_s120_T60_cd5 [F] x3; vol_350 momentum_mvote_v3of5 d_x25_T35_cd1 x4; dchg_28 tape_exhaust_fade_native e_t60_s60_T0_cd5 [F] x1; pasl_14 manual_cci_go c_t12_s150_cd1 x2; time_m_5 bands_vwap_break_native e_t60_s120_T0_cd5 x1; tick_500 levels_prior_day_break e_t40_s15_T0_cd5 x4 | +183k | +223k | +138k | +154k | +188k | +138k | -19k | 28.5k | +1009k | 8 of 8 |
| #5 N=8: pasl_40 levels_profile_nodes_break_native e_t20_s120_T0_cd5 x3; time_m_10 bands_vwap_walk_native e_t40_s60_T0_cd5 x3; tm120 momentum_er_trend_z e_t40_s15_T0_cd5 x2; swing_pct_8 levels_vwap_break_native INV e_t40_s120_T60_cd5 [F] x1; time_m_4 structure_libpattern_threebar c_t4_s40_cd1 x4; renko_20 levels_vwap_break_native e_t40_s60_T0_cd5 x2; pasl_14 manual_cci_go c_t12_s100_cd1 x2; mrenko_20 momentum_er_trend_z e_t60_s60_T0_cd5 x1 | +146k | +226k | +126k | +165k | +165k | +126k | -21k | 28.6k | +1020k | 8 of 8 |
| #6 N=8: pasl_40 levels_profile_nodes_break_native e_t20_s120_T0_cd5 x3; RDO22 vsess_50 levels_vwap_reject e_t60_s30_T0_cd5 [F] x4; time_m_4 bands_vwap_break d_x25_T60_cd1 x1; pasl_14 manual_cci_go c_t12_s100_cd1 x2; time_m_4 bands_vwap_break c_t12_s150_cd1 x1; vol_1700 bands_bollinger_break_native INV d_x25_T35_cd1 [F] x2; tick_300 trend_libstack_ema_stack e_t20_s60_T0_cd5 x3; rng_20 structure_breakout_brk INV d_x15_T35_cd1 [F] x2 | +206k | +217k | +161k | +121k | +146k | +121k | -21k | 30.1k | +1009k | 7 of 8 |
| #7 N=6: RDO4 tm30 bands_vwap_break e_t120_s60_T0_cd5 x2; pasl_40 levels_profile_nodes_break_native e_t20_s120_T0_cd5 x2; swing_pct_8 levels_vwap_break_native INV e_t40_s120_T60_cd5 [F] x1; vol_350 momentum_mvote_v3of5 d_x25_T35_cd1 x5; pasl_14 manual_cci_go c_t12_s60_cd1 x6; vsess_80 levels_gaps_break INV e_t40_s120_T0_cd5 [F] x2 | +201k | +222k | +166k | +147k | +182k | +147k | -19k | 32.2k | +1012k | 5 of 6 |
| #8 N=8: pasl_40 levels_profile_nodes_break_native e_t20_s120_T0_cd5 x2; dchg_10 levels_stack_reject c_t8_s60_cd1 [F] x3; time_m_10 bands_vwap_walk_native e_t40_s60_T0_cd5 x5; renko_28 momentum_rsi_mom e_t20_s120_T0_cd5 x1; RDO24 time_m_7 bands_bollinger_walk e_t120_s15_T0_cd5 x3; pasl_14 manual_cci_go c_t12_s100_cd1 x1; renko_20 levels_vwap_break_native e_t40_s60_T0_cd5 x2; rng_20 levels_prior_day_break_native e_t120_s30_T60_cd5 x1 | +229k | +287k | +209k | +221k | +158k | +158k | -26k | 32.7k | +1316k | 7 of 8 |
| #9 N=8: tm30 bands_vwap_break e_t120_s60_T0_cd5 x3; pasl_40 levels_profile_nodes_break_native e_t20_s120_T0_cd5 x3; cdr_100 levels_vwap_break e_t60_s120_T0_cd5 x1; time_m_7 barnative_delta_run e_t60_s30_T0_cd5 x2; tib_15000 structure_libpattern_rangeexp INV e_t40_s15_T60_cd5 [F] x2; pasl_14 manual_cci_go c_t12_s60_cd1 x3; time_m_7 bands_envelope_break_sma_native e_t120_s15_T60_cd5 x2; vsess_80 levels_vwap_retest_native e_t20_s120_T0_cd5 x2 | +268k | +276k | +216k | +171k | +206k | +171k | -28k | 32.8k | +1303k | 8 of 8 |
| #10 N=6: tm30 bands_vwap_break e_t120_s60_T0_cd5 x3; dchg_10 levels_stack_reject c_t12_s60_cd1 [F] x1; tib_6000 momentum_mvote_v5of5_native d_x20_T35_cd1 x4; dchg_28 tape_exhaust_fade_native c_t12_s100_cd1 [F] x3; vol_350 momentum_mvote_v3of5 d_x25_T35_cd1 x3; time_m_13 trend_libstack_ema_hold e_t40_s15_T0_cd5 x4 | +224k | +244k | +151k | +144k | +142k | +142k | -32k | 32.8k | +1042k | 6 of 6 |
| #11 N=6: tm15 levels_book_walls_loose_break INV e_t120_s30_T0_cd5 [F] x3; pnf_10 tape_exhaust_fade e_t20_s120_T0_cd5 [F] x2; dib_240 levels_vwap_reject e_t40_s120_T0_cd5 [F] x1; RDO21 time_m_7 barnative_delta_run e_t120_s30_T0_cd5 x2; pasl_14 manual_cci_go c_t12_s60_cd1 x4; rng_20 structure_breakout_brk INV d_x15_T60_cd1 [F] x6 | +204k | +201k | +227k | +141k | +88k | +88k | -20k | 33.0k | +1019k | 5 of 6 |
| #12 N=6: tm30 bands_vwap_break e_t120_s60_T0_cd5 x2; dchg_10 levels_stack_reject c_t8_s60_cd1 [F] x4; pnf_7 levels_fib15_break_native c_t6_s150_cd1 x2; rng_28 levels_vwap_break_native d_x25_T35_cd1 x4; swing_pct_8 levels_vwap_break_native INV e_t40_s120_T60_cd5 [F] x2; RDO22 vsess_50 levels_vwap_reject e_t60_s30_T0_cd5 [F] x4 | +251k | +206k | +190k | +179k | +110k | +110k | -28k | 33.4k | +1017k | 5 of 6 |
| #13 N=6: dchg_10 levels_stack_reject c_t8_s60_cd1 [F] x4; RDO24 time_m_7 bands_bollinger_walk e_t120_s15_T0_cd5 x3; vsess_80 levels_vwap_retest_native e_t60_s120_T0_cd5 x2; time_m_13 trend_libstack_ema_hold e_t60_s30_T0_cd5 x3; time_m_4 bands_vwap_break c_t8_s60_cd1 x3; pasl_14 manual_cci_go c_t12_s60_cd1 x3 | +178k | +201k | +155k | +212k | +82k | +82k | -18k | 35.6k | +1000k | 5 of 6 |
| #14 N=6: pasl_40 levels_profile_nodes_break_native e_t20_s120_T0_cd5 x7; wrenko_10 levels_vwap_bands_break_native c_t8_s60_cd1 x1; dchg_10 levels_stack_reject c_t12_s60_cd1 [F] x1; pnf_7 levels_fib15_break_native c_t12_s150_cd1 x2; cusum_28 trend_heikin_run_native e_t120_s60_T0_cd5 x1; time_m_4 bands_vwap_break d_x25_T60_cd1 x6 | +215k | +268k | +125k | +170k | +113k | +113k | -32k | 35.7k | +1026k | 6 of 6 |
| #15 N=5: RDO5 tm15 levels_book_walls_loose_break_native INV e_t120_s30_T0_cd5 [F] x4; dchg_10 levels_stack_reject c_t12_s60_cd1 [F] x4; time_m_3 momentum_er_trend_native c_t8_s40_cd1 x3; pasl_14 manual_cci_go c_t12_s100_cd1 x3; tick_500 levels_prior_day_break e_t40_s15_T0_cd5 x4 | +174k | +231k | +106k | +137k | +166k | +106k | -23k | 36.1k | +1020k | 4 of 5 |
| #16 N=6: pasl_10 bands_envelope_break_sma c_t12_s40_cd1 x3; pasl_40 levels_profile_nodes_break_native e_t20_s120_T0_cd5 x4; wrenko_10 levels_vwap_bands_break_native e_t120_s60_T0_cd5 x2; time_m_10 bands_vwap_walk_native e_t40_s60_T0_cd5 x5; frenko_28 levels_trendline_break e_t40_s30_T0_cd5 x2; vsess_80 levels_vwap_retest_native INV c_t12_s150_cd1 [F] x2 | +244k | +340k | +175k | +228k | +190k | +175k | -30k | 36.6k | +1339k | 6 of 6 |
| #17 N=8: tm30 bands_vwap_break e_t120_s60_T0_cd5 x4; cdr_100 levels_vwap_break e_t60_s120_T0_cd5 x1; swing_pct_8 levels_vwap_break_native INV e_t40_s120_T60_cd5 [F] x2; RDO12 dlt_100 barnative_delta_run e_t120_s15_T0_cd5 x2; RDO22 vsess_50 levels_vwap_reject e_t60_s30_T0_cd5 [F] x3; pasl_14 manual_cci_go c_t12_s100_cd1 x2; vsess_80 levels_vwap_retest_native e_t20_s120_T0_cd5 x2; tick_500 levels_prior_day_break e_t40_s15_T0_cd5 x2 | +323k | +365k | +242k | +201k | +230k | +201k | -36k | 36.6k | +1566k | 6 of 8 |
| #18 N=8: tm15 levels_book_walls_loose_break INV e_t120_s30_T0_cd5 [F] x4; pasl_40 levels_profile_nodes_break_native e_t20_s120_T0_cd5 x3; tm30 bands_vwap_break e_t120_s60_T0_cd5 x1; mrenko_14 levels_book_walls_loose_break_native e_t60_s60_T60_cd5 x1; cusum_28 trend_heikin_run_native c_t12_s150_cd1 x1; wrenko_10 levels_vwap_bands_break_native c_t12_s60_cd1 x2; RDO21 time_m_7 barnative_delta_run e_t120_s30_T0_cd5 x3; pasl_14 manual_cci_go c_t12_s100_cd1 x3 | +340k | +307k | +204k | +176k | +147k | +147k | -29k | 37.1k | +1354k | 7 of 8 |
| #19 N=5: tm30 bands_vwap_break e_t120_s60_T0_cd5 x2; dchg_10 levels_stack_reject c_t8_s60_cd1 [F] x6; urenko_20 levels_vwap_bands_reject e_t60_s60_T0_cd5 [F] x2; renko_20 levels_vwap_break_native e_t40_s60_T0_cd5 x3; rng_20 structure_breakout_brk INV d_x15_T60_cd1 [F] x5 | +159k | +168k | +197k | +130k | +161k | +130k | -33k | 37.3k | +1002k | 5 of 5 |
| #20 N=4: pasl_10 bands_envelope_break_sma c_t12_s40_cd1 x6; time_m_10 bands_vwap_walk_native e_t40_s60_T0_cd5 x5; vol_350 momentum_mvote_v3of5 d_x25_T35_cd1 x4; cusum_80 levels_profile_nodes_false_break_native e_t60_s15_T60_cd5 [F] x3 | +192k | +273k | +152k | +154k | +131k | +131k | -22k | 38.6k | +1001k | 4 of 4 |

Rank 31+ share (cells outside the old RDO1..30 incl. identical-stream twins): top-20 mixes 125 of 136 cells (92%); all 50 best mixes of T2 (N=3..8 x 5 floors x with/without fade): 230 of 260.
Distinct cells in the top-20 mixes: 83; clusters: 72; clusters that contain an RDO1..30 cell: 10.

### T5. Walk-forward (OUT OF SAMPLE): pick on data before the cut (four six-month blocks back all > 0 for the MIX; for "5P" also for every CELL), income floor 70% of the re-pick lineup income on the same pre-cut window, trade the next half-year. Cuts 2025-05-13 / 2025-11-13 / 2026-05-13; net / max DD / worst week in $k per half-year.
| picker | N | OOS net c1 / c2 / c3 | sum | OOS DD c1 / c2 / c3 | OOS worst week c1 / c2 / c3 | in-sample DD at pick | random-mix median OOS net | random median DD | share of 300 random mixes with worse OOS net/DD |
|---|---|---|---|---|---|---|---|---|---|
| whole list | 3 | 188 / 158 / 83 | 429 | 92 / 77 / 122 | -49 / -37 / -54 | 23 / 29 / 39 | 145 / 217 / 124 | 51 / 83 / 121 | 30% / 35% / 34% |
| whole list | 4 | 169 / 196 / 133 | 498 | 61 / 45 / 85 | -28 / -24 / -33 | 20 / 24 / 33 | 138 / 222 / 128 | 51 / 82 / 110 | 52% / 85% / 67% |
| whole list | 5 | 174 / 128 / 111 | 413 | 53 / 51 / 58 | -25 / -29 / -51 | 19 / 23 / 28 | 132 / 226 / 127 | 48 / 72 / 102 | 61% / 35% / 73% |
| whole list | 6 | 142 / 163 / 127 | 432 | 60 / 41 / 104 | -29 / -30 / -35 | 14 / 14 / 23 | 133 / 221 / 133 | 46 / 73 / 99 | 38% / 72% / 43% |
| whole list | 8 | 117 / 193 / 117 | 427 | 63 / 50 / 88 | -30 / -18 / -40 | 14 / 18 / 20 | 134 / 227 / 130 | 40 / 71 / 90 | 15% / 67% / 40% |
| 5P list | 3 | 130 / 198 / 99 | 428 | 84 / 42 / 117 | -34 / -19 / -54 | 27 / 30 / 38 | 192 / 288 / 174 | 67 / 118 / 132 | 15% / 95% / 31% |
| 5P list | 4 | 199 / 193 / 131 | 522 | 43 / 36 / 79 | -14 / -17 / -41 | 22 / 24 / 27 | 186 / 295 / 166 | 68 / 116 / 133 | 83% / 95% / 64% |
| 5P list | 5 | 141 / 140 / 185 | 466 | 29 / 42 / 84 | -18 / -22 / -47 | 19 / 22 / 27 | 186 / 279 / 174 | 65 / 111 / 124 | 86% / 75% / 77% |
| 5P list | 6 | 139 / 201 / 218 | 558 | 21 / 32 / 79 | -11 / -17 / -37 | 16 / 18 / 24 | 178 / 292 / 154 | 64 / 113 / 110 | 98% / 99% / 85% |
| 5P list | 8 | 135 / 182 / 150 | 467 | 26 / 30 / 68 | -10 / -17 / -29 | 14 / 17 / 18 | 182 / 285 / 164 | 66 / 110 / 109 | 89% / 99% / 75% |
| 14-cell pool | 3 | 163 / 313 / 331 | 807 | 76 / 51 / 57 | -38 / -28 / -51 | 75 / 68 / 63 | 229 / 356 / 449 | 63 / 103 / 87 | 16% / 94% / 73% |
| 14-cell pool | 4 | 229 / 297 / 337 | 863 | 53 / 64 / 54 | -29 / -39 / -28 | 67 / 60 / 64 | 237 / 392 / 472 | 62 / 101 / 77 | 61% / 74% / 58% |
| 14-cell pool | 5 | 171 / 290 / 305 | 766 | 52 / 65 / 34 | -23 / -35 / -29 | 65 / 55 / 52 | 246 / 384 / 469 | 56 / 99 / 72 | 29% / 71% / 97% |
| 14-cell pool | 6 | 240 / 281 / 335 | 856 | 63 / 63 / 48 | -24 / -37 / -39 | 58 / 52 / 52 | 245 / 386 / 489 | 53 / 101 / 73 | 31% / 73% / 60% |
| 14-cell pool | 8 | 252 / 327 / 339 | 918 | 51 / 68 / 42 | -22 / -44 / -24 | 54 / 47 / 48 | 253 / 399 / 479 | 49 / 101 / 65 | 42% / 81% / 73% |
| current re-pick lineup (fixed, tape) | - | 210 / 320 / 397 | 927 | 51 / 100 / 52 | -29 / -63 / -20 | - | - | - | - |
| live trio AS BUILT (exact) | - | 131 / 166 / 455 | 753 | 40 / 41 / 31 | -33 / -33 / -14 | - | - | - | - |
| live trio BARE (exact) | - | 181 / 293 / 837 | 1312 | 74 / 93 / 108 | -53 / -48 / -48 | - | - | - | - |

### T6. Controls (whole list, tape, 18 lots, in-sample)
| N | floor | searched best DD | best of 4,000 random mixes (5 periods > 0, income >= floor) | median DD of those random mixes | n of 4,000 meeting the floor | week-permutation null: searched DD (5 reps) | day-shift null: searched DD (5 reps) |
|---|---|---|---|---|---|---|---|
| 4 | 1000k | 38.6k | 81.8k | 165.4k | 404 | 33.9 - 40.6 k | 35.4 - 43.5 k |
| 4 | 1300k | 51.8k | 101.9k | 177.8k | 137 | 43.7 - 47.8 k | 47.0 - 57.6 k |
| 6 | 1000k | 32.2k | 68.4k | 147.0k | 373 | 27.9 - 32.6 k | 29.1 - 39.1 k |
| 6 | 1300k | 36.6k | 90.7k | 161.2k | 61 | 34.7 - 44.1 k | 38.1 - 44.0 k |
| 8 | 1000k | 25.7k | 64.6k | 134.2k | 288 | 24.2 - 28.4 k | 23.2 - 26.8 k |

### T7. FADE cell in the mix: DD with the fade cell forced vs left free (whole list; "free" mixes may or may not contain one)
| floor | N | DD forced | free | free mix has a fade cell | income forced / free |
|---|---|---|---|---|---|
| 1000k | 4 | 38.6k | 34.6k | no | +1001k / +1055k |
| 1000k | 5 | 36.1k | 36.3k | yes | +1020k / +1030k |
| 1000k | 6 | 32.2k | 29.9k | no | +1012k / +1005k |
| 1000k | 8 | 25.7k | 26.7k | yes | +1067k / +1011k |
| 1300k | 4 | 51.8k | 45.9k | no | +1308k / +1307k |
| 1300k | 5 | 41.0k | 41.5k | no | +1300k / +1321k |
| 1300k | 6 | 36.6k | 38.0k | no | +1339k / +1348k |
| 1300k | 8 | 32.7k | 33.0k | yes | +1316k / +1301k |
| 1560k | 4 | 56.5k | 54.7k | no | +1565k / +1579k |
| 1560k | 5 | 51.8k | 55.3k | yes | +1575k / +1588k |
| 1560k | 6 | 44.2k | 42.6k | yes | +1588k / +1565k |
| 1560k | 8 | 36.6k | 36.6k | yes | +1566k / +1566k |

### T8. Long-only / short-only pool (598 cells: top 250 long per server by P0 R/DD + all 98 short-only; 190 clusters), tape, searched weights, in-sample, fade forced
| mix | P0 | P1 | P2 | P3 | P4 | worst period | worst week | ALL max DD | ALL net | cells outside RDO1..30 |
|---|---|---|---|---|---|---|---|---|---|---|
| floor 1000k N=4: dib_240 barnative_run_cont_long_WITH c_t12_s60_cd1 x8; vol_750 momentum_stoch_zone_break_long_WITH e_t120_s15_T0_cd5 x4; vol_750 levels_vwap_bands_retest_native_long_WITH c_t12_s40_cd1 x3; dlt_70 bands_keltner_walk_long_INV e_t120_s30_T60_cd5 [F] x3 | +286k | +258k | +157k | +118k | +153k | +118k | -38k | 43.2k | +1024k | 4 of 4 |
| floor 1000k N=6: rng_10 tape_speed_follow_native_long_WITH c_t12_s60_cd1 x1; rng_20 pullback_ema_depth_long_WITH c_t8_s150_cd1 x2; vol_750 momentum_stoch_zone_break_long_WITH e_t120_s15_T0_cd5 x2; time_m_4 tape_delta_follow_native_long_INV d_x25_T35_cd1 [F] x4; vol_750 momentum_mvote_v3of5_native_long_WITH e_t120_s120_T60_cd5 x4; vol_750 levels_vwap_bands_retest_native_long_WITH c_t12_s40_cd1 x5 | +294k | +232k | +191k | +120k | +132k | +120k | -21k | 34.6k | +1033k | 6 of 6 |
| floor 1000k N=8: rng_14 structure_swing_bos_long_WITH c_t12_s150_cd1 x2; cusum_56 momentum_cci_zero_native_long_WITH d_x25_T10_cd1 x2; pasl_10 levels_vwap_retest_native_long_WITH d_x25_T60_cd1 x1; dib_240 barnative_run_cont_long_WITH c_t12_s60_cd1 x5; dchg_10 barnative_speed_burst_go_long_INV c_t12_s60_cd1 [F] x1; vol_750 momentum_stoch_zone_break_long_WITH e_t120_s15_T0_cd5 x3; time_m_1 bands_vwap_break_long_WITH c_t12_s60_cd1 x1; time_m_4 levels_fib15_break_long_INV c_t8_s40_cd1 [F] x3 | +295k | +250k | +196k | +80k | +117k | +80k | -18k | 26.4k | +1011k | 8 of 8 |
| floor 1300k N=4: tm15 structure_inside_outside_long_WITH e_t120_s15_T0_cd5 x7; dib_240 barnative_run_cont_long_WITH c_t12_s60_cd1 x6; tm600 trend_ma_hma_price_long_INV c_t12_s150_cd1 [F] x1; renko_10 pullback_ema_depth_native_long_WITH e_t120_s120_T60_cd5 x4 | +345k | +331k | +274k | +109k | +230k | +109k | -35k | 46.3k | +1346k | 4 of 4 |
| floor 1300k N=6: tm15 structure_inside_outside_long_WITH e_t120_s15_T0_cd5 x6; rng_14 structure_swing_bos_long_WITH c_t12_s150_cd1 x1; dib_240 barnative_run_cont_long_WITH c_t12_s60_cd1 x4; rng_20 pullback_ema_depth_long_WITH c_t8_s150_cd1 x2; renko_10 pullback_ema_depth_native_long_WITH e_t120_s120_T60_cd5 x4; time_m_4 levels_fib15_break_long_INV c_t8_s40_cd1 [F] x1 | +357k | +324k | +279k | +90k | +218k | +90k | -29k | 43.3k | +1335k | 6 of 6 |
| floor 1300k N=8: tm15 structure_inside_outside_long_WITH e_t120_s15_T0_cd5 x4; rng_14 structure_swing_bos_long_WITH c_t12_s100_cd1 x1; dchg_10 momentum_mvote_v4of5_native_long_WITH e_t120_s120_T60_cd5 x1; renko_28 momentum_cci_brk_long_WITH e_t60_s30_T0_cd5 x2; dib_240 barnative_run_cont_long_WITH c_t12_s60_cd1 x3; rng_20 pullback_ema_depth_long_WITH c_t8_s150_cd1 x3; renko_10 pullback_ema_depth_native_long_WITH e_t120_s120_T60_cd5 x3; time_m_4 tape_delta_follow_native_long_INV c_t12_s150_cd1 [F] x1 | +355k | +325k | +293k | +116k | +181k | +116k | -28k | 38.8k | +1321k | 8 of 8 |
| floor 1560k N=4: renko_28 momentum_cci_brk_long_WITH e_t60_s30_T0_cd5 x4; vol_750 momentum_stoch_zone_break_long_WITH e_t120_s15_T0_cd5 x10; time_m_4 tape_delta_follow_native_long_INV d_x25_T35_cd1 [F] x3; time_m_4 tape_delta_follow_native_long_INV d_x25_T35_cd1 [F] x1 | +428k | +383k | +305k | +188k | +193k | +188k | -61k | 79.1k | +1587k | 4 of 4 |
| floor 1560k N=6: renko_28 momentum_cci_brk_long_WITH e_t60_s30_T0_cd5 x3; dchg_10 barnative_speed_burst_go_long_INV c_t12_s60_cd1 [F] x1; time_m_4 tape_delta_follow_native_long_WITH e_t120_s30_T0_cd5 x7; cusum_40 barnative_run_cont_long_WITH e_t60_s120_T60_cd5 x1; rng_20 pullback_ema_depth_long_WITH c_t8_s150_cd1 x5; time_m_4 tape_delta_follow_native_long_INV c_t12_s150_cd1 [F] x1 | +408k | +389k | +281k | +110k | +245k | +110k | -55k | 67.9k | +1565k | 6 of 6 |
| floor 1560k N=8: rng_14 structure_swing_bos_long_WITH c_t12_s150_cd1 x2; renko_28 momentum_cci_brk_long_WITH e_t60_s30_T0_cd5 x2; vsess_600 xmarket_rates_against_ZN_long_WITH e_t120_s30_T0_cd5 x2; renko_10 pullback_ema_depth_native_long_WITH e_t120_s120_T60_cd5 x4; cusum_40 trend_libstack_ema_hold_long_WITH e_t20_s120_T0_cd5 x1; vol_750 momentum_stoch_zone_break_long_WITH e_t120_s15_T0_cd5 x5; time_m_4 tape_delta_follow_native_long_INV d_x25_T35_cd1 [F] x1; rng_20 pullback_ema_depth_long_WITH c_t8_s150_cd1 x1 | +442k | +366k | +346k | +115k | +238k | +115k | -45k | 56.1k | +1582k | 8 of 8 |

### T9. FADE / INVERSE passers (whole list = both-sided pool + long/short pool; full list of 407 in autopilot/EX_MIX_fade_passers.csv with P0..P4 tape nets)
| pool | kind | passers | positive in all 5 tape periods |
|---|---|---|---|
| both | DEPTH (needs book) | 6 | 4 |
| both | pure bar | 104 | 13 |
| both | tape-feature | 182 | 28 |
| ls | pure bar | 53 | 1 |
| ls | tape-feature | 62 | 11 |

Pure-bar both-sided fade / inverse passers positive in all five TAPE periods (reproducible on a live NT8 bar feed without depth; filters named dlt/vr need bid-ask volume = tick feed, not depth), by P0 R/DD. Bar family flag: time and price bars are convention-proof; vsess / dchg / vol / tick rows wait for the EX-RM bar convention.
| row | trigger | filters | bracket | inverse | RDO | P0 | P1 | P2 | P3 | P4 | ALL max DD |
|---|---|---|---|---|---|---|---|---|---|---|---|
| vsess_50 | levels_vwap_reject | bare | e_t60_s30_T0_cd5 | reject/fade | RDO22 | +27k | +20k | +19k | +8k | +27k | 13.0k |
| dchg_10 | levels_stack_reject | vwap+vr800_1+dlt+B_psar | c_t12_s60_cd1 | reject/fade | - | +5k | +9k | +4k | +8k | +7k | 10.4k |
| vsess_50 | levels_vwap_reject | bare | e_t120_s30_T0_cd5 | reject/fade | - | +21k | +18k | +11k | +10k | +24k | 14.7k |
| dchg_10 | levels_stack_reject | vwap+ema100+vr800_1+B_ma_ema | c_t12_s60_cd1 | reject/fade | - | +9k | +9k | +8k | +6k | +1k | 10.1k |
| dchg_10 | levels_stack_reject | vwap+vr800_1+B_ma_ema | c_t12_s60_cd1 | reject/fade | - | +9k | +6k | +5k | +7k | +1k | 15.4k |
| vsess_50 | levels_vwap_reject | bare | e_t40_s30_T0_cd5 | reject/fade | - | +10k | +21k | +13k | +7k | +15k | 14.6k |
| vsess_50 | levels_vwap_reject | bare | e_t120_s30_T60_cd5 | reject/fade | - | +8k | +15k | +16k | +1k | +7k | 21.6k |
| urenko_20 | levels_vwap_bands_reject | bare | e_t60_s60_T0_cd5 | reject/fade | - | +5k | +9k | +9k | +7k | +14k | 15.7k |
| time_m_2 | levels_vwap_break INV | ema100+B_ma_ema | c_t12_s60_cd1 | INV | - | +5k | +8k | +2k | +5k | +1k | 16.0k |
| vsess_50 | levels_vwap_reject | bare | e_t60_s120_T60_cd5 | reject/fade | - | +6k | +21k | +14k | +6k | +6k | 22.2k |
| vsess_50 | levels_vwap_reject | bare | e_t60_s120_T0_cd5 | reject/fade | - | +9k | +42k | +5k | +9k | +22k | 30.3k |
| vol_350 | momentum_rsi_mom_native INV | vr800_1.3 | e_t120_s30_T0_cd5 | INV | - | +15k | +11k | +2k | +6k | +0k | 47.7k |
| cusum_80 | levels_profile_nodes_false_break_native | bare | e_t60_s15_T60_cd5 | reject/fade | - | +5k | +14k | +2k | +0k | +2k | 8.3k |

### T10. Exact stage: exact-engine 1-lot sets TL3_HF_MX01..MX20 (book MF1, p484 fee, day = ET exit + 7 h, Nov 2025 zeroed) vs the tape series of the same cell on the SAME months (months = months finished at write time; only rows with 42 months are final)
```
            set          row                cell  months  trades    P0    P1    P2    P3    P4    ALL    DD  tapeALL(same months)  tapeDD
0   TL3_HF_MX01      pasl_40   e_t20_s120_T0_cd5      42    1090   0.9  10.5   3.9   5.4   9.6   37.3  12.8                  68.0     7.9
1   TL3_HF_MX02    time_m_10    e_t40_s60_T0_cd5      42    1206  17.3  25.5  17.8  27.5   8.3  109.2   7.8                  99.3    12.6
2   TL3_HF_MX03  swing_pct_8  e_t40_s120_T60_cd5      42    1372  -8.5   7.4   5.4   2.1   2.5   -2.4  18.4                  -6.5    28.8
3   TL3_HF_MX04      pasl_14       c_t12_s60_cd1      42    1515   7.2   6.9   6.1  13.8   9.0   54.2   6.3                  71.0     7.6
4   TL3_HF_MX05         tm30   e_t120_s60_T0_cd5      42    1202  37.4  36.6  19.6  15.3  22.1  161.1  11.8                 171.3    13.0
5   TL3_HF_MX06      pasl_10       c_t12_s40_cd1      42    1470  13.0  11.1   7.8  -5.2   5.5   34.9   8.2                  44.4     7.1
6   TL3_HF_MX07      pasl_14      c_t12_s100_cd1      42    1229   2.9  10.7   6.7   8.3   1.9   47.6   8.4                  64.9     9.8
7   TL3_HF_MX08     renko_20    e_t40_s60_T0_cd5      42    1662   3.3  21.1   8.1  11.7  22.9   81.0  20.2                 103.9    21.1
8   TL3_HF_MX09    wrenko_10   e_t120_s60_T0_cd5      42    1381  34.2  32.5  24.0  19.4  21.4  149.1  20.1                 155.2    27.3
9   TL3_HF_MX10    wrenko_10   e_t120_s60_T0_cd5      42    1335  24.4  25.8   7.5  28.8  17.2  121.9  18.7                 147.2    17.8
10  TL3_HF_MX11     time_m_4      c_t12_s150_cd1      42    1299  10.3  -7.7  15.4   0.4   8.7   38.4  12.9                  36.5    12.9
11  TL3_HF_MX12      pasl_14      c_t12_s100_cd1      42    1221   0.4  13.9   4.2   7.5   3.5   45.6   9.8                  59.9    12.3
12  TL3_HF_MX13     time_m_4       d_x25_T60_cd1      42    1219   7.3   9.2   4.2  11.9   1.1   39.2  10.0                  48.3     8.9
13  TL3_HF_MX14         tm15   e_t120_s30_T0_cd5      42    1280  13.1  19.0  10.0  10.5   7.4   68.1  10.0                  96.9     9.5
14  TL3_HF_MX15     renko_10       d_x25_T35_cd1      42    1438  15.9   7.1   3.6   0.1   6.3   22.7  13.0                  23.0    11.9
15  TL3_HF_MX16       rng_40   e_t120_s30_T0_cd5      42    1575  39.5  24.5  16.5  22.9  16.3  144.4  15.6                 154.3    17.5
16  TL3_HF_MX17     renko_20   e_t40_s120_T0_cd5      42    1460  -1.3  18.4   6.0  10.6  13.8   60.4  30.6                 100.9    35.1
17  TL3_HF_MX18    time_m_45       c_t12_s60_cd1      42    2071   6.1   7.8   8.1   6.1   4.7   36.2  10.6                  35.7    10.3
18  TL3_HF_MX19      pasl_14      c_t12_s150_cd1      42    1160  -0.5  12.8   4.2   8.6   3.5   41.3  10.3                  51.6    14.6
19  TL3_HF_MX20     time_m_5   e_t60_s120_T0_cd5      42    1313   7.8  35.2  13.9  -4.8  19.2   92.6  26.2                 104.2    22.5
20  TL3_HF_MX21        tm120    e_t40_s15_T0_cd5      42    1686   6.5   8.2   5.8  -4.3  13.1   45.5  13.2                  42.9    12.7
21  TL3_HF_MX22     time_m_4        c_t4_s40_cd1      42     930   1.1   3.9   0.6  -0.6  -0.8    5.1   5.4                   2.5     7.2
22  TL3_HF_MX23    mrenko_20    e_t60_s60_T0_cd5      42    1402   4.1  18.8  12.6  16.7  18.7  106.5  24.5                 101.2    27.1
23  TL3_HF_MX24      pasl_14      c_t12_s100_cd1      42    1194   1.9  14.1   9.0   6.8   1.7   49.7   7.9                  64.4    10.3
24  TL3_HF_MX25       rng_20       d_x15_T35_cd1      42     956   0.4   3.4   3.2  -1.3  -1.6    6.4   7.3                  15.3     7.0
25  TL3_HF_MX26     renko_28   e_t20_s120_T0_cd5      42    1550  -5.6   8.8  12.2   7.2  10.7   38.6  15.9                  41.8    20.9
26  TL3_HF_MX27       rng_20  e_t120_s30_T60_cd5      42    1894   0.2  -4.8   4.2  -6.8   5.4   -2.8  17.4                  43.5    12.2
27  TL3_HF_MX28     time_m_7    e_t60_s30_T0_cd5      42    1213  13.3  16.1  20.1  -4.4  13.3   64.1  13.4                  70.1    12.0
28  TL3_HF_MX29     time_m_7  e_t120_s15_T60_cd5      42    2008  10.5   4.3  -2.3  -0.8   5.3   12.4  13.3                  14.8    15.8
29  TL3_HF_MX30    time_m_13    e_t40_s15_T0_cd5      42    1224   3.0   9.7   1.3   1.7   4.4   24.5   6.6                  35.6     7.3
30  TL3_HF_MX31       pnf_10   e_t20_s120_T0_cd5      42    1121   8.2   7.4  29.6  -4.3   5.3   51.7  22.7                  40.2    24.1
31  TL3_HF_MX32       rng_20       d_x15_T60_cd1      42     961   0.4   3.2   3.5  -1.5  -1.5    7.4   7.6                  16.6     7.0
32  TL3_HF_MX33        pnf_7       c_t6_s150_cd1      42     934   4.6   3.0   2.8   4.9   1.1   17.8   6.0                  24.2     6.3
33  TL3_HF_MX34       rng_28       d_x25_T35_cd1      42    1228   5.8   7.1   2.2  10.9  -6.5   21.3   8.9                  28.0     8.6
34  TL3_HF_MX35    time_m_13    e_t60_s30_T0_cd5      42    1106   6.3  15.8  10.4  19.3   3.2   66.7   9.0                  60.6    11.0
35  TL3_HF_MX36     time_m_4        c_t8_s60_cd1      42    1497   0.4   5.0   7.4   3.5   3.8   27.9   7.3                  27.3     6.4
36  TL3_HF_MX37    wrenko_10        c_t8_s60_cd1      42    4233  24.0   8.2  12.4  -2.9   0.2   45.1  16.6                  34.0    13.9
37  TL3_HF_MX38        pnf_7      c_t12_s150_cd1      41    1060   1.3  13.3   7.3   4.9  -0.3   33.0  10.0                  39.0    10.8
38  TL3_HF_MX39     cusum_28   e_t120_s60_T0_cd5      41    1482  16.4  12.1  23.4  22.6  26.1  120.7  29.0                 112.0    25.4
39  TL3_HF_MX40     time_m_3        c_t8_s40_cd1      40    1916   5.4  10.7   3.2 -14.1   5.2   20.6  17.4                  23.3    17.4
40  TL3_HF_MX41      pasl_14      c_t12_s100_cd1      11     389  -0.8   8.3   0.0   1.5  -0.2    8.0   7.6                  13.8    12.9
41  TL3_HF_MX42    frenko_28    e_t40_s30_T0_cd5      14     808  -4.5  -1.5   6.0   5.6   0.0    8.7  14.3                   1.4    20.2
42  TL3_HF_MX43         tm30   e_t120_s60_T0_cd5      10     274   4.5   0.1  10.8   8.2  14.1   39.7  10.6                  42.1    12.2
43  TL3_HF_MX44    mrenko_14   e_t60_s60_T60_cd5       4     272   0.0   0.5   1.5  -2.3  -4.9   -5.2   8.8                  -3.0     8.3
44  TL3_HF_MX45     cusum_28      c_t12_s150_cd1       1      43   0.0   0.0  -1.1  -0.1   0.0   -1.3   4.5                   1.7     4.6
45  TL3_HF_MX46    wrenko_10       c_t12_s60_cd1       1      56   0.0   0.0   0.0   0.0   1.7    1.7   2.7                   4.2     2.7
46  TL3_HF_MX47         tm30   e_t120_s60_T0_cd5       0       0   0.0   0.0   0.0   0.0   0.0    0.0   0.0                   6.0     0.0
47  TL3_HF_MX48    urenko_20    e_t60_s60_T0_cd5       0       0   0.0   0.0   0.0   0.0   0.0    0.0   0.0                   1.1     0.0
48  TL3_HF_MX49       rng_20       d_x15_T60_cd1       0       0   0.0   0.0   0.0   0.0   0.0    0.0   0.0                   2.2     0.0
49  TL3_HF_MX50     cusum_80   e_t60_s15_T60_cd5       0       0   0.0   0.0   0.0   0.0   0.0    0.0   0.0                  -1.8     1.8

```
#### T11. Re-pick on EXACT 1-lot numbers (1-lot scaled x lots; A = EX_LINEUP2 14-cell pool; A2 = same without RDO9/12/17 (real-size breaks); B/B2 = plus every MX set finished with 42 months and positive in all five exact periods; searched weights, 18 lots, one per cluster, fade forced; IN-SAMPLE; the MX cells are NOT yet gate-tested)
exact MX sets finished (42 months): 37 of 50 ; positive in all five exact periods: 20 ['TL3_HF_MX01', 'TL3_HF_MX02', 'TL3_HF_MX04', 'TL3_HF_MX05', 'TL3_HF_MX07', 'TL3_HF_MX08', 'TL3_HF_MX09', 'TL3_HF_MX10', 'TL3_HF_MX12', 'TL3_HF_MX13', 'TL3_HF_MX14', 'TL3_HF_MX15', 'TL3_HF_MX16', 'TL3_HF_MX18', 'TL3_HF_MX23', 'TL3_HF_MX24', 'TL3_HF_MX30', 'TL3_HF_MX33', 'TL3_HF_MX35', 'TL3_HF_MX36']
| pool | N | floor | lots | P0..P4 | worst week | ALL max DD | ALL net |
|---|---|---|---|---|---|---|---|
| A 14 RDO | 4 | 700k | RDO9 x4; RDO12 x3; RDO17 x7; RDO25 x4 | +333k / +185k / +131k / +46k / +73k | -32k | 44.8k | +763k |
| B 14 RDO + MX | 4 | 700k | RDO22 x3; MX01 pasl_40 e_t20_s120_T0_cd5 x4; MX07 pasl_14 c_t12_s100_cd1 x3; MX33 pnf_7 c_t6_s150_cd1 x8 | +118k / +145k / +110k / +112k / +137k | -27k | 36.0k | +716k |
| A2 RDO ex 9,12,17 | 4 | 700k | RDO4 x5; RDO5 x1; RDO18 x7; RDO21 x5 | +400k / +411k / +256k / +116k / +293k | -46k | 64.8k | +1650k |
| B2 A2 + MX | 4 | 700k | RDO22 x3; MX01 pasl_40 e_t20_s120_T0_cd5 x4; MX07 pasl_14 c_t12_s100_cd1 x3; MX33 pnf_7 c_t6_s150_cd1 x8 | +118k / +145k / +110k / +112k / +137k | -27k | 36.0k | +716k |
| A 14 RDO | 6 | 700k | RDO9 x4; RDO12 x4; RDO17 x5; RDO21 x1; RDO25 x3; RDO30 x1 | +339k / +222k / +145k / +57k / +94k | -29k | 41.5k | +888k |
| B 14 RDO + MX | 6 | 700k | RDO12 x2; RDO18 x4; RDO22 x1; MX01 pasl_40 e_t20_s120_T0_cd5 x3; MX04 pasl_14 c_t12_s60_cd1 x2; MX33 pnf_7 c_t6_s150_cd1 x6 | +143k / +180k / +97k / +113k / +128k | -21k | 24.4k | +718k |
| A2 RDO ex 9,12,17 | 6 | 700k | RDO2 x2; RDO4 x4; RDO5 x1; RDO18 x6; RDO21 x4; RDO25 x1 | +432k / +395k / +236k / +111k / +262k | -43k | 57.6k | +1602k |
| B2 A2 + MX | 6 | 700k | RDO18 x3; RDO22 x2; MX01 pasl_40 e_t20_s120_T0_cd5 x3; MX07 pasl_14 c_t12_s100_cd1 x2; MX33 pnf_7 c_t6_s150_cd1 x5; MX36 time_m_4 c_t8_s60_cd1 x3 | +117k / +154k / +117k / +106k / +135k | -20k | 27.1k | +714k |
| A 14 RDO | 8 | 700k | RDO2 x1; RDO4 x1; RDO9 x4; RDO12 x3; RDO17 x5; RDO21 x1; RDO25 x2; RDO30 x1 | +380k / +253k / +160k / +53k / +114k | -28k | 40.4k | +1011k |
| B 14 RDO + MX | 8 | 700k | RDO4 x1; RDO12 x1; RDO17 x2; RDO18 x3; MX01 pasl_40 e_t20_s120_T0_cd5 x3; MX04 pasl_14 c_t12_s60_cd1 x3; MX13 time_m_4 d_x25_T60_cd1 x1; MX33 pnf_7 c_t6_s150_cd1 x4 | +176k / +193k / +107k / +117k / +125k | -18k | 23.4k | +805k |
| A2 RDO ex 9,12,17 | 8 | 700k | RDO2 x2; RDO4 x3; RDO5 x1; RDO18 x5; RDO21 x4; RDO22 x1; RDO25 x1; RDO30 x1 | +438k / +376k / +241k / +121k / +266k | -42k | 58.5k | +1613k |
| B2 A2 + MX | 8 | 700k | RDO4 x1; RDO22 x1; MX01 pasl_40 e_t20_s120_T0_cd5 x3; MX07 pasl_14 c_t12_s100_cd1 x2; MX13 time_m_4 d_x25_T60_cd1 x3; MX30 time_m_13 e_t40_s15_T0_cd5 x2; MX33 pnf_7 c_t6_s150_cd1 x5; MX36 time_m_4 c_t8_s60_cd1 x1 | +117k / +174k / +98k / +113k / +112k | -20k | 25.3k | +739k |
| A 14 RDO | 4 | 1100k | RDO4 x3; RDO9 x4; RDO17 x7; RDO21 x4 | +409k / +283k / +219k / +45k / +158k | -40k | 55.1k | +1162k |
| B 14 RDO + MX | 4 | 1100k | RDO18 x5; RDO22 x2; MX05 tm30 e_t120_s60_T0_cd5 x4; MX33 pnf_7 c_t6_s150_cd1 x7 | +291k / +265k / +168k / +148k / +201k | -26k | 42.4k | +1202k |
| A2 RDO ex 9,12,17 | 4 | 1100k | RDO4 x5; RDO5 x1; RDO18 x7; RDO21 x5 | +400k / +411k / +256k / +116k / +293k | -46k | 64.8k | +1650k |
| B2 A2 + MX | 4 | 1100k | RDO18 x5; RDO22 x2; MX05 tm30 e_t120_s60_T0_cd5 x4; MX33 pnf_7 c_t6_s150_cd1 x7 | +291k / +265k / +168k / +148k / +201k | -26k | 42.4k | +1202k |
| A 14 RDO | 6 | 1100k | RDO2 x1; RDO4 x3; RDO9 x6; RDO17 x5; RDO21 x2; RDO30 x1 | +426k / +274k / +199k / +48k / +160k | -26k | 44.8k | +1166k |
| B 14 RDO + MX | 6 | 1100k | RDO12 x4; RDO22 x2; MX01 pasl_40 e_t20_s120_T0_cd5 x3; MX05 tm30 e_t120_s60_T0_cd5 x3; MX16 rng_40 e_t120_s30_T0_cd5 x1; MX33 pnf_7 c_t6_s150_cd1 x5 | +272k / +307k / +157k / +133k / +188k | -24k | 33.9k | +1218k |
| A2 RDO ex 9,12,17 | 6 | 1100k | RDO2 x2; RDO4 x4; RDO5 x1; RDO18 x6; RDO21 x4; RDO25 x1 | +432k / +395k / +236k / +111k / +262k | -43k | 57.6k | +1602k |
| B2 A2 + MX | 6 | 1100k | RDO18 x4; RDO22 x2; MX01 pasl_40 e_t20_s120_T0_cd5 x2; MX05 tm30 e_t120_s60_T0_cd5 x3; MX07 pasl_14 c_t12_s100_cd1 x2; MX33 pnf_7 c_t6_s150_cd1 x5 | +240k / +252k / +157k / +143k / +190k | -22k | 33.3k | +1126k |
| A 14 RDO | 8 | 1100k | RDO4 x2; RDO9 x4; RDO12 x4; RDO17 x3; RDO18 x1; RDO21 x1; RDO25 x2; RDO30 x1 | +359k / +286k / +166k / +63k / +153k | -24k | 42.4k | +1109k |
| B 14 RDO + MX | 8 | 1100k | RDO12 x1; RDO22 x2; MX01 pasl_40 e_t20_s120_T0_cd5 x3; MX05 tm30 e_t120_s60_T0_cd5 x2; MX07 pasl_14 c_t12_s100_cd1 x2; MX13 time_m_4 d_x25_T60_cd1 x3; MX16 rng_40 e_t120_s30_T0_cd5 x1; MX33 pnf_7 c_t6_s150_cd1 x4 | +221k / +245k / +144k / +161k / +160k | -20k | 29.0k | +1101k |
| A2 RDO ex 9,12,17 | 8 | 1100k | RDO2 x2; RDO4 x3; RDO5 x1; RDO18 x5; RDO21 x4; RDO22 x1; RDO25 x1; RDO30 x1 | +438k / +376k / +241k / +121k / +266k | -42k | 58.5k | +1613k |
| B2 A2 + MX | 8 | 1100k | RDO18 x3; RDO22 x2; MX01 pasl_40 e_t20_s120_T0_cd5 x3; MX05 tm30 e_t120_s60_T0_cd5 x2; MX09 wrenko_10 e_t120_s60_T0_cd5 x1; MX18 time_m_45 c_t12_s60_cd1 x1; MX24 pasl_14 c_t12_s100_cd1 x2; MX33 pnf_7 c_t6_s150_cd1 x4 | +224k / +256k / +168k / +144k / +192k | -23k | 30.9k | +1125k |
| A 14 RDO | 4 | 1300k | RDO4 x5; RDO17 x5; RDO18 x5; RDO21 x3 | +412k / +366k / +232k / +78k / +241k | -35k | 59.7k | +1466k |
| B 14 RDO + MX | 4 | 1300k | RDO9 x8; RDO17 x2; RDO21 x3; MX05 tm30 e_t120_s60_T0_cd5 x5 | +433k / +307k / +224k / +103k / +177k | -33k | 45.3k | +1334k |
| A2 RDO ex 9,12,17 | 4 | 1300k | RDO4 x5; RDO5 x1; RDO18 x7; RDO21 x5 | +400k / +411k / +256k / +116k / +293k | -46k | 64.8k | +1650k |
| B2 A2 + MX | 4 | 1300k | RDO18 x6; RDO22 x1; MX05 tm30 e_t120_s60_T0_cd5 x5; MX33 pnf_7 c_t6_s150_cd1 x6 | +314k / +296k / +175k / +156k / +204k | -29k | 48.6k | +1300k |
| A 14 RDO | 6 | 1300k | RDO2 x2; RDO4 x3; RDO6 x1; RDO9 x4; RDO17 x5; RDO21 x3 | +462k / +314k / +217k / +62k / +167k | -32k | 47.3k | +1303k |
| B 14 RDO + MX | 6 | 1300k | RDO22 x4; MX01 pasl_40 e_t20_s120_T0_cd5 x3; MX05 tm30 e_t120_s60_T0_cd5 x3; MX07 pasl_14 c_t12_s100_cd1 x3; MX16 rng_40 e_t120_s30_T0_cd5 x1; MX33 pnf_7 c_t6_s150_cd1 x4 | +273k / +273k / +187k / +165k / +233k | -26k | 38.7k | +1329k |
| A2 RDO ex 9,12,17 | 6 | 1300k | RDO2 x2; RDO4 x4; RDO5 x1; RDO18 x6; RDO21 x4; RDO25 x1 | +432k / +395k / +236k / +111k / +262k | -43k | 57.6k | +1602k |
| B2 A2 + MX | 6 | 1300k | RDO22 x2; MX01 pasl_40 e_t20_s120_T0_cd5 x3; MX05 tm30 e_t120_s60_T0_cd5 x2; MX07 pasl_14 c_t12_s100_cd1 x4; MX16 rng_40 e_t120_s30_T0_cd5 x3; MX36 time_m_4 c_t8_s60_cd1 x4 | +255k / +272k / +191k / +180k / +201k | -23k | 37.4k | +1357k |
| A 14 RDO | 8 | 1300k | RDO2 x2; RDO4 x2; RDO6 x1; RDO9 x3; RDO12 x2; RDO17 x3; RDO21 x3; RDO25 x2 | +440k / +317k / +202k / +77k / +165k | -36k | 45.3k | +1300k |
| B 14 RDO + MX | 8 | 1300k | RDO17 x3; RDO18 x1; RDO21 x3; MX01 pasl_40 e_t20_s120_T0_cd5 x2; MX04 pasl_14 c_t12_s60_cd1 x2; MX05 tm30 e_t120_s60_T0_cd5 x3; MX15 renko_10 d_x25_T35_cd1 x3; MX16 rng_40 e_t120_s30_T0_cd5 x1 | +362k / +295k / +197k / +134k / +188k | -27k | 32.9k | +1305k |
| A2 RDO ex 9,12,17 | 8 | 1300k | RDO2 x2; RDO4 x3; RDO5 x1; RDO18 x5; RDO21 x4; RDO22 x1; RDO25 x1; RDO30 x1 | +438k / +376k / +241k / +121k / +266k | -42k | 58.5k | +1613k |
| B2 A2 + MX | 8 | 1300k | RDO22 x3; MX01 pasl_40 e_t20_s120_T0_cd5 x3; MX05 tm30 e_t120_s60_T0_cd5 x3; MX07 pasl_14 c_t12_s100_cd1 x2; MX16 rng_40 e_t120_s30_T0_cd5 x1; MX33 pnf_7 c_t6_s150_cd1 x2; MX35 time_m_13 e_t60_s30_T0_cd5 x1; MX36 time_m_4 c_t8_s60_cd1 x3 | +246k / +271k / +190k / +168k / +216k | -23k | 33.7k | +1302k |
| A 14 RDO | 4 | 1500k | RDO4 x5; RDO17 x4; RDO18 x5; RDO21 x4 | +417k / +379k / +243k / +84k / +254k | -35k | 61.0k | +1524k |
| B 14 RDO + MX | 4 | 1500k | RDO21 x5; RDO22 x1; MX05 tm30 e_t120_s60_T0_cd5 x5; MX15 renko_10 d_x25_T35_cd1 x7 | +444k / +357k / +239k / +117k / +248k | -39k | 50.1k | +1518k |
| A2 RDO ex 9,12,17 | 4 | 1500k | RDO4 x5; RDO5 x1; RDO18 x7; RDO21 x5 | +400k / +411k / +256k / +116k / +293k | -46k | 64.8k | +1650k |
| B2 A2 + MX | 4 | 1500k | RDO21 x5; RDO22 x1; MX05 tm30 e_t120_s60_T0_cd5 x5; MX15 renko_10 d_x25_T35_cd1 x7 | +444k / +357k / +239k / +117k / +248k | -39k | 50.1k | +1518k |
| A 14 RDO | 6 | 1500k | RDO4 x5; RDO9 x2; RDO15 x1; RDO17 x2; RDO18 x4; RDO21 x4 | +429k / +382k / +242k / +90k / +263k | -41k | 54.9k | +1550k |
| B 14 RDO + MX | 6 | 1500k | RDO22 x3; MX01 pasl_40 e_t20_s120_T0_cd5 x3; MX05 tm30 e_t120_s60_T0_cd5 x3; MX07 pasl_14 c_t12_s100_cd1 x3; MX16 rng_40 e_t120_s30_T0_cd5 x3; MX36 time_m_4 c_t8_s60_cd1 x3 | +312k / +309k / +214k / +193k / +245k | -28k | 42.6k | +1536k |
| A2 RDO ex 9,12,17 | 6 | 1500k | RDO2 x2; RDO4 x4; RDO5 x1; RDO18 x6; RDO21 x4; RDO25 x1 | +432k / +395k / +236k / +111k / +262k | -43k | 57.6k | +1602k |
| B2 A2 + MX | 6 | 1500k | RDO18 x2; RDO21 x4; RDO22 x2; MX05 tm30 e_t120_s60_T0_cd5 x4; MX15 renko_10 d_x25_T35_cd1 x3; MX24 pasl_14 c_t12_s100_cd1 x3 | +372k / +355k / +244k / +138k / +241k | -33k | 42.3k | +1516k |
| A 14 RDO | 8 | 1500k | RDO2 x1; RDO4 x4; RDO9 x3; RDO12 x1; RDO15 x1; RDO17 x2; RDO21 x4; RDO25 x2 | +458k / +360k / +232k / +80k / +229k | -38k | 52.1k | +1503k |
| B 14 RDO + MX | 8 | 1500k | RDO12 x3; RDO17 x2; MX01 pasl_40 e_t20_s120_T0_cd5 x3; MX02 time_m_10 e_t40_s60_T0_cd5 x2; MX05 tm30 e_t120_s60_T0_cd5 x2; MX07 pasl_14 c_t12_s100_cd1 x2; MX10 wrenko_10 e_t120_s60_T0_cd5 x1; MX16 rng_40 e_t120_s30_T0_cd5 x3 | +338k / +365k / +189k / +221k / +172k | -25k | 38.8k | +1522k |
| A2 RDO ex 9,12,17 | 8 | 1500k | RDO2 x2; RDO4 x3; RDO5 x1; RDO18 x5; RDO21 x4; RDO22 x1; RDO25 x1; RDO30 x1 | +438k / +376k / +241k / +121k / +266k | -42k | 58.5k | +1613k |
| B2 A2 + MX | 8 | 1500k | RDO21 x2; RDO22 x3; MX01 pasl_40 e_t20_s120_T0_cd5 x2; MX05 tm30 e_t120_s60_T0_cd5 x2; MX10 wrenko_10 e_t120_s60_T0_cd5 x1; MX16 rng_40 e_t120_s30_T0_cd5 x2; MX24 pasl_14 c_t12_s100_cd1 x3; MX36 time_m_4 c_t8_s60_cd1 x3 | +305k / +317k / +228k / +186k / +240k | -25k | 37.8k | +1506k |


## Caveats (plain)
* BASIS. Tables T1-T9 are the TAPE estimator (corrected-scale bars, hf_bulk2 pipeline, 1 lot, fee $4.84/lot in, session 0 = Asia, day = ET exit + 7 h, 42 months, Nov 2025 zeroed). Lots = 1-lot series x whole-contract lots (linear), which is what EX_LINEUP2 called "1-lot scaled"; real-size fills are not modelled (EX_LINEUP2 showed 0.15-0.95 real/1-lot ratios per cell). The tape stage reproduces the stored RDO tape series of 29 cells to the dollar (max abs daily diff 0.0): the tape pipeline here is the one the old table used. The live rows (BARE, AS BUILT) are EXACT-engine numbers (EX_BARE.md), not tape, so they are the only cross-basis rows.
* IN-SAMPLE. The list (pass-60 at >= 1 trade/session, both-sided balanced) was selected on P0..P2 (2025-05-13..2026-11-13) of the same series; every mix is picked on P0..P4 or the cut window, so T2-T4, T8 are in-sample and the DD there is a floor, not a forecast. The walk-forward (T5) removes the mix choice from the future but NOT the list-level selection (cells that failed later were never in the list), so its OOS numbers are still flattering for every picker, the 14-pool included; read it as picker-vs-picker and picker-vs-random-from-the-same-list.
* WHY THE DD DROPS. T6: the same search on week-permuted or day-shifted copies of the cells finds the same DD. The in-sample DD reduction is a diversification effect (many weakly correlated positive-drift cells; one per correlation cluster), not evidence of timing edge, and not evidence that the extra cells hold a live edge.
* WALK-FORWARD RESULT. The unfiltered whole list does NOT hold out of sample (T5): OOS DD 2-4 times the in-sample DD, OOS net below the re-pick lineup and below the 14-pool picks, and no better than random whole-list mixes. Only the per-cell-consistent list (5P: every cell positive in all periods, causal inside each cut) beats random mixes (85-99% in N=6/8) and has a lower OOS DD than the 14-pool picks in 2 of 3 half-years; its OOS net is lower because the floor is 70% of the re-pick income by construction, and in the latest half-year its DD ($68-84k) is above the re-pick lineup ($52k) and the live as-built trio ($31k).
* RANK 31+. "Outside RDO1..30" = identity of (row, base, variant, cell) or an identical daily stream; correlated look-alikes of RDO cells (same cluster) count as outside. 72 clusters in the top-20 mixes, 10 of them contain an RDO cell.
* CLUSTER RULE (mine; the earlier cluster code is not archived): greedy by P0 R/DD, a cell joins the first cluster whose best cell has weekly-P&L correlation >= 0.8 over the full 2023-04..2026-11 history (EX_REDO used P0..P2 weeks only). Exactly one cell per cluster in every mix. No separate "one per bar-row family" rule was applied (row families are mixed in the best mixes: time, range, renko, pasl, volume-clock).
* POOL SIZE. The order said '~267' balanced cells and a 15-cell pool: 267 is the balanced subset of the 22 null rows; the whole corrected population has 2,330 balanced pass-60 cells at >= 1/session (1,968 after identical-stream removal, all tape-run). EX_LINEUP2's pool is 14 cells (RDO2,4,5,6,9,12,15,16,17,18,21,22,25,30); the 15th in the order is RDO1 (negative in P3/P4). The pool-14 search here uses TAPE series (the same cells, same search), so the pool and whole-list numbers are like for like; EX_LINEUP2's own best (exact basis, equal-weight / 1/DD weights) is a different basis and is not mixed in.
* LONG/SHORT POOL (T8): top 250 long-only cells per server by P0 R/DD plus all 98 short-only passers (598 cells, not the full 6,000 long-only passers); balance rule does not apply; mixes of long-only cells are directional by construction.
* PURE BAR. "Pure bar" follows EX_WALL: trigger without book_/tape_/barnative_ prefix. dlt filters need bid/ask volume per tick (NT8 tick data, not depth). Of the 13 pure-bar both-sided fades positive in all five tape periods only RDO22 (vsess_50 VWAP reject) has an exact run (EX_WALL); vsess/dchg/vol rows wait for the EX-RM bar convention. The fades the mixes use most are RDO5 (needs depth, phase-fragile per EX_WALL), a small rng_20 breakout-INV cell (pure bar, positive only 3 of 5 periods, DD $7k), and dchg_10 stack-reject / cusum_80 profile false-break.
* EXACT STAGE IN PROGRESS. 840 exact rows (MX01-MX20) at class -3 run at the fleet rate; T10 shows what had finished at write time. No re-pick on exact numbers is claimed until the sets reach 42 months.
* NOT DONE: real-size twins (no finalist yet); fit / packs for new cells (no cell is chosen yet: the pick waits for the exact numbers); volume-clock cells (not queued, convention pending); full 2,330 balanced list incl. duplicates is represented by 1,968 stream-unique cells.
* Code: code/ex_mix/ (cand.py, run_tape.sh, redo_bulk_ch.py, agg_daily.py, prep.py, mixlib2.py, run_search.py, analyze_wf.py, ctrl.py, gen_md.py, build_mx.py, exact_read.py). Data: data_ex_mix/*.pkl (small), autopilot/EX_MIX_cells.csv, autopilot/EX_MIX_fade_passers.csv. Server scratch: ex_mix/ under the redo root on C and D.
