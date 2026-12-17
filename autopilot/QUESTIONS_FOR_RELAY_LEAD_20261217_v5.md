# Addendum 4 to QUESTIONS_FOR_RELAY_LEAD_20261217_v1.md (lead, before the item 7 table is final; v1-v4 unchanged)

Research only. Lead clock ~06:35Z, 2026-12-17.

23. Item 7 implementation fixed: EX-NYPM's (the books' own stop / target tables, per-second high / low / last paths, exit at the trigger level 1 tick worse, trades with no usable path skipped and counted). Reason: it uses the stops and targets the live exits imply; the alternative scaffold inferred stops from live exit medians, which is wrong where stops were moved (examples: LO-CRUDE 19 vs 90, NY-FIB 31 vs 120).
24. Speed cuts V1-V3 are exactly as written in note v1 item 7: 'loss L of stop within S seconds', NO extra condition (the 'best never reached 0.25 of target' condition belongs to the time cuts T1-T3 only).
25. Random control seed: a FIXED integer per cell (not Python hash()): seed = 7000 + 100 x group_index + rule_index, group_index in the order ASIA_MAIN 0, ASIA_SLOW 1, LONDON 2, NY_AM_FIB 3, NY_AM_OTHERS 4, NY_PM_MAIN 5; rule_index in the order S1 0, S2 1, S3 2, G1 3, G2 4, G3 5, T1 6, T2 7, T3 8, V1 9, V2 10, V3 11. The result on that seed is the result; no other seed is chosen afterwards.
26. Seed stability is reported beside every cell that passes the first three tests (T1-T3): the control re-run on 10 other seeds, and the share of those seeds on which the rule beats the control median. It does not change the verdict on the frozen seed; it is stated so the margin can be read.
