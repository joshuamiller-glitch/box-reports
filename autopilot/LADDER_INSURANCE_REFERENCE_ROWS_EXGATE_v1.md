# LADDER_INSURANCE_REFERENCE_ROWS_EXGATE_v1 (EX-GATE; calculator of LADDER_INSURANCE_SPEC_EXGATE_v1.md; labels and decision-row paths, no engine replay, no income claim)
Three reference rows per session, last six months first then pooled (subset = trade ENTRY ET month >= 2026-07): (1) REVISED state-only ladder = PAY, PROTECT (PROTECT_ALT), TIGHTEN, with NO close at any dial (the relay revised ladder); (2) state-only ladder with the OUT close at HIGH where its line exists (the earlier reference); (3) FIXED HALF SALE (Josh today). State-only = state-bin odds only (open result x progress x time in trade), out of fold, K = 5 wall seconds, veto on. A dial with no rung is absent (every rung silent). Fires files: LADDER_FIRES_REVISED_STATE_ONLY_<S>_v1.parquet and LADDER_FIRES_STATE_ONLY_<S>_v1.parquet on serverC.

## NYPM
Dial lines with state-only odds (line chosen on all trades; held-out precision / touched by fold):
| rung | dial | line | held-out precision / touched, folds 0..4 |
|---|---|---|---|
| PAY | LOW | SILENT | n/a; n/a; n/a; n/a; n/a |
| PAY | MEDIUM | SILENT | n/a; n/a; n/a; n/a; n/a |
| PAY | HIGH | SILENT | n/a; n/a; n/a; n/a; n/a |
| PROTECT_ALT | LOW | SILENT | n/a; n/a; n/a; n/a; n/a |
| PROTECT_ALT | MEDIUM | 0.75 | 0.731 / 22.0%; 0.754 / 23.5%; 0.661 / 20.6%; 0.711 / 23.3%; 0.738 / 22.5% |
| PROTECT_ALT | HIGH | 0.75 | 0.731 / 22.0%; 0.754 / 23.5%; 0.661 / 20.6%; 0.711 / 23.3%; 0.738 / 22.5% |
| TIGHTEN | LOW | SILENT | n/a; n/a; n/a; n/a; n/a |
| TIGHTEN | MEDIUM | SILENT | n/a; n/a; n/a; n/a; n/a |
| TIGHTEN | HIGH | SILENT | n/a; n/a; n/a; n/a; n/a |
| OUT | LOW | SILENT | n/a; n/a; n/a; n/a; n/a |
| OUT | MEDIUM | SILENT | n/a; n/a; n/a; n/a; n/a |
| OUT | HIGH | SILENT | n/a; n/a; n/a; n/a; n/a |

### NYPM (1) REVISED state-only ladder, no close
| dial | subset | trades | acted | PREMIUM R | /trade | PAYOUT R | /trade | NET R | NET /trade | Target trades touched | (a) n | (a) acted | (a) loss without | (a) loss with | (b) n | (b) acted | (b) loss without | (b) loss with | p5 without | p5 with | worst-5% mean without | with | mean result without | with |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| MEDIUM | last6m | 461 | 81 | 8.0 | 0.017 | 6.9 | 0.015 | -1.1 | -0.002 | 5.7% | 57 | 7.0% | -0.959 | -0.934 | 55 | 0.0% | -0.969 | -0.969 | -1.000 | -1.000 | -1.003 | -1.003 | 0.069 | 0.067 |
| MEDIUM | pooled | 2678 | 597 | 55.0 | 0.021 | 49.6 | 0.019 | -5.4 | -0.002 | 8.5% | 260 | 10.8% | -0.964 | -0.924 | 299 | 0.0% | -0.971 | -0.971 | -0.997 | -0.996 | -1.002 | -1.002 | 0.058 | 0.056 |
| HIGH | last6m | 461 | 81 | 8.0 | 0.017 | 6.9 | 0.015 | -1.1 | -0.002 | 5.7% | 57 | 7.0% | -0.959 | -0.934 | 55 | 0.0% | -0.969 | -0.969 | -1.000 | -1.000 | -1.003 | -1.003 | 0.069 | 0.067 |
| HIGH | pooled | 2678 | 597 | 55.0 | 0.021 | 49.6 | 0.019 | -5.4 | -0.002 | 8.5% | 260 | 10.8% | -0.964 | -0.924 | 299 | 0.0% | -0.971 | -0.971 | -0.997 | -0.996 | -1.002 | -1.002 | 0.058 | 0.056 |

