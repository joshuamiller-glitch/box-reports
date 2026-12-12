# MANAGER OVERLAP TABLE v2 (W-OPS, 17:15Z box clock; supersedes v1): same tags and bands as v1 (STABLE >=60% of weeks in band / modal; RECENT last 6 of 6 agree >=5; WANDERING; ADAPTIVE not computed) on EX-LON's EXLON_WEEKS_SETTINGS_LONG_v2.csv + FIXED csv (never-reach-0.5T share, engine and realistic-perfect dollars, runner share returning to entry, chain gain of tighten / take-now per week and book) and EX-NYPM's weekly settings (incl. stage 3-6: BE0 sign, range filter threshold, HC60 flag rate). Caveats as v1: leave-one-week-out choices are mechanically stable; dollar rows (gain, engine, perfect) are EFFECTS, not settings: their WANDERING tag says the effect moves week to week.

## EX-LON
| session | book | decision | setting | weeks | tag | evidence | recent |
|---|---|---|---|---|---|---|---|
| Asia | ALL | book_now | lightgbm_threshold_q_top_share_in_profit_seconds | 12 | STABLE | median 0.0035, band +-0.1, in band 100% of weeks, range 0.0005 to 0.1 | last 6 median 0.002 (100% in own band) |
| Asia | ALL | book_now | lightgbm_threshold_value | 12 | STABLE | median 0.919, band +-0.23, in band 92% of weeks, range 0.144 to 1 | last 6 median 0.919 (100% in own band) |
| Asia | ALL | book_now | logistic_threshold_q_top_share_in_profit_seconds | 12 | STABLE | median 0.0035, band +-0.1, in band 100% of weeks, range 0.0005 to 0.1 | last 6 median 0.01 (100% in own band) |
| Asia | ALL | book_now | logistic_threshold_value | 12 | STABLE | median 0.99, band +-0.248, in band 100% of weeks, range 0.865 to 0.998 | last 6 median 0.977 (100% in own band) |
| Asia | AS-FADE | base_full_stop_rate | share | 12 | STABLE | median 0.164, band +-0.1, in band 67% of weeks, range 0.053 to 0.324 | last 6 median 0.212 (67% in own band) |
| Asia | AS-FADE | first_partial | chosen_setting_leave_this_week_out | 64 | STABLE | mode [0.75, [1, 2], false] in 100% of weeks | last 6: 100% same |
| Asia | AS-FADE | first_profit | p_full_stop_if_reached_0.50R | 12 | STABLE | median 0, band +-0.1, in band 100% of weeks, range 0 to 0 | last 6 median 0 (100% in own band) |
| Asia | AS-FADE | first_profit | p_full_stop_if_reached_0.75R | 12 | STABLE | median 0, band +-0.1, in band 100% of weeks, range 0 to 0 | last 6 median 0 (100% in own band) |
| Asia | AS-FADE | first_profit | x1_stops(smallest level with p<=base/3) | 12 | STABLE | median 0.5, band +-0.125, in band 100% of weeks, range 0.5 to 0.5 | last 6 median 0.5 (100% in own band) |
| Asia | AS-FADE | n_trades | n | 12 | WANDERING | median 24, band +-6, in band 33% of weeks, range 15 to 44 | last 6 median 35 (67% in own band) |
| Asia | AS-FADE | perfect | engine_usd | 32 | WANDERING | median -245, band +-61.2, in band 6% of weeks, range -1.46e+04 to 1.3e+04 | last 6 median -2.56e+03 (0% in own band) |
| Asia | AS-FADE | perfect | gap_realistic_usd | 32 | WANDERING | median 1.67e+04, band +-4.17e+03, in band 28% of weeks, range -2.56e+03 to 5.06e+04 | last 6 median 3.52e+04 (33% in own band) |
| Asia | AS-FADE | perfect | realistic_perfect_usd | 32 | WANDERING | median 1.62e+04, band +-4.05e+03, in band 25% of weeks, range 1.22e+03 to 3.81e+04 | last 6 median 3.35e+04 (50% in own band) |
| Asia | AS-FADE | pre_half | n_trades | 32 | WANDERING | median 16, band +-4, in band 41% of weeks, range 6 to 44 | last 6 median 35 (67% in own band) |
| Asia | AS-FADE | pre_half | share_never_reach_0.5T | 32 | WANDERING | median 0.469, band +-0.1, in band 50% of weeks, range 0.227 to 0.786 | last 6 median 0.46 (67% in own band) |
| Asia | AS-FADE | proof_of_life | chosen_setting_leave_this_week_out | 64 | STABLE | mode [60, 0.25] in 100% of weeks | last 6: 100% same |
| Asia | AS-FADE | proof_of_life | flagged_full_stop_share | 2 | FEW WEEKS (2) |  |  |
| Asia | AS-FADE | proof_of_life | flagged_n_at_60s | 12 | STABLE | median 0, band +-1, in band 83% of weeks, range 0 to 3 | last 6 median 1 (83% in own band) |
| Asia | AS-FADE | runner | n_runner_legs | 32 | WANDERING | median 9, band +-2.25, in band 28% of weeks, range 2 to 23 | last 6 median 19.5 (33% in own band) |
| Asia | AS-FADE | runner | pullback_after_+0.5R_q50/q75/q90_stops | 12 | WANDERING | mode 0.29/0.67/0.86 in 8% of weeks | last 6: 17% same |
| Asia | AS-FADE | runner | share_returned_to_entry_after_half | 32 | WANDERING | median 0.207, band +-0.1, in band 47% of weeks, range 0 to 0.6 | last 6 median 0.245 (50% in own band) |
| Asia | AS-FADE | runner | take_rest_now_gain_chain_usd | 32 | WANDERING | median -570, band +-142, in band 9% of weeks, range -5.63e+03 to 9.42e+03 | last 6 median 812 (0% in own band) |
| Asia | AS-FADE | runner | tighten_to_entry_gain_chain_usd | 32 | WANDERING | median 645, band +-161, in band 12% of weeks, range -5.27e+03 to 3.12e+03 | last 6 median 1.42e+03 (0% in own band) |
| Asia | AS-PNF | base_full_stop_rate | share | 9 | STABLE | median 0.1, band +-0.1, in band 89% of weeks, range 0 to 0.316 | last 6 median 0.134 (67% in own band) |
| Asia | AS-PNF | first_partial | chosen_setting_leave_this_week_out | 64 | STABLE | mode [1.5, [1, 2], false] in 94% of weeks | last 6: 100% same |
| Asia | AS-PNF | first_profit | p_full_stop_if_reached_0.50R | 7 | STABLE | median 0, band +-0.1, in band 100% of weeks, range 0 to 0 | last 6 median 0 (100% in own band) |
| Asia | AS-PNF | first_profit | p_full_stop_if_reached_0.75R | 5 | FEW WEEKS (5) |  |  |
| Asia | AS-PNF | first_profit | p_full_stop_if_reached_1.00R | 3 | FEW WEEKS (3) |  |  |
| Asia | AS-PNF | first_profit | x1_stops(smallest level with p<=base/3) | 9 | STABLE | mode 0.5 in 67% of weeks | last 6: 83% same |
| Asia | AS-PNF | n_trades | n | 9 | STABLE | median 11, band +-2.75, in band 67% of weeks, range 8 to 19 | last 6 median 11.5 (50% in own band) |
| Asia | AS-PNF | perfect | engine_usd | 31 | WANDERING | median 2.27e+03, band +-568, in band 10% of weeks, range -3.87e+04 to 1.24e+05 | last 6 median 2.36e+03 (0% in own band) |
| Asia | AS-PNF | perfect | gap_realistic_usd | 31 | WANDERING | median 5.47e+04, band +-1.37e+04, in band 16% of weeks, range 9.72e+03 to 1.51e+05 | last 6 median 6.76e+04 (0% in own band) |
| Asia | AS-PNF | perfect | realistic_perfect_usd | 31 | WANDERING | median 6.12e+04, band +-1.53e+04, in band 35% of weeks, range 1.65e+04 to 1.62e+05 | last 6 median 6.94e+04 (0% in own band) |
| Asia | AS-PNF | pre_half | n_trades | 31 | WANDERING | median 10, band +-2.5, in band 42% of weeks, range 2 to 20 | last 6 median 10 (33% in own band) |
| Asia | AS-PNF | pre_half | share_never_reach_0.5T | 31 | WANDERING | median 0.412, band +-0.1, in band 39% of weeks, range 0 to 0.833 | last 6 median 0.438 (67% in own band) |
| Asia | AS-PNF | proof_of_life | chosen_setting_leave_this_week_out | 64 | STABLE | mode [60, 0.5] in 91% of weeks | last 6: 100% same |
| Asia | AS-PNF | proof_of_life | flagged_n_at_60s | 9 | STABLE | median 0, band +-1, in band 100% of weeks, range 0 to 1 | last 6 median 0 (100% in own band) |
| Asia | AS-PNF | runner | n_runner_legs | 31 | WANDERING | median 5, band +-1.25, in band 35% of weeks, range 1 to 11 | last 6 median 7.5 (0% in own band) |
| Asia | AS-PNF | runner | pullback_after_+0.5R_q50/q75/q90_stops | 9 | WANDERING | mode 0.87/0.92/0.94 in 11% of weeks | last 6: 17% same |
| Asia | AS-PNF | runner | share_returned_to_entry_after_half | 31 | WANDERING | median 0.222, band +-0.1, in band 29% of weeks, range 0 to 1 | last 6 median 0.195 (50% in own band) |
| Asia | AS-PNF | runner | take_rest_now_gain_chain_usd | 31 | WANDERING | median 1.88e+03, band +-469, in band 10% of weeks, range -3.48e+04 to 2.7e+04 | last 6 median 2.08e+03 (33% in own band) |
| Asia | AS-PNF | runner | tighten_to_entry_gain_chain_usd | 31 | WANDERING | median 18, band +-4.5, in band 3% of weeks, range -2.33e+04 to 6.64e+03 | last 6 median 1.83e+03 (0% in own band) |
| Asia | AS-RSI | first_partial | chosen_setting_leave_this_week_out | 64 | STABLE | mode [0.75, [1, 2], false] in 100% of weeks | last 6: 100% same |
| Asia | AS-RSI | perfect | engine_usd | 32 | WANDERING | median 6.04e+03, band +-1.51e+03, in band 12% of weeks, range -4.99e+04 to 2.7e+04 | last 6 median -9.76e+03 (0% in own band) |
| Asia | AS-RSI | perfect | gap_realistic_usd | 32 | WANDERING | median 1.84e+04, band +-4.59e+03, in band 25% of weeks, range 315 to 5.88e+04 | last 6 median 4.1e+04 (50% in own band) |
| Asia | AS-RSI | perfect | realistic_perfect_usd | 32 | WANDERING | median 2.55e+04, band +-6.37e+03, in band 38% of weeks, range 3.33e+03 to 5.51e+04 | last 6 median 3.12e+04 (0% in own band) |
| Asia | AS-RSI | pre_half | n_trades | 32 | WANDERING | median 5, band +-1.25, in band 56% of weeks, range 1 to 10 | last 6 median 5.5 (50% in own band) |
| Asia | AS-RSI | pre_half | share_never_reach_0.5T | 32 | WANDERING | median 0.5, band +-0.1, in band 28% of weeks, range 0 to 1 | last 6 median 0.55 (33% in own band) |
| Asia | AS-RSI | proof_of_life | chosen_setting_leave_this_week_out | 64 | STABLE | mode [60, 0.25] in 100% of weeks | last 6: 100% same |
| Asia | AS-RSI | runner | n_runner_legs | 28 | WANDERING | median 3, band +-0.75, in band 21% of weeks, range 1 to 6 | last 6 median 2.5 (50% in own band) |
| Asia | AS-RSI | runner | share_returned_to_entry_after_half | 28 | STABLE | median 0, band +-0.1, in band 100% of weeks, range 0 to 0 | last 6 median 0 (100% in own band) |
| Asia | AS-RSI | runner | take_rest_now_gain_chain_usd | 28 | WANDERING | median 408, band +-102, in band 14% of weeks, range -3.03e+03 to 3.1e+03 | last 6 median -354 (0% in own band) |
| Asia | AS-RSI | runner | tighten_to_entry_gain_chain_usd | 28 | STABLE | median 0, band +-0.05, in band 100% of weeks, range 0 to 0 | last 6 median 0 (100% in own band) |
| Asia | KO-FADE | first_partial | chosen_setting_leave_this_week_out | 64 | STABLE | mode [0.75, [1, 2], false] in 100% of weeks | last 6: 100% same |
| Asia | KO-FADE | perfect | engine_usd | 32 | WANDERING | median 1.73e+03, band +-432, in band 9% of weeks, range -1.81e+04 to 2.07e+04 | last 6 median 3.8e+03 (0% in own band) |
| Asia | KO-FADE | perfect | gap_realistic_usd | 32 | WANDERING | median 9.38e+03, band +-2.34e+03, in band 25% of weeks, range 2.66e+03 to 2.63e+04 | last 6 median 1.14e+04 (50% in own band) |
| Asia | KO-FADE | perfect | realistic_perfect_usd | 32 | WANDERING | median 1.07e+04, band +-2.67e+03, in band 19% of weeks, range 615 to 3.31e+04 | last 6 median 1.61e+04 (0% in own band) |
| Asia | KO-FADE | pre_half | n_trades | 32 | RECENT | median 4, band +-1, in band 59% of weeks, range 1 to 7 | last 6 median 4 (83% in own band) |
| Asia | KO-FADE | pre_half | share_never_reach_0.5T | 32 | WANDERING | median 0.607, band +-0.1, in band 0% of weeks, range 0 to 1 | last 6 median 0.5 (33% in own band) |
| Asia | KO-FADE | proof_of_life | chosen_setting_leave_this_week_out | 64 | STABLE | mode [300, 0.5] in 97% of weeks | last 6: 67% same |
| Asia | KO-FADE | runner | n_runner_legs | 22 | WANDERING | median 1.5, band +-0.375, in band 0% of weeks, range 1 to 4 | last 6 median 2 (33% in own band) |
| Asia | KO-FADE | runner | share_returned_to_entry_after_half | 22 | STABLE | median 0, band +-0.1, in band 100% of weeks, range 0 to 0 | last 6 median 0 (100% in own band) |
| Asia | KO-FADE | runner | take_rest_now_gain_chain_usd | 22 | WANDERING | median -400, band +-100, in band 9% of weeks, range -8.78e+03 to 1.02e+04 | last 6 median -3.01e+03 (0% in own band) |
| Asia | KO-FADE | runner | tighten_to_entry_gain_chain_usd | 22 | STABLE | median 0, band +-0.05, in band 100% of weeks, range 0 to 0 | last 6 median 0 (100% in own band) |
| Asia | KO-FIB | base_full_stop_rate | share | 11 | WANDERING | median 0.4, band +-0.1, in band 45% of weeks, range 0.222 to 0.75 | last 6 median 0.465 (50% in own band) |
| Asia | KO-FIB | first_partial | chosen_setting_leave_this_week_out | 64 | STABLE | mode [0.75, [1, 2], false] in 100% of weeks | last 6: 100% same |
| Asia | KO-FIB | first_profit | p_full_stop_if_reached_0.50R | 10 | WANDERING | median 0.286, band +-0.1, in band 50% of weeks, range 0.143 to 0.667 | last 6 median 0.286 (50% in own band) |
| Asia | KO-FIB | first_profit | p_full_stop_if_reached_0.75R | 10 | STABLE | median 0.211, band +-0.1, in band 70% of weeks, range 0.125 to 0.6 | last 6 median 0.254 (67% in own band) |
| Asia | KO-FIB | first_profit | p_full_stop_if_reached_1.00R | 7 | WANDERING | median 0.125, band +-0.1, in band 57% of weeks, range 0 to 0.2 | last 6 median 0.134 (67% in own band) |
| Asia | KO-FIB | first_profit | p_full_stop_if_reached_1.50R | 6 | STABLE | median 0, band +-0.1, in band 100% of weeks, range 0 to 0 | last 6 median 0 (100% in own band) |
| Asia | KO-FIB | first_profit | p_full_stop_if_reached_2.00R | 3 | FEW WEEKS (3) |  |  |
| Asia | KO-FIB | first_profit | x1_stops(smallest level with p<=base/3) | 11 | WANDERING | mode none in 45% of weeks | last 6: 50% same |
| Asia | KO-FIB | n_trades | n | 11 | STABLE | median 13, band +-3.25, in band 82% of weeks, range 9 to 22 | last 6 median 14.5 (83% in own band) |
| Asia | KO-FIB | perfect | engine_usd | 32 | WANDERING | median -115, band +-28.8, in band 0% of weeks, range -6.21e+04 to 5.63e+04 | last 6 median 853 (0% in own band) |
| Asia | KO-FIB | perfect | gap_realistic_usd | 32 | WANDERING | median 6.29e+04, band +-1.57e+04, in band 47% of weeks, range 9.76e+03 to 1.25e+05 | last 6 median 8.09e+04 (50% in own band) |
| Asia | KO-FIB | perfect | realistic_perfect_usd | 32 | WANDERING | median 6.32e+04, band +-1.58e+04, in band 50% of weeks, range 1.5e+04 to 1.47e+05 | last 6 median 8.42e+04 (50% in own band) |
| Asia | KO-FIB | pre_half | n_trades | 32 | WANDERING | median 11.5, band +-2.88, in band 53% of weeks, range 4 to 22 | last 6 median 14.5 (67% in own band) |
| Asia | KO-FIB | pre_half | share_never_reach_0.5T | 32 | WANDERING | median 0.793, band +-0.1, in band 50% of weeks, range 0.571 to 1 | last 6 median 0.75 (67% in own band) |
| Asia | KO-FIB | proof_of_life | chosen_setting_leave_this_week_out | 64 | STABLE | mode [60, 0.25] in 100% of weeks | last 6: 100% same |
| Asia | KO-FIB | proof_of_life | flagged_full_stop_share | 1 | FEW WEEKS (1) |  |  |
| Asia | KO-FIB | proof_of_life | flagged_n_at_60s | 11 | STABLE | median 1, band +-1, in band 100% of weeks, range 0 to 2 | last 6 median 1 (100% in own band) |
| Asia | KO-FIB | runner | n_runner_legs | 27 | WANDERING | median 3, band +-0.75, in band 33% of weeks, range 1 to 6 | last 6 median 4.5 (50% in own band) |
| Asia | KO-FIB | runner | pullback_after_+0.5R_q50/q75/q90_stops | 11 | WANDERING | mode 1.38/1.60/1.61 in 9% of weeks | last 6: 17% same |
| Asia | KO-FIB | runner | share_returned_to_entry_after_half | 27 | STABLE | median 0, band +-0.1, in band 100% of weeks, range 0 to 0 | last 6 median 0 (100% in own band) |
| Asia | KO-FIB | runner | take_rest_now_gain_chain_usd | 27 | WANDERING | median 1.1e+03, band +-275, in band 19% of weeks, range -9e+03 to 5.11e+03 | last 6 median 1.35e+03 (0% in own band) |
| Asia | KO-FIB | runner | tighten_to_entry_gain_chain_usd | 27 | STABLE | median 0, band +-0.05, in band 100% of weeks, range 0 to 0 | last 6 median 0 (100% in own band) |
| Asia | KO-RVWB | base_full_stop_rate | share | 11 | STABLE | median 0.118, band +-0.1, in band 73% of weeks, range 0 to 0.278 | last 6 median 0.143 (67% in own band) |
| Asia | KO-RVWB | first_partial | chosen_setting_leave_this_week_out | 64 | STABLE | mode [0.75, [1, 2], false] in 100% of weeks | last 6: 100% same |
| Asia | KO-RVWB | first_profit | p_full_stop_if_reached_0.50R | 10 | STABLE | median 0, band +-0.1, in band 100% of weeks, range 0 to 0 | last 6 median 0 (100% in own band) |
| Asia | KO-RVWB | first_profit | p_full_stop_if_reached_0.75R | 9 | STABLE | median 0, band +-0.1, in band 100% of weeks, range 0 to 0 | last 6 median 0 (100% in own band) |
| Asia | KO-RVWB | first_profit | x1_stops(smallest level with p<=base/3) | 11 | STABLE | mode 0.5 in 82% of weeks | last 6: 100% same |
| Asia | KO-RVWB | n_trades | n | 11 | RECENT | median 17, band +-4.25, in band 55% of weeks, range 10 to 23 | last 6 median 18 (83% in own band) |
| Asia | KO-RVWB | perfect | engine_usd | 32 | WANDERING | median 1.03e+04, band +-2.57e+03, in band 12% of weeks, range -4.93e+04 to 8.31e+04 | last 6 median 8.84e+03 (0% in own band) |
| Asia | KO-RVWB | perfect | gap_realistic_usd | 32 | WANDERING | median 8.65e+04, band +-2.16e+04, in band 38% of weeks, range -7.14e+04 to 1.8e+05 | last 6 median 1.3e+05 (33% in own band) |
| Asia | KO-RVWB | perfect | realistic_perfect_usd | 32 | WANDERING | median 7.45e+04, band +-1.86e+04, in band 28% of weeks, range 250 to 1.78e+05 | last 6 median 1.38e+05 (50% in own band) |
| Asia | KO-RVWB | pre_half | n_trades | 32 | WANDERING | median 12, band +-3, in band 41% of weeks, range 1 to 23 | last 6 median 17.5 (67% in own band) |
| Asia | KO-RVWB | pre_half | share_never_reach_0.5T | 32 | WANDERING | median 0.369, band +-0.1, in band 53% of weeks, range 0 to 0.833 | last 6 median 0.264 (33% in own band) |
| Asia | KO-RVWB | proof_of_life | chosen_setting_leave_this_week_out | 64 | STABLE | mode [120, 0.25] in 84% of weeks | last 6: 33% same |
| Asia | KO-RVWB | proof_of_life | flagged_n_at_60s | 11 | STABLE | median 0, band +-1, in band 100% of weeks, range 0 to 1 | last 6 median 0 (100% in own band) |
| Asia | KO-RVWB | runner | n_runner_legs | 32 | WANDERING | median 7, band +-1.75, in band 31% of weeks, range 1 to 16 | last 6 median 12.5 (67% in own band) |
| Asia | KO-RVWB | runner | pullback_after_+0.5R_q50/q75/q90_stops | 11 | WANDERING | mode 0.30/0.32/0.33 in 9% of weeks | last 6: 17% same |
| Asia | KO-RVWB | runner | share_returned_to_entry_after_half | 32 | WANDERING | median 0.24, band +-0.1, in band 41% of weeks, range 0 to 1 | last 6 median 0.281 (67% in own band) |
| Asia | KO-RVWB | runner | take_rest_now_gain_chain_usd | 32 | WANDERING | median 554, band +-138, in band 0% of weeks, range -1.07e+04 to 1.45e+04 | last 6 median 8.68e+03 (0% in own band) |
| Asia | KO-RVWB | runner | tighten_to_entry_gain_chain_usd | 32 | WANDERING | median 0, band +-0.05, in band 28% of weeks, range -9.48e+03 to 1.07e+04 | last 6 median 622 (0% in own band) |
| Asia | KO-V3B16 | first_partial | chosen_setting_leave_this_week_out | 64 | STABLE | mode [0.75, [1, 2], false] in 100% of weeks | last 6: 100% same |
| Asia | KO-V3B16 | perfect | engine_usd | 31 | WANDERING | median 4.62e+03, band +-1.15e+03, in band 19% of weeks, range -1.28e+04 to 1.66e+04 | last 6 median 4.71e+03 (33% in own band) |
| Asia | KO-V3B16 | perfect | gap_realistic_usd | 31 | WANDERING | median 4.26e+03, band +-1.06e+03, in band 23% of weeks, range -1e+03 to 2.21e+04 | last 6 median 4.88e+03 (33% in own band) |
| Asia | KO-V3B16 | perfect | realistic_perfect_usd | 31 | WANDERING | median 8.88e+03, band +-2.22e+03, in band 35% of weeks, range 1.25e+03 to 2.21e+04 | last 6 median 8.98e+03 (67% in own band) |
| Asia | KO-V3B16 | pre_half | n_trades | 31 | WANDERING | median 3, band +-0.75, in band 32% of weeks, range 1 to 6 | last 6 median 3 (50% in own band) |
| Asia | KO-V3B16 | pre_half | share_never_reach_0.5T | 31 | WANDERING | median 0.5, band +-0.1, in band 35% of weeks, range 0 to 1 | last 6 median 0.5 (33% in own band) |
| Asia | KO-V3B16 | proof_of_life | chosen_setting_leave_this_week_out | 64 | STABLE | mode [300, 0.5] in 91% of weeks | last 6: 100% same |
| Asia | KO-V3B16 | runner | n_runner_legs | 25 | WANDERING | median 2, band +-0.5, in band 40% of weeks, range 1 to 5 | last 6 median 2 (50% in own band) |
| Asia | KO-V3B16 | runner | share_returned_to_entry_after_half | 25 | STABLE | median 0, band +-0.1, in band 100% of weeks, range 0 to 0 | last 6 median 0 (100% in own band) |
| Asia | KO-V3B16 | runner | take_rest_now_gain_chain_usd | 25 | WANDERING | median 184, band +-46, in band 12% of weeks, range -3.3e+03 to 1.31e+03 | last 6 median 621 (0% in own band) |
| Asia | KO-V3B16 | runner | tighten_to_entry_gain_chain_usd | 25 | STABLE | median 0, band +-0.05, in band 100% of weeks, range 0 to 0 | last 6 median 0 (100% in own band) |
| London | ALL | book_now | lightgbm_threshold_q_top_share_in_profit_seconds | 12 | STABLE | median 0.0035, band +-0.1, in band 100% of weeks, range 0.0005 to 0.1 | last 6 median 0.002 (100% in own band) |
| London | ALL | book_now | lightgbm_threshold_value | 12 | STABLE | median 0.919, band +-0.23, in band 92% of weeks, range 0.144 to 1 | last 6 median 0.919 (100% in own band) |
| London | ALL | book_now | logistic_threshold_q_top_share_in_profit_seconds | 12 | STABLE | median 0.0035, band +-0.1, in band 100% of weeks, range 0.0005 to 0.1 | last 6 median 0.01 (100% in own band) |
| London | ALL | book_now | logistic_threshold_value | 12 | STABLE | median 0.99, band +-0.248, in band 100% of weeks, range 0.865 to 0.998 | last 6 median 0.977 (100% in own band) |
| London | LO-BOND | base_full_stop_rate | share | 10 | STABLE | median 0, band +-0.1, in band 90% of weeks, range 0 to 0.4 | last 6 median 0 (83% in own band) |
| London | LO-BOND | first_partial | chosen_setting_leave_this_week_out | 64 | STABLE | mode [0.75, [1, 2], false] in 100% of weeks | last 6: 100% same |
| London | LO-BOND | first_profit | x1_stops(smallest level with p<=base/3) | 10 | STABLE | mode none in 100% of weeks | last 6: 100% same |
| London | LO-BOND | n_trades | n | 10 | WANDERING | median 15.5, band +-3.88, in band 50% of weeks, range 5 to 23 | last 6 median 12 (33% in own band) |
| London | LO-BOND | perfect | engine_usd | 31 | WANDERING | median -2.17e+03, band +-543, in band 6% of weeks, range -1.23e+04 to 2.82e+04 | last 6 median -4.25e+03 (33% in own band) |
| London | LO-BOND | perfect | gap_realistic_usd | 31 | WANDERING | median 2.23e+04, band +-5.59e+03, in band 48% of weeks, range 3.84e+03 to 5.66e+04 | last 6 median 2.12e+04 (33% in own band) |
| London | LO-BOND | perfect | realistic_perfect_usd | 31 | WANDERING | median 2.76e+04, band +-6.9e+03, in band 32% of weeks, range 5.19e+03 to 8.49e+04 | last 6 median 1.7e+04 (50% in own band) |
| London | LO-BOND | pre_half | n_trades | 31 | WANDERING | median 12, band +-3, in band 39% of weeks, range 1 to 29 | last 6 median 7 (50% in own band) |
| London | LO-BOND | pre_half | share_never_reach_0.5T | 31 | WANDERING | median 0.438, band +-0.1, in band 45% of weeks, range 0 to 0.875 | last 6 median 0.419 (67% in own band) |
| London | LO-BOND | proof_of_life | chosen_setting_leave_this_week_out | 64 | STABLE | mode [300, 0.5] in 97% of weeks | last 6: 100% same |
| London | LO-BOND | proof_of_life | flagged_n_at_60s | 10 | STABLE | median 0, band +-1, in band 100% of weeks, range 0 to 0 | last 6 median 0 (100% in own band) |
| London | LO-BOND | runner | n_runner_legs | 31 | WANDERING | median 6, band +-1.5, in band 32% of weeks, range 1 to 21 | last 6 median 5 (33% in own band) |
| London | LO-BOND | runner | share_returned_to_entry_after_half | 31 | WANDERING | median 0.2, band +-0.1, in band 42% of weeks, range 0 to 0.5 | last 6 median 0.2 (33% in own band) |
| London | LO-BOND | runner | take_rest_now_gain_chain_usd | 31 | WANDERING | median -1.12e+03, band +-281, in band 16% of weeks, range -8.81e+03 to 5.73e+03 | last 6 median -1.26e+03 (33% in own band) |
| London | LO-BOND | runner | tighten_to_entry_gain_chain_usd | 31 | WANDERING | median 0, band +-0.05, in band 23% of weeks, range -5.06e+03 to 2.64e+03 | last 6 median 0 (33% in own band) |
| London | LO-CRUDE | base_full_stop_rate | share | 9 | STABLE | median 0, band +-0.1, in band 78% of weeks, range 0 to 0.333 | last 6 median 0 (83% in own band) |
| London | LO-CRUDE | first_partial | chosen_setting_leave_this_week_out | 64 | STABLE | mode [0.75, [1, 2], false] in 100% of weeks | last 6: 100% same |
| London | LO-CRUDE | first_profit | x1_stops(smallest level with p<=base/3) | 9 | STABLE | mode none in 100% of weeks | last 6: 100% same |
| London | LO-CRUDE | n_trades | n | 9 | STABLE | median 8, band +-2, in band 67% of weeks, range 5 to 11 | last 6 median 7 (83% in own band) |
| London | LO-CRUDE | perfect | engine_usd | 31 | WANDERING | median 5.92e+03, band +-1.48e+03, in band 6% of weeks, range -5.69e+04 to 4.29e+04 | last 6 median -3.76e+03 (0% in own band) |
| London | LO-CRUDE | perfect | gap_realistic_usd | 31 | WANDERING | median 3.02e+04, band +-7.56e+03, in band 35% of weeks, range 4.89e+03 to 1.1e+05 | last 6 median 2.18e+04 (0% in own band) |
| London | LO-CRUDE | perfect | realistic_perfect_usd | 31 | WANDERING | median 3.12e+04, band +-7.8e+03, in band 39% of weeks, range 1.8e+03 to 1.26e+05 | last 6 median 2.44e+04 (50% in own band) |
| London | LO-CRUDE | pre_half | n_trades | 31 | WANDERING | median 6, band +-1.5, in band 35% of weeks, range 1 to 22 | last 6 median 5.5 (33% in own band) |
| London | LO-CRUDE | pre_half | share_never_reach_0.5T | 31 | WANDERING | median 0.308, band +-0.1, in band 35% of weeks, range 0 to 1 | last 6 median 0.328 (0% in own band) |
| London | LO-CRUDE | proof_of_life | chosen_setting_leave_this_week_out | 64 | STABLE | mode [300, 0.25] in 94% of weeks | last 6: 100% same |
| London | LO-CRUDE | proof_of_life | flagged_n_at_60s | 7 | STABLE | median 0, band +-1, in band 100% of weeks, range 0 to 0 | last 6 median 0 (100% in own band) |
| London | LO-CRUDE | runner | n_runner_legs | 30 | WANDERING | median 4, band +-1, in band 57% of weeks, range 1 to 17 | last 6 median 3 (67% in own band) |
| London | LO-CRUDE | runner | share_returned_to_entry_after_half | 30 | WANDERING | median 0.268, band +-0.1, in band 43% of weeks, range 0 to 1 | last 6 median 0.143 (0% in own band) |
| London | LO-CRUDE | runner | take_rest_now_gain_chain_usd | 30 | WANDERING | median 15, band +-3.75, in band 0% of weeks, range -5.02e+03 to 9.08e+03 | last 6 median 285 (0% in own band) |
| London | LO-CRUDE | runner | tighten_to_entry_gain_chain_usd | 30 | WANDERING | median 0, band +-0.05, in band 30% of weeks, range -1.04e+04 to 6.24e+03 | last 6 median 0 (50% in own band) |
| London | kolnb09 | base_full_stop_rate | share | 6 | WANDERING | median 0.113, band +-0.1, in band 33% of weeks, range 0 to 0.333 | last 6 median 0.113 (33% in own band) |
| London | kolnb09 | first_partial | chosen_setting_leave_this_week_out | 64 | STABLE | mode [0.5, [1, 2], true] in 69% of weeks | last 6: 100% same |
| London | kolnb09 | first_profit | p_full_stop_if_reached_0.50R | 1 | FEW WEEKS (1) |  |  |
| London | kolnb09 | first_profit | x1_stops(smallest level with p<=base/3) | 6 | STABLE | mode none in 83% of weeks | last 6: 83% same |
| London | kolnb09 | n_trades | n | 6 | STABLE | median 7.5, band +-1.88, in band 67% of weeks, range 5 to 10 | last 6 median 7.5 (67% in own band) |
| London | kolnb09 | perfect | engine_usd | 28 | WANDERING | median 782, band +-195, in band 11% of weeks, range -1.68e+04 to 1.04e+04 | last 6 median 2.72e+03 (0% in own band) |
| London | kolnb09 | perfect | gap_realistic_usd | 28 | WANDERING | median 1.02e+04, band +-2.55e+03, in band 36% of weeks, range 435 to 3.54e+04 | last 6 median 8.38e+03 (33% in own band) |
| London | kolnb09 | perfect | realistic_perfect_usd | 28 | WANDERING | median 8.1e+03, band +-2.03e+03, in band 25% of weeks, range 2e+03 to 2.9e+04 | last 6 median 8.22e+03 (33% in own band) |
| London | kolnb09 | pre_half | n_trades | 28 | WANDERING | median 5.5, band +-1.38, in band 21% of weeks, range 1 to 15 | last 6 median 5 (50% in own band) |
| London | kolnb09 | pre_half | share_never_reach_0.5T | 28 | WANDERING | median 0.317, band +-0.1, in band 43% of weeks, range 0 to 1 | last 6 median 0.309 (50% in own band) |
| London | kolnb09 | proof_of_life | chosen_setting_leave_this_week_out | 64 | STABLE | mode [120, 0.25] in 81% of weeks | last 6: 100% same |
| London | kolnb09 | proof_of_life | flagged_n_at_60s | 6 | STABLE | median 0, band +-1, in band 100% of weeks, range 0 to 0 | last 6 median 0 (100% in own band) |
| London | kolnb09 | runner | n_runner_legs | 27 | WANDERING | median 4, band +-1, in band 33% of weeks, range 1 to 10 | last 6 median 4 (50% in own band) |
| London | kolnb09 | runner | pullback_after_+0.5R_q50/q75/q90_stops | 6 | WANDERING | mode 0.09/0.10/0.12 in 17% of weeks | last 6: 17% same |
| London | kolnb09 | runner | share_returned_to_entry_after_half | 27 | WANDERING | median 0.2, band +-0.1, in band 33% of weeks, range 0 to 1 | last 6 median 0.0715 (67% in own band) |
| London | kolnb09 | runner | take_rest_now_gain_chain_usd | 27 | WANDERING | median 175, band +-43.8, in band 4% of weeks, range -6.03e+03 to 9.3e+03 | last 6 median -1.36e+03 (0% in own band) |
| London | kolnb09 | runner | tighten_to_entry_gain_chain_usd | 27 | WANDERING | median 0, band +-0.05, in band 33% of weeks, range -5.74e+03 to 4.76e+03 | last 6 median 0 (50% in own band) |

