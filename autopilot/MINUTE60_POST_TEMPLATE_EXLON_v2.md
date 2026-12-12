# MINUTE60_POST_TEMPLATE_EXLON_v2 (EX-LON, 12 Dec 2026; NEW VERSION: in the SIZE and PER BOOK lines read lots against the CAP-FIRST table in NIGHT1_SIZE_CHECK_CAP_FIRST_EXLON.md: LOW entries KO-RVWB 4, AS-RSI 4 (2 with clip), AS-PNF 6, KO-FIB 8 (4 with clip), KO-FADE 3, KO-V3B16 4, HIGH at the cap; AS-FADE 3 always (bare); add one field to the SIZE line of the paste block: "ER half lines (CHOPPY-MARKET SIZER) seen <n>, on a LOW entry without the line <none|book ts>"; nothing else changes)

# MINUTE-60 POST TEMPLATE FOR THE RELAY (EX-LON, 12 Dec 2026; Asia night 1: Sun 13 Dec 23:00Z = 16:00 MT; POST AT 00:00Z = 17:00 MT; same template on every Asia night: 60 minutes after 23:00Z (22:00Z in summer time); field names = the checklist (FIRST_NIGHT_CHECKLIST_v19.md rows 1-13) and the size / signal / exit lines; the market log columns (LIVE_5S_LOG_COLUMNS.md: contract_symbol, roll_flag) are a separate file and only matter on the roll day)
PASTE THIS BLOCK AND FILL THE BRACKETS (one line per item; write 'none' where nothing happened; add the log line only for anything abnormal):
```
MINUTE-60 | night key <ET date of 18:00 ET start> | posted <HH:MMZ> / <HH:MM MT>
LOAD      | build <v160?> | contract_id <id> | counter at 23:00Z <0?> | reload lines <none|ts>
SIZE      | size lines taken <n> blocked <n> | lots_traded above cap_lots <none|book ts> | cap_bound lines <n>
PER BOOK  | KO-FIB n=<> lots <> | KO-RVWB n=<> lots <> | AS-PNF n=<> lots <> | AS-RSI n=<> lots <> | AS-FADE n=<> lots <> | KO-FADE n=<> lots <> | KO-V3B16 n=<>  (entries taken in the first hour; baseline per book in FIRST_NIGHT_COMPARISON_SHEET_EXLON.md: AS-FADE about 7.6 a night, KO-FIB 3.0, KO-RVWB 3.5, AS-PNF 1.8, AS-RSI 1.2, KO-FADE 0.7, KO-V3B16 0.6; the first hour carries about 20-45% of them)
CLIP      | KO-FIB range2/clip_fired <> | AS-RSI <> | first decision after load clip_window_ok = 0 <yes|no>
EXITS     | per book exit words (first hour): KO-FIB <Stop x, Target x, Partial x> | KO-RVWB <> | AS-PNF <> | AS-RSI <> | AS-FADE <> | KO-FADE <>   (OLD-BUILD SYMPTOM CHECK: a trade that reached 0.5 T and then ended at -R, or a winner that sold ALL lots at +T with no partial line = old structure: FLAG)
COUNT     | counted-full-stop lines <n> | n_fullstops_so_far at the last signal <n> | RECOUNT (pair_recount_v2.py on the exit log) <n> | match <yes|no>
PAIR      | armed <yes|no> (count >= 3) | third counted stop at <HH:MMZ / HH:MM MT> | pause until <HH:MMZ> | signals blocked <n> | signals halved <n> | half before the 3rd stop <none> | blocked signal reappeared <none>
GATES     | signals not taken: <n> | gate named <position state|stack cap|loss counter|zone counter|model band|NONE>   (no gate named = NOTE FOR THE RELAY)
MANAGER   | action lines (N1 / N2 / partial) <n>, any missing field <none>
SCORES    | scores_NQ.csv rows <n> | missing-inputs <0?> | latency max <ms> | model action <none>
FAIL ROWS | <none | runbook row numbers>
```
HOW TO FILL THE COUNT LINE: export the exit lines (book, entry time, exit time, first entry price, LAST exit price, word) and the signal lines of the first hour to the CSV layout of PAIR_RECOUNT_TOOL_EXLON.md and run python3 pair_recount_v2.py log.csv. EXPECTED IN THE FIRST HOUR (last 25 recent nights): a counted stop on about 3 nights in 10 within the first hour; the pair armed by 00:00Z on about 1 night in 4 (17% of armed nights have their first pair action inside the first hour, 61% within two hours); so 'armed no' at 00:00Z is the usual line.
Mountain times for the template: the Asia night 16:00-00:00 MT (23:00Z-07:00Z); minute 60 = 17:00 MT = 00:00Z.
