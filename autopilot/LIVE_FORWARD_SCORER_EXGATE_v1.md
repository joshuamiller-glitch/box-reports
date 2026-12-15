# LIVE_FORWARD_SCORER_EXGATE_v1 (EX-GATE; the one tool for the real forward test from 2026-12-10; research only)
Code: outputs/code/live_forward_scorer_exgate.py (standard library; it IMPORTS EX-NYPM's code/daily_forward_check_exnypm.py for the Wilson 80% formula and uses the same definitions of (a) right, (b) caught, (c) target trades flagged and the shrunk k = 25 row, so there is one set of formulas, not two). Put both files in one folder.
## Usage
`python3 live_forward_scorer_exgate.py LOG.csv --lookup ENTRY_STATE_TABLE_PARITY_EXGATE_v1 [--version ALL|FROZEN] [--from 2026-12-10] [--to YYYY-MM-DD] [--session ASIA|NY_AM|NY_PM]`
LOG.csv is either (A) the relay's ENTRY LOG of EX-NYPM's DAILY_FORWARD_CHECK_EXNYPM_v1.md (one row per entry, flagged or not, with bare outcomes; add a `side` column LONG / SHORT for the state-table flag; model_flag and rule_flag are used if present), or (B) the PUBLIC trade log trades_NQ.csv as is.
## What it prints, per session (Asia, NY AM, NY PM; London never acts)
Cumulative table: entries, state-table flag count and per 100, (a) full-stop share of flagged, Wilson 80% lower, shrunk k = 25, (b) share of all full stops caught, (c) target trades flagged, and the full-stop share of the UNFLAGGED; the 3-minute rule row (needs rule_flag) and the model row (needs model_flag); a TIME-TO-A-READABLE-VERDICT line (flags so far, flags per trading day, the flagged entries needed for an 80% half-width of 0.10 at the observed right share, the trading days that takes); per-week and per-day counts.
## What the public log can and cannot do (mode B)
- Only trades the book TOOK are in it: skipped or halved entries are missing, so this is not the check of 'what the table would have skipped' but 'what the flagged cells did'.
- Outcome = the live exit word: full stop if exit == 'Stop' and the loss is at least 95% of the book's original stop (Asia books known; NY books: the word alone), target if 'Target'; every other exit word (Cut, Take, Bell, ModelTake, ExitRatchet, ReadsOut...) is a MANAGED exit with no bare outcome and is EXCLUDED and counted (154 of 655 rows on 2026-11-23 to 12-15). The excluded managed exits are exactly the trades the live manager touched. Two biases follow, in opposite directions: (i) the full-stop SHARE of what remains is pushed UP, because only Stop and Target exits are left, so the share is Stop / (Stop + Target) (Asia base 0.692 in the public log against 0.414 in the research window; all rows 406 Stop and 130 Target of 655); (ii) a trade the manager cut early never shows its bare stop, so (b) 'caught' is UNDERSTATED. Read the flagged against the unflagged share inside the same log, never against the lab; the relay must log bare outcomes for the real check.
- The 3-minute rule flag is NOT in the log (the trail side at entry is not logged): the rule row prints 'not logged'. Needed: one column `rule_flag` (or `trail_side_3m`) per entry, computed as TRAIL3M_RECIPE_EXGATE_v1.md.
- Therefore the real check needs the relay's ENTRY LOG (mode A) with the bare outcomes, as DAILY_FORWARD_CHECK_EXNYPM_v1.md specifies; mode B is a monitor.
## Self-test: the 2026-10-30 .. 2026-12-09 entries (research entries in the entry-log format, frozen table version)
It reproduces the never-seen numbers of ENTRY_STATE_TABLE_PACK_EXGATE_v1.md exactly: Asia 372 entries, 29 flags (7.8 per 100), right 0.690 (Wilson lower 0.572, shrunk 0.562), caught 0.130, target trades flagged 8 of 95; the 3-minute rule 73 flags, 0.493, caught 0.234, 14 of 95; NY AM 143 entries, 7 flags, 0.571, caught 0.082, 0 of 80; the rule 35 flags, 0.371; NY PM 65 entries, 5 flags, 0.600, caught 0.103, 2 of 33; the rule 31 flags, 0.419. (NY AM uses all books of the session, as the pack's table does.) Time to a readable verdict from this sample: Asia about 6 more trading days at 1.1 flags a day; NY AM about 114 more trading days at 0.29 a day; NY PM about 159 more at 0.22 a day: only Asia can be read within a month or two.
## Self-test output (excerpt) and the public-log run (2026-11-23 .. 12-15)

```
# LIVE FORWARD SCORER: SELFTEST_ENTRY_LOG.csv, table version FROZEN, window 2026-10-30 .. today
closed entries 580; managed exits excluded (public log) 0; still open 0; rows are ENTRY LOG: bare outcomes

## ASIA: 372 closed entries, 26 trading days; base full-stop share 0.414
| row | entries | flagged (per 100) | (a) full-stop share of flagged | Wilson 80% lower | shrunk k=25 | (b) caught | (c) target trades flagged | full-stop share of UNFLAGGED |
|---|---|---|---|---|---|---|---|---|
| state table (FROZEN) | 372 | 29 (7.8) | 0.690 | 0.572 | 0.562 | 0.130 | 8 of 95 | 0.391 |
| 3-minute rule | 372 | 73 (19.6) | 0.493 | 0.419 | 0.473 | 0.234 | 14 of 95 | 0.395 |

TIME TO A READABLE VERDICT (state table): flagged so far 29 (1.12 per day over 26 trading days); about 35 flagged entries are needed for an 80% half-width of 0.10 at right 0.69, so about 6 more trading days

per week (Monday): entries / flagged / flagged full stops / unflagged full stops
- 2026-10-26: 1 / 0 / 0 / 0
- 2026-11-02: 32 / 4 / 3 / 14
- 2026-11-09: 77 / 5 / 3 / 33
- 2026-11-16: 71 / 4 / 3 / 34
- 2026-11-23: 88 / 9 / 6 / 19
- 2026-11-30: 72 / 5 / 3 / 25
- 2026-12-07: 31 / 2 / 2 / 9

per day: entries / flagged / flagged full stops / flagged targets
- 2026-10-30: 1 / 0 / 0 / 0
- 2026-11-05: 1 / 0 / 0 / 0
- 2026-11-06: 31 / 4 / 3 / 1
- 2026-11-09: 7 / 1 / 1 / 0
- 2026-11-10: 23 / 1 / 1 / 0
```

Public log, ALL table, from 2026-11-23 (managed exits excluded):
```
# LIVE FORWARD SCORER: trades_NQ.csv, table version ALL, window 2026-11-23 .. today
closed entries 501; managed exits excluded (public log) 154; still open 0; rows are PUBLIC LIVE LOG: only trades the book took; the outcome is the live exit word, not the bare outcome

## ASIA: 146 closed entries, 16 trading days; base full-stop share 0.692
| row | entries | flagged (per 100) | (a) full-stop share of flagged | Wilson 80% lower | shrunk k=25 | (b) caught | (c) target trades flagged | full-stop share of UNFLAGGED |
|---|---|---|---|---|---|---|---|---|
| state table (ALL) | 146 | 10 (6.8) | 0.800 | 0.602 | 0.723 | 0.079 | 2 of 45 | 0.684 |
| 3-minute rule | not logged (needs rule_flag / trail_side_3m per entry) | | | | | | | |

TIME TO A READABLE VERDICT (state table): flagged so far 10 (0.62 per day over 16 trading days); about 26 flagged entries are needed for an 80% half-width of 0.10 at right 0.80, so about 27 more trading days
```