### NYPM (2) state-only ladder with OUT close at HIGH
| dial | subset | trades | acted | PREMIUM R | /trade | PAYOUT R | /trade | NET R | NET /trade | Target trades touched | (a) n | (a) acted | (a) loss without | (a) loss with | (b) n | (b) acted | (b) loss without | (b) loss with | p5 without | p5 with | worst-5% mean without | with | mean result without | with |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| MEDIUM | last6m | 461 | 81 | 8.0 | 0.017 | 6.9 | 0.015 | -1.1 | -0.002 | 5.7% | 57 | 7.0% | -0.959 | -0.934 | 55 | 0.0% | -0.969 | -0.969 | -1.000 | -1.000 | -1.003 | -1.003 | 0.069 | 0.067 |
| MEDIUM | pooled | 2678 | 597 | 55.0 | 0.021 | 49.6 | 0.019 | -5.4 | -0.002 | 8.5% | 260 | 10.8% | -0.964 | -0.924 | 299 | 0.0% | -0.971 | -0.971 | -0.997 | -0.996 | -1.002 | -1.002 | 0.058 | 0.056 |
| HIGH | last6m | 461 | 81 | 8.0 | 0.017 | 6.9 | 0.015 | -1.1 | -0.002 | 5.7% | 57 | 7.0% | -0.959 | -0.934 | 55 | 0.0% | -0.969 | -0.969 | -1.000 | -1.000 | -1.003 | -1.003 | 0.069 | 0.067 |
| HIGH | pooled | 2678 | 597 | 55.0 | 0.021 | 49.6 | 0.019 | -5.4 | -0.002 | 8.5% | 260 | 10.8% | -0.964 | -0.924 | 299 | 0.0% | -0.971 | -0.971 | -0.997 | -0.996 | -1.002 | -1.002 | 0.058 | 0.056 |

### NYPM (3) FIXED HALF SALE (Josh today)
| dial | subset | trades | acted | PREMIUM R | /trade | PAYOUT R | /trade | NET R | NET /trade | Target trades touched | (a) n | (a) acted | (a) loss without | (a) loss with | (b) n | (b) acted | (b) loss without | (b) loss with | p5 without | p5 with | worst-5% mean without | with | mean result without | with |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| FIXED_HALF | last6m | 461 | 204 | 36.0 | 0.078 | 21.7 | 0.047 | -14.3 | -0.031 | 98.7% | 57 | 50.9% | -0.959 | -0.658 | 55 | 0.0% | -0.969 | -0.969 | -1.000 | -0.996 | -1.003 | -1.002 | 0.069 | 0.038 |
| FIXED_HALF | pooled | 2678 | 1014 | 159.2 | 0.059 | 116.8 | 0.044 | -42.4 | -0.016 | 98.7% | 260 | 54.6% | -0.964 | -0.637 | 299 | 0.0% | -0.971 | -0.971 | -0.997 | -0.996 | -1.002 | -1.001 | 0.058 | 0.042 |

## ASIA
Dial lines with state-only odds (line chosen on all trades; held-out precision / touched by fold):
| rung | dial | line | held-out precision / touched, folds 0..4 |
|---|---|---|---|
| PAY | LOW | SILENT | n/a; n/a; n/a; n/a; n/a |
| PAY | MEDIUM | SILENT | n/a; n/a; n/a; n/a; n/a |
| PAY | HIGH | SILENT | n/a; n/a; n/a; n/a; n/a |
| PROTECT_ALT | LOW | SILENT | n/a; n/a; n/a; n/a; n/a |
| PROTECT_ALT | MEDIUM | 0.75 | 0.737 / 38.8%; 0.733 / 31.1%; 0.746 / 27.1%; 0.767 / 29.2%; 0.727 / 31.4% |
| PROTECT_ALT | HIGH | 0.65 | 0.563 / 75.3%; 0.622 / 60.2%; 0.632 / 53.8%; 0.621 / 56.2%; 0.652 / 58.0% |
| TIGHTEN | LOW | SILENT | n/a; n/a; n/a; n/a; n/a |
| TIGHTEN | MEDIUM | SILENT | n/a; n/a; n/a; n/a; n/a |
| TIGHTEN | HIGH | 0.97 | 0.600 / 8.2%; 0.583 / 8.6%; 0.644 / 6.5%; n/a; 0.554 / 7.8% |
| OUT | LOW | SILENT | n/a; n/a; n/a; n/a; n/a |
| OUT | MEDIUM | 0.97 | 0.676 / 8.2%; 0.646 / 8.6%; n/a; n/a; 0.703 / 7.8% |
| OUT | HIGH | 0.60 | 0.599 / 69.7%; 0.596 / 73.5%; 0.607 / 72.9%; 0.620 / 76.7%; 0.601 / 73.0% |

