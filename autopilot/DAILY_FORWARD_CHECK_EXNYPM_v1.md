# DAILY_FORWARD_CHECK_EXNYPM_v1: the exact daily forward check of the entry-model flags against the 3-minute rule (EX-NYPM, 15 Dec 2026; research only)

Purpose: from 2026-12-10 onward, from the relay's public trades log, measure on UNSEEN live entries what the lab measured out of fold: of the entries the entry model flagged (skip / halve), how many ended at the full stop, how many of all full stops did it catch, and how many target trades did it flag, next to the 3-minute trail rule on the same entries. The reference code is code/daily_forward_check_exnypm.py (standard library; copy on box 1 /mnt/l2/l2vast/_exnypm_box1/daily_forward_check.py); tested on the lab table (881 NY AM entries after 2026-06-14).

## 1. What the relay logs (one row per ENTRY, flagged or not, every session separately)
session, book, side (LONG / SHORT; the state-table cell is book x side), entry_ns, trading_day (the strategy's trading day, ET date of entry + 6 h), fade (0 / 1; the draft fade list: NY-FIB, NY-NODE, NY-BOLL, NP-DELTA, plus the Asia / London fade books of the book table), model_flag (1 = the pack's action at the entry second, dial as live: skip or halve counts as flagged; log the dial), model_odds (the calibrated committee odds at the entry second: needed for the matched-count row), rule_flag (1 = the entry is against the 3-minute trail: ATR 70 x 1.5, TRAIL3M_RECIPE_EXGATE_v1.md), outcome_full_stop, outcome_target (see 2), and the S6-S8 caveat of the recipe (flow inputs fed as trained). EVERY entry must be logged, including the ones the live book skipped, because the check needs the outcome of the entry as if it had been taken.

## 2. The outcome definition (the only place where live and lab can differ)
- outcome_full_stop = 1 if the bare trade ends at its ORIGINAL stop (-1 R, exit counted), 0 otherwise. For an entry the live book took untouched by the manager, it is the live exit. For an entry the manager changed (cut, half, take, stop to entry) or the entry model skipped, it must come from the BARE replay of that entry (same entry second, original stop, no manager), computed by the engine from the tape after the trade would have ended (a skipped or halved entry is a counterfactual; never use the live P&L of a managed trade).
- outcome_target = 1 if the bare trade ends at its target; books without a target are 0 for every entry (and have no target row).
- A trade whose bare outcome is not yet known (still inside its maximum life, 5 hours at most for NY AM / NY PM) is left EMPTY and is excluded from every denominator (reported as "still open"). Entries are scored only after the day is closed.
- Roll days are excluded (contract roll inside the data); entries with an unavailable input group are logged with missing_rule values as the recipe says, never dropped.

## 3. The daily computation (per session; non-fade books are the test set, fade books a reference table; London / Asia / NY AM / NY PM separately)
For the window [2026-12-10, today] (cumulative) and for the last 20 trading days (rolling), over the CLOSED entries:
1. entries N; flagged n_m (model), n_r (rule); flags per 100 = 100 n / N.
2. (a) right = full-stop share of the flagged = k / n, with k = flagged entries with outcome_full_stop = 1; 80% Wilson lower band (z = 1.2816): lo = (p + z^2/2n - z sqrt(p(1-p)/n + z^2/4n^2)) / (1 + z^2/n); shrunk (k 25) = (k + 25 b) / (n + 25) with b = the base full-stop rate of all N entries.
3. (b) caught = k / (all entries with outcome_full_stop = 1 in N).
4. (c) target flagged = flagged entries with outcome_target = 1, as a count of all target trades and as a share.
5. The same four figures for the RULE row, for the MODEL row as logged, and for the MODEL AT THE RULE'S COUNT (top-n_r entries by model_odds): the like-with-like row; the verdict "model beats rule" uses the matched-count row (the model beats the rule only if (a) and (b) are better and (c) is not worse), and is printed only when n_r >= 30; below that the table prints the figures and "too few flags".
6. A per-day table: entries, model flags, model-flagged full stops, model-flagged targets, rule flags, rule-flagged full stops, rule-flagged targets.
Rolling 20-day figures are for monitoring; the decision figure is the cumulative one.

## 4. How long until the check can say something (from the lab rates; not a guarantee)
NY AM non-fade: about 4-5 entries per trading day, the dial flags 6-14 per 100 = 0.3-0.6 flags per day, the rule flags about 30 per 100 = 1.3 per day; an 80% Wilson half-width of 0.10 on (a) needs about 60 flags: 100-200 trading days for the model dial, about 45 days for the rule. NY PM non-fade: about 3 entries per day: longer. So: run the table daily, but read the model-vs-rule verdict from the cumulative window after n_r >= 30 (about 25 trading days for the rule) and the dial rows only after 60 model flags; do not read the last-20-days window as evidence.

## 5. Traps
(1) Survivorship: only taken entries have a live outcome; the skipped ones need the bare replay (see 2). (2) The log must carry the flags as the live code computed them at the entry second, not recomputed later (recomputed flags see later data). (3) Same trading day and entry second as the lab tables (entry_ns = signal + 1 s). (4) The 3-minute rule flag must use the SAME bars as the lab (quote-mid, finished 3-minute bar before the signal minute); a rule computed from trade-price bars is a different rule. (5) Shrunk figures always use k = 25 around the base rate of the same entries. (6) Entries logged before 2026-12-10 are not part of the forward check even if the model was live (the lab months end 2026-11-05). (7) Dial or pack revisions start a new window: log the pack name with each row and report each pack separately.

## 6. Run
python3 daily_forward_check_exnypm.py LOG.csv --from 2026-12-10 --session NYAM > DAILY_FORWARD_NYAM_YYYYMMDD.md (one run per session; --to for a closed window). Output: the table of 3 above and the per-day table. No profit tables.

## 7. Reading the public trade log instead of the entry log (EX-GATE's mode B, LIVE_FORWARD_SCORER_EXGATE_v1.md)
A monitor only, not the check: it holds only the trades the live book took, with the live exit word, so (1) there is no rule row (the trail side at entry is not logged); (2) managed exits (cut, take, half, model exits) have no bare outcome and are dropped; what remains is Stop and Target exits only, so the full-stop share becomes Stop / (Stop + Target) and is biased UP (Asia public log 0.692 against 0.414 in the research window); (3) (b) 'caught' is understated, because a trade the manager cut early never shows its bare stop. Use it for counts and the per-week trend, never for the verdict.
