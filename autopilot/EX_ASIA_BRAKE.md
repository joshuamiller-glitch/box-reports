# EX_ASIA_BRAKE: do the v90 Asia books need a day brake? (order 3 Dec 17:05Z; exact, size-neutral fills + target switch (TG base), caps lots-scaled; recent windows first)

Base = v90 with Asia := TL3_EXS_SN1_AS84_F2_TG: income +3979k / max DD 29.9k / worst week -21.4k / worst day -24.7k / score 133.2 (L26 +951k, L13 +476k). Brakes: consec N = halt the book after N consecutive full-stop losses of the session (v90 has N = 3 on every Asia book); book X = close and halt the book when its day P&L <= -X R (R = lots x stop pts x $20 of that book).

## 1. Own distribution of full stops per trading day (exact trades, 2023-09..2026-10)

| book | trades | days traded | stop rate | mean stops / day | share of days with 2+ stops | with 3+ stops | net on days with 2+ stops | net on days with 3+ | net on all other days | net total |
|---|---|---|---|---|---|---|---|---|---|---|
| MX16 x6 (stop 30 pt?) | 1247 | 759 | 63% | 1.04 | 26.0% | 11.1% | -22k | -112k | +459k | +437k |
| N0083 x8 | 799 | 535 | 25% | 0.38 | 3.4% | 0.4% | -79k | -14k | +394k | +315k |
| MX02 x2 | 1208 | 882 | 15% | 0.21 | 2.0% | 0.1% | -46k | -5k | +192k | +146k |
| N0122 x2 | 482 | 439 | 23% | 0.25 | 2.7% | 0.2% | -12k | -5k | +109k | +96k |

## 2. Day brakes on the Asia books (base N = 3 stays on the books not named)

| set | form | L13 | L26 | income | % of base | max DD | worst week | worst day | score | held-out score / DD | WF | DD <= base at >= 97% |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| AS84_F2_TG | v90 Asia (TG), as is | +476k | +951k | +3979k | 100.0% | 29.9k | -21.4k | -24.7k | 133.2 | 0 / 10 | 0% | no |
| AS_B_all_c1 | ALL four books stop-run halt N = 1 | +452k | +907k | +3840k | 96.5% | 27.7k | -18.1k | -23.5k | 138.6 | 7 / 8 | 49% | no |
| AS_B_all_c2 | ALL four books stop-run halt N = 2 | +456k | +953k | +3939k | 99.0% | 28.5k | -21.4k | -23.3k | 138.2 | 6 / 10 | 33% | YES |
| AS_B_all_x1 | ALL four books day loss cap 1 R | +438k | +917k | +3880k | 97.5% | 28.1k | -19.5k | -24.7k | 138.3 | 9 / 10 | 46% | YES |
| AS_B_all_x2 | ALL four books day loss cap 2 R | +477k | +952k | +3959k | 99.5% | 29.9k | -21.4k | -24.7k | 132.6 | 1 / 10 | 7% | no |
| AS_B_all_x3 | ALL four books day loss cap 3 R | +476k | +951k | +3979k | 100.0% | 29.9k | -21.4k | -24.7k | 133.2 | 0 / 10 | 0% | no |
| AS_B_m16_c1 | MX16 only stop-run halt N = 1 | +452k | +918k | +3875k | 97.4% | 26.4k | -20.1k | -23.5k | 146.8 | 9 / 10 | 55% | YES |
| AS_B_m16_c2 | MX16 only stop-run halt N = 2 | +461k | +956k | +3946k | 99.2% | 28.5k | -21.4k | -23.3k | 138.4 | 6 / 10 | 34% | YES |
| AS_B_m16_x1 | MX16 only day loss cap 1 R | +444k | +927k | +3895k | 97.9% | 26.8k | -21.4k | -23.3k | 145.4 | 9 / 10 | 48% | YES |
| AS_B_m16_x2 | MX16 only day loss cap 2 R | +477k | +951k | +3959k | 99.5% | 29.9k | -21.4k | -24.7k | 132.6 | 1 / 10 | 7% | no |
| AS_B_m16_x3 | MX16 only day loss cap 3 R | +476k | +951k | +3979k | 100.0% | 29.9k | -21.4k | -24.7k | 133.2 | 0 / 10 | 0% | no |
| AS_B_n83_c1 | N0083 only stop-run halt N = 1 | +479k | +949k | +3951k | 99.3% | 33.0k | -19.4k | -26.3k | 119.6 | 0 / 6 | 15% | no |
| AS_B_n83_c2 | N0083 only stop-run halt N = 2 | +474k | +948k | +3975k | 99.9% | 29.9k | -21.4k | -24.7k | 133.1 | 0 / 10 | 1% | no |
| AS_B_n83_x1 | N0083 only day loss cap 1 R | +474k | +947k | +3966k | 99.7% | 33.1k | -19.5k | -27.9k | 120.0 | 0 / 6 | 7% | no |
| AS_B_n83_x2 | N0083 only day loss cap 2 R | +476k | +951k | +3979k | 100.0% | 29.9k | -21.4k | -24.7k | 133.2 | 0 / 10 | 0% | no |
| AS_B_n83_x3 | N0083 only day loss cap 3 R | +476k | +951k | +3979k | 100.0% | 29.9k | -21.4k | -24.7k | 133.2 | 0 / 10 | 0% | no |
| AS_B_m02_c2 | MX02 only stop-run halt N = 2 | +473k | +949k | +3975k | 99.9% | 29.9k | -21.4k | -24.7k | 133.1 | 0 / 10 | 1% | no |
| AS_B_m02_x2 | MX02 only day loss cap 2 R | +476k | +951k | +3979k | 100.0% | 29.9k | -21.4k | -24.7k | 133.2 | 0 / 10 | 0% | no |
| AS_B_n22_c2 | N0122 only stop-run halt N = 2 | +476k | +951k | +3979k | 100.0% | 29.9k | -21.4k | -24.7k | 133.3 | 4 / 10 | 1% | no |
| AS_B_n22_x2 | N0122 only day loss cap 2 R | +476k | +951k | +3979k | 100.0% | 29.9k | -21.4k | -24.7k | 133.3 | 4 / 10 | 1% | no |

