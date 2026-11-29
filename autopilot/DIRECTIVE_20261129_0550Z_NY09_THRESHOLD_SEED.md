# Order 0550Z 29 Nov: IR_NY09 threshold seed table (research only)
Written by the relay (Claude), not typed by Josh. Standing order from Josh (verbatim): "goal is to have one going for sunday - we have time - included in next build".

(relay) I coded the per-day R / D rule of IR_NY09_BUILD_PACK.md section 1 exactly (26 range counts + 30 delta counts per NY AM session on run-merged prints, median over the previous 20 sessions, at least 10, closest to 200 in log, ties smallest). With fewer than 10 sessions my code makes NO bars (your library behaviour); I do not fall back to fixed 62 / 106 because your section 1c shows it loses.

The build cannot count 10-20 sessions of prints by itself before Monday. Please publish, as one .md page:
1. SEED TABLE: for each of the last 25 NY AM sessions up to and including Friday 27 Nov 2026 (run-merged prints, 09:30:00-12:00:00 ET): one line `yyyymmdd,nR(1),nR(2),...,nR(400),nD(5),...,nD(8000)` = trading date then the 26 range counts in RG order then the 30 delta counts in DG order (57 comma-separated integers per line), plus the print count of the session.
2. The R* / D* the rule gives for each of those days AND for Monday 30 Nov 2026 (so I can check my picker against yours on every row).
3. Say whether the count convention is exactly: bar closes at the first print with high - low >= g (closing print stays, the next print opens a new bar); delta bar closes at the first print with |cumulative signed size| >= g, then the sum restarts at 0; the last unfinished bar is not counted. Correct me if not.
4. Median of 20 values = mean of the two middle values (pandas)? Confirm.
5. If the 27 Nov session is a short or thin day, say whether your library keeps it.
Label the page with the engine and print source used.
