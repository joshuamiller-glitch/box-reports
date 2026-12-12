# FEEDS-ADD WITH THE 5-SECOND READINGS (EX-LON, 12 Dec 2026; EX-GATE LABELS_v6 x5_ columns; Asia + London, 32 weeks where the x5 columns exist; pre-half decision: target = the trade never reaches 0.5 T; at t seconds after the fill; readings side-signed (returns, flow, divergence; extremes mapped to favourable / adverse); own readings = excursion over stop, best so far, pullback, book, session, side; ADD = change in 8-fold week-grouped CV AUC of a logistic model when the group is added; shuffle band = 5th-95th percentile of ADD with the group rows permuted (30 shuffles); alone AUC = best single column of the group (sign-agnostic); n = trades with the group present; coverage: NQ and ES / RTY / CL / ZN to 26 Oct (YM in the recent weeks; ZN / CL partial after 12 Oct); internals off)

## t = 60 s: 2444 trades, never share 0.48
| group | n with data | alone AUC (best column) | ADD (CV AUC) | shuffle band | outside |
|---|---|---|---|---|---|
| NQ_flow (delta15/30/60, pace30, big30) | 2301 | 0.591 | +0.0036 | -0.0043 to +0.0002 | YES |
| NQ_price (ret15/30/60, up/dn60/300) | 2301 | 0.622 | +0.0063 | -0.0090 to -0.0012 | YES |
| ES (5-second returns, extremes, divergence vs NQ, flow) | 2300 | 0.620 | -0.0025 | -0.0098 to +0.0008 | no |
| RTY (5-second returns, extremes, divergence vs NQ, flow) | 2293 | 0.596 | -0.0041 | -0.0100 to -0.0017 | no |
| YM (5-second returns, extremes, divergence vs NQ) | 1337 | 0.575 | -0.0080 | -0.0143 to +0.0038 | no |
| CL (5-second returns, extremes, divergence vs NQ) | 1986 | 0.561 | -0.0043 | -0.0086 to +0.0009 | no |
| ZN (5-second returns, extremes, divergence vs NQ) | 1894 | 0.536 | +0.0019 | -0.0071 to -0.0004 | YES |

## t = 120 s: 2378 trades, never share 0.48
| group | n with data | alone AUC (best column) | ADD (CV AUC) | shuffle band | outside |
|---|---|---|---|---|---|
| NQ_flow (delta15/30/60, pace30, big30) | 2253 | 0.604 | +0.0043 | -0.0045 to -0.0004 | YES |
| NQ_price (ret15/30/60, up/dn60/300) | 2253 | 0.634 | +0.0017 | -0.0071 to -0.0005 | YES |
| ES (5-second returns, extremes, divergence vs NQ, flow) | 2252 | 0.621 | -0.0021 | -0.0107 to -0.0022 | YES |
| RTY (5-second returns, extremes, divergence vs NQ, flow) | 2243 | 0.603 | -0.0108 | -0.0105 to -0.0033 | YES |
| YM (5-second returns, extremes, divergence vs NQ) | 1292 | 0.580 | -0.0066 | -0.0140 to -0.0014 | no |
| CL (5-second returns, extremes, divergence vs NQ) | 1945 | 0.558 | -0.0078 | -0.0084 to -0.0012 | no |
| ZN (5-second returns, extremes, divergence vs NQ) | 1858 | 0.551 | -0.0030 | -0.0060 to +0.0016 | no |

## t = 300 s: 2189 trades, never share 0.48
| group | n with data | alone AUC (best column) | ADD (CV AUC) | shuffle band | outside |
|---|---|---|---|---|---|
| NQ_flow (delta15/30/60, pace30, big30) | 2092 | 0.608 | -0.0015 | -0.0048 to -0.0003 | no |
| NQ_price (ret15/30/60, up/dn60/300) | 2092 | 0.682 | -0.0028 | -0.0056 to -0.0009 | no |
| ES (5-second returns, extremes, divergence vs NQ, flow) | 2088 | 0.666 | -0.0076 | -0.0090 to -0.0030 | no |
| RTY (5-second returns, extremes, divergence vs NQ, flow) | 2075 | 0.638 | -0.0075 | -0.0109 to -0.0007 | no |
| YM (5-second returns, extremes, divergence vs NQ) | 1156 | 0.634 | -0.0021 | -0.0120 to -0.0014 | no |
| CL (5-second returns, extremes, divergence vs NQ) | 1805 | 0.559 | -0.0082 | -0.0091 to -0.0005 | no |
| ZN (5-second returns, extremes, divergence vs NQ) | 1716 | 0.547 | -0.0083 | -0.0077 to -0.0006 | YES |