# V2_BASE_RATE_DRIFT_BY_MONTH_EXGATE_v1 (EX-GATE; relay note 1135Z allowed job; descriptive only: no sweep, no cut, no replay)
Source: the V2b entry tables (EXGATE_V2B_ENTRY_TABLE_<SESSION>_v1.parquet: bare replay labels, exit counted, roll-day trades out). Per session and month: the number of trades, and the rates of FULL STOP, STRAIGHT-TO-STOP (ends at the stop, best below +0.2 R) and REACHES TARGET (the Target fills; counted among trades that have a target, n shown), each with the 5th to 95th percentile band of a monthly rate if the true rate were the session's pooled rate over all months (binomial at the month's n); a star marks a month outside its band. The last month of data (December 2026) is partial (to about 12-09/10). Months are entry ET months; Asia entries on the last evening of a month belong to that month (the night-label month differs by a day for a few trades).
## Plain description (the Asia full-stop step)
Asia: the full-stop rate sat near 0.15-0.20 for 2024 (0.146 for the year) and 2025 (0.189), with single months between 0.07 and 0.30 (Mar-Apr 2025 0.27-0.30), then in 2026 it moved up: Jan 0.20 and Feb 0.26 are still near the old level, Mar 0.32, Apr 0.18 (one low month), and every month from May 2026 is at or above 0.30 (May 0.33, Jun 0.34, Jul 0.36, Aug 0.30, Sep 0.31, Oct 0.35, Nov 0.43, Dec 0.39 on 92 trades). The 2026 rate is 0.322 against 0.146 in 2024 and 0.189 in 2025; the first 60% of trades (to 2026-03-29) 0.193, the last 40% 0.337. Is it a step or a trend? The best single break is between Jan and Feb 2026: 0.177 before, 0.330 after (it explains 63% of the variance of the monthly series, a straight line explains 59%): the two descriptions cannot be told apart on 31 months. What the months show is a rise between Feb and May 2026 into a new level near 0.30-0.36 which held for six months, then a further rise in Nov-Dec to 0.39-0.43, so it looks like a step followed by a second leg rather than a smooth drift. The straight-to-stop rate moved with it (0.087 in January, 0.14 in Sep, 0.19 in Nov, 0.22 in Dec against a pooled 0.096): the added full stops are largely trades that never went green. The reaches-Target rate rose too (0.156 in January to 0.23-0.28 in Mar-Jul, Oct, Nov): more trades end at an extreme (more full stops and more Targets); I did not test whether that is a volatility regime, it is only what the rates show. The number of Asia trades per month varied between 224 and 487 in 2026 (231 and 244 in Jan-Feb, 371 in Mar, 487 in Jul) without a clean growth. London: full stop 0.046 (2024), 0.077 (2025), 0.099 (2026); a weak upward drift (the best break, Jun 2026, 0.072 to 0.111, explains 13% of the variance: not a clean step); a single month on few trades is noisy (see its table). NY PM: 0.225, 0.246, 0.315; best break Feb 2026, 0.240 before and 0.321 after (step 24% of the variance against 12% for a line): a step in early 2026, like Asia but smaller. NY AM: 0.256 before and 0.319 after the Feb 2026 break (23% against 10%): the same step. All three sessions with a sizeable stop rate moved up together around Feb 2026, which points to the market regime and not to a book. Descriptive only: no cause is tested here.

