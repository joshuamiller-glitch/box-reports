# FEEDS-ADD TABLE, ASIA AND LONDON (EX-LON, 12 Dec 2026; MANAGER_FEEDS_ADD_ASIA.md). LEVEL: 1-MINUTE bars (ES, YM, RTY, 6J, CL, ZN, ZB, side-signed 2- and 5-minute returns, last completed minute at the entry); internals off in Asia / London; the 5-SECOND futures readings are NOT tested (no 5-second futures on the box files used; EX-GATE v6 x5_ columns not present in the week files). SAMPLE: the live week 7-10 Dec (11 Dec has no futures columns), Asia + London trades with futures data, at the decision second t; target = the trade never reaches 0.5 T (the pre-half decision); alone AUC = max(AUC, 1 - AUC) of the feed by itself; ADD = change in 5-fold cross-validated AUC of a logistic model on the own readings (excursion over stop, best so far, pullback) when the feed is added; SHUFFLE BAND = 5th-95th percentile of ADD with the feed column permuted (150 shuffles); n = trades. WARNING: the futures columns are constants per trade (read at the fill), so they carry the market state at entry, not a reading that updates in the trade; 40-70 trades per cell: very little power: an ADD inside the band is NOTHING; a value outside the band is a lead.

## Asia+London, t = 30 s: n = 57 trades, never-reach-0.5T share 0.44; own-readings CV AUC 0.526
| feed (1-minute, side-signed) | n with data | alone AUC | ADD | shuffle band | outside band |
|---|---|---|---|---|---|
| ES_ret5m | 57 | 0.583 | -0.010 | -0.187 to +0.096 | no |
| ES_ret2m | 57 | 0.532 | -0.094 | -0.217 to +0.071 | no |
| YM_ret5m | 57 | 0.521 | -0.007 | -0.183 to +0.081 | no |
| YM_ret2m | 56 | 0.514 | +0.001 | -0.067 to +0.185 | no |
| RTY_ret5m | 57 | 0.572 | -0.039 | -0.206 to +0.064 | no |
| RTY_ret2m | 56 | 0.511 | -0.016 | -0.083 to +0.139 | no |
| 6J_ret5m | 55 | 0.501 | -0.009 | -0.053 to +0.208 | no |
| 6J_ret2m | 51 | 0.580 | +0.035 | -0.088 to +0.111 | no |
| CL_ret5m | 56 | 0.519 | -0.041 | -0.081 to +0.207 | no |
| CL_ret2m | 57 | 0.547 | +0.069 | -0.181 to +0.085 | no |
| ZN_ret5m | 49 | 0.531 | +0.024 | -0.072 to +0.095 | no |
| ZN_ret2m | 51 | 0.519 | -0.042 | -0.086 to +0.134 | no |
| ZB_ret5m | 43 | 0.572 | +0.066 | -0.180 to +0.153 | no |
| ZB_ret2m | 43 | 0.632 | +0.110 | -0.163 to +0.096 | YES |

## Asia+London, t = 60 s: n = 52 trades, never-reach-0.5T share 0.38; own-readings CV AUC 0.641
| feed (1-minute, side-signed) | n with data | alone AUC | ADD | shuffle band | outside band |
|---|---|---|---|---|---|
| ES_ret5m | 52 | 0.620 | -0.052 | -0.102 to +0.065 | no |
| ES_ret2m | 52 | 0.666 | +0.034 | -0.099 to +0.060 | no |
| YM_ret5m | 51 | 0.536 | -0.053 | -0.090 to +0.060 | no |
| YM_ret2m | 50 | 0.547 | -0.042 | -0.053 to +0.079 | no |
| RTY_ret5m | 50 | 0.586 | -0.080 | -0.093 to +0.073 | no |
| RTY_ret2m | 50 | 0.598 | -0.007 | -0.111 to +0.065 | no |
| 6J_ret5m | 49 | 0.520 | -0.030 | -0.084 to +0.096 | no |
| 6J_ret2m | 45 | 0.599 | -0.002 | -0.077 to +0.094 | no |
| CL_ret5m | 51 | 0.544 | -0.026 | -0.109 to +0.040 | no |
| CL_ret2m | 51 | 0.520 | -0.024 | -0.103 to +0.054 | no |
| ZN_ret5m | 39 | 0.574 | +0.050 | -0.074 to +0.183 | no |
| ZN_ret2m | 46 | 0.650 | -0.025 | -0.099 to +0.077 | no |
| ZB_ret5m | 41 | 0.573 | -0.016 | -0.074 to +0.122 | no |
| ZB_ret2m | 39 | 0.531 | -0.032 | -0.098 to +0.064 | no |

## Asia+London, t = 120 s: n = 49 trades, never-reach-0.5T share 0.37; own-readings CV AUC 0.620
| feed (1-minute, side-signed) | n with data | alone AUC | ADD | shuffle band | outside band |
|---|---|---|---|---|---|
| ES_ret5m | 49 | 0.648 | -0.075 | -0.101 to +0.045 | no |
| ES_ret2m | 49 | 0.688 | -0.002 | -0.100 to +0.070 | no |
| YM_ret5m | 49 | 0.583 | -0.075 | -0.100 to +0.041 | no |
| YM_ret2m | 49 | 0.596 | -0.005 | -0.101 to +0.063 | no |
| RTY_ret5m | 48 | 0.614 | -0.167 | -0.074 to +0.080 | YES |
| RTY_ret2m | 48 | 0.578 | -0.032 | -0.098 to +0.063 | no |
| 6J_ret5m | 47 | 0.570 | +0.067 | -0.095 to +0.082 | no |
| 6J_ret2m | 47 | 0.545 | +0.000 | -0.102 to +0.089 | no |
| CL_ret5m | 49 | 0.573 | -0.011 | -0.085 to +0.064 | no |
| CL_ret2m | 48 | 0.566 | -0.127 | -0.073 to +0.082 | YES |
| ZN_ret5m | 41 | 0.554 | -0.045 | -0.113 to +0.077 | no |
| ZN_ret2m | 43 | 0.642 | -0.038 | -0.087 to +0.072 | no |
| ZB_ret5m | 37 | 0.554 | +0.000 | -0.116 to +0.055 | no |
| ZB_ret2m | 38 | 0.668 | -0.058 | -0.109 to +0.067 | no |