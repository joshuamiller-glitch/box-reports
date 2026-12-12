# MANAGER OVERLAP TABLE v1 (W-OPS, 17:02Z 12 Dec; code autopilot/MANAGER_OVERLAP_PIPELINE_wops_overlap_v2.py): tags STABLE / RECENT / WANDERING per setting per book across the weeks of EX-LON's and EX-NYPM's per-week settings csvs. STABLE = same value (modal) or inside the fixed band around the median in >= 60% of the weeks; RECENT = not stable but the last 6 weeks agree (>= 5 of 6); WANDERING = neither (kept, not dropped). ADAPTIVE (setting moves with a regime variable): NOT COMPUTED here (no regime csv yet). Bands fixed in advance (share/probability 0.10, seconds max(15 s,25%), counts max(1,25%), other 25%, min 0.05).
*** READ THIS BEFORE USING 'STABLE': EX-LON's 'chosen_setting_leave_this_week_out' rows are picked by leave-one-week-out over the OTHER 31 weeks: two neighbouring weeks pick from 30 of the same 31 weeks, so the choice is MECHANICALLY stable (100% same on most cells). STABLE here says the choice does not depend on one week, NOT that the setting's effect is stable. The weekly EFFECT is the 'gain_over_live' rows of EX-NYPM (below): those WANDER on every book.

## 1. EX-LON Asia / London: first partial and proof of life (chosen leave-this-week-out, 32 weeks; value = [level x T, [legs], flag] for first_partial and [seconds, fraction of stop] for proof_of_life)
| session | book | decision | setting | weeks | tag | evidence | recent |
|---|---|---|---|---|---|---|---|
| Asia | AS-FADE | first_partial | chosen_setting_leave_this_week_out | 32 | STABLE | mode [0.75, [1, 2], false] in 100% of weeks | last 6: 100% same |
| Asia | AS-FADE | proof_of_life | chosen_setting_leave_this_week_out | 32 | STABLE | mode [60, 0.25] in 100% of weeks | last 6: 100% same |
| Asia | AS-PNF | first_partial | chosen_setting_leave_this_week_out | 32 | STABLE | mode [1.5, [1, 2], false] in 94% of weeks | last 6: 100% same |
| Asia | AS-PNF | proof_of_life | chosen_setting_leave_this_week_out | 32 | STABLE | mode [60, 0.5] in 91% of weeks | last 6: 83% same |
| Asia | AS-RSI | first_partial | chosen_setting_leave_this_week_out | 32 | STABLE | mode [0.75, [1, 2], false] in 100% of weeks | last 6: 100% same |
| Asia | AS-RSI | proof_of_life | chosen_setting_leave_this_week_out | 32 | STABLE | mode [60, 0.25] in 100% of weeks | last 6: 100% same |
| Asia | KO-FADE | first_partial | chosen_setting_leave_this_week_out | 32 | STABLE | mode [0.75, [1, 2], false] in 100% of weeks | last 6: 100% same |
| Asia | KO-FADE | proof_of_life | chosen_setting_leave_this_week_out | 32 | STABLE | mode [300, 0.5] in 97% of weeks | last 6: 83% same |
| Asia | KO-FIB | first_partial | chosen_setting_leave_this_week_out | 32 | STABLE | mode [0.75, [1, 2], false] in 100% of weeks | last 6: 100% same |
| Asia | KO-FIB | proof_of_life | chosen_setting_leave_this_week_out | 32 | STABLE | mode [60, 0.25] in 100% of weeks | last 6: 100% same |
| Asia | KO-RVWB | first_partial | chosen_setting_leave_this_week_out | 32 | STABLE | mode [0.75, [1, 2], false] in 100% of weeks | last 6: 100% same |
| Asia | KO-RVWB | proof_of_life | chosen_setting_leave_this_week_out | 32 | STABLE | mode [120, 0.25] in 84% of weeks | last 6: 50% same |
| Asia | KO-V3B16 | first_partial | chosen_setting_leave_this_week_out | 32 | STABLE | mode [0.75, [1, 2], false] in 100% of weeks | last 6: 100% same |
| Asia | KO-V3B16 | proof_of_life | chosen_setting_leave_this_week_out | 32 | STABLE | mode [300, 0.5] in 91% of weeks | last 6: 100% same |
| London | LO-BOND | first_partial | chosen_setting_leave_this_week_out | 32 | STABLE | mode [0.75, [1, 2], false] in 100% of weeks | last 6: 100% same |
| London | LO-BOND | proof_of_life | chosen_setting_leave_this_week_out | 32 | STABLE | mode [300, 0.5] in 97% of weeks | last 6: 100% same |
| London | LO-CRUDE | first_partial | chosen_setting_leave_this_week_out | 32 | STABLE | mode [0.75, [1, 2], false] in 100% of weeks | last 6: 100% same |
| London | LO-CRUDE | proof_of_life | chosen_setting_leave_this_week_out | 32 | STABLE | mode [300, 0.25] in 94% of weeks | last 6: 83% same |
| London | kolnb09 | first_partial | chosen_setting_leave_this_week_out | 32 | STABLE | mode [0.5, [1, 2], true] in 69% of weeks | last 6: 100% same |
| London | kolnb09 | proof_of_life | chosen_setting_leave_this_week_out | 32 | STABLE | mode [120, 0.25] in 81% of weeks | last 6: 83% same |