## Asia (roll-day trades out; last 12 months of data 202601 .. 202612; band = 5th to 95th percentile of the monthly rate if the true rate were the session pooled rate over all months; * = outside the band)
Pooled rates (all months): full stop 0.251, straight-to-stop 0.096, reaches Target 0.175.
| month | trades | full stop (band) | straight-to-stop (band) | reaches Target (n with a target; band) |
|---|---|---|---|---|
| 202601 | 231 | 0.203 (0.20-0.30) | 0.087 (0.06-0.13) | 0.156 (0.13-0.22) n=199 |
| 202602 | 244 | 0.262 (0.20-0.30) | 0.102 (0.07-0.13) | 0.181 (0.13-0.22) n=210 |
| 202603 | 371 | 0.318* (0.21-0.29) | 0.097 (0.07-0.12) | 0.236* (0.14-0.21) n=313 |
| 202604 | 224 | 0.183* (0.21-0.30) | 0.062 (0.06-0.13) | 0.203 (0.13-0.22) n=187 |
| 202605 | 296 | 0.331* (0.21-0.29) | 0.095 (0.07-0.12) | 0.234* (0.14-0.21) n=256 |
| 202606 | 424 | 0.342* (0.22-0.29) | 0.101 (0.07-0.12) | 0.253* (0.14-0.21) n=364 |
| 202607 | 487 | 0.363* (0.22-0.28) | 0.113 (0.07-0.12) | 0.232* (0.14-0.21) n=422 |
| 202608 | 301 | 0.296* (0.21-0.29) | 0.090 (0.07-0.12) | 0.189 (0.14-0.21) n=254 |
| 202609 | 293 | 0.314* (0.21-0.29) | 0.140* (0.07-0.13) | 0.172 (0.14-0.22) n=244 |
| 202610 | 350 | 0.346* (0.21-0.29) | 0.126* (0.07-0.12) | 0.232* (0.14-0.21) n=298 |
| 202611 | 346 | 0.431* (0.21-0.29) | 0.191* (0.07-0.12) | 0.283* (0.14-0.21) n=318 |
| 202612 | 92 | 0.391* (0.17-0.33) | 0.217* (0.04-0.15) | 0.264* (0.11-0.24) n=91 |

## London (roll-day trades out; last 12 months of data 202601 .. 202612; band = 5th to 95th percentile of the monthly rate if the true rate were the session pooled rate over all months; * = outside the band)
Pooled rates (all months): full stop 0.082, straight-to-stop 0.047, reaches Target 0.378.
| month | trades | full stop (band) | straight-to-stop (band) | reaches Target (n with a target; band) |
|---|---|---|---|---|
| 202601 | 96 | 0.083 (0.04-0.14) | 0.031 (0.01-0.08) | 0.482 (0.27-0.48) n=56 |
| 202602 | 98 | 0.082 (0.04-0.13) | 0.061 (0.01-0.08) | 0.386 (0.25-0.50) n=44 |
| 202603 | 175 | 0.126* (0.05-0.12) | 0.074 (0.02-0.07) | 0.453 (0.29-0.47) n=86 |
| 202604 | 119 | 0.050 (0.04-0.13) | 0.042 (0.02-0.08) | 0.449 (0.29-0.48) n=69 |
| 202605 | 137 | 0.066 (0.04-0.12) | 0.044 (0.02-0.08) | 0.457 (0.29-0.47) n=70 |
| 202606 | 145 | 0.117 (0.05-0.12) | 0.083* (0.02-0.08) | 0.425 (0.29-0.47) n=73 |
| 202607 | 129 | 0.109 (0.05-0.12) | 0.054 (0.02-0.08) | 0.500* (0.29-0.47) n=66 |
| 202608 | 106 | 0.104 (0.04-0.13) | 0.066 (0.02-0.08) | 0.433 (0.28-0.48) n=60 |
| 202609 | 151 | 0.086 (0.05-0.12) | 0.053 (0.02-0.08) | 0.417 (0.29-0.46) n=84 |
| 202610 | 140 | 0.079 (0.04-0.12) | 0.050 (0.02-0.08) | 0.377 (0.28-0.48) n=61 |
| 202611 | 36 | 0.278* (0.03-0.17) | 0.250* (0.00-0.11) | 0.560* (0.24-0.52) n=25 |
| 202612 | 16 | 0.250* (0.00-0.19) | 0.000 (0.00-0.12) | 0.600 (0.20-0.60) n=15 |

