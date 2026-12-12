# NQ ORDER-FLOW (ds3_flow1s, 1-second L2 flow arrays; to 2026-10-30) FEEDS-ADD TEST, ASIA + LONDON (EX-LON, 12 Dec 2026): same method as MANAGER_FEEDS_ADD_X5.md (pre-half target never reaches 0.5 T; 8-fold week-grouped CV logistic on the own readings; ADD with a 30-shuffle band; readings side-signed: a long's support is the bid side); the arrays are read at the decision second of the trade (path second at or before entry + t); alone AUC = best single column of the group

## t = 60 s: 2291 trades (weeks to 30 Oct), never share 0.48
| group | alone AUC | ADD | shuffle band | outside |
|---|---|---|---|---|
| delta (5 / 10 / 30 s, signed) | 0.557 | -0.0028 | -0.0037 to +0.0004 | no |
| large prints and sweeps (net, 30 s) | 0.553 | -0.0022 | -0.0037 to +0.0014 | no |
| absorption / iceberg (against, with; 30 s) | 0.596 | +0.0053 | -0.0026 to +0.0005 | YES |
| book pull (support, ahead; 5 s) and refill | 0.592 | +0.0059 | -0.0034 to +0.0000 | YES |
| ALL flow groups | 0.596 | +0.0035 | -0.0092 to -0.0015 | YES |

## t = 120 s: 2244 trades (weeks to 30 Oct), never share 0.48
| group | alone AUC | ADD | shuffle band | outside |
|---|---|---|---|---|
| delta (5 / 10 / 30 s, signed) | 0.535 | -0.0033 | -0.0035 to +0.0010 | no |
| large prints and sweeps (net, 30 s) | 0.539 | -0.0029 | -0.0036 to +0.0003 | no |
| absorption / iceberg (against, with; 30 s) | 0.594 | -0.0006 | -0.0025 to +0.0013 | no |
| book pull (support, ahead; 5 s) and refill | 0.599 | +0.0063 | -0.0036 to +0.0015 | YES |
| ALL flow groups | 0.599 | -0.0003 | -0.0097 to -0.0020 | YES |

## t = 300 s: 2084 trades (weeks to 30 Oct), never share 0.48
| group | alone AUC | ADD | shuffle band | outside |
|---|---|---|---|---|
| delta (5 / 10 / 30 s, signed) | 0.558 | -0.0020 | -0.0034 to -0.0002 | no |
| large prints and sweeps (net, 30 s) | 0.557 | -0.0018 | -0.0030 to +0.0008 | no |
| absorption / iceberg (against, with; 30 s) | 0.612 | +0.0012 | -0.0021 to +0.0007 | YES |
| book pull (support, ahead; 5 s) and refill | 0.605 | +0.0002 | -0.0030 to +0.0004 | no |
| ALL flow groups | 0.612 | +0.0000 | -0.0089 to -0.0016 | YES |