## 2. EX-LON 12 recent weeks: path settings and learned-model thresholds per book (FEW WEEKS = fewer than 6 weeks of that cell)
| session | book | decision | setting | weeks | tag | evidence | recent |
|---|---|---|---|---|---|---|---|
| Asia | ALL | book_now | lightgbm_threshold_q_top_share_in_profit_seconds | 12 | STABLE | median 0.0035, band +-0.1, in band 100% of weeks, range 0.0005 to 0.1 | last 6 median 0.002 (100% in own band) |
| Asia | ALL | book_now | lightgbm_threshold_value | 12 | STABLE | median 0.919, band +-0.23, in band 92% of weeks, range 0.144 to 1 | last 6 median 0.919 (100% in own band) |
| Asia | ALL | book_now | logistic_threshold_q_top_share_in_profit_seconds | 12 | STABLE | median 0.0035, band +-0.1, in band 100% of weeks, range 0.0005 to 0.1 | last 6 median 0.01 (100% in own band) |
| Asia | ALL | book_now | logistic_threshold_value | 12 | STABLE | median 0.99, band +-0.248, in band 100% of weeks, range 0.865 to 0.998 | last 6 median 0.977 (100% in own band) |
| Asia | AS-FADE | base_full_stop_rate | share | 12 | STABLE | median 0.164, band +-0.1, in band 67% of weeks, range 0.053 to 0.324 | last 6 median 0.212 (67% in own band) |
| Asia | AS-FADE | first_profit | p_full_stop_if_reached_0.50R | 12 | STABLE | median 0, band +-0.1, in band 100% of weeks, range 0 to 0 | last 6 median 0 (100% in own band) |
| Asia | AS-FADE | first_profit | p_full_stop_if_reached_0.75R | 12 | STABLE | median 0, band +-0.1, in band 100% of weeks, range 0 to 0 | last 6 median 0 (100% in own band) |
| Asia | AS-FADE | first_profit | x1_stops(smallest level with p<=base/3) | 12 | STABLE | median 0.5, band +-0.125, in band 100% of weeks, range 0.5 to 0.5 | last 6 median 0.5 (100% in own band) |
| Asia | AS-FADE | n_trades | n | 12 | WANDERING | median 24, band +-6, in band 33% of weeks, range 15 to 44 | last 6 median 35 (67% in own band) |
| Asia | AS-FADE | proof_of_life | flagged_full_stop_share | 2 | FEW WEEKS (2) |  |  |
| Asia | AS-FADE | proof_of_life | flagged_n_at_60s | 12 | STABLE | median 0, band +-1, in band 83% of weeks, range 0 to 3 | last 6 median 1 (83% in own band) |
| Asia | AS-FADE | runner | pullback_after_+0.5R_q50/q75/q90_stops | 12 | WANDERING | mode 0.29/0.67/0.86 in 8% of weeks | last 6: 17% same |
| Asia | AS-PNF | base_full_stop_rate | share | 9 | STABLE | median 0.1, band +-0.1, in band 89% of weeks, range 0 to 0.316 | last 6 median 0.134 (67% in own band) |
| Asia | AS-PNF | first_profit | p_full_stop_if_reached_0.50R | 7 | STABLE | median 0, band +-0.1, in band 100% of weeks, range 0 to 0 | last 6 median 0 (100% in own band) |
| Asia | AS-PNF | first_profit | p_full_stop_if_reached_0.75R | 5 | FEW WEEKS (5) |  |  |
| Asia | AS-PNF | first_profit | p_full_stop_if_reached_1.00R | 3 | FEW WEEKS (3) |  |  |
| Asia | AS-PNF | first_profit | x1_stops(smallest level with p<=base/3) | 9 | STABLE | mode 0.5 in 67% of weeks | last 6: 83% same |
| Asia | AS-PNF | n_trades | n | 9 | STABLE | median 11, band +-2.75, in band 67% of weeks, range 8 to 19 | last 6 median 11.5 (50% in own band) |
| Asia | AS-PNF | proof_of_life | flagged_n_at_60s | 9 | STABLE | median 0, band +-1, in band 100% of weeks, range 0 to 1 | last 6 median 0 (100% in own band) |
| Asia | AS-PNF | runner | pullback_after_+0.5R_q50/q75/q90_stops | 9 | WANDERING | mode 0.87/0.92/0.94 in 11% of weeks | last 6: 17% same |
| Asia | KO-FIB | base_full_stop_rate | share | 11 | WANDERING | median 0.4, band +-0.1, in band 45% of weeks, range 0.222 to 0.75 | last 6 median 0.465 (50% in own band) |
| Asia | KO-FIB | first_profit | p_full_stop_if_reached_0.50R | 10 | WANDERING | median 0.286, band +-0.1, in band 50% of weeks, range 0.143 to 0.667 | last 6 median 0.286 (50% in own band) |
| Asia | KO-FIB | first_profit | p_full_stop_if_reached_0.75R | 10 | STABLE | median 0.211, band +-0.1, in band 70% of weeks, range 0.125 to 0.6 | last 6 median 0.254 (67% in own band) |
| Asia | KO-FIB | first_profit | p_full_stop_if_reached_1.00R | 7 | WANDERING | median 0.125, band +-0.1, in band 57% of weeks, range 0 to 0.2 | last 6 median 0.134 (67% in own band) |
| Asia | KO-FIB | first_profit | p_full_stop_if_reached_1.50R | 6 | STABLE | median 0, band +-0.1, in band 100% of weeks, range 0 to 0 | last 6 median 0 (100% in own band) |
| Asia | KO-FIB | first_profit | p_full_stop_if_reached_2.00R | 3 | FEW WEEKS (3) |  |  |
| Asia | KO-FIB | first_profit | x1_stops(smallest level with p<=base/3) | 11 | WANDERING | mode none in 45% of weeks | last 6: 50% same |
| Asia | KO-FIB | n_trades | n | 11 | STABLE | median 13, band +-3.25, in band 82% of weeks, range 9 to 22 | last 6 median 14.5 (83% in own band) |
| Asia | KO-FIB | proof_of_life | flagged_full_stop_share | 1 | FEW WEEKS (1) |  |  |
| Asia | KO-FIB | proof_of_life | flagged_n_at_60s | 11 | STABLE | median 1, band +-1, in band 100% of weeks, range 0 to 2 | last 6 median 1 (100% in own band) |
| Asia | KO-FIB | runner | pullback_after_+0.5R_q50/q75/q90_stops | 11 | WANDERING | mode 1.38/1.60/1.61 in 9% of weeks | last 6: 17% same |
| Asia | KO-RVWB | base_full_stop_rate | share | 11 | STABLE | median 0.118, band +-0.1, in band 73% of weeks, range 0 to 0.278 | last 6 median 0.143 (67% in own band) |
| Asia | KO-RVWB | first_profit | p_full_stop_if_reached_0.50R | 10 | STABLE | median 0, band +-0.1, in band 100% of weeks, range 0 to 0 | last 6 median 0 (100% in own band) |
| Asia | KO-RVWB | first_profit | p_full_stop_if_reached_0.75R | 9 | STABLE | median 0, band +-0.1, in band 100% of weeks, range 0 to 0 | last 6 median 0 (100% in own band) |
| Asia | KO-RVWB | first_profit | x1_stops(smallest level with p<=base/3) | 11 | STABLE | mode 0.5 in 82% of weeks | last 6: 100% same |
| Asia | KO-RVWB | n_trades | n | 11 | RECENT | median 17, band +-4.25, in band 55% of weeks, range 10 to 23 | last 6 median 18 (83% in own band) |
| Asia | KO-RVWB | proof_of_life | flagged_n_at_60s | 11 | STABLE | median 0, band +-1, in band 100% of weeks, range 0 to 1 | last 6 median 0 (100% in own band) |
| Asia | KO-RVWB | runner | pullback_after_+0.5R_q50/q75/q90_stops | 11 | WANDERING | mode 0.30/0.32/0.33 in 9% of weeks | last 6: 17% same |
| London | ALL | book_now | lightgbm_threshold_q_top_share_in_profit_seconds | 12 | STABLE | median 0.0035, band +-0.1, in band 100% of weeks, range 0.0005 to 0.1 | last 6 median 0.002 (100% in own band) |
| London | ALL | book_now | lightgbm_threshold_value | 12 | STABLE | median 0.919, band +-0.23, in band 92% of weeks, range 0.144 to 1 | last 6 median 0.919 (100% in own band) |
| London | ALL | book_now | logistic_threshold_q_top_share_in_profit_seconds | 12 | STABLE | median 0.0035, band +-0.1, in band 100% of weeks, range 0.0005 to 0.1 | last 6 median 0.01 (100% in own band) |
| London | ALL | book_now | logistic_threshold_value | 12 | STABLE | median 0.99, band +-0.248, in band 100% of weeks, range 0.865 to 0.998 | last 6 median 0.977 (100% in own band) |
| London | LO-BOND | base_full_stop_rate | share | 10 | STABLE | median 0, band +-0.1, in band 90% of weeks, range 0 to 0.4 | last 6 median 0 (83% in own band) |
| London | LO-BOND | first_profit | x1_stops(smallest level with p<=base/3) | 10 | STABLE | mode none in 100% of weeks | last 6: 100% same |
| London | LO-BOND | n_trades | n | 10 | WANDERING | median 15.5, band +-3.88, in band 50% of weeks, range 5 to 23 | last 6 median 12 (33% in own band) |
| London | LO-BOND | proof_of_life | flagged_n_at_60s | 10 | STABLE | median 0, band +-1, in band 100% of weeks, range 0 to 0 | last 6 median 0 (100% in own band) |
| London | LO-CRUDE | base_full_stop_rate | share | 9 | STABLE | median 0, band +-0.1, in band 78% of weeks, range 0 to 0.333 | last 6 median 0 (83% in own band) |
| London | LO-CRUDE | first_profit | x1_stops(smallest level with p<=base/3) | 9 | STABLE | mode none in 100% of weeks | last 6: 100% same |
| London | LO-CRUDE | n_trades | n | 9 | STABLE | median 8, band +-2, in band 67% of weeks, range 5 to 11 | last 6 median 7 (83% in own band) |
| London | LO-CRUDE | proof_of_life | flagged_n_at_60s | 7 | STABLE | median 0, band +-1, in band 100% of weeks, range 0 to 0 | last 6 median 0 (100% in own band) |
| London | kolnb09 | base_full_stop_rate | share | 6 | WANDERING | median 0.113, band +-0.1, in band 33% of weeks, range 0 to 0.333 | last 6 median 0.113 (33% in own band) |
| London | kolnb09 | first_profit | p_full_stop_if_reached_0.50R | 1 | FEW WEEKS (1) |  |  |
| London | kolnb09 | first_profit | x1_stops(smallest level with p<=base/3) | 6 | STABLE | mode none in 83% of weeks | last 6: 83% same |
| London | kolnb09 | n_trades | n | 6 | STABLE | median 7.5, band +-1.88, in band 67% of weeks, range 5 to 10 | last 6 median 7.5 (67% in own band) |
| London | kolnb09 | proof_of_life | flagged_n_at_60s | 6 | STABLE | median 0, band +-1, in band 100% of weeks, range 0 to 0 | last 6 median 0 (100% in own band) |
| London | kolnb09 | runner | pullback_after_+0.5R_q50/q75/q90_stops | 6 | WANDERING | mode 0.09/0.10/0.12 in 17% of weeks | last 6: 17% same |