## NY PM (roll-day trades out; last 12 months of data 202601 .. 202612; band = 5th to 95th percentile of the monthly rate if the true rate were the session pooled rate over all months; * = outside the band)
Pooled rates (all months): full stop 0.268, straight-to-stop 0.112, reaches Target 0.408.
| month | trades | full stop (band) | straight-to-stop (band) | reaches Target (n with a target; band) |
|---|---|---|---|---|
| 202601 | 100 | 0.260 (0.20-0.34) | 0.130 (0.06-0.17) | 0.377 (0.30-0.51) n=69 |
| 202602 | 89 | 0.348 (0.19-0.35) | 0.146 (0.06-0.17) | 0.462 (0.29-0.52) n=52 |
| 202603 | 100 | 0.400* (0.20-0.34) | 0.150 (0.06-0.17) | 0.439 (0.30-0.52) n=66 |
| 202604 | 87 | 0.287 (0.20-0.34) | 0.126 (0.06-0.17) | 0.442 (0.29-0.52) n=52 |
| 202605 | 94 | 0.255 (0.19-0.34) | 0.149 (0.06-0.17) | 0.456 (0.30-0.51) n=57 |
| 202606 | 103 | 0.301 (0.19-0.34) | 0.136 (0.06-0.17) | 0.515 (0.30-0.52) n=66 |
| 202607 | 102 | 0.363* (0.20-0.34) | 0.137 (0.06-0.17) | 0.493 (0.30-0.51) n=69 |
| 202608 | 83 | 0.325 (0.19-0.35) | 0.157 (0.06-0.17) | 0.473 (0.29-0.51) n=55 |
| 202609 | 104 | 0.212 (0.20-0.34) | 0.067 (0.07-0.16) | 0.431 (0.32-0.50) n=72 |
| 202610 | 106 | 0.321 (0.20-0.34) | 0.113 (0.07-0.16) | 0.473 (0.31-0.50) n=74 |
| 202611 | 51 | 0.471* (0.18-0.37) | 0.157 (0.04-0.20) | 0.500 (0.28-0.52) n=46 |
| 202612 | 15 | 0.333 (0.07-0.47) | 0.067 (0.00-0.27) | 0.600 (0.20-0.60) n=15 |

## NY AM (roll-day trades out; last 12 months of data 202601 .. 202612; band = 5th to 95th percentile of the monthly rate if the true rate were the session pooled rate over all months; * = outside the band)
Pooled rates (all months): full stop 0.283, straight-to-stop 0.122, reaches Target 0.536.
| month | trades | full stop (band) | straight-to-stop (band) | reaches Target (n with a target; band) |
|---|---|---|---|---|
| 202601 | 177 | 0.271 (0.23-0.34) | 0.102 (0.08-0.16) | 0.561 (0.47-0.60) n=139 |
| 202602 | 198 | 0.308 (0.23-0.34) | 0.101 (0.09-0.16) | 0.623* (0.47-0.60) n=162 |
| 202603 | 194 | 0.376* (0.23-0.34) | 0.124 (0.08-0.16) | 0.568 (0.47-0.60) n=155 |
| 202604 | 177 | 0.288 (0.23-0.34) | 0.141 (0.08-0.16) | 0.507 (0.47-0.60) n=144 |
| 202605 | 194 | 0.268 (0.23-0.34) | 0.108 (0.08-0.16) | 0.627* (0.47-0.60) n=158 |
| 202606 | 226 | 0.319 (0.23-0.33) | 0.133 (0.09-0.16) | 0.668* (0.48-0.59) n=187 |
| 202607 | 220 | 0.382* (0.23-0.33) | 0.141 (0.09-0.16) | 0.549 (0.48-0.60) n=182 |
| 202608 | 188 | 0.319 (0.23-0.34) | 0.165* (0.09-0.16) | 0.523 (0.47-0.60) n=151 |
| 202609 | 177 | 0.249 (0.23-0.34) | 0.124 (0.08-0.16) | 0.536 (0.46-0.61) n=140 |
| 202610 | 176 | 0.335 (0.23-0.34) | 0.131 (0.08-0.16) | 0.576 (0.47-0.60) n=139 |
| 202611 | 109 | 0.339 (0.21-0.36) | 0.147 (0.07-0.17) | 0.670* (0.45-0.63) n=91 |
| 202612 | 38 | 0.342 (0.16-0.39) | 0.211 (0.05-0.21) | 0.636 (0.39-0.67) n=33 |
