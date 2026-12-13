# NY PM range inputs: independent audit (EX-GATE, 13 Dec 2026; own code rgaudit.py, not EX-NYPM's)
Sample: 200 random NY PM entries 2024-07..2026-12 (seed fixed) from his stored table /tmp/rb/wb/feat2_NP.parquet (RG_*), side and stop R from my K10 NY PM trade lists and event files.
Independent data path: 1-minute bars rebuilt by me from the raw NQ print arrays (store3 days_root: ts / px / sz / inst), regular hours 09:30-16:00 ET, front contract = the instrument with the largest RTH volume that day, bar stamp = minute start; his table was built from a separate 1-minute bar file (NQ_1m.parquet). Recipe applied exactly as in NY_DESK_RANGE_RECIPE_EXNYPM_v1.md: usable bars = RTH bars that START strictly before the entry minute; opening range = usable bars starting before 10:00; prior day = the last earlier ET day with RTH prints, with its own front contract, last RTH close / RTH high / RTH low.
| input | max diff vs stored | rows differing (>1e-6 / of 200) | causal | note |
|---|---|---|---|---|
| RG_pos | 0 | 0 | yes | uses only bars before the entry minute |
| RG_range_R | 0 | 0 | yes | (hi - lo) / R |
| RG_vwap_R | 2.6e-6 | 1 | yes | float rounding |
| RG_or_R | 0 | 0 | yes | NY PM entries are at or after 12:00: the 09:30-10:00 opening range is complete before every entry; no day-final value used |
| RG_prior_close_R | 2.85 (one row) | 1 | yes (causal) | one wrong-contract row, see below |
| RG_prior_hi_R | 0.52 (one row) | 1 | yes (causal) | same row |
| RG_prior_lo_R | 3.21 (one row) | 1 | yes (causal) | same row |
Result: 199 of 200 rows reproduce all seven inputs exactly from raw prints; no input reads at or after the entry minute.
Leak probe (does the test have power?): recomputing RG_pos with bars up to AND including the entry minute changes the value in 198 of 200 rows, so the stored values are the strict (before the entry minute) version.
Prior day complete before the entry: yes for every row (prior day = an earlier ET date, its last RTH bar before 16:00 ET, or the early close on half days; no row uses the current day's close, high or low for the prior-day levels).
Findings that are not look-ahead but matter for plumbing:
1. WRONG-CONTRACT ROW (1 of 200): NP-BOND 2026-10-20 12:01 ET: his prior-day close / high / low are 342 points (2.85 R at R = 120) away from mine; my front contract is the same on both days (id 261401), so his table took the prior day from another contract (a back-month instrument winning the volume count in the vendor bar file). Effect on the three prior-day inputs of that row only (-3.41 R in his table against -0.56 R).
2. ROLL DAYS (3 of 200): on a roll day the front contract of the day differs from the previous day's front (2025-06-18, 2024-12-19, 2026-06-17); his table and mine both take the prior-day levels from the previous day's own contract and the price from the current front, so the three prior-day inputs carry the calendar spread on those days (both agree, 0 difference), i.e. an artefact of the recipe, not a leak; live needs an explicit rule for the roll (compute the prior-day levels on the same contract as the entry, or roll-adjust).
3. Not checked here: the six DS (desk-state) inputs (EX-NYPM's own audit 0.0; they come from the base engine trade log, no raw data of mine), N3_dstopR, F1-F6.
Verdict: the seven NY PM range inputs are causal at the entry and reproducible from raw prints (199 / 200 exact); the NY PM cut_two_thirds effect does not come from a look-ahead in them. Two plumbing items remain: the roll rule and the wrong-contract row (0.5 percent of rows).
Data: serverC /mnt/l2/l2vast/_exgate_v157/audit/rg_audit_rows.csv (200 rows, mine and his values side by side).