Nested over this grid (pick = lowest training DD at training income >= 97%): test DD <= base 10 / 10, test income >= 97% 7 / 10. Picks: MX16 only stop-run halt N = 1, ALL four books stop-run halt N = 2, ALL four books stop-run halt N = 2, MX16 only day loss cap 1 R, MX16 only day loss cap 1 R, ALL four books stop-run halt N = 2, ALL four books day loss cap 1 R, MX16 only stop-run halt N = 1, ALL four books stop-run halt N = 2, ALL four books day loss cap 1 R

## 3. Exit keys (from the key grid; the non-TG rows are compared with the TG base: the TG switch itself moves DD, see the TG row of table 2)

| set | form | L13 | L26 | income | % of base | max DD | worst week | worst day | score | held-out score / DD | WF | DD <= base at >= 97% |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| AS84_F2_TG | v90 Asia (TG), as is | +476k | +951k | +3979k | 100.0% | 29.9k | -21.4k | -24.7k | 133.2 | 0 / 10 | 0% | no |
| AS_K_m16_gb50_75 | MX16 gb [0.5, 0.75] (keep 75% arm 50%) | +469k | +948k | +3990k | 100.3% | 28.5k | -21.4k | -24.7k | 140.0 | 7 / 8 | 33% | YES |
| AS_K_m02_gb50_75 | MX02 gb [0.5, 0.75] | +467k | +943k | +3899k | 98.0% | 27.7k | -21.9k | -24.5k | 140.6 | 9 / 9 | 55% | YES |
| AS_K_J1 | JOINT J1 = MX02 gb50_75 + MX16 gb50_75 (non-TG) | +464k | +945k | +3914k | 98.4% | 27.9k | -21.9k | -24.5k | 140.4 | 9 / 9 | 55% | YES |
| AS_K_J1_TG | JOINT J1 on TG | +464k | +945k | +3914k | 98.4% | 27.9k | -21.9k | -24.5k | 140.4 | 9 / 9 | 55% | YES |
| AS_K_J2_TG | J2 = MX02 gb50_75 + MX16 gb50_67 on TG | +458k | +933k | +3895k | 97.9% | 28.7k | -21.9k | -24.5k | 135.5 | 9 / 9 | 43% | YES |

Nested over this grid (pick = lowest training DD at training income >= 97%): test DD <= base 9 / 10, test income >= 97% 9 / 10. Picks: MX02 gb [0.5, 0.75], MX16 gb [0.5, 0.75] (keep 75% arm 50%), MX16 gb [0.5, 0.75] (keep 75% arm 50%), MX02 gb [0.5, 0.75], MX02 gb [0.5, 0.75], MX16 gb [0.5, 0.75] (keep 75% arm 50%), MX02 gb [0.5, 0.75], MX02 gb [0.5, 0.75], MX02 gb [0.5, 0.75], MX02 gb [0.5, 0.75]