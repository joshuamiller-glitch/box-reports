# EX_V104_FORWARD - forward check, NOV 5-13 ONLY (2026-12-04)

**CAVEAT (read first):** the exact rows landed so far reflect 2026-11-05..11-13 only (7 trading days: Thu-Fri 11-05 / 11-06 = week 1, Mon-Fri 11-09..11-13 = week 2). The engine store (ev1113b) ends 11-13 and the dispatcher skips months after 202611, so the forward events for 11-16..12-02 (EX-GATE's _ext1116 files) are in the streams but were NOT simulated; every 202612 row is ineligible; every NP row for 202611 fails (feed age_2026-11.parquet has 13 of 31 columns). So NY PM is missing from this table, and no conclusion beyond Nov 5-13 is drawn. EX-GATE is building an extended store and result tree; the reader code/ex_fit/r457_fwdread.py takes the tree path and months as arguments and will produce the 4-week table.

Sets: R450 FWD4 (19 books with forward events, NY-FIB on the corrected table, LNB04 corrected convention; AS + LO + NY AM only) and R451 variants (NY AM session replaced; London halt off). Trading day = exit date + 6 h (Sunday-evening Asia belongs to Monday). DD is the peak-floored-at-0 drawdown of the summed daily series, worst day the worst trading day.

| set | week of 11-02 (11-05, 11-06) | week of 11-09 | total | DD | worst day |
|---|---|---|---|---|---|
|   session AS             | -1.4k | +4.0k | +2.7k | 12.9k | -10.2k |
|   session LO             | -1.9k | +2.0k | +0.1k | 5.4k | -3.6k |
|   session NY             | +1.4k | +49.4k | +50.8k | 6.0k | -6.0k |
| NY chop off              | -1.5k | +57.2k | +55.7k | 4.1k | -4.1k |
| NY sizer 0.40            | -1.8k | +41.0k | +39.2k | 11.5k | -11.5k |
| NY-FIB lots 1            | -2.7k | +48.9k | +46.2k | 8.3k | -8.3k |
| NMA04 off                | -2.4k | +52.1k | +49.8k | 9.3k | -9.3k |
| NY-FIB 1 + NMA04 off     | -3.2k | +45.7k | +42.5k | 9.3k | -9.3k |
| NY triple                | -3.2k | +47.6k | +44.4k | 8.8k | -8.8k |
| London halt off          | -1.8k | +55.4k | +53.5k | 8.3k | -8.3k |

## What Nov 5-13 says (weekly numbers, no p-values, 7 trading days)
- Total book (AS + LO + NY AM, no NY PM): +53.5k; week 1 -1.8k, week 2 +55.4k; DD 8.3k, worst day -8.3k (NY AM 11-11 -6.0k, Asia -10.2k on the 11-09 session day in its own session series).
- NY AM chop (a) cap 3 OFF: +55.7k, DD 4.1k, worst day -4.1k: the forward days do NOT support chop (a): it cost 2.2k and added 4.2k of DD in this 7-day window (one episode: 11-11).
- NY AM sizer 0.40: +39.2k, DD 11.5k: worse than 0.30 in this window (supports 0.30 over 0.40: -14.3k and +3.2k DD).
- NY-FIB lots 1: +46.2k, DD 8.3k (same DD, -7.3k income); NMA04 off: +49.8k, DD 9.3k; NY-FIB 1 + NMA04 off: +42.5k, DD 9.3k; triple: +44.4k, DD 8.8k: none of the NY AM cuts lowers DD in these 7 days and all cost 3.7-11k of a strong week: they contradict the cut candidates (weak evidence: one week, one NY AM episode).
- London halt off: identical to halt on (the halt never acted in these days).
- 7 days is far too short to rank rules; the full Nov 5 - Dec 2 table waits for the extended store.
