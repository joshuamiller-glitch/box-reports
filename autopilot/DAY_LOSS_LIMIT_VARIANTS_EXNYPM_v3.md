# DAY-LOSS-LIMIT, EXACT NY PM (EX-NYPM, 12 Dec 2026; EXGATE_NYPM_K10_trades_v1.csv; rule: no new entry once the day's realised net of the entries taken is at or below -X; description only; v2 has NY AM)
| limit X | income change | worst day (base -25,715) | days it fires | 15 worst days change |
|---|---|---|---|---|
| 5,000 | +14,526 | -17,099 | 103 | +53,226 |
| 8,000 | -13,086 | -19,930 | 57 | +33,576 |
| 10,000 | -13,450 | -19,930 | 27 | +23,758 |
| 15,000 | -19,248 | -19,930 | 5 | +1,823 |
HALVES (first 302 days / last 303): X 5k income change -2.4k / +16.9k; X 8k -22.5k / +9.4k; X 3k +8.7k / -47.5k. The income sign flips between halves at every limit: NOT a lead. The 5k result (+14.5k whole history) is a recent-half effect; what it removes is NP-BOND (-34.8k of dropped trades, a gain) against NP-DOW (+28.1k dropped, a loss): offsetting books, not a day-risk effect. The worst-day and 15-worst-days improvement is real at every limit (worst -25.7k -> -17.1k to -19.9k) but costs income at 8k, 10k and 15k (-13k to -19k): insurance, not a gain. NY AM (v2): 10k costs -21.7k; NY PM 10k costs -13.5k.
