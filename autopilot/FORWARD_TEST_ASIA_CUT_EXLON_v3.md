# Forward read of the Asia early-cut pack AS_cut3_h300s by month (EX-LON v3, replaces v2)

**CORRECTION TO v1 (the rate).** v1 counted fires per 100 over only the trades that have per-second scores (1,507 of 1,817 since July) and gave 46.2 per 100 at LOW and "54-55 in Nov-Dec". That denominator was wrong for the live pack: it acts on every Asia trade, including those with no per-second rows (they cannot fire, but they are trades). With ALL Asia trades as the denominator the LOW rate is 38.3 per 100 since 2026-07-01 (EX-NYPM measured 37.7 on the same 1,817 trades: the 0.6 difference is his own committee build; the two agree), and November is 39.2, December 39.0 under the plain vote (37.8 and 39.8 under the committee line). The training rate on the same denominator is 31.0 per 100 (2,135 fires on 6,894 trades; the manifest's 33.7 divides by the 6,223 scored trades). So the drift is 31.0 -> 38.3, about +7, not +20.

**Headline for the dial choice, plainly: at the LOW dial the pack cuts about 38 trades in every 100 since July (Nov 39, Dec 39), against 31 per 100 over the fit period. The "54-55 per 100" was an arithmetic error on my side; it is withdrawn.**

**Which object does the live pack score.** The manifest default is the plain vote (S = 2 of 2 members above their lines_vote lines, K = 5, once per trade); the committee line is the alternative. Their rates agree to 0.1 per 100 (July-December LOW 38.4 vote, 38.3 committee; whole period 30.9 and 31.0), so there is ONE rate: **38.4 per 100 at LOW since July, 31 over the fit period.** Tables below use the plain vote (the manifest default); committee_p numbers are in the csv beside it.

**This is NOT yet a never-seen test.** The shipped pack (final fit built 2026-12-15 about 17:50Z) was fitted on every Asia trade row up to the last night in the tables, 2026-12-09, so Nov and early Dec are inside its fit; the stored scores are out-of-fold (each row scored by members that did not see its fold). The only never-seen Asia trades are those from 2026-12-10 on (the live record in the public log); for them see the daily check recipe at the end.

Right = EX-GATE cut_right (exit counted). Trades = ALL Asia trades of the window. Target touched = fires on trades that later ended at the target / all target trades. Stop-before = full-stop trades fired before the stop by minute 1 / 2 / 5 / 10 (% of full-stop trades). No profit table.

## Dial LOW (rate over the fit period on all trades: 31.0 per 100)

| window | trades | fires per 100 | right | median fire s | target touched / target trades | full stops cut before the stop, min 1 / 2 / 5 / 10 % |
|---|---|---|---|---|---|---|
| 2026-07 | 439 | 40.8 | 0.760 | 139 | 8 / 43 | 18.9 / 21.4 / 29.5 / 33.5 |
| 2026-08 | 288 | 34.4 | 0.657 | 211 | 2 / 22 | 15.6 / 18.2 / 25.3 / 34.4 |
| 2026-09 | 289 | 35.6 | 0.718 | 365 | 5 / 20 | 13.1 / 14.6 / 18.5 / 20.8 |
| 2026-10 | 336 | 39.9 | 0.731 | 194 | 5 / 33 | 19.2 / 22.2 / 27.8 / 33.8 |
| 2026-11 | 347 | 39.2 | 0.743 | 52 | 5 / 43 | 27.4 / 32.7 / 39.4 / 42.0 |
| 2026-12 | 118 | 39.0 | 0.761 | 50 | 4 / 17 | 25.6 / 28.0 / 36.6 / 40.2 |
| 2026-07..12 | 1817 | 38.4 | 0.730 | 129 | 29 / 178 | 20.1 / 23.2 / 29.9 / 34.5 |
| 2026-01..06 | 1755 | 35.3 | 0.695 | 128 | 14 / 173 | 19.9 / 24.7 / 29.9 / 33.9 |
| 2024-07..2026-12 (all) | 6894 | 30.9 | 0.702 | 147 | 64 / 549 | 18.9 / 22.3 / 27.8 / 31.5 |

## Dial MEDIUM (rate over the fit period on all trades: 16.3 per 100)

| window | trades | fires per 100 | right | median fire s | target touched / target trades | full stops cut before the stop, min 1 / 2 / 5 / 10 % |
|---|---|---|---|---|---|---|
| 2026-07 | 439 | 25.3 | 0.818 | 313 | 5 / 43 | 5.7 / 8.5 / 14.9 / 18.5 |
| 2026-08 | 288 | 17.7 | 0.784 | 472 | 0 / 22 | 5.2 / 5.8 / 11.7 / 16.2 |
| 2026-09 | 289 | 18.3 | 0.887 | 564 | 2 / 20 | 3.8 / 5.4 / 8.5 / 11.5 |
| 2026-10 | 336 | 20.2 | 0.912 | 378 | 1 / 33 | 4.5 / 6.6 / 11.6 / 15.2 |
| 2026-11 | 347 | 23.1 | 0.838 | 142 | 1 / 43 | 11.5 / 14.6 / 20.8 / 24.3 |
| 2026-12 | 118 | 24.6 | 0.931 | 171 | 0 / 17 | 7.3 / 14.6 / 19.5 / 25.6 |
| 2026-07..12 | 1817 | 21.6 | 0.852 | 294 | 9 / 178 | 6.5 / 9.2 / 14.7 / 18.5 |
| 2026-01..06 | 1755 | 19.3 | 0.825 | 431 | 4 / 173 | 5.1 / 7.7 / 12.1 / 17.1 |
| 2024-07..2026-12 (all) | 6894 | 16.3 | 0.828 | 356 | 17 / 549 | 5.8 / 8.1 / 12.7 / 16.6 |

## Dial HIGH (rate over the fit period on all trades: 6.1 per 100)

| window | trades | fires per 100 | right | median fire s | target touched / target trades | full stops cut before the stop, min 1 / 2 / 5 / 10 % |
|---|---|---|---|---|---|---|
| 2026-07 | 439 | 10.3 | 0.773 | 331 | 1 / 43 | 1.8 / 3.6 / 6.4 / 9.3 |
| 2026-08 | 288 | 4.9 | 0.857 | 286 | 0 / 22 | 1.9 / 2.6 / 4.5 / 7.1 |
| 2026-09 | 289 | 4.2 | 0.833 | 374 | 1 / 20 | 0.8 / 2.3 / 2.3 / 3.8 |
| 2026-10 | 336 | 7.7 | 0.923 | 368 | 0 / 33 | 0.5 / 2.0 / 4.5 / 9.6 |
| 2026-11 | 347 | 10.4 | 0.861 | 173 | 1 / 43 | 4.9 / 5.8 / 9.3 / 11.5 |
| 2026-12 | 118 | 11.9 | 1.000 | 254 | 0 / 17 | 2.4 / 6.1 / 12.2 / 17.1 |
| 2026-07..12 | 1817 | 8.1 | 0.856 | 289 | 3 / 178 | 2.1 / 3.6 / 6.3 / 9.4 |
| 2026-01..06 | 1755 | 7.3 | 0.905 | 400 | 1 / 173 | 1.7 / 2.6 / 4.3 / 7.3 |
| 2024-07..2026-12 (all) | 6894 | 6.1 | 0.891 | 340 | 6 / 549 | 1.8 / 3.0 / 5.1 / 7.6 |

## Act-rate drift and the rate-targeted option

- LOW: 31.0 per 100 over the whole fit period, 35.3 for 2026-01..06, 38.4 for 2026-07..12 (months 34.4-40.8). MEDIUM 16.3 -> 21.6, HIGH 6.1 -> 8.1 (July-December). The right share at LOW stays 0.70-0.76 and target trades touched are 29 of 148 July-December, so the extra cuts are not worse by right share.
- **Option, not a change: a rate-targeted LOW line.** A committee line of 0.549 (taken from the 2026-09-01 onward score distribution, out-of-fold) holds LOW at 11.9 per 100 on all 1,090 Asia trades since 2026-09-01 (the shipped LOW line gives 38.0 there). At 0.549: right 0.915, median fire 281 s, target trades touched 2 of 113, full stops cut before the stop by minute 1 / 2 / 5 / 10 = 4.2 / 6.4 / 9.7 / 13.7 %. The line is set on the months it is read on, so it is a rate description, not an out-of-sample result. It sits between the shipped MEDIUM line (0.370) and HIGH line (0.610); the shipped HIGH dial already acts on 8.1 per 100 July-December.

## Daily forward check (the only never-seen test: live trades from 2026-12-10)

Template: DAILY_FORWARD_CHECK_EXGATE_v1. Once the relay logs the live early-cut fires, each day compute, from the live fires file joined to the public trades log (ALL Asia trades of that day as the denominator):
1. Trades of the day (all Asia trades entered that day, count n).
2. Cuts per 100 = first fires of the cut set per trade / n x 100, at the dial the live pack runs. Compare with 31 (fit period) and 38 (since July) at LOW, 16 / 22 at MEDIUM, 6 / 8 at HIGH; read the 5-day rolling figure, a single day is noise.
3. Right = share of fired trades that end at or below the cut price (exit counted; EX-GATE cut_right definition). Compare with 0.70-0.76 at LOW (0.85-0.88 at MEDIUM, 0.88-0.90 at HIGH).
4. Target touched = fired trades that later reached the target, over target trades of the day. Training reference 29 of 148 July-December at LOW.
5. Median fire second (compare 120-130 s at LOW) and the share of full-stop trades cut before the stop by minute 1 / 2 / 5 / 10 (LOW July-December about 25 / 29 / 36 / 42 %).
6. Flag: 5-day cut rate more than 8 per 100 above 38 or below 24 at LOW; right under 0.60 over 40 or more fires.

## What I cannot say yet

- Whether the shipped final fit holds on trades it has not seen (from 2026-12-10): no input rows exist for them here; the replica-built tables for 11-05..12-09 serve the entry packs, whose fit ended about 2026-11-05.
- Per-month right shares rest on 47-182 fires, so single months move by several points.

Files: box 1 /mnt/l2/l2vast/_exlon_box1/work/FWD_AS_CUT_vote.csv and FWD_AS_CUT_committee.csv (all months, all dials), scripts fwd_cut2.py and fwd_cut3.py.

## Weekly dial rate, 2026-09-28 to 2026-12-09 (is the drift steady or a few bad weeks?)

Plain vote (manifest default), all Asia trades of the Monday-based week as denominator; fit-period rates 31.0 / 16.3 / 6.1 per 100. Out-of-fold scores, not a never-seen test.

| week from | trades | LOW per 100 | MEDIUM per 100 | HIGH per 100 | LOW right |
|---|---|---|---|---|---|
| 2026-09-28 | 74 | 40.5 | 29.7 | 9.5 | 0.767 |
| 2026-10-05 | 66 | 37.9 | 18.2 | 6.1 | 0.760 |
| 2026-10-12 | 70 | 35.7 | 21.4 | 4.3 | 0.720 |
| 2026-10-19 | 76 | 38.2 | 17.1 | 9.2 | 0.690 |
| 2026-10-26 | 98 | 43.9 | 20.4 | 9.2 | 0.744 |
| 2026-11-02 | 37 | 32.4 | 13.5 | 2.7 | 0.833 |
| 2026-11-09 | 101 | 33.7 | 22.8 | 8.9 | 0.824 |
| 2026-11-16 | 99 | 46.5 | 23.2 | 12.1 | 0.783 |
| 2026-11-23 | 92 | 39.1 | 26.1 | 12.0 | 0.667 |
| 2026-11-30 | 79 | 44.3 | 25.3 | 10.1 | 0.629 |
| 2026-12-07 | 57 | 33.3 | 24.6 | 15.8 | 0.842 |

- LOW runs between 32.4 and 46.5 per 100 in every one of the 11 weeks (mean 38.7), above the fit-period 31.0 in 9 of 11 weeks and below it in none (the two lowest are 32.4 and 33.3 on 37 and 57 trades). It is a steady lift of about 7 points, not a few bad weeks; the highest weeks (11-16: 46.5, 11-30: 44.3, 10-26: 43.9) are spread across the period.
- Weekly noise: a week has 37-101 trades, so one standard deviation of a 38 per 100 rate is about 5-8 points; the week-to-week swing here is within that.
- MEDIUM and HIGH show a drift upward late in the period: HIGH 2.7-9.5 per 100 until 11-09 and 10.1-15.8 from 11-16 on (fit period 6.1); MEDIUM 22-26 from 11-09 (fit period 16.3). LOW right stays 0.63-0.84 by week (weakest weeks 11-23 at 0.667 and 11-30 at 0.629).
- Reading for the dial choice: the LOW dial acts on about 38 of every 100 trades and has done so every week since late September; it is a level shift, not an episode.