### ASIA (1) REVISED state-only ladder, no close
| dial | subset | trades | acted | PREMIUM R | /trade | PAYOUT R | /trade | NET R | NET /trade | Target trades touched | (a) n | (a) acted | (a) loss without | (a) loss with | (b) n | (b) acted | (b) loss without | (b) loss with | p5 without | p5 with | worst-5% mean without | with | mean result without | with |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| MEDIUM | last6m | 1869 | 368 | 62.3 | 0.033 | 51.5 | 0.028 | -10.9 | -0.006 | 16.4% | 203 | 29.1% | -0.982 | -0.886 | 253 | 0.8% | -0.979 | -0.977 | -1.008 | -1.006 | -1.021 | -1.020 | 0.056 | 0.050 |
| MEDIUM | pooled | 7094 | 2212 | 290.4 | 0.041 | 233.6 | 0.033 | -56.9 | -0.008 | 20.2% | 484 | 35.5% | -0.973 | -0.857 | 680 | 1.0% | -0.974 | -0.971 | -1.000 | -1.000 | -1.016 | -1.014 | 0.077 | 0.069 |
| HIGH | last6m | 1869 | 961 | 190.8 | 0.102 | 185.4 | 0.099 | -5.4 | -0.003 | 52.0% | 203 | 70.4% | -0.982 | -0.739 | 253 | 8.7% | -0.979 | -0.953 | -1.008 | -1.004 | -1.021 | -1.016 | 0.056 | 0.053 |
| HIGH | pooled | 7094 | 4336 | 742.1 | 0.105 | 637.6 | 0.090 | -104.5 | -0.015 | 55.6% | 484 | 73.8% | -0.973 | -0.724 | 680 | 10.9% | -0.974 | -0.941 | -1.000 | -1.000 | -1.016 | -1.010 | 0.077 | 0.062 |

### ASIA (2) state-only ladder with OUT close at HIGH
| dial | subset | trades | acted | PREMIUM R | /trade | PAYOUT R | /trade | NET R | NET /trade | Target trades touched | (a) n | (a) acted | (a) loss without | (a) loss with | (b) n | (b) acted | (b) loss without | (b) loss with | p5 without | p5 with | worst-5% mean without | with | mean result without | with |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| MEDIUM | last6m | 1869 | 368 | 62.3 | 0.033 | 51.5 | 0.028 | -10.9 | -0.006 | 16.4% | 203 | 29.1% | -0.982 | -0.886 | 253 | 0.8% | -0.979 | -0.977 | -1.008 | -1.006 | -1.021 | -1.020 | 0.056 | 0.050 |
| MEDIUM | pooled | 7094 | 2212 | 290.4 | 0.041 | 233.6 | 0.033 | -56.9 | -0.008 | 20.2% | 484 | 35.5% | -0.973 | -0.857 | 680 | 1.0% | -0.974 | -0.971 | -1.000 | -1.000 | -1.016 | -1.014 | 0.077 | 0.069 |
| HIGH | last6m | 1869 | 1609 | 758.9 | 0.406 | 653.2 | 0.349 | -105.7 | -0.057 | 71.7% | 203 | 100.0% | -0.982 | -0.158 | 253 | 95.7% | -0.979 | -0.419 | -1.008 | -0.554 | -1.021 | -0.727 | 0.056 | -0.001 |
| HIGH | pooled | 7094 | 6025 | 2478.4 | 0.349 | 2001.9 | 0.282 | -476.5 | -0.067 | 69.8% | 484 | 100.0% | -0.973 | -0.132 | 680 | 91.9% | -0.974 | -0.438 | -1.000 | -0.563 | -1.016 | -0.728 | 0.077 | 0.010 |

