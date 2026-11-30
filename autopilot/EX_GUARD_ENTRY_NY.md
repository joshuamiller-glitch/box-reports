# EX_GUARD_ENTRY_NY: states at ENTRY vs becoming a full stop (1740Z item 5), NY-FIB on TL3_DX_NY_SBK4_K1T30, 3481 trades, 481 full stops (14%)

positive = against the trade direction at the entry second; AUC 0.5 = none.

| state | mean (full stops) | mean (others) | AUC |
|---|---|---|---|
| speed300 | -36.370 | -22.276 | 0.406 |
| tape60 | 0.015 | 0.046 | 0.415 |
| mins_since_open | 606.139 | 620.304 | 0.422 |
| es_z | -0.890 | -0.588 | 0.432 |
| ha60_run | 0.563 | 0.805 | 0.434 |
| speed60 | 0.148 | 5.403 | 0.442 |
| volexp | 1.678 | 1.738 | 0.454 |
| tape300 | -0.029 | -0.021 | 0.456 |
| rty_z | -0.502 | -0.319 | 0.458 |
| pull60 | 1.218 | 1.254 | 0.468 |
| aggr_run | 1.936 | 2.170 | 0.478 |
| own_thin | -0.087 | -0.102 | 0.521 |
| imb5 | -0.042 | -0.046 | 0.512 |
| ha300_run | 0.593 | 0.493 | 0.510 |

Walk-forward (ridge on net per trade from the entry states, refit 14 days, test from 2024-04, 3087 trades): skip a trade when predicted net < threshold; saving = - net of the skipped trades (half size: half of it).
| skip when predicted net < | trades skipped | stops skipped | winners skipped | saving if skipped | saving if half size |
|---|---|---|---|---|---|
| $0 | 750 | 99 | 531 | -$178,403 | -$89,202 |
| $-500 | 129 | 17 | 99 | -$95,577 | -$47,789 |
| $-1000 | 36 | 4 | 30 | -$45,969 | -$22,984 |
| $-2000 | 7 | 2 | 5 | $5,265 | $2,633 |

Random control: 750 trades skipped at random: saving median -$252,790, 95th pct -$75,113; the rule at 0 saved -$178,403 (74% of random draws lower).