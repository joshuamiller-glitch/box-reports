# EX_GUARD QUICK TABLE (1740Z item 6): the two best settings found, all-day joint on the true v47 rows (NY AM TL3_DX_NY_SBK4_K1T30 + Asia TL3_DX_AS_LATE_off + NY PM TL3_DX_NP_SBK2_F2 + London TL3_DX_LO_EXJ_V47 + v47 IR sleeve)

### NY-FIB: same-side-loss skip 2 -> 3 (TL3_DX_NY_EXG_FIB_g3_only) vs base (all-day joint on the true v47 rows; income / maxDD / worst week / worst day)

| window | base | setting | diff income |
|---|---|---|---|
| L3M | $539,573 / -$51,205 / -$26,664 / -$34,087 | $541,354 / -$48,149 / -$17,159 / -$34,087 | $1,782 |
| L6M | $1,738,397 / -$51,205 / -$26,664 / -$34,087 | $1,743,773 / -$48,149 / -$26,436 / -$34,087 | $5,376 |
| 2026 | $2,031,044 / -$99,266 / -$67,695 / -$55,054 | $2,025,268 / -$106,317 / -$74,746 / -$65,139 | -$5,777 |
| ALL | $4,790,456 / -$99,266 / -$67,695 / -$55,054 | $4,796,184 / -$106,317 / -$74,746 / -$65,139 | $5,728 |
| EARLIER | $2,345,270 / -$84,849 / -$51,282 / -$38,339 | $2,354,979 / -$86,814 / -$49,159 / -$38,339 | $9,709 |
| LATER | $2,445,186 / -$99,266 / -$67,695 / -$55,054 | $2,441,205 / -$106,317 / -$74,746 / -$65,139 | -$3,981 |

Random control (same non-zero daily differences, 118 days, signs flipped at random 5,000x): observed income difference $5,728, share of random draws >= observed 46%; same differences placed on random days 300x: max-DD -$106,317 observed vs random median -$99,266 (share of random draws with DD shallower than observed 97%).

Walk-forward on the choice (every 14 days from 2024-04, trailing 6M: take the setting if its income >= 95% of base and its drawdown no deeper, else base): WF $4,170,699 / -$106,317 / -$74,746 / -$55,054 vs base $4,201,242 / -$99,266 / -$67,695 / -$55,054 vs always-setting $4,199,416 / -$106,317 / -$74,746 / -$65,139 (income / DD / worst week / worst day); the setting is chosen in 54% of the periods; WF income >= base in 81% of periods INCLUDING ties (periods where base was kept); among the 24 periods where WF differs from base it is higher in 46% (gate 58%: FAIL); setting alone >= base in 69% of 2-week periods.

### NY-FIB: same-side-loss skip OFF (TL3_DX_NY_EXG_FIB_goff_only) vs base (all-day joint on the true v47 rows; income / maxDD / worst week / worst day)

| window | base | setting | diff income |
|---|---|---|---|
| L3M | $539,573 / -$51,205 / -$26,664 / -$34,087 | $541,354 / -$48,149 / -$17,159 / -$34,087 | $1,782 |
| L6M | $1,738,397 / -$51,205 / -$26,664 / -$34,087 | $1,743,773 / -$48,149 / -$26,436 / -$34,087 | $5,376 |
| 2026 | $2,031,044 / -$99,266 / -$67,695 / -$55,054 | $2,018,450 / -$106,317 / -$74,746 / -$65,139 | -$12,594 |
| ALL | $4,790,456 / -$99,266 / -$67,695 / -$55,054 | $4,799,127 / -$106,317 / -$74,746 / -$65,139 | $8,671 |
| EARLIER | $2,345,270 / -$84,849 / -$51,282 / -$38,339 | $2,364,740 / -$88,808 / -$49,159 / -$38,339 | $19,470 |
| LATER | $2,445,186 / -$99,266 / -$67,695 / -$55,054 | $2,434,387 / -$106,317 / -$74,746 / -$65,139 | -$10,799 |

Random control (same non-zero daily differences, 119 days, signs flipped at random 5,000x): observed income difference $8,671, share of random draws >= observed 44%; same differences placed on random days 300x: max-DD -$106,317 observed vs random median -$99,266 (share of random draws with DD shallower than observed 96%).

Walk-forward on the choice (every 14 days from 2024-04, trailing 6M: take the setting if its income >= 95% of base and its drawdown no deeper, else base): WF $4,167,723 / -$106,317 / -$74,746 / -$55,054 vs base $4,201,242 / -$99,266 / -$67,695 / -$55,054 vs always-setting $4,195,865 / -$106,317 / -$74,746 / -$65,139 (income / DD / worst week / worst day); the setting is chosen in 54% of the periods; WF income >= base in 84% of periods INCLUDING ties (periods where base was kept); among the 24 periods where WF differs from base it is higher in 54% (gate 58%: FAIL); setting alone >= base in 72% of 2-week periods.

### AS-NR7: same-side-loss skip 1 -> 2 (TL3_DX_AS_EXG_NR7_IR_g2_only) vs base (all-day joint on the true v47 rows; income / maxDD / worst week / worst day)

| window | base | setting | diff income |
|---|---|---|---|
| L3M | $539,573 / -$51,205 / -$26,664 / -$34,087 | $575,481 / -$57,043 / -$29,753 / -$36,466 | $35,908 |
| L6M | $1,738,397 / -$51,205 / -$26,664 / -$34,087 | $1,741,010 / -$57,043 / -$37,186 / -$40,796 | $2,614 |
| 2026 | $2,031,044 / -$99,266 / -$67,695 / -$55,054 | $2,066,758 / -$94,195 / -$63,693 / -$55,054 | $35,714 |
| ALL | $4,790,456 / -$99,266 / -$67,695 / -$55,054 | $4,847,330 / -$94,195 / -$63,693 / -$55,054 | $56,874 |
| EARLIER | $2,345,270 / -$84,849 / -$51,282 / -$38,339 | $2,360,975 / -$80,279 / -$51,282 / -$40,859 | $15,705 |
| LATER | $2,445,186 / -$99,266 / -$67,695 / -$55,054 | $2,486,355 / -$94,195 / -$63,693 / -$55,054 | $41,169 |

Random control (same non-zero daily differences, 415 days, signs flipped at random 5,000x): observed income difference $56,874, share of random draws >= observed 25%; same differences placed on random days 300x: max-DD -$94,195 observed vs random median -$99,357 (share of random draws with DD shallower than observed 5%).

Walk-forward on the choice (every 14 days from 2024-04, trailing 6M: take the setting if its income >= 95% of base and its drawdown no deeper, else base): WF $4,240,531 / -$99,266 / -$67,695 / -$55,054 vs base $4,201,242 / -$99,266 / -$67,695 / -$55,054 vs always-setting $4,269,083 / -$94,195 / -$63,693 / -$55,054 (income / DD / worst week / worst day); the setting is chosen in 66% of the periods; WF income >= base in 75% of periods INCLUDING ties (periods where base was kept); among the 45 periods where WF differs from base it is higher in 62% (gate 58%: PASS); setting alone >= base in 63% of 2-week periods.