## 3. EX-NYPM NY: BOOK (x first profit of target) / CUT (open against R) / gain over live (the effect), 32 weeks
| session | book | decision | setting | weeks | tag | evidence | recent |
|---|---|---|---|---|---|---|---|
| NY AM | NY-FIB | BOOK | x_first_profit_of_target | 32 | WANDERING | median 0.5, band +-0.125, in band 25% of weeks, range 0.33 to 1 | last 6 median 0.415 (67% in own band) |
| NY AM | NY-FIB | BOTH | gain_over_live_usd | 32 | WANDERING | median 1.21e+03, band +-301, in band 9% of weeks, range 108 to 1.84e+04 | last 6 median 6.4e+03 (0% in own band) |
| NY AM | NY-FIB | CUT | c_open_against_R | 32 | WANDERING | mode none in 53% of weeks | last 6: 33% same |
| NY AM | NY-NODE | BOOK | x_first_profit_of_target | 32 | WANDERING | median 0.67, band +-0.168, in band 16% of weeks, range 0.33 to 1 | last 6 median 0.67 (33% in own band) |
| NY AM | NY-NODE | BOTH | gain_over_live_usd | 32 | WANDERING | median 8.79e+03, band +-2.2e+03, in band 25% of weeks, range 1.6e+03 to 3.8e+04 | last 6 median 1.49e+04 (50% in own band) |
| NY AM | NY-NODE | CUT | c_open_against_R | 32 | WANDERING | mode none in 47% of weeks | last 6: 33% same |
| NY PM | NP-DELTA | BOOK | x_first_profit_of_target | 32 | RECENT | median 1, band +-0.25, in band 53% of weeks, range 0.33 to 1 | last 6 median 0.835 (83% in own band) |
| NY PM | NP-DELTA | BOTH | gain_over_live_usd | 32 | WANDERING | median 9.82e+03, band +-2.46e+03, in band 28% of weeks, range 2.15e+03 to 2.38e+04 | last 6 median 9.82e+03 (67% in own band) |
| NY PM | NP-DELTA | CUT | c_open_against_R | 32 | WANDERING | mode none in 53% of weeks | last 6: 67% same |
