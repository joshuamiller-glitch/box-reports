# WALK_FORWARD_R_EXGATE_v1 (EX-GATE; R multiples of the bare trade: flagged against unflagged entries, per session, all arms; research only)
Measured: in the walk-forward (trailing 6-month window; the 12-month window in the csv) at the rule's count, for each arm the entries it flags (to skip): mean bare_R of the FLAGGED entries and of the UNFLAGGED entries of the same months, and the summed R of the flagged (R lost if they were all skipped = minus this sum is the R saved; positive sum = the flags removed trades that made money). bare_R = the bare replay result in R multiples of the initial risk (scales with lots). Pooled over all test months, then the last six test months. Per-month rows: WALK_FORWARD_EXT_MONTHS_EXGATE_v1.csv (sumR, unflagR, unflagn).

**ASIA, all test months** (23 months)
| arm | flags | mean R flagged | mean R unflagged | summed R of the flagged | right |
|---|---|---|---|---|---|
| rule 3-min trail | 828 | 0.031 | 0.067 | 25.6 | 0.310 |
| table book x side | 828 | 0.062 | 0.061 | 51.7 | 0.590 |
| table book x bucket30 | 828 | 0.038 | 0.065 | 31.9 | 0.345 |
| committee of 2 members, seed 1 | 828 | 0.033 | 0.066 | 27.1 | 0.610 |
| mixed committee (rank average of 8 incl. new families) | 828 | 0.063 | 0.061 | 52.0 | 0.614 |
| random at same count | 828 | 0.060 | 0.061 | 49.4 | 0.295 |

**ASIA, last six test months** (8 months)
| arm | flags | mean R flagged | mean R unflagged | summed R of the flagged | right |
|---|---|---|---|---|---|
| rule 3-min trail | 334 | 0.117 | 0.055 | 39.2 | 0.371 |
| table book x side | 334 | -0.004 | 0.077 | -1.5 | 0.708 |
| table book x bucket30 | 334 | 0.138 | 0.052 | 46.2 | 0.438 |
| committee of 2 members, seed 1 | 334 | -0.060 | 0.086 | -20.1 | 0.731 |
| mixed committee (rank average of 8 incl. new families) | 334 | 0.054 | 0.066 | 18.1 | 0.713 |
| random at same count | 334 | 0.048 | 0.067 | 15.9 | 0.377 |

**NYAM, all test months** (22 months)
| arm | flags | mean R flagged | mean R unflagged | summed R of the flagged | right |
|---|---|---|---|---|---|
| rule 3-min trail | 658 | 0.092 | 0.063 | 60.7 | 0.305 |
| table book x side | 658 | 0.100 | 0.060 | 65.7 | 0.437 |
| table book x bucket30 | 658 | 0.011 | 0.097 | 7.1 | 0.452 |
| committee of 2 members, seed 1 | 658 | 0.054 | 0.079 | 35.3 | 0.476 |
| mixed committee (rank average of 8 incl. new families) | 658 | 0.075 | 0.070 | 49.2 | 0.468 |
| random at same count | 658 | 0.100 | 0.060 | 65.9 | 0.286 |

**NYAM, last six test months** (7 months)
| arm | flags | mean R flagged | mean R unflagged | summed R of the flagged | right |
|---|---|---|---|---|---|
| rule 3-min trail | 226 | 0.066 | 0.104 | 15.0 | 0.350 |
| table book x side | 226 | 0.087 | 0.095 | 19.7 | 0.479 |
| table book x bucket30 | 226 | -0.017 | 0.137 | -3.9 | 0.461 |
| committee of 2 members, seed 1 | 226 | 0.091 | 0.094 | 20.6 | 0.482 |
| mixed committee (rank average of 8 incl. new families) | 226 | 0.090 | 0.094 | 20.4 | 0.473 |
| random at same count | 226 | 0.165 | 0.064 | 37.2 | 0.323 |

