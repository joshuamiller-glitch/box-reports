# WL05 AND PAIR: HOW SURE (EX-NYPM, 12 Dec 2026; bootstrap of the EXACT per-week WL05 values (EXGATE_BE_weekly_v1.csv, BE0 = WL05 within 10%) and the exact per-night pair delta (EXGATE_PAIR60_pernight_v1.csv, 69 nights 1 Sep - 9 Dec); 20,000 resamples; block bootstrap: weeks sorted by date, circular blocks of 4 weeks (the 32 weeks are 12 recent + 20 random, not contiguous: blocks of neighbouring sampled weeks are a mild dependence guard); IID row also shown; interval = 5th to 95th percentile (90%) of the resampled sum; P(sum > 0) = share of resamples with a positive sum; the observed sum is the exact total)

| series | n | observed sum | block-4 90% interval | P(sum>0) block | iid 90% interval | P(sum>0) iid | weeks / nights positive | sample mean +/- | largest single week or night share of the sum |
|---|---|---|---|---|---|---|---|---|---|
| WL05 NY-NODE | 32 | +31985 | +4535 to +59521 | 0.97 | +6750 to +58175 | 0.98 | 19 of 32 | +1000 | 22% |
| WL05 NY-OFI | 32 | +27420 | +7720 to +48281 | 0.99 | +4170 to +51950 | 0.97 | 13 of 32 | +857 | 30% |
| WL05 NY-BOLL | 32 | +12510 | +410 to +26450 | 0.96 | +3340 to +23075 | 0.99 | 10 of 32 | +391 | 39% |
| WL05 NP-DOW | 32 | +11301 | -6558 to +31211 | 0.84 | -8404 to +32023 | 0.82 | 8 of 32 | +353 | 63% |
| WL05 NP-DELTA | 32 | +6560 | -13390 to +26040 | 0.71 | -10250 to +23010 | 0.75 | 13 of 32 | +205 | 73% |
| PAIR per night (all 69 nights) | 69 | +46490 | -39343 to +143426 | 0.79 | -35834 to +129636 | 0.82 | 20 of 69 | +674 | 47% |
| PAIR on the ARMED nights only | 31 | +46490 | -37956 to +135460 | 0.81 | -36237 to +127535 | 0.82 | 20 of 31 | +1500 | 47% |

READ (EX-NYPM): see the intervals: an interval that straddles zero means the sign is not established at 90%; the sums are exact, the intervals describe week-to-week (night-to-night) variation only: they say nothing about regime change or model error; 32 weekly values (69 nights) are few; the NODE / OFI intervals also inherit the +/-10k sizing noise of the exact rows.