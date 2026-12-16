# Does the early cut cut drawdown? Bare-path R with and without the cut (EX-LON v1, research only)

Definition (my assumption; the live cut's own exit R is not stored): the LOW cut sells half at the open R at the fire second and holds the other half to the bare exit: R with the cut = 0.5 x opR at the fire + 0.5 x bare R on fired trades, bare R otherwise; no costs. ALL trades of the session in the window are in the path (fired or not), in trading-day then entry-time order; days = trading days; weeks = ISO weeks. Max drawdown = largest peak-to-trough fall of the cumulative R path in trade order (positive number; smaller = better). "diff" = with cut minus without; interval = paired bootstrap of WEEKS (600 draws). Fires: Asia = the shipped h300s final-fit replay at the LOW vote lines since 2026-07-01 (the live rate, 799 fires on 1,883 trades), and the stored out-of-fold vote fires (lab) for the longer windows; London v1b, NY AM and NY PM = stored out-of-fold live fires at their LOW lines. Last six months = since 2026-06-10.

**Plain answer.** At a small mean cost the cut lowers the day-to-day swing and the single worst day, mostly in Asia; the max drawdown falls in the point estimates but the intervals mostly include zero. Asia (live replay, since 07-01, 24 weeks): mean R per trade -0.002 (-0.026 to +0.024), SD of daily R 7.34 -> 6.14 (-1.21; -1.65 to -0.71), worst day -14.85 -> -10.80 R (+4.06; +0.47 to +4.06), max drawdown 49.5 -> 34.3 R (-15.2; -24.2 to -1.1). Combined four sessions since 07-01: mean -0.004, SD of daily R 8.08 -> 7.08 (-1.00; -1.36 to -0.52), max drawdown 34.9 -> 29.1 R (-5.8; -15.9 to +0.6). London, NY AM and NY PM: mean cost 0.003 to 0.017 R per trade and no reliable change in drawdown (NY AM six months: +2.3 R, worse; NY PM -0.9 R, intervals include 0); only the SD of daily R in NY PM falls (-0.18; -0.25 to -0.11). The worst single trade does not change in any set (I did not check why). The worst week gets worse in the combined last six months (-0.8; interval -1.2 to +0.3). Caveats: the Asia live-replay is in-sample for 82 % of its trades; the drawdown intervals rest on 24 to 27 weeks and include 0 outside Asia; bootstrap of weeks keeps a week's internal order but reorders weeks.

| set | metric | without the cut | with the cut | diff | 95 % interval | trades / fired | days / weeks |
|---|---|---|---|---|---|---|---|
| Asia live replay since 2026-07-01 | mean R per trade | 0.059 | 0.056 | -0.002 | -0.026 to +0.024 | 1883 / 799 | 113 / 24 |
| Asia live replay since 2026-07-01 | worst trade R | -1.154 | -1.154 | +0.000 | +0.000 to +0.000 | 1883 / 799 | 113 / 24 |
| Asia live replay since 2026-07-01 | worst day sum R | -14.854 | -10.799 | +4.055 | +0.465 to +4.055 | 1883 / 799 | 113 / 24 |
| Asia live replay since 2026-07-01 | worst week sum R | -17.372 | -14.356 | +3.017 | -0.177 to +4.924 | 1883 / 799 | 113 / 24 |
| Asia live replay since 2026-07-01 | SD of daily R | 7.344 | 6.135 | -1.209 | -1.654 to -0.705 | 1883 / 799 | 113 / 24 |
| Asia live replay since 2026-07-01 | max drawdown R | 49.513 | 34.274 | -15.239 | -24.236 to -1.117 | 1883 / 799 | 113 / 24 |
| Asia OOF vote last six months | mean R per trade | 0.063 | 0.048 | -0.014 | -0.029 to +0.000 | 2196 / 809 | 128 / 27 |
| Asia OOF vote last six months | worst trade R | -1.154 | -1.154 | +0.000 | -0.011 to +0.000 | 2196 / 809 | 128 / 27 |
| Asia OOF vote last six months | worst day sum R | -14.854 | -11.732 | +3.122 | +0.929 to +3.980 | 2196 / 809 | 128 / 27 |
| Asia OOF vote last six months | worst week sum R | -17.372 | -15.622 | +1.750 | -0.493 to +2.891 | 2196 / 809 | 128 / 27 |
| Asia OOF vote last six months | SD of daily R | 7.421 | 6.339 | -1.083 | -1.406 to -0.719 | 2196 / 809 | 128 / 27 |
| Asia OOF vote last six months | max drawdown R | 49.513 | 45.121 | -4.392 | -14.271 to +3.605 | 2196 / 809 | 128 / 27 |
| Asia OOF vote pooled | mean R per trade | 0.083 | 0.069 | -0.014 | -0.022 to -0.006 | 7147 / 2133 | 610 / 124 |
| Asia OOF vote pooled | worst trade R | -1.254 | -1.254 | +0.000 | +0.000 to +0.000 | 7147 / 2133 | 610 / 124 |
| Asia OOF vote pooled | worst day sum R | -14.854 | -11.732 | +3.122 | +0.672 to +3.980 | 7147 / 2133 | 610 / 124 |
| Asia OOF vote pooled | worst week sum R | -27.249 | -22.648 | +4.601 | -0.493 to +4.601 | 7147 / 2133 | 610 / 124 |
| Asia OOF vote pooled | SD of daily R | 5.719 | 5.007 | -0.712 | -0.858 to -0.579 | 7147 / 2133 | 610 / 124 |
| Asia OOF vote pooled | max drawdown R | 49.512 | 45.121 | -4.392 | -14.566 to +4.863 | 7147 / 2133 | 610 / 124 |
| London v1b OOF last six months | mean R per trade | 0.046 | 0.043 | -0.003 | -0.007 to +0.002 | 680 / 62 | 121 / 27 |
| London v1b OOF last six months | worst trade R | -1.021 | -1.021 | +0.000 | +0.000 to +0.004 | 680 / 62 | 121 / 27 |
| London v1b OOF last six months | worst day sum R | -4.345 | -4.032 | +0.314 | -0.022 to +0.314 | 680 / 62 | 121 / 27 |
| London v1b OOF last six months | worst week sum R | -2.360 | -2.499 | -0.139 | -0.676 to +0.000 | 680 / 62 | 121 / 27 |
| London v1b OOF last six months | SD of daily R | 1.316 | 1.295 | -0.020 | -0.050 to +0.006 | 680 / 62 | 121 / 27 |
| London v1b OOF last six months | max drawdown R | 7.501 | 7.502 | +0.001 | -0.639 to +1.604 | 680 / 62 | 121 / 27 |
| NY AM LOW OOF last six months | mean R per trade | 0.090 | 0.083 | -0.007 | -0.016 to +0.002 | 1065 / 156 | 127 / 27 |
| NY AM LOW OOF last six months | worst trade R | -1.025 | -1.025 | +0.000 | +0.000 to +0.006 | 1065 / 156 | 127 / 27 |
| NY AM LOW OOF last six months | worst day sum R | -6.240 | -6.240 | +0.000 | -0.151 to +0.189 | 1065 / 156 | 127 / 27 |
| NY AM LOW OOF last six months | worst week sum R | -11.751 | -10.690 | +1.061 | -1.135 to +1.061 | 1065 / 156 | 127 / 27 |
| NY AM LOW OOF last six months | SD of daily R | 3.516 | 3.442 | -0.074 | -0.156 to +0.001 | 1065 / 156 | 127 / 27 |
| NY AM LOW OOF last six months | max drawdown R | 20.493 | 22.805 | +2.312 | -2.676 to +5.701 | 1065 / 156 | 127 / 27 |
| NY PM LOW OOF last six months | mean R per trade | 0.108 | 0.091 | -0.017 | -0.037 to -0.000 | 534 / 125 | 128 / 27 |
| NY PM LOW OOF last six months | worst trade R | -1.058 | -1.058 | +0.000 | +0.000 to +0.030 | 534 / 125 | 128 / 27 |
| NY PM LOW OOF last six months | worst day sum R | -3.835 | -3.606 | +0.229 | -0.210 to +0.959 | 534 / 125 | 128 / 27 |
| NY PM LOW OOF last six months | worst week sum R | -5.011 | -4.303 | +0.708 | -0.996 to +0.708 | 534 / 125 | 128 / 27 |
| NY PM LOW OOF last six months | SD of daily R | 2.062 | 1.882 | -0.180 | -0.254 to -0.111 | 534 / 125 | 128 / 27 |
| NY PM LOW OOF last six months | max drawdown R | 9.899 | 8.977 | -0.922 | -2.204 to +3.158 | 534 / 125 | 128 / 27 |
| Combined with Asia live replay since 2026-07-01 | mean R per trade | 0.066 | 0.062 | -0.004 | -0.018 to +0.010 | 3832 / 1094 | 115 / 24 |
| Combined with Asia live replay since 2026-07-01 | worst trade R | -1.154 | -1.154 | +0.000 | +0.000 to +0.000 | 3832 / 1094 | 115 / 24 |
| Combined with Asia live replay since 2026-07-01 | worst day sum R | -11.355 | -10.096 | +1.259 | +0.124 to +2.066 | 3832 / 1094 | 115 / 24 |
| Combined with Asia live replay since 2026-07-01 | worst week sum R | -20.938 | -19.289 | +1.650 | -0.890 to +3.906 | 3832 / 1094 | 115 / 24 |
| Combined with Asia live replay since 2026-07-01 | SD of daily R | 8.084 | 7.082 | -1.002 | -1.359 to -0.519 | 3832 / 1094 | 115 / 24 |
| Combined with Asia live replay since 2026-07-01 | max drawdown R | 34.887 | 29.052 | -5.835 | -15.880 to +0.603 | 3832 / 1094 | 115 / 24 |
| Combined 4 sessions (Asia lab OOF) last six months | mean R per trade | 0.072 | 0.061 | -0.011 | -0.020 to -0.002 | 4475 / 1152 | 130 / 27 |
| Combined 4 sessions (Asia lab OOF) last six months | worst trade R | -1.154 | -1.154 | +0.000 | -0.011 to +0.000 | 4475 / 1152 | 130 / 27 |
| Combined 4 sessions (Asia lab OOF) last six months | worst day sum R | -11.355 | -10.378 | +0.977 | -0.290 to +1.574 | 4475 / 1152 | 130 / 27 |
| Combined 4 sessions (Asia lab OOF) last six months | worst week sum R | -20.938 | -21.746 | -0.808 | -1.206 to +0.300 | 4475 / 1152 | 130 / 27 |
| Combined 4 sessions (Asia lab OOF) last six months | SD of daily R | 8.124 | 7.249 | -0.874 | -1.158 to -0.567 | 4475 / 1152 | 130 / 27 |
| Combined 4 sessions (Asia lab OOF) last six months | max drawdown R | 34.887 | 30.804 | -4.083 | -9.882 to +3.398 | 4475 / 1152 | 130 / 27 |
| Combined 4 sessions (Asia lab OOF) pooled | mean R per trade | 0.073 | 0.065 | -0.008 | -0.012 to -0.004 | 17076 / 3549 | 612 / 124 |
| Combined 4 sessions (Asia lab OOF) pooled | worst trade R | -1.254 | -1.254 | +0.000 | +0.000 to +0.000 | 17076 / 3549 | 612 / 124 |
| Combined 4 sessions (Asia lab OOF) pooled | worst day sum R | -17.744 | -15.751 | +1.993 | -0.698 to +1.993 | 17076 / 3549 | 612 / 124 |
| Combined 4 sessions (Asia lab OOF) pooled | worst week sum R | -34.136 | -28.568 | +5.567 | -2.703 to +5.567 | 17076 / 3549 | 612 / 124 |
| Combined 4 sessions (Asia lab OOF) pooled | SD of daily R | 6.817 | 6.200 | -0.617 | -0.743 to -0.498 | 17076 / 3549 | 612 / 124 |
| Combined 4 sessions (Asia lab OOF) pooled | max drawdown R | 51.261 | 44.338 | -6.923 | -13.401 to +3.006 | 17076 / 3549 | 612 / 124 |

Files: /mnt/l2/l2vast/_work_exlon/CUT_DRAWDOWN.csv (all sets, pooled windows included), CUT_DD_TRADES.parquet (per-trade R with and without the cut); scripts cut_dd.py, dd_metrics.py.
