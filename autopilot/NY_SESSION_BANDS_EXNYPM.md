# NY SESSION BANDS: WHAT A NORMAL / GOOD / BAD NY AM AND NY PM SESSION LOOKS LIKE AT CAP-10k LOTS (EX-NYPM, 12 Dec 2026; for classifying Monday 14 Dec and the first week: NOT to judge a rule on one session). SOURCES: (a) my path replay of the observed legs at cap-10k lots (chain level; the legs cover the 32 tested weeks: the last 25 sessions available are the 25 latest trading days in the legs, 2 Nov - 30 Nov 2026 and earlier recent weeks; path worst-day numbers matched the exact ladder within a few k at the cap); (b) W-OPS exact weekly bands (WEEKLY_BANDS_K10_KC10.txt, exact engine, plain K and KC cells, 118 weeks)

## NY AM books (NY session = all books of the session at cap-10k lots, one day = one session)
| window | sessions | p10 | p25 | median | p75 | p90 | worst | best | share of sessions with a loss | mean trades per session |
|---|---|---|---|---|---|---|---|---|---|---|
| last 25 sessions in the legs (to 2026-12-04) | 25 | -11428 | -8750 | -726 | +7045 | +13023 | -14765 | +31998 | 56% | 12.5 |
| all 154 sessions of the 32 tested weeks | 154 | -14011 | -7711 | -268 | +9812 | +20091 | -30875 | +40551 | 51% | 13.4 |
EXACT (v4 ladder, cap 10k, history to 9 Dec, 607 days): worst day -29826, biggest loss -9759, income per day +2286, days below half the day's peak 53%.

## NY PM books (NP session = all books of the session at cap-10k lots, one day = one session)
| window | sessions | p10 | p25 | median | p75 | p90 | worst | best | share of sessions with a loss | mean trades per session |
|---|---|---|---|---|---|---|---|---|---|---|
| last 25 sessions in the legs (to 2026-12-04) | 25 | -9720 | -4660 | +20 | +12733 | +21940 | -14120 | +27302 | 48% | 3.7 |
| all 155 sessions of the 32 tested weeks | 155 | -12747 | -5943 | +275 | +8716 | +16853 | -28989 | +32931 | 48% | 5.3 |
EXACT (v4 ladder, cap 10k, history to 9 Dec, 605 days): worst day -25716, biggest loss -9689, income per day +594, days below half the day's peak 34%.

## EXACT WEEKLY BANDS (WEEKLY_BANDS_K10_KC10.txt; dollars in thousands; worst day of the week percentiles 10/25/50/75/90; weekly income 10/50/90; share of negative weeks; share of negative days):
- NY AM books, 118 weeks (SEL months): worst day of the week [-17.3, -14.1, -9.2, -5.9, -3.0]k; weekly income p10 / p50 / p90 [-22.2, +11.1, +41.4]k; negative weeks 29%; negative days 49%; last 14 weeks: worst day [-16.5, -13.7, -9.2, -5.0, -3.8]k, weekly income [-14.0, +0.4, +26.0]k, negative weeks 43%; last 6 weeks: worst day [-9.3, -7.6, -4.4, -3.8, -2.8]k, weekly income [-8.7, +5.9, +26.3]k.
- NY PM books, 118 weeks: worst day of the week [-13.2, -9.9, -7.1, -3.8, -1.5]k; weekly income [-14.1, +2.6, +20.8]k; negative weeks 43%; negative days 48%; last 14 weeks: worst day [-9.6, -7.7, -7.0, -3.6, -1.5]k, weekly income [-8.5, +10.8, +21.8]k, negative weeks 29%; last 6 weeks: worst day [-7.1, -6.9, -5.6, -3.6, -2.2]k, weekly income [-10.6, +12.2, +19.8]k.

## HOW TO CLASSIFY MONDAY (a classification of the SESSION, not a verdict on a rule): GOOD = a session at or above the 75th percentile of the last-25 table (NY AM about ++7045 or better); NORMAL = between the 25th and 75th percentiles; BAD = at or below the 10th percentile (a loss of about -11428 or worse) but still inside the history worst day (NY AM -29.8k); ABNORMAL (to investigate, not a bad day) = a session loss beyond the history worst day at the cap (NY AM -29.8k, NY PM -25.7k) or lots above the cap lots or no WL05 lock line after a +15 pts NODE print.