### ASIA (3) FIXED HALF SALE (Josh today)
| dial | subset | trades | acted | PREMIUM R | /trade | PAYOUT R | /trade | NET R | NET /trade | Target trades touched | (a) n | (a) acted | (a) loss without | (a) loss with | (b) n | (b) acted | (b) loss without | (b) loss with | p5 without | p5 with | worst-5% mean without | with | mean result without | with |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| FIXED_HALF | last6m | 1869 | 912 | 165.1 | 0.088 | 137.3 | 0.073 | -27.7 | -0.015 | 99.7% | 203 | 55.2% | -0.982 | -0.567 | 253 | 0.0% | -0.979 | -0.979 | -1.008 | -1.006 | -1.021 | -1.017 | 0.056 | 0.041 |
| FIXED_HALF | pooled | 7094 | 2932 | 497.5 | 0.070 | 401.3 | 0.057 | -96.2 | -0.014 | 99.7% | 484 | 52.9% | -0.973 | -0.571 | 680 | 0.0% | -0.974 | -0.974 | -1.000 | -1.000 | -1.016 | -1.013 | 0.077 | 0.063 |

## NYAM
Dial lines with state-only odds (line chosen on all trades; held-out precision / touched by fold):
| rung | dial | line | held-out precision / touched, folds 0..4 |
|---|---|---|---|
| PAY | LOW | SILENT | n/a; n/a; n/a; n/a; n/a |
| PAY | MEDIUM | SILENT | 0.653 / 17.2%; n/a; 0.688 / 10.5%; n/a; n/a |
| PAY | HIGH | 0.65 | 0.557 / 22.0%; 0.674 / 13.7%; 0.620 / 13.2%; 0.590 / 11.7%; 0.744 / 11.3% |
| PROTECT_ALT | LOW | SILENT | n/a; n/a; n/a; n/a; n/a |
| PROTECT_ALT | MEDIUM | 0.85 | 0.773 / 17.2%; 0.690 / 12.0%; 0.719 / 10.5%; 0.703 / 8.3%; 0.769 / 10.2% |
| PROTECT_ALT | HIGH | 0.80 | 0.620 / 29.2%; 0.603 / 24.3%; 0.637 / 20.7%; 0.678 / 16.3%; 0.679 / 21.7% |
| TIGHTEN | LOW | SILENT | n/a; n/a; n/a; n/a; n/a |
| TIGHTEN | MEDIUM | SILENT | n/a; n/a; n/a; n/a; n/a |
| TIGHTEN | HIGH | SILENT | n/a; n/a; n/a; n/a; n/a |
| OUT | LOW | SILENT | n/a; n/a; n/a; n/a; n/a |
| OUT | MEDIUM | SILENT | n/a; n/a; n/a; n/a; n/a |
| OUT | HIGH | 0.97 | 0.614 / 24.7%; 0.619 / 15.6%; 0.571 / 19.3%; 0.650 / 19.8%; 0.647 / 22.7% |

### NYAM (1) REVISED state-only ladder, no close
| dial | subset | trades | acted | PREMIUM R | /trade | PAYOUT R | /trade | NET R | NET /trade | Target trades touched | (a) n | (a) acted | (a) loss without | (a) loss with | (b) n | (b) acted | (b) loss without | (b) loss with | p5 without | p5 with | worst-5% mean without | with | mean result without | with |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| MEDIUM | last6m | 908 | 62 | 5.0 | 0.006 | 5.6 | 0.006 | 0.6 | 0.001 | 1.9% | 89 | 3.4% | -0.983 | -0.971 | 131 | 0.0% | -0.973 | -0.973 | -0.997 | -0.996 | -1.000 | -1.000 | 0.088 | 0.089 |
| MEDIUM | pooled | 4393 | 511 | 37.6 | 0.009 | 35.0 | 0.008 | -2.7 | -0.001 | 2.7% | 345 | 6.1% | -0.979 | -0.956 | 534 | 0.0% | -0.980 | -0.980 | -0.997 | -0.996 | -1.000 | -1.000 | 0.093 | 0.092 |
| HIGH | last6m | 908 | 163 | 26.5 | 0.029 | 22.4 | 0.025 | -4.1 | -0.004 | 8.7% | 89 | 18.0% | -0.983 | -0.904 | 131 | 0.0% | -0.973 | -0.973 | -0.997 | -0.996 | -1.000 | -1.000 | 0.088 | 0.084 |
| HIGH | pooled | 4393 | 1059 | 160.6 | 0.037 | 126.7 | 0.029 | -33.9 | -0.008 | 11.7% | 345 | 18.6% | -0.979 | -0.888 | 534 | 0.7% | -0.980 | -0.978 | -0.997 | -0.996 | -1.000 | -1.000 | 0.093 | 0.085 |