## EX-NYPM
| session | book | decision | setting | weeks | tag | evidence | recent |
|---|---|---|---|---|---|---|---|
| NP | KO-NPA04 | HC60 cut half pre-half | flag rate at 120 s (flagged / open) | 28 | RECENT | median 0.167, band +-0.1, in band 50% of weeks, range 0 to 1 | last 6 median 0.2 (83% in own band) |
| NP | KO-NPA04 | HC60 cut half pre-half | flag rate at 60 s (flagged / open) | 29 | RECENT | median 0.167, band +-0.1, in band 24% of weeks, range 0 to 0.5 | last 6 median 0.243 (100% in own band) |
| NP | KO-NPA04 | HC60 cut half pre-half | gain at 120 s path dollars | 28 | WANDERING | median 0, band +-0.05, in band 36% of weeks, range -830 to 945 | last 6 median 205 (0% in own band) |
| NP | KO-NPA04 | HC60 cut half pre-half | gain at 60 s path dollars | 29 | WANDERING | median 0, band +-0.05, in band 41% of weeks, range -2e+03 to 1.52e+03 | last 6 median 160 (0% in own band) |
| NP | NP-BOND | HC60 cut half pre-half | flag rate at 120 s (flagged / open) | 27 | STABLE | median 0, band +-0.1, in band 85% of weeks, range 0 to 0.2 | last 6 median 0 (67% in own band) |
| NP | NP-BOND | HC60 cut half pre-half | flag rate at 60 s (flagged / open) | 27 | STABLE | median 0, band +-0.1, in band 85% of weeks, range 0 to 0.25 | last 6 median 0 (83% in own band) |
| NP | NP-BOND | HC60 cut half pre-half | gain at 120 s path dollars | 27 | STABLE | median 0, band +-0.05, in band 85% of weeks, range -1.2e+04 to 1.8e+03 | last 6 median 0 (67% in own band) |
| NP | NP-BOND | HC60 cut half pre-half | gain at 60 s path dollars | 27 | STABLE | median 0, band +-0.05, in band 85% of weeks, range -1.2e+04 to 3.95e+03 | last 6 median 0 (83% in own band) |
| NP | NP-DELTA | HC60 cut half pre-half | flag rate at 120 s (flagged / open) | 32 | RECENT | median 0.118, band +-0.1, in band 53% of weeks, range 0 to 0.3 | last 6 median 0.134 (100% in own band) |
| NP | NP-DELTA | HC60 cut half pre-half | flag rate at 60 s (flagged / open) | 32 | STABLE | median 0, band +-0.1, in band 84% of weeks, range 0 to 0.357 | last 6 median 0.111 (67% in own band) |
| NP | NP-DELTA | HC60 cut half pre-half | gain at 120 s path dollars | 32 | WANDERING | median 0, band +-0.05, in band 34% of weeks, range -8.92e+03 to 9.22e+03 | last 6 median 1.08e+03 (0% in own band) |
| NP | NP-DELTA | HC60 cut half pre-half | gain at 60 s path dollars | 32 | WANDERING | median 0, band +-0.05, in band 53% of weeks, range -6.91e+03 to 6.24e+03 | last 6 median -1.77e+03 (0% in own band) |
| NP | NP-DOW | BE0 range filter | prior-day NQ RTH range threshold pts (25th pct of other weeks) | 32 | STABLE | median 250, band +-62.4, in band 100% of weeks, range 246 to 257 | last 6 median 249 (100% in own band) |
| NP | NP-DOW | HC60 cut half pre-half | flag rate at 120 s (flagged / open) | 29 | WANDERING | median 0, band +-0.1, in band 59% of weeks, range 0 to 0.5 | last 6 median 0.0715 (67% in own band) |
| NP | NP-DOW | HC60 cut half pre-half | flag rate at 60 s (flagged / open) | 29 | STABLE | median 0, band +-0.1, in band 72% of weeks, range 0 to 0.5 | last 6 median 0.0715 (83% in own band) |
| NP | NP-DOW | HC60 cut half pre-half | gain at 120 s path dollars | 29 | WANDERING | median 0, band +-0.05, in band 59% of weeks, range -5.26e+03 to 1.03e+04 | last 6 median 0 (50% in own band) |
| NP | NP-DOW | HC60 cut half pre-half | gain at 60 s path dollars | 29 | STABLE | median 0, band +-0.05, in band 72% of weeks, range -5.81e+03 to 9.58e+03 | last 6 median 0 (50% in own band) |
| NY | KO-NK2 | HC60 cut half pre-half | flag rate at 120 s (flagged / open) | 30 | STABLE | median 0, band +-0.1, in band 77% of weeks, range 0 to 0.5 | last 6 median 0.125 (0% in own band) |
| NY | KO-NK2 | HC60 cut half pre-half | flag rate at 60 s (flagged / open) | 31 | STABLE | median 0, band +-0.1, in band 87% of weeks, range 0 to 0.5 | last 6 median 0 (83% in own band) |
| NY | KO-NK2 | HC60 cut half pre-half | gain at 120 s path dollars | 30 | STABLE | median 0, band +-0.05, in band 77% of weeks, range -4.16e+03 to 2.26e+03 | last 6 median 0 (50% in own band) |
| NY | KO-NK2 | HC60 cut half pre-half | gain at 60 s path dollars | 31 | STABLE | median 0, band +-0.05, in band 87% of weeks, range -920 to 1.32e+03 | last 6 median 0 (83% in own band) |
| NY | NY-BOLL | BE0 range filter | prior-day NQ RTH range threshold pts (25th pct of other weeks) | 32 | STABLE | median 250, band +-62.4, in band 100% of weeks, range 246 to 257 | last 6 median 249 (100% in own band) |
| NY | NY-BOLL | HC60 cut half pre-half | flag rate at 120 s (flagged / open) | 17 | STABLE | median 0, band +-0.1, in band 71% of weeks, range 0 to 0.333 | last 6 median 0 (67% in own band) |
| NY | NY-BOLL | HC60 cut half pre-half | flag rate at 60 s (flagged / open) | 17 | STABLE | median 0, band +-0.1, in band 94% of weeks, range 0 to 0.222 | last 6 median 0 (100% in own band) |
| NY | NY-BOLL | HC60 cut half pre-half | gain at 120 s path dollars | 17 | STABLE | median 0, band +-0.05, in band 71% of weeks, range -1.66e+03 to 5.14e+03 | last 6 median 0 (67% in own band) |
| NY | NY-BOLL | HC60 cut half pre-half | gain at 60 s path dollars | 17 | STABLE | median 0, band +-0.05, in band 94% of weeks, range -5.54e+03 to 0 | last 6 median 0 (100% in own band) |
| NY | NY-EMA | HC60 cut half pre-half | flag rate at 120 s (flagged / open) | 18 | STABLE | median 0, band +-0.1, in band 67% of weeks, range 0 to 1 | last 6 median 0.188 (33% in own band) |
| NY | NY-EMA | HC60 cut half pre-half | flag rate at 60 s (flagged / open) | 18 | STABLE | median 0, band +-0.1, in band 61% of weeks, range 0 to 0.5 | last 6 median 0.191 (50% in own band) |
| NY | NY-EMA | HC60 cut half pre-half | gain at 120 s path dollars | 18 | STABLE | median 0, band +-0.05, in band 67% of weeks, range -2.58e+03 to 2.15e+03 | last 6 median 0 (33% in own band) |
| NY | NY-EMA | HC60 cut half pre-half | gain at 60 s path dollars | 18 | STABLE | median 0, band +-0.05, in band 61% of weeks, range -4.98e+03 to 3.48e+03 | last 6 median -1.64e+03 (0% in own band) |
| NY | NY-FIB | HC60 cut half pre-half | flag rate at 120 s (flagged / open) | 32 | STABLE | median 0.083, band +-0.1, in band 84% of weeks, range 0 to 0.5 | last 6 median 0.15 (67% in own band) |
| NY | NY-FIB | HC60 cut half pre-half | flag rate at 60 s (flagged / open) | 32 | STABLE | median 0.0545, band +-0.1, in band 75% of weeks, range 0 to 0.3 | last 6 median 0.183 (50% in own band) |
| NY | NY-FIB | HC60 cut half pre-half | gain at 120 s path dollars | 32 | WANDERING | median 0, band +-0.05, in band 25% of weeks, range -7.26e+03 to 5.38e+03 | last 6 median 1.1e+03 (0% in own band) |
| NY | NY-FIB | HC60 cut half pre-half | gain at 60 s path dollars | 32 | WANDERING | median 0, band +-0.05, in band 47% of weeks, range -1.21e+04 to 5.32e+03 | last 6 median 1.34e+03 (0% in own band) |
| NY | NY-NODE | BE0 range filter | prior-day NQ RTH range threshold pts (25th pct of other weeks) | 32 | STABLE | median 250, band +-62.4, in band 100% of weeks, range 246 to 257 | last 6 median 249 (100% in own band) |
| NY | NY-NODE | HC60 cut half pre-half | flag rate at 120 s (flagged / open) | 32 | WANDERING | median 0.182, band +-0.1, in band 59% of weeks, range 0 to 0.6 | last 6 median 0.287 (33% in own band) |
| NY | NY-NODE | HC60 cut half pre-half | flag rate at 60 s (flagged / open) | 32 | STABLE | median 0.0975, band +-0.1, in band 66% of weeks, range 0 to 0.6 | last 6 median 0.146 (50% in own band) |
| NY | NY-NODE | HC60 cut half pre-half | gain at 120 s path dollars | 32 | WANDERING | median 0, band +-0.05, in band 12% of weeks, range -1.89e+04 to 1.49e+04 | last 6 median 1.51e+03 (0% in own band) |
| NY | NY-NODE | HC60 cut half pre-half | gain at 60 s path dollars | 32 | WANDERING | median 0, band +-0.05, in band 25% of weeks, range -1.89e+04 to 1.55e+04 | last 6 median 2.4e+03 (0% in own band) |
| NY | NY-OFI | BE0 range filter | prior-day NQ RTH range threshold pts (25th pct of other weeks) | 32 | STABLE | median 250, band +-62.4, in band 100% of weeks, range 246 to 257 | last 6 median 249 (100% in own band) |
| NY | NY-OFI | HC60 cut half pre-half | flag rate at 120 s (flagged / open) | 29 | STABLE | median 0.091, band +-0.1, in band 76% of weeks, range 0 to 0.375 | last 6 median 0.1 (67% in own band) |
| NY | NY-OFI | HC60 cut half pre-half | flag rate at 60 s (flagged / open) | 29 | RECENT | median 0.143, band +-0.1, in band 41% of weeks, range 0 to 0.385 | last 6 median 0.159 (83% in own band) |
| NY | NY-OFI | HC60 cut half pre-half | gain at 120 s path dollars | 29 | WANDERING | median 0, band +-0.05, in band 41% of weeks, range -5.94e+03 to 7.85e+03 | last 6 median 0 (50% in own band) |
| NY | NY-OFI | HC60 cut half pre-half | gain at 60 s path dollars | 29 | WANDERING | median 0, band +-0.05, in band 28% of weeks, range -5.99e+03 to 7.98e+03 | last 6 median 1.32e+03 (0% in own band) |
| NY | konma04 | HC60 cut half pre-half | flag rate at 120 s (flagged / open) | 31 | WANDERING | median 0.125, band +-0.1, in band 29% of weeks, range 0 to 0.333 | last 6 median 0.0835 (67% in own band) |
| NY | konma04 | HC60 cut half pre-half | flag rate at 60 s (flagged / open) | 32 | STABLE | median 0, band +-0.1, in band 66% of weeks, range 0 to 0.25 | last 6 median 0 (67% in own band) |
| NY | konma04 | HC60 cut half pre-half | gain at 120 s path dollars | 31 | WANDERING | median 0, band +-0.05, in band 42% of weeks, range -2.84e+03 to 960 | last 6 median 0 (50% in own band) |
| NY | konma04 | HC60 cut half pre-half | gain at 60 s path dollars | 32 | WANDERING | median 0, band +-0.05, in band 56% of weeks, range -1.91e+03 to 1.41e+03 | last 6 median 0 (67% in own band) |
| NY | konmc01 | HC60 cut half pre-half | flag rate at 120 s (flagged / open) | 30 | STABLE | median 0, band +-0.1, in band 80% of weeks, range 0 to 1 | last 6 median 0 (67% in own band) |
| NY | konmc01 | HC60 cut half pre-half | flag rate at 60 s (flagged / open) | 31 | STABLE | median 0, band +-0.1, in band 87% of weeks, range 0 to 0.333 | last 6 median 0 (83% in own band) |
| NY | konmc01 | HC60 cut half pre-half | gain at 120 s path dollars | 30 | STABLE | median 0, band +-0.05, in band 80% of weeks, range -5.33e+03 to 4.94e+03 | last 6 median 0 (67% in own band) |
| NY | konmc01 | HC60 cut half pre-half | gain at 60 s path dollars | 31 | STABLE | median 0, band +-0.05, in band 87% of weeks, range -4.94e+03 to 5.1e+03 | last 6 median 0 (83% in own band) |
| NY AM | KO-NK2 | BE0 stop-to-entry after the half | BE0 gain path dollars | 32 | WANDERING | median 0, band +-0.05, in band 41% of weeks, range -2.44e+03 to 1.42e+03 | last 6 median -442 (0% in own band) |
| NY AM | KO-NK2 | BE0 stop-to-entry after the half | BE0 gain sign (path, gated mechanical tighten) | 32 | STABLE | mode off in 84% of weeks | last 6: 100% same |
| NY AM | KO-NK2 | BE0 stop-to-entry after the half | tighten gate threshold exc_over_target above | 32 | STABLE | median 0.02, band +-0.05, in band 100% of weeks, range 0.02 to 0.02 | last 6 median 0.02 (100% in own band) |
| NY AM | NY-BOLL | BE0 stop-to-entry after the half | BE0 gain path dollars | 18 | WANDERING | median 210, band +-52.5, in band 0% of weeks, range -3.74e+03 to 6.93e+03 | last 6 median 1.37e+03 (0% in own band) |
| NY AM | NY-BOLL | BE0 stop-to-entry after the half | BE0 gain sign (path, gated mechanical tighten) | 18 | WANDERING | mode off in 50% of weeks | last 6: 67% same |
| NY AM | NY-BOLL | BE0 stop-to-entry after the half | tighten gate threshold exc_over_target above | 18 | STABLE | median 0.02, band +-0.05, in band 100% of weeks, range 0.02 to 0.02 | last 6 median 0.02 (100% in own band) |
| NY AM | NY-EMA | BE0 stop-to-entry after the half | BE0 gain path dollars | 18 | WANDERING | median -124, band +-31.1, in band 17% of weeks, range -2.38e+03 to 3.01e+03 | last 6 median -69.5 (0% in own band) |
| NY AM | NY-EMA | BE0 stop-to-entry after the half | BE0 gain sign (path, gated mechanical tighten) | 18 | STABLE | mode off in 94% of weeks | last 6: 83% same |
| NY AM | NY-EMA | BE0 stop-to-entry after the half | tighten gate threshold exc_over_target above | 18 | STABLE | median 0.02, band +-0.05, in band 100% of weeks, range 0.02 to 0.02 | last 6 median 0.02 (100% in own band) |
| NY AM | NY-FIB | BE0 stop-to-entry after the half | BE0 gain path dollars | 22 | STABLE | median 0, band +-0.05, in band 86% of weeks, range -3.08e+03 to 0 | last 6 median 0 (83% in own band) |
| NY AM | NY-FIB | BE0 stop-to-entry after the half | BE0 gain sign (path, gated mechanical tighten) | 22 | STABLE | mode off in 100% of weeks | last 6: 100% same |
| NY AM | NY-FIB | BE0 stop-to-entry after the half | tighten gate threshold exc_over_target above | 22 | STABLE | median 0.02, band +-0.05, in band 100% of weeks, range 0.02 to 0.02 | last 6 median 0.02 (100% in own band) |
| NY AM | NY-FIB | BOOK | x_first_profit_of_target | 32 | WANDERING | median 0.5, band +-0.125, in band 25% of weeks, range 0.33 to 1 | last 6 median 0.415 (67% in own band) |
| NY AM | NY-FIB | BOTH | gain_over_live_usd | 32 | WANDERING | median 1.21e+03, band +-301, in band 9% of weeks, range 108 to 1.84e+04 | last 6 median 6.4e+03 (0% in own band) |
| NY AM | NY-FIB | CUT | c_open_against_R | 32 | WANDERING | mode none in 53% of weeks | last 6: 33% same |
| NY AM | NY-NODE | BE0 stop-to-entry after the half | BE0 gain path dollars | 32 | WANDERING | median 318, band +-79.6, in band 0% of weeks, range -1.06e+04 to 1.98e+04 | last 6 median 314 (0% in own band) |
| NY AM | NY-NODE | BE0 stop-to-entry after the half | BE0 gain sign (path, gated mechanical tighten) | 32 | WANDERING | mode off in 50% of weeks | last 6: 50% same |
| NY AM | NY-NODE | BE0 stop-to-entry after the half | tighten gate threshold exc_over_target above | 32 | STABLE | median 0.02, band +-0.05, in band 100% of weeks, range 0.02 to 0.02 | last 6 median 0.02 (100% in own band) |
| NY AM | NY-NODE | BOOK | x_first_profit_of_target | 32 | WANDERING | median 0.67, band +-0.168, in band 16% of weeks, range 0.33 to 1 | last 6 median 0.67 (33% in own band) |
| NY AM | NY-NODE | BOTH | gain_over_live_usd | 32 | WANDERING | median 8.79e+03, band +-2.2e+03, in band 25% of weeks, range 1.6e+03 to 3.8e+04 | last 6 median 1.49e+04 (50% in own band) |
| NY AM | NY-NODE | CUT | c_open_against_R | 32 | WANDERING | mode none in 47% of weeks | last 6: 33% same |
| NY AM | NY-OFI | BE0 stop-to-entry after the half | BE0 gain path dollars | 28 | WANDERING | median 0, band +-0.05, in band 25% of weeks, range -4.37e+03 to 9.8e+03 | last 6 median 853 (0% in own band) |
| NY AM | NY-OFI | BE0 stop-to-entry after the half | BE0 gain sign (path, gated mechanical tighten) | 28 | WANDERING | mode off in 54% of weeks | last 6: 50% same |
| NY AM | NY-OFI | BE0 stop-to-entry after the half | tighten gate threshold exc_over_target above | 28 | STABLE | median 0.02, band +-0.05, in band 100% of weeks, range 0.02 to 0.02 | last 6 median 0.02 (100% in own band) |
| NY AM | konma04 | BE0 stop-to-entry after the half | BE0 gain path dollars | 31 | WANDERING | median -20, band +-5, in band 3% of weeks, range -2.69e+03 to 1.14e+03 | last 6 median -45 (0% in own band) |
| NY AM | konma04 | BE0 stop-to-entry after the half | BE0 gain sign (path, gated mechanical tighten) | 31 | STABLE | mode off in 77% of weeks | last 6: 83% same |
| NY AM | konma04 | BE0 stop-to-entry after the half | tighten gate threshold exc_over_target above | 31 | STABLE | median 0.02, band +-0.05, in band 100% of weeks, range 0.02 to 0.02 | last 6 median 0.02 (100% in own band) |
| NY AM | konmc01 | BE0 stop-to-entry after the half | BE0 gain path dollars | 26 | WANDERING | median 0, band +-0.05, in band 42% of weeks, range -1.15e+04 to 7.2e+03 | last 6 median 0 (33% in own band) |
| NY AM | konmc01 | BE0 stop-to-entry after the half | BE0 gain sign (path, gated mechanical tighten) | 26 | STABLE | mode off in 77% of weeks | last 6: 67% same |
| NY AM | konmc01 | BE0 stop-to-entry after the half | tighten gate threshold exc_over_target above | 26 | STABLE | median 0.02, band +-0.05, in band 100% of weeks, range 0.02 to 0.02 | last 6 median 0.02 (100% in own band) |
| NY PM | KO-NPA04 | BE0 stop-to-entry after the half | BE0 gain path dollars | 28 | STABLE | median 0, band +-0.05, in band 96% of weeks, range -1.52e+03 to 0 | last 6 median 0 (100% in own band) |
| NY PM | KO-NPA04 | BE0 stop-to-entry after the half | BE0 gain sign (path, gated mechanical tighten) | 28 | STABLE | mode off in 100% of weeks | last 6: 100% same |
| NY PM | KO-NPA04 | BE0 stop-to-entry after the half | tighten gate threshold exc_over_target above | 28 | STABLE | median 0.02, band +-0.05, in band 100% of weeks, range 0.02 to 0.02 | last 6 median 0.02 (100% in own band) |
| NY PM | NP-BOND | BE0 stop-to-entry after the half | BE0 gain path dollars | 24 | STABLE | median 0, band +-0.05, in band 100% of weeks, range 0 to 0 | last 6 median 0 (100% in own band) |
| NY PM | NP-BOND | BE0 stop-to-entry after the half | BE0 gain sign (path, gated mechanical tighten) | 24 | STABLE | mode off in 100% of weeks | last 6: 100% same |
| NY PM | NP-BOND | BE0 stop-to-entry after the half | tighten gate threshold exc_over_target above | 24 | STABLE | median 0.02, band +-0.05, in band 100% of weeks, range 0.02 to 0.02 | last 6 median 0.02 (100% in own band) |
| NY PM | NP-DELTA | BE0 stop-to-entry after the half | BE0 gain path dollars | 32 | WANDERING | median 0, band +-0.05, in band 25% of weeks, range -1.13e+04 to 8.18e+03 | last 6 median -264 (0% in own band) |
| NY PM | NP-DELTA | BE0 stop-to-entry after the half | BE0 gain sign (path, gated mechanical tighten) | 32 | WANDERING | mode off in 59% of weeks | last 6: 67% same |
| NY PM | NP-DELTA | BE0 stop-to-entry after the half | tighten gate threshold exc_over_target above | 32 | STABLE | median 0.02, band +-0.05, in band 100% of weeks, range 0.02 to 0.02 | last 6 median 0.02 (100% in own band) |
| NY PM | NP-DELTA | BOOK | x_first_profit_of_target | 32 | RECENT | median 1, band +-0.25, in band 53% of weeks, range 0.33 to 1 | last 6 median 0.835 (83% in own band) |
| NY PM | NP-DELTA | BOTH | gain_over_live_usd | 32 | WANDERING | median 9.82e+03, band +-2.46e+03, in band 28% of weeks, range 2.15e+03 to 2.38e+04 | last 6 median 9.82e+03 (67% in own band) |
| NY PM | NP-DELTA | CUT | c_open_against_R | 32 | WANDERING | mode none in 53% of weeks | last 6: 67% same |
| NY PM | NP-DOW | BE0 stop-to-entry after the half | BE0 gain path dollars | 27 | WANDERING | median 0, band +-0.05, in band 44% of weeks, range -1.02e+04 to 1.78e+04 | last 6 median 0 (67% in own band) |
| NY PM | NP-DOW | BE0 stop-to-entry after the half | BE0 gain sign (path, gated mechanical tighten) | 27 | STABLE | mode off in 74% of weeks | last 6: 100% same |
| NY PM | NP-DOW | BE0 stop-to-entry after the half | tighten gate threshold exc_over_target above | 27 | STABLE | median 0.02, band +-0.05, in band 100% of weeks, range 0.02 to 0.02 | last 6 median 0.02 (100% in own band) |