**NYPM, all test months** (22 months)
| arm | flags | mean R flagged | mean R unflagged | summed R of the flagged | right |
|---|---|---|---|---|---|
| rule 3-min trail | 1072 | 0.062 | 0.061 | 66.1 | 0.265 |
| table book x side | 1072 | 0.059 | 0.064 | 63.0 | 0.343 |
| table book x bucket30 | 1072 | 0.068 | 0.054 | 72.8 | 0.293 |
| committee of 2 members, seed 1 | 1072 | 0.046 | 0.077 | 49.7 | 0.389 |
| mixed committee (rank average of 8 incl. new families) | 1072 | 0.051 | 0.072 | 54.3 | 0.389 |
| random at same count | 1072 | 0.061 | 0.062 | 64.9 | 0.270 |

**NYPM, last six test months** (7 months)
| arm | flags | mean R flagged | mean R unflagged | summed R of the flagged | right |
|---|---|---|---|---|---|
| rule 3-min trail | 334 | 0.153 | 0.066 | 51.1 | 0.278 |
| table book x side | 334 | 0.129 | 0.092 | 43.0 | 0.366 |
| table book x bucket30 | 334 | 0.129 | 0.092 | 43.0 | 0.327 |
| committee of 2 members, seed 1 | 334 | 0.040 | 0.188 | 13.4 | 0.431 |
| mixed committee (rank average of 8 incl. new families) | 334 | 0.051 | 0.177 | 16.9 | 0.419 |
| random at same count | 334 | 0.077 | 0.147 | 25.9 | 0.287 |

**LONDON, all test months** (22 months)
| arm | flags | mean R flagged | mean R unflagged | summed R of the flagged | right |
|---|---|---|---|---|---|
| rule 3-min trail | 955 | 0.034 | 0.031 | 32.9 | 0.084 |
| table book x side | 955 | 0.061 | 0.013 | 57.9 | 0.160 |
| table book x bucket30 | 955 | 0.027 | 0.036 | 25.3 | 0.067 |
| committee of 2 members, seed 1 | 955 | 0.051 | 0.020 | 48.5 | 0.168 |
| mixed committee (rank average of 8 incl. new families) | 955 | 0.058 | 0.015 | 55.1 | 0.165 |
| random at same count | 955 | 0.020 | 0.041 | 18.7 | 0.094 |

**LONDON, last six test months** (7 months)
| arm | flags | mean R flagged | mean R unflagged | summed R of the flagged | right |
|---|---|---|---|---|---|
| rule 3-min trail | 280 | 0.052 | 0.056 | 14.7 | 0.111 |
| table book x side | 280 | 0.077 | 0.044 | 21.6 | 0.209 |
| table book x bucket30 | 280 | 0.054 | 0.055 | 15.0 | 0.073 |
| committee of 2 members, seed 1 | 280 | 0.080 | 0.042 | 22.5 | 0.189 |
| mixed committee (rank average of 8 incl. new families) | 280 | 0.112 | 0.026 | 31.4 | 0.186 |
| random at same count | 280 | 0.074 | 0.045 | 20.7 | 0.114 |

Reading: in R the picture is much weaker than in right share. Mean bare R of the flagged entries over all test months: Asia committee 0.033 (rule 0.031, (book, side) table 0.062, random 0.060) against unflagged 0.066; NY AM committee 0.054 (rule 0.092, random 0.100) against unflagged 0.079; NY PM committee 0.046 (rule 0.062, random 0.061) against 0.077; London committee 0.051 (rule 0.034, random 0.020). The flagged entries are not net losers in R in any session (every mean is positive): skipping them removes full stops (-1 R) but also winners; only in Asia's last six test months does the committee flag a net-negative group (mean -0.06, sum -20 R against +0.09 for the unflagged) and NY AM's bucket table (-0.02, sum -4 R). So the model's advantage is in full-stop share, not (yet) in R of the flagged trades at the rule's count; an R-aware use (skip or halve, with the R of each) is a separate question. No profit table; counts are the measure.