### NYAM (2) state-only ladder with OUT close at HIGH
| dial | subset | trades | acted | PREMIUM R | /trade | PAYOUT R | /trade | NET R | NET /trade | Target trades touched | (a) n | (a) acted | (a) loss without | (a) loss with | (b) n | (b) acted | (b) loss without | (b) loss with | p5 without | p5 with | worst-5% mean without | with | mean result without | with |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| MEDIUM | last6m | 908 | 62 | 5.0 | 0.006 | 5.6 | 0.006 | 0.6 | 0.001 | 1.9% | 89 | 3.4% | -0.983 | -0.971 | 131 | 0.0% | -0.973 | -0.973 | -0.997 | -0.996 | -1.000 | -1.000 | 0.088 | 0.089 |
| MEDIUM | pooled | 4393 | 511 | 37.6 | 0.009 | 35.0 | 0.008 | -2.7 | -0.001 | 2.7% | 345 | 6.1% | -0.979 | -0.956 | 534 | 0.0% | -0.980 | -0.980 | -0.997 | -0.996 | -1.000 | -1.000 | 0.093 | 0.092 |
| HIGH | last6m | 908 | 252 | 107.8 | 0.119 | 74.0 | 0.081 | -33.8 | -0.037 | 8.7% | 89 | 18.0% | -0.983 | -0.887 | 131 | 16.8% | -0.973 | -0.914 | -0.997 | -0.994 | -1.000 | -0.998 | 0.088 | 0.051 |
| HIGH | pooled | 4393 | 1468 | 493.5 | 0.112 | 383.8 | 0.087 | -109.7 | -0.025 | 11.7% | 345 | 18.8% | -0.979 | -0.862 | 534 | 22.8% | -0.980 | -0.893 | -0.997 | -0.994 | -1.000 | -0.999 | 0.093 | 0.068 |

### NYAM (3) FIXED HALF SALE (Josh today)
| dial | subset | trades | acted | PREMIUM R | /trade | PAYOUT R | /trade | NET R | NET /trade | Target trades touched | (a) n | (a) acted | (a) loss without | (a) loss with | (b) n | (b) acted | (b) loss without | (b) loss with | p5 without | p5 with | worst-5% mean without | with | mean result without | with |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| FIXED_HALF | last6m | 908 | 507 | 52.9 | 0.058 | 37.9 | 0.042 | -15.0 | -0.016 | 93.8% | 89 | 57.3% | -0.983 | -0.673 | 131 | 0.8% | -0.973 | -0.971 | -0.997 | -0.996 | -1.000 | -1.000 | 0.088 | 0.072 |
| FIXED_HALF | pooled | 4393 | 2197 | 235.2 | 0.054 | 152.2 | 0.035 | -82.9 | -0.019 | 93.4% | 345 | 54.2% | -0.979 | -0.689 | 534 | 0.4% | -0.980 | -0.979 | -0.997 | -0.996 | -1.000 | -1.000 | 0.093 | 0.074 |

