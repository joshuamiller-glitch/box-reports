# LIVE_LOG_SPEC_EXNYPM_v1: what the relay's entry log must record (EX-NYPM, 16 Dec 2026; for DAILY_FORWARD_CHECK_EXNYPM_v1c and LIVE_FORWARD_SCORER_EXGATE_v1b)

FILE: `entry_log_<SESSION>_<YYYYMM>.csv` (SESSION = NYAM, NYPM, ASIA, LONDON), UTF-8, header row, one row per ENTRY SIGNAL, written at the signal second; the outcome columns are filled in a second pass (see 3). Rotate monthly; never edit a closed month except to fill outcome columns. One file per session so each scorer run is one session.

## 1. Columns written at the signal second (every entry, flagged or not, skipped or taken)
| column | type | meaning |
|---|---|---|
| session | text | NYAM / NYPM / ASIA / LONDON (the pack's session) |
| book | text | book name exactly as in the trade log's `book` column (not book_id) |
| side | text | LONG / SHORT |
| signal_ns | int64 | signal time, exchange ns UTC (the second the book decides) |
| entry_ns | int64 | order time = signal_ns + 1 s (the training convention); the actual fill time goes in fill_ns |
| trading_day | date | ET date of (entry time + 6 h) |
| fade | 0/1 | 1 for the draft fade books (NY-FIB, NY-NODE, NY-BOLL, NP-DELTA, and the Asia / London fade books of the book table) |
| model_pack | text | pack name and revision (e.g. bundle_entry_NYAM_v2n): each pack is scored separately |
| model_odds | float | the calibrated committee odds at the entry second (17 digits) |
| dial1, dial2, dial3 | 0/1 | the flag at each dial line (LOW / MEDIUM / HIGH) |
| model_flag | 0/1 | the flag of the DIAL THE STRATEGY RUNS (the one the action uses) |
| state_cell | text | book and side as `book:SIDE` (Asia book rule: `book:BOOK`) |
| state_flag | 0/1 | the state-table flag (the pack's lookup version in state_version) |
| state_version | text | lookup name and X (e.g. ALL_2026-12 X=0.477) |
| rule_flag | 0/1 | the 3-minute trail rule: 1 = the entry is against the 3-minute trail side (TRAIL3M_RECIPE_EXGATE_v1.md) |
| trail_side_3m | -1/0/+1 | the trail side itself (0 while warming up) |
| action | text | what the strategy did at the flag: skip / halve / none (taken at full size) |
| risk_pts | float | original stop distance in points |
| target_pts | float or empty | target distance in points (empty = no target) |
| lots | int | lots planned |

## 2. Fill details (written when the order fills; empty if skipped)
fill_ns, fill_price, lots_filled.

## 3. Outcome columns (second pass, after the trade or its bare replay is over)
| column | type | how the relay gets it |
|---|---|---|
| bare_exit | text | Stop / Target / Other: the exit of the BARE replay of this entry (same entry second, ORIGINAL stop and target, no manager, no skip, no halve): for an untouched live trade it is the live exit; for a skipped, halved or manager-touched entry it comes from the engine's bare replay run on the day's tape after the day closes (the same bare-replay engine that makes the lab tables: one run per day, outside session hours) |
| outcome_full_stop | 0/1 | bare_exit = Stop at the original stop (-1 R); empty while the replay is not finished |
| outcome_target | 0/1 | bare_exit = Target |
| bare_exit_ns | int64 | time of the bare exit |
| bare_R | float | the bare result in multiples of the stop |
| live_exit_word, live_exit_ns | text, int64 | the live trade's own exit (for information only; the check never uses live P&L of a managed trade) |
Rows with outcome columns empty are "still open" and are skipped by the scorer.

## 4. What the relay never needs to log
Per-second prices or books, any model input value (the 77 / 79 inputs), order-book depth, live P&L, tick data, the pack's weights, entries of sessions without a pack, anything outside the signal second. The 77 / 79 inputs are only logged for a debugging day on request (inputs_<session>_<date>.csv, same order as the pack), not for the forward check.

## 5. Example rows (32 columns, header = sections 1-3 in order; illustrative values)
NY AM (skipped entry, bare replay hit the stop):
`NYAM,NY-OFI,SHORT,1795013401000000000,1795013402000000000,2026-12-17,0,bundle_entry_NYAM_v2n,0.5412903225806452,1,1,0,1,NY-OFI:SHORT,1,ALL_2026-12 X=0.477,1,-1,skip,60.0,,3,,,,Stop,1,0,1795015120000000000,-1.0,,`
Asia (halved entry, live and bare both stopped; the book rule makes the cell the book):
`ASIA,KO-FIB,LONG,1795004710000000000,1795004711000000000,2026-12-17,1,bundle_entry_AS_v2n,0.6620689655172414,1,1,1,1,KO-FIB:BOOK,1,BOOKRULE_2026-12 X=0.42,0,1,halve,30.0,120.0,8,1795004712000000000,29561.25,4,Stop,1,0,1795005031000000000,-1.0,Stop,1795005031000000000`

## 6. Checks the scorer runs on the file
entry_ns = signal_ns + 1 s; one row per (book, side, signal_ns); outcome_full_stop and outcome_target never both 1; skipped entries have empty fill columns but must still get a bare outcome; flags 0/1 only; rows from a pack revision are kept in the file under their model_pack name and never mixed with another revision's figures.
