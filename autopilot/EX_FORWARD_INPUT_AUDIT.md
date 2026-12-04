| book | sess | trigger/filter inputs and their last date | last fwd event | stored events | fwd events | expected 13 d | ratio | rebuilt |
|---|---|---|---|---|---|---|---|---|
| NPA04 | NP | bars tm180 (confluence_user, triggers_b) | 2026-11-27 | 1252 | 13 | 16.3 | 0.80 | no (inputs reach 12-02) |
| MX16 | AS | bars rng_40 + feat_d lines (fib15) to 12-02 | 2026-12-02 | 1537 | 60 | 33.7 | 1.78 | no (inputs reach 12-02) |
| MX02 | AS | bars (time_m_10), vwap/ema/vr800 from bars; stats scale rootF | 2026-12-02 | 1256 | 33 | 22.1 | 1.49 | no (inputs reach 12-02) |
| N0122 (V3A02) | AS | bars time_m_2 + feat_d lines (vwap) to 12-02 | 2026-12-02 | 503 | 13 | 9.3 | 1.40 | no (inputs reach 12-02) |
| V3A21 | AS | bars time_m_15 only | 2026-12-02 | 824 | 17 | 13.4 | 1.27 | no (inputs reach 12-02) |
| LNH07 | LO | bars time_m_7 + feat_d lines (fib5) to 12-02 | 2026-12-02 | 1155 | 24 | 19.3 | 1.25 | no (inputs reach 12-02) |
| V3B16 | AS | bars vsess_30 (exact-split) only | 2026-12-02 | 600 | 9 | 8.2 | 1.10 | no (inputs reach 12-02) |
| V3C18 | AS | bars time_m_4 only | 2026-12-01 | 956 | 19 | 15.7 | 1.21 | no (inputs reach 12-02) |
| NMA04 | NY | bars tm30 + feat_d lines (prior_day) to 12-02 | 2026-12-01 | 1540 | 22 | 26.6 | 0.83 | no (inputs reach 12-02) |
| LNA03 | LO | bars tm10 (triggers_b profile VA from bars) ; approximate (816/893 stored) | 2026-12-02 | 893 | 8 | 12.4 | 0.65 | no (inputs reach 12-02) |
| NMD03 | NY | bars renko_40 + feat_d lines (prior_day) to 12-02 | 2026-11-27 | 524 | 3 | 7.6 | 0.39 | no (inputs reach 12-02) |
| NMC01 | NY | bars pasl_10 only | 2026-12-02 | 676 | 10 | 9.7 | 1.04 | no (inputs reach 12-02) |
| NMA06 | NY | bars time_m_13 only | 2026-12-02 | 649 | 7 | 9.0 | 0.78 | no (inputs reach 12-02) |
| LNB07 | LO | bars cusum_28 only (filters vr800/dlt/ema) | 2026-12-02 | 1317 | 12 | 22.9 | 0.52 | no (inputs reach 12-02) |
| LNB09 | LO | bars cusum_28 only | 2026-12-02 | 1018 | 8 | 17.3 | 0.46 | no (inputs reach 12-02) |
| LNC08 | LO | bars cusum_20 + feat_d lines (fib60) to 12-02 | 2026-12-02 | 562 | 5 | 8.0 | 0.62 | no (inputs reach 12-02) |
| NPA02 | NP | bars time_m_10 (avwap0930 from bars) | 2026-12-01 | 1322 | 11 | 17.8 | 0.62 | no (inputs reach 12-02) |
| NPA10 | NP | bars pasl_56 (triggers_b absorb/exhaust from bars) | 2026-12-02 | 614 | 5 | 6.9 | 0.73 | no (inputs reach 12-02) |
| NY-FIB | NY | feat_d lines / jnr atr (ev4) to 12-02; old-stats convention | 2026-12-02 | 25009 | 268 | 368.2 | 0.73 | no (inputs reach 12-02) |
| LNB04 | LO | bars dlt_150 + feat_d lines (fib5) + corrected stats table | 2026-12-02 | 696 | 17 | 8.4 | 2.01 | no (inputs reach 12-02) |
| V2_pnf_7_1 | nan | bars pnf_7 only | 2026-11-30 | 234 | 7 | 4.7 | 1.48 | no (inputs reach 12-02) |
| LNG03 (add, not in v102c) | LO | feat_c/time_m_2 tape-run table (ended 11-13) | 2026-12-02 | 830 | 0 -> 15 | ~9 | 1.7 | YES rebuilt feat_c 11-16..12-02 (bit-identical on 4,320 overlap rows) |
| V3C19 / V3B09 (adds) | AS | feat_c/vsess_120 tape_speed (ended 11-13) | 12-02 | 769 / 699 | 9 / 7 | | | rebuilt feat_c vsess_120 on xT bars: forward events UNCHANGED (identical ts) |