## LONDON
Dial lines with state-only odds (line chosen on all trades; held-out precision / touched by fold):
| rung | dial | line | held-out precision / touched, folds 0..4 |
|---|---|---|---|
| PAY | LOW | SILENT | n/a; n/a; n/a; n/a; n/a |
| PAY | MEDIUM | SILENT | n/a; n/a; n/a; n/a; n/a |
| PAY | HIGH | SILENT | n/a; n/a; n/a; n/a; n/a |
| PROTECT_ALT | LOW | SILENT | n/a; n/a; n/a; n/a; n/a |
| PROTECT_ALT | MEDIUM | SILENT | n/a; n/a; n/a; n/a; n/a |
| PROTECT_ALT | HIGH | 0.65 | 0.570 / 46.8%; 0.620 / 25.8%; 0.649 / 26.0%; 0.642 / 24.3%; 0.690 / 18.8% |
| TIGHTEN | LOW | SILENT | n/a; n/a; n/a; n/a; n/a |
| TIGHTEN | MEDIUM | SILENT | n/a; n/a; n/a; n/a; n/a |
| TIGHTEN | HIGH | SILENT | n/a; n/a; n/a; n/a; n/a |
| OUT | LOW | SILENT | n/a; n/a; n/a; n/a; n/a |
| OUT | MEDIUM | SILENT | n/a; n/a; n/a; n/a; n/a |
| OUT | HIGH | SILENT | n/a; n/a; n/a; n/a; n/a |

### LONDON (1) REVISED state-only ladder, no close
| dial | subset | trades | acted | PREMIUM R | /trade | PAYOUT R | /trade | NET R | NET /trade | Target trades touched | (a) n | (a) acted | (a) loss without | (a) loss with | (b) n | (b) acted | (b) loss without | (b) loss with | p5 without | p5 with | worst-5% mean without | with | mean result without | with |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| HIGH | last6m | 578 | 115 | 9.1 | 0.016 | 7.8 | 0.014 | -1.2 | -0.002 | 12.9% | 24 | 16.7% | -0.990 | -0.938 | 38 | 2.6% | -0.993 | -0.986 | -1.000 | -0.996 | -1.006 | -1.004 | 0.054 | 0.052 |
| HIGH | pooled | 2852 | 717 | 47.4 | 0.017 | 41.3 | 0.014 | -6.1 | -0.002 | 16.7% | 93 | 21.5% | -0.982 | -0.909 | 135 | 3.0% | -0.983 | -0.974 | -0.990 | -0.988 | -1.001 | -0.999 | 0.032 | 0.030 |

### LONDON (2) state-only ladder with OUT close at HIGH
| dial | subset | trades | acted | PREMIUM R | /trade | PAYOUT R | /trade | NET R | NET /trade | Target trades touched | (a) n | (a) acted | (a) loss without | (a) loss with | (b) n | (b) acted | (b) loss without | (b) loss with | p5 without | p5 with | worst-5% mean without | with | mean result without | with |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| HIGH | last6m | 578 | 115 | 9.1 | 0.016 | 7.8 | 0.014 | -1.2 | -0.002 | 12.9% | 24 | 16.7% | -0.990 | -0.938 | 38 | 2.6% | -0.993 | -0.986 | -1.000 | -0.996 | -1.006 | -1.004 | 0.054 | 0.052 |
| HIGH | pooled | 2852 | 717 | 47.4 | 0.017 | 41.3 | 0.014 | -6.1 | -0.002 | 16.7% | 93 | 21.5% | -0.982 | -0.909 | 135 | 3.0% | -0.983 | -0.974 | -0.990 | -0.988 | -1.001 | -0.999 | 0.032 | 0.030 |

### LONDON (3) FIXED HALF SALE (Josh today)
| dial | subset | trades | acted | PREMIUM R | /trade | PAYOUT R | /trade | NET R | NET /trade | Target trades touched | (a) n | (a) acted | (a) loss without | (a) loss with | (b) n | (b) acted | (b) loss without | (b) loss with | p5 without | p5 with | worst-5% mean without | with | mean result without | with |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| FIXED_HALF | last6m | 578 | 227 | 18.8 | 0.033 | 10.4 | 0.018 | -8.5 | -0.015 | 99.3% | 24 | 50.0% | -0.990 | -0.749 | 38 | 2.6% | -0.993 | -0.978 | -1.000 | -0.996 | -1.006 | -1.004 | 0.054 | 0.039 |
| FIXED_HALF | pooled | 2852 | 1075 | 85.2 | 0.030 | 61.8 | 0.022 | -23.4 | -0.008 | 99.0% | 93 | 59.1% | -0.982 | -0.693 | 135 | 2.2% | -0.983 | -0.970 | -0.990 | -0.983 | -1.001 | -0.998 | 0.032 | 0.024 |