omitted: 12 of the 33 ON books without a per-signal ledger; benchmark B incomplete (no model components, no checklist); off-book voters kolnb07 / kolnh07 / kolnb04 missing

# ROSTER SELECTION, WAVE 2 NOTE (version 1; DESCRIPTIVE; research only; points and contracts only; EXPLORATORY; contaminated: not an out-of-sample test)
Adds the 8 replayed lists that pass the haircut screen of the cross-market registry (SHORTLIST_v4_replay_haircut.csv 7ffad01e...; full-window replay files; per-trade net per lot after fee minus 0.75 points per trade; first-print entry, base bracket, no manager, no gates, no size chain; the list's own lots and stop used; size costs of the cost study applied by the ladder) to the all-21-book E4 roster at the same exposure matching as the main procedure (E4 half and E4 capped at 3 budgets; ladder factor applied to the list's lots too). The 4 micro lanes of the shortlist are NOT used (gross, no cost model). The lists were selected or frozen on data including the test period: the TEST column is NOT out-of-sample for them. Counted in R: 8 lists x 2 budgets x 3 windows x 3 rosters = 144 evaluations (8 additions x 2 budgets = 16 roster tests); BH family +8 tests (one per list). No list was added to the frozen file of the main search and nothing here changes its result.
## TEST window (E4 half budget; reused dates; contaminated for the lists)
| list | median week (roster alone of 21 books / plus list) | closing drawdown (21 books / plus list) | net (21 books / plus list) | comparator row median week / drawdown |
|---|---|---|---|---|
| L732f05d4 | 1,064 / 1,110 | 4,097 / 5,025 | 69,979 / 76,114 | 1,382 / 5,125 |
| L06c82c2a | 1,064 / 998 | 4,097 / 4,651 | 69,979 / 73,294 | 1,382 / 5,125 |
| L526d3fe0 | 1,064 / 890 | 4,097 / 4,821 | 69,979 / 69,849 | 1,382 / 5,125 |
| L9e56fd71 | 1,064 / 933 | 4,097 / 5,347 | 69,979 / 72,449 | 1,382 / 5,125 |
| L06c0e4cb | 1,064 / 994 | 4,097 / 4,592 | 69,979 / 75,986 | 1,382 / 5,125 |
| L7c9a4d01 | 1,064 / 1,083 | 4,097 / 4,964 | 69,979 / 75,074 | 1,382 / 5,125 |
| L0eef44e1 | 1,064 / 1,117 | 4,097 / 4,581 | 69,979 / 74,114 | 1,382 / 5,125 |
| L4bdd521a.BRF80_40_w4 | 1,064 / 993 | 4,097 / 4,498 | 69,979 / 73,587 | 1,382 / 5,125 |
## VALIDATION window (E4 half budget)
| list | median week (roster alone of 21 books / plus list) | closing drawdown (21 books / plus list) | net (21 books / plus list) | comparator row median week / drawdown |
|---|---|---|---|---|
| L732f05d4 | 1,147 / 1,080 | 1,626 / 1,724 | 14,521 / 15,062 | 1,460 / 1,847 |
| L06c82c2a | 1,147 / 1,124 | 1,626 / 1,566 | 14,521 / 15,795 | 1,460 / 1,847 |
| L526d3fe0 | 1,147 / 1,097 | 1,626 / 1,416 | 14,521 / 15,416 | 1,460 / 1,847 |
| L9e56fd71 | 1,147 / 958 | 1,626 / 1,722 | 14,521 / 15,987 | 1,460 / 1,847 |
| L06c0e4cb | 1,147 / 1,213 | 1,626 / 1,724 | 14,521 / 15,574 | 1,460 / 1,847 |
| L7c9a4d01 | 1,147 / 1,150 | 1,626 / 1,576 | 14,521 / 15,300 | 1,460 / 1,847 |
| L0eef44e1 | 1,147 / 1,059 | 1,626 / 1,724 | 14,521 / 14,350 | 1,460 / 1,847 |
| L4bdd521a.BRF80_40_w4 | 1,147 / 1,179 | 1,626 / 1,717 | 14,521 / 15,952 | 1,460 / 1,847 |
## Reading
At matched exposure every added list RAISES the closing drawdown of the 21-book roster on the TEST window (from 4,097 to between 4,498 and 5,347) and moves the median week by -174 to +53 (three lists higher, five lower); net rises by 2,500 to 6,100 for seven of the eight lists (one list -130). On VALIDATION the drawdown is higher for five of eight and the median week lower for five of eight. No list gives a higher median week with a lower drawdown on both windows; the 21-book E4 roster at its matched row stays below the comparator row on median week (the comparator is the full-simulation row with day controls). The replay is optimistic by about 0.75 points per trade even after the haircut is applied here only on the list trades (the chain books carry the engine's own costs). Conclusion: no registry list is shown to improve ordinary-week income or marked downside when added to the E4 books at the same exposure; this is descriptive on contaminated dates and is not a validation of any list. The lists remain candidates for an independent test only if untouched dates become available.
Files: outputs/p9_roster/out/wave2_descriptive_FIT_VAL_TEST.csv (all budgets and windows).
