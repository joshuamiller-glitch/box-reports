# EX-LON FIXED RULES, LEAVE-ONE-WEEK-OUT OVER THE 32 WEEKS (Asia / London; EX-GATE EXGATE_WEEKS_<week>_LABELS_v5 + PERFECT_v4: the CURRENT 22-book mix replayed on each week's tape, no cap; reference = the engine's own manager result per trade; my simulator: fixed rules, NOT the learned models). GRID: first partial at 0.5 / 0.75 / 1.0 / 1.5 x T (T = the book's target points in the engine trade; first print at or above the level, one tick against, fee 4.84 a lot) x fraction 1/3 or 1/2 of the lots (whole lots, minimum 1; 1-lot trades: no partial) x stop to entry after the partial (the rest exits at entry less a tick if the path returns to entry before the live exit) or not = 16 settings; PROOF-OF-LIFE CUT at 60 / 120 / 300 s if best price < 0.10 stop and down >= 0.25 or 0.5 stop (cut half the lots at the next print less a tick) = 6 settings; 22 settings per book over 32 weeks: MULTIPLE-COMPARISON NOTE: the chosen setting is the best of 16 (partial) or 6 (cut); each held-out week uses the choice made on the other 31 weeks only.

## FIRST-PARTIAL RULES (grid 16)
| book | session | trades | chosen setting (level xT, fraction, stop-to-entry) | fits that chose it (of 32) | held-out gain over the engine, dollars | positive weeks / weeks traded | engine worst day / rule worst day | engine largest loss / rule | days below half engine / rule | +50% to full stop engine / rule |
|---|---|---|---|---|---|---|---|---|---|---|
| KO-FIB | Asia | 365 | [0.75, [1, 2], false] | 32 | +6508 | 6 / 32 | -27083 / -27083 | -10977 / -10977 | 14/82 / 14/82 | 0 of 74 / 0 of 74 |
| KO-RVWB | Asia | 390 | [0.75, [1, 2], false] | 32 | +155737 | 30 / 32 | -37172 / -36914 | -21867 / -21867 | 29/104 / 28/105 | 0 of 234 / 0 of 234 |
| AS-FADE | Asia | 615 | [0.75, [1, 2], false] | 32 | +33565 | 31 / 32 | -10040 / -9264 | -2820 / -2820 | 44/103 / 42/103 | 0 of 333 / 0 of 333 |
| AS-PNF | Asia | 299 | [1.5, [1, 2], false] | 30 | +33120 | 16 / 31 | -26094 / -26094 | -16377 / -16377 | 13/89 / 12/91 | 0 of 165 / 0 of 165 |
| AS-RSI | Asia | 150 | [0.75, [1, 2], false] | 32 | +20185 | 14 / 32 | -38909 / -38909 | -21867 / -21867 | 5/71 / 5/71 | 0 of 78 / 0 of 78 |
| KO-FADE | Asia | 109 | [0.75, [1, 2], false] | 32 | +15978 | 14 / 32 | -6134 / -6134 | -5069 / -5069 | 1/46 / 1/47 | 0 of 41 / 0 of 41 |
| KO-V3B16 | Asia | 102 | [0.75, [1, 2], false] | 32 | +2014 | 5 / 31 | -12818 / -12818 | -10889 / -10889 | 0/65 / 0/65 | 0 of 45 / 0 of 45 |
| LO-CRUDE | London | 228 | [0.75, [1, 2], false] | 32 | +87129 | 28 / 31 | -34132 / -33322 | -43076 / -43076 | 16/84 / 16/84 | 0 of 164 / 0 of 164 |
| kolnb09 | London | 179 | [0.5, [1, 2], true] | 22 | -3109 | 12 / 28 | -9090 / -9090 | -7319 / -7319 | 11/50 / 12/51 | 0 of 110 / 0 of 110 |
| LO-BOND | London | 373 | [0.75, [1, 2], false] | 32 | +29081 | 25 / 31 | -28487 / -28590 | -14279 / -14279 | 35/93 / 32/93 | 0 of 215 / 0 of 215 |

