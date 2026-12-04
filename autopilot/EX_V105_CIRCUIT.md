# EX_V105_CIRCUIT - the 10 deepest v105 episodes by book, and a cross-session day circuit breaker (EX-FIT, 2026-12-04 18:57Z; research only)

**FIRST LINE: no day-level circuit breaker passes. The deep episodes are multi-day (2-8 days) and the stops are everyday events (about 6-7 full stops a trading day across the four sessions), so a rule that acts after N stops or after a day loss either kills 12-60% of the income without lowering the DD, or fires on so few days that it changes nothing. Best cells: day P&L <= -15k stand down 2 hours (DD 25.01k, -1.0k; income -18k = 99.6%; held-out 6 / 6, luck 30, WF 42 / 58 / 31 = FAIL, knock-out FAIL); after 6 full stops in the day halve the rest (DD 23.66k, -2.4k, but income -482k = 88.8%: fails the 97% constraint).**
## 1. The 10 deepest episodes of v105 (+4,296k / DD 26.03k): P&L by session inside the episode window (k), and the first trading day with more than 2 full stops (all sessions)
| # | episode | depth | Asia | London | NY AM | NY PM | first day > 2 stops (stops that day) | worst books in the window |
|---|---|---|---|---|---|---|---|---|
| 1 | 2025-12-08..12-10 | 26.0k | -10.1 | -7.2 | -14.2 | +8.9 | 12-08 (5) | NMD03 -10.4, MX16 -9.0, LNB07 -5.2 |
| 2 | 2025-01-19..01-21 | 24.4k | -6.3 | -5.1 | -10.2 | -2.7 | 01-21 (10) | NMC01 -5.5, MX16 -5.4, NMA06 -3.6 |
| 3 | 2026-03-23..03-30 | 23.8k | -13.6 | +28.9 | -14.3 | -14.9 | 03-23 (22) | NP-DOW -8.5, N0122 -7.1, NMA04 -6.1 |
| 4 | 2025-05-29..05-30 | 23.6k | +6.9 | +1.1 | +3.5 | -16.5 | 05-29 (8) | NP-DOW -10.3, NMC01 -9.4, NP-BOND -7.8 |
| 5 | 2024-06-20..06-25 | 22.6k | -5.0 | -3.9 | -13.2 | +8.8 | 06-20 (8) | NMD03 -4.7, MX16 -4.6, LNH07 -3.9 |
| 6 | 2025-08-07..08-12 | 22.6k | -5.0 | -2.3 | +9.2 | -15.0 | 08-08 (7) | NP-BOND -9.0, NP-DOW -8.1, NMD03 -3.9 |
| 7 | 2024-09-29..09-30 | 22.0k | -9.6 | -0.1 | -6.6 | -5.7 | 09-30 (8) | NP-BOND -7.8, MX16 -7.6, NMA06 -6.6 |
| 8 | 2025-01-29..01-31 | 21.9k | +12.1 | -9.7 | -8.6 | +3.6 | 01-29 (7) | NP-DOW -5.6, NMD03 -4.6, LNB09 -4.6 |
| 9 | 2024-05-06..05-15 | 21.5k | -5.0 | -0.8 | -6.3 | -3.7 | 05-08 (3) | NMD03 -9.4, NP-DOW -6.1, LNB04 -4.9 |
| 10 | 2026-06-25..06-26 | 21.5k | -9.8 | -5.4 | +12.5 | +2.1 | 06-25 (10) | LNA03 -5.4, MX16 -5.1, N0083 -3.7 |
Reading: only one episode (12-08 / 12-10 2025: Asia -10.1, London -7.2, NY AM -14.2, with NY PM +8.9) is spread across the sessions of one day; the others are concentrated: NY PM alone in #4 and #6 (-16.5k, -15.0k), NY AM in #5 (-13.2k) and #1, Asia in #7 and #10. The first ">2 stops" day is the first day of the episode in nine of ten (3 to 22 stops), i.e. the day count of stops is high every day and does not flag the episodes in advance: v105 takes about 6-7 full stops on an average trading day.
## 2. Replay screen of cross-session day breakers on the v105 trade stream (19,000 trades; the replay reproduces the exact v105 series to the dollar with no rule; the rule scales or skips the ENTRIES made after the trigger, counted on the original outcomes; knock-on effects on the engine layers are not re-simulated, so this is a screen, not an exact row)
Trading day = 18:00 ET to 17:59 ET (entry time + 6 h).
| rule | entries scaled | income vs v105 | DD | ww | wd | held-out | luck | WF | knock-out of the delta |
|---|---|---|---|---|---|---|---|---|---|
| after 2 full stops: halve the rest of the day | 11,058 | -1,274k (70.3%) | 22.43k | -13.20k | -13.17k | 0 / 10 | 30 | 21 / 23 / 15 | FAIL / FAIL |
| after 3 stops: halve | 8,422 | -944k (78.0%) | 25.85k | -18.73k | -13.90k | 4 / 10 | 30 | 42 / 42 / 38 | FAIL |
| after 4 stops: halve | 6,535 | -819k (80.9%) | 24.83k | -18.90k | -16.16k | 0 / 10 | 30 | 27 / 19 / 8 | FAIL |
| after 5 stops: halve | 4,946 | -580k (86.5%) | 26.60k | -23.61k | -18.83k | 1 / 6 | 30 | 40 / 15 / 8 | FAIL |
| after 6 stops: halve | 3,697 | -482k (88.8%) | 23.66k | -20.39k | -18.83k | 1 / 10 | 30 | 37 / 15 / 8 | FAIL |
| after 8 stops: halve | 1,940 | -266k (93.8%) | 27.01k | -15.98k | -22.45k | 1 / 3 | 30 | 33 / 12 / 8 | FAIL |
| after 10 stops: halve | 907 | -101k (97.6%) | 26.61k | -19.96k | -23.64k | 0 / 5 | 24 | 39 / 27 / 38 | FAIL |
| after 14 stops: halve | 239 | -39k (99.1%) | 26.03k | -18.03k | -23.64k | 0 / 7 | 15 | 22 / 27 / 23 | FAIL |
| every "skip" version of the above | 239-11,058 | -79k to -2,548k | 26.0-45.8k | -18.0 to -29.2k | | 0 / 0 to 0 / 7 | 26-30 | 0-34 | FAIL |
| day P&L <= -6k: stand down 2 h / 4 h / rest of day | 491 / 870 / 2,377 | -148k / -278k / -582k | 33.5 / 38.1 / 43.0k | -21.7 / -28.1 / -30.0k | | 2 / 5, 1 / 1, 0 / 0 | 5-30 | 10-27 | FAIL |
| day P&L <= -10k: 2 h / 4 h / day | 220 / 353 / 612 | -92k / -132k / -190k | 31.4 / 29.4 / 28.8k | -21.2 / -23.1 / -25.5k | | 0 / 0 | 9-30 | 19-27 | FAIL |
| day P&L <= -12k: 2 h / day | 113 / 299 | -49k / -129k | 28.2 / 30.4k | -18.0 / -22.3k | | 2 / 2, 0 / 0 | 3 / 25 | 25-54 | FAIL |
| day P&L <= -15k: 2 h / 4 h / day | 28 / 48 / 64 | -18k / -11k / -10k | 25.01 / 27.06 / 27.20k | -18.03k | -22.65 / -21.90k | 6 / 6, 3 / 3 | 30 / 7 / 7 | 42 / 58 / 31 | FAIL |
| day P&L <= -20k: 2 h / day | 10 / 15 | -14k / -19k | 28.1 / 28.2k | -18.03k | | 0 / 1 | 0-1 | 4-9 | FAIL |
Reading: the stop-count breakers cut income by 12-60% at best DD 22.4-24.8k (after 2-6 stops): the books are built to take many small stops, so a day count of stops is not a signal; and the P&L-based breakers raise the DD in nearly every cell (stand-down after a loss skips the entries that would have recovered it: 6k-12k thresholds +2 to +17k DD). The only DD-lowering cell that keeps income above 97% is day P&L <= -15k stand down for 2 hours (DD 25.01k, -1.0k at -18k income, 28 entries skipped over 3 years): held-out 6 / 6 and luck 30 but WF 42 / 58 / 31 and the knock-out of the delta fail: it is a one-off effect of a handful of days (28 entries). The live chop (a) is NY-AM-only; a cross-session breaker is a new rule and nothing on this grid supports coding it. A forward screen is not worth running: no cell clears the in-sample gates. An exact row would need a single combined run of all four sessions with a day-level hook (not built).
