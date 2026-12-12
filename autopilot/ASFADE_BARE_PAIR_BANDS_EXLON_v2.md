# ASFADE BARE PAIR BANDS v2 (EX-LON, 12 Dec 2026): EX-GATE's exact AS-FADE-bare cell replaces my chain estimate (v1 stays)
Source: EXGATE_ASFADE_BARE_v2_rows.csv and EXGATE_ASFADE_BARE_PAIR60KC_pernight_v2.csv (EXACT engine, KC10 = Sunday base, AS-FADE bare = 3 lots, no ER half; pair = pause 60 min + half size from the third counted stop). Windows: last 25 nights = labels 6 Nov-9 Dec; 69 nights = 14 Sep-9 Dec.

| Sunday build D (KC10 + PAIR60, AS-FADE bare) | chain estimate (v1) | EXACT (v2) |
|---|---|---|
| last 25 nights: base -> with pair | -> +23.2k | -20,331 -> +21,909 |
| pair delta, last 25 nights | +44.9k | +42.2k |
| worst night, last 25 | (-22k) | -40,811 -> -21,945 |
| max nightly drawdown, last 25 | 58.8k | 108,391 -> 68,862 |
| 69 nights: base -> with pair | | 129,909 -> 162,296 (delta +32.4k) |
| worst night, 69 | | -40,811 -> -33,337 |
| max nightly drawdown, 69 | | 117,695 -> 103,429 |
| history to 9 Dec (6,929 trades, Jul 2024-) | | 1,809,361 -> 1,867,042 (+57.7k); worst -46,808 -> -43,832; dd 172,264 -> 170,885 |
| armed nights / dropped / halved / new (last 25, per-night file) | unchanged | 18 of 25 / 136 / 67 / 26 |

Reading: bare AS-FADE makes the base night worse (last 25 base -7.5k with ER half -> -20.3k; worst night -35.9k -> -40.8k; drawdown 94.0k -> 108.4k) and the pair helps more (delta +42.2k vs +39.9k before). With pair the last-25 total is +21.9k (was +32.4k), the worst night -21.9k (unchanged), drawdown 68.9k (was 56.3k). My chain figures were within +1.3k on income and +1.2k on delta (+10k on drawdown): chain ranks hold, drawdown understated. Pair on the 69 nights still does not cut the max drawdown much (117.7k -> 103.4k).
(Per-night file tail-25 re-sum gives base -22.8k / pair +19.5k / dd 97.8k -> 60.6k: its last 25 rows are not the same 25 labels as the table; the table's labels are the reference.)