## PROOF-OF-LIFE CUT RULES (grid 6)
| book | session | trades | chosen setting (level xT, fraction, stop-to-entry) | fits that chose it (of 32) | held-out gain over the engine, dollars | positive weeks / weeks traded | engine worst day / rule worst day | engine largest loss / rule | days below half engine / rule | +50% to full stop engine / rule |
|---|---|---|---|---|---|---|---|---|---|---|
| KO-FIB | Asia | 365 | [60, 0.25] | 32 | +36223 | 20 / 32 | -27083 / -25783 | -10977 / -10977 | 14/82 / 13/82 | 0 of 74 / 0 of 74 |
| KO-RVWB | Asia | 390 | [120, 0.25] | 27 | -32950 | 5 / 32 | -37172 / -35859 | -21867 / -21867 | 29/104 / 30/104 | 0 of 234 / 0 of 234 |
| AS-FADE | Asia | 615 | [60, 0.25] | 32 | +5809 | 15 / 32 | -10040 / -10040 | -2820 / -2820 | 44/103 / 46/104 | 0 of 333 / 0 of 333 |
| AS-PNF | Asia | 299 | [60, 0.5] | 29 | -5843 | 1 / 31 | -26094 / -26094 | -16377 / -16377 | 13/89 / 13/88 | 0 of 165 / 0 of 165 |
| AS-RSI | Asia | 150 | [60, 0.25] | 32 | +14937 | 5 / 32 | -38909 / -37689 | -21867 / -21867 | 5/71 / 5/70 | 0 of 78 / 0 of 78 |
| KO-FADE | Asia | 109 | [300, 0.5] | 31 | -1558 | 3 / 32 | -6134 / -6099 | -5069 / -5069 | 1/46 / 1/46 | 0 of 41 / 0 of 41 |
| KO-V3B16 | Asia | 102 | [300, 0.5] | 29 | -6321 | 0 / 31 | -12818 / -12818 | -10889 / -10889 | 0/65 / 0/65 | 0 of 45 / 0 of 45 |
| LO-CRUDE | London | 228 | [300, 0.25] | 30 | -26340 | 2 / 31 | -34132 / -45562 | -43076 / -43076 | 16/84 / 14/82 | 0 of 164 / 0 of 164 |
| kolnb09 | London | 179 | [120, 0.25] | 26 | -2266 | 2 / 28 | -9090 / -8260 | -7319 / -7229 | 11/50 / 12/50 | 0 of 110 / 0 of 110 |
| LO-BOND | London | 373 | [300, 0.5] | 31 | +0 | 0 / 31 | -28487 / -28487 | -14279 / -14279 | 35/93 / 35/93 | 0 of 215 / 0 of 215 |

## IN-SAMPLE GAIN OF EVERY SETTING (all 32 weeks, dollars; for the grid size and the shape: not a result)
- KO-FIB partial: [0.75, [1, 2], true] +6508; [0.75, [1, 2], false] +6508; [0.75, [1, 3], true] +4881; [0.75, [1, 3], false] +4881; [0.5, [1, 2], true] +1395; [0.5, [1, 2], false] +1395; [0.5, [1, 3], true] +756; [0.5, [1, 3], false] +756; [1.0, [1, 2], false] +0; [1.0, [1, 2], true] +0; [1.0, [1, 3], false] +0; [1.0, [1, 3], true] +0; [1.5, [1, 2], false] +0; [1.5, [1, 2], true] +0; [1.5, [1, 3], false] +0; [1.5, [1, 3], true] +0
- KO-RVWB partial: [0.75, [1, 2], true] +155737; [0.75, [1, 2], false] +155737; [0.75, [1, 3], true] +111472; [0.75, [1, 3], false] +111472; [0.5, [1, 2], false] +55556; [0.5, [1, 3], false] +39824; [1.0, [1, 2], true] +13282; [1.0, [1, 2], false] +13282; [1.0, [1, 3], false] +9476; [1.0, [1, 3], true] +9476; [1.5, [1, 2], false] +0; [1.5, [1, 2], true] +0; [1.5, [1, 3], false] +0; [1.5, [1, 3], true] +0; [0.5, [1, 2], true] -12258; [0.5, [1, 3], true] -44052
- AS-FADE partial: [0.75, [1, 3], true] +33565; [0.75, [1, 3], false] +33565; [0.75, [1, 2], true] +33565; [0.75, [1, 2], false] +33565; [0.5, [1, 3], false] +3999; [0.5, [1, 2], false] +3999; [1.0, [1, 2], true] +1742; [1.0, [1, 2], false] +1742; [1.0, [1, 3], false] +1742; [1.0, [1, 3], true] +1742; [1.5, [1, 2], false] +705; [1.5, [1, 2], true] +705; [1.5, [1, 3], false] +705; [1.5, [1, 3], true] +705; [0.5, [1, 2], true] -7288; [0.5, [1, 3], true] -7288
- AS-PNF partial: [1.5, [1, 2], false] +44735; [1.5, [1, 2], true] +44735; [1.0, [1, 2], true] +39041; [1.0, [1, 2], false] +39041; [1.5, [1, 3], true] +33678; [1.5, [1, 3], false] +33678; [1.0, [1, 3], false] +28300; [1.0, [1, 3], true] +28300; [0.75, [1, 2], false] +14391; [0.75, [1, 2], true] +14391; [0.75, [1, 3], false] +10221; [0.75, [1, 3], true] +10221; [0.5, [1, 3], false] -21330; [0.5, [1, 2], false] -31198; [0.5, [1, 2], true] -77289; [0.5, [1, 3], true] -77533