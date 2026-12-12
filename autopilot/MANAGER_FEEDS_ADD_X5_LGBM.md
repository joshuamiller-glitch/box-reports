# FEEDS-ADD WITH THE 5-SECOND READINGS (EX-LON, 12 Dec 2026; EX-GATE LABELS_v6 x5_ columns; Asia + London, 32 weeks where the x5 columns exist; pre-half decision: target = the trade never reaches 0.5 T; at t seconds after the fill; readings side-signed (returns, flow, divergence; extremes mapped to favourable / adverse); own readings = excursion over stop, best so far, pullback, book, session, side; ADD = change in 8-fold week-grouped CV AUC of a LightGBM model when the group is added; shuffle band = 5th-95th percentile of ADD with the group rows permuted (10 shuffles); alone AUC = best single column of the group (sign-agnostic); n = trades with the group present; coverage: NQ and ES / RTY / CL / ZN to 26 Oct (YM in the recent weeks; ZN / CL partial after 12 Oct); internals off)

## t = 60 s: 2444 trades, never share 0.48
| group | n with data | alone AUC (best column) | ADD (CV AUC) | shuffle band | outside |
|---|---|---|---|---|---|
| NQ_flow (delta15/30/60, pace30, big30) | 2301 | 0.591 | +0.0040 | -0.0059 to +0.0047 | no |
| NQ_price (ret15/30/60, up/dn60/300) | 2301 | 0.622 | -0.0057 | -0.0057 to +0.0050 | YES |
| ES (5-second returns, extremes, divergence vs NQ, flow) | 2300 | 0.620 | -0.0076 | -0.0135 to -0.0017 | no |
| RTY (5-second returns, extremes, divergence vs NQ, flow) | 2293 | 0.596 | -0.0119 | -0.0159 to -0.0003 | no |
| YM (5-second returns, extremes, divergence vs NQ) | 1337 | 0.575 | -0.0181 | -0.0254 to -0.0028 | no |
| CL (5-second returns, extremes, divergence vs NQ) | 1986 | 0.561 | -0.0111 | -0.0128 to +0.0016 | no |
| ZN (5-second returns, extremes, divergence vs NQ) | 1894 | 0.536 | -0.0085 | -0.0139 to -0.0043 | no |

## t = 120 s: 2378 trades, never share 0.48
| group | n with data | alone AUC (best column) | ADD (CV AUC) | shuffle band | outside |
|---|---|---|---|---|---|
| NQ_flow (delta15/30/60, pace30, big30) | 2253 | 0.604 | -0.0005 | -0.0049 to +0.0043 | no |
| NQ_price (ret15/30/60, up/dn60/300) | 2253 | 0.634 | -0.0014 | -0.0072 to -0.0003 | no |
| ES (5-second returns, extremes, divergence vs NQ, flow) | 2252 | 0.621 | -0.0004 | -0.0148 to +0.0002 | no |
| RTY (5-second returns, extremes, divergence vs NQ, flow) | 2243 | 0.603 | -0.0094 | -0.0129 to -0.0028 | no |
| YM (5-second returns, extremes, divergence vs NQ) | 1292 | 0.580 | -0.0182 | -0.0219 to -0.0051 | no |
| CL (5-second returns, extremes, divergence vs NQ) | 1945 | 0.558 | -0.0089 | -0.0119 to -0.0005 | no |
| ZN (5-second returns, extremes, divergence vs NQ) | 1858 | 0.551 | -0.0028 | -0.0142 to +0.0005 | no |

## t = 300 s: 2189 trades, never share 0.48
| group | n with data | alone AUC (best column) | ADD (CV AUC) | shuffle band | outside |
|---|---|---|---|---|---|
| NQ_flow (delta15/30/60, pace30, big30) | 2092 | 0.608 | -0.0066 | -0.0064 to -0.0010 | YES |
| NQ_price (ret15/30/60, up/dn60/300) | 2092 | 0.682 | -0.0093 | -0.0085 to -0.0035 | YES |
| ES (5-second returns, extremes, divergence vs NQ, flow) | 2088 | 0.666 | -0.0113 | -0.0137 to -0.0070 | no |
| RTY (5-second returns, extremes, divergence vs NQ, flow) | 2075 | 0.638 | -0.0135 | -0.0115 to -0.0079 | YES |
| YM (5-second returns, extremes, divergence vs NQ) | 1156 | 0.634 | -0.0242 | -0.0252 to -0.0127 | no |
| CL (5-second returns, extremes, divergence vs NQ) | 1805 | 0.559 | -0.0121 | -0.0124 to -0.0036 | no |
| ZN (5-second returns, extremes, divergence vs NQ) | 1716 | 0.547 | -0.0081 | -0.0103 to -0.0007 | no |