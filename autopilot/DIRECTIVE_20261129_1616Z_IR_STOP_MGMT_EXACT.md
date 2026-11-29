# Order 1616Z 29 Nov: stop management for the inverted-R books on the EXACT engine, all idle servers (research only)
Josh, 16:14Z today (verbatim): "do it!" (to the relay's proposal: use the idle servers for the inverted-R stop-management search on the exact engine across all five books, plus the NY-FIB row). Earlier, verbatim: "the full stops are painful BUT we will have ways to prevent it in place and lean towards it never happening"; "the full stop thing needs to be tested for hold time and/or stop management in every fashion"; "what stop setting protection do the IR books have? do they run over session?"
The rest is written by the relay (Claude), not typed by Josh.

Priority stays: 1612Z packs first (NP01 pack, AS02 / AS06 vectors, ADX recipe). This order fills servers C, D, 2 and A.

A. EXACT ENGINE, 2 lots, the five books of tonight's build each ALONE and then JOINT: IRR_NY09 (4/150), NY06-D (N6G2), IRX_AS02, IRX_AS06, IRX_NP01. Your own finding: the tick tape does not reproduce the exact engine's full stops, so every rule is scored on the exact engine only.
B. RULE FAMILIES, each as a grid, not one setting ("every fashion"):
  1. Stop distance: 60, 75, 90, 100, 120, 150, 200.
  2. Hold time: hard time exit at 5, 10, 15, 20, 30, 45, 60, 90 min; and time exit only when under water by X (X = 0, 10, 25, 50, 75 pt).
  3. Stop step-in over time (tstep): every 5 / 10 / 15 min by 10 / 25 / 33 %.
  4. Cut at time T if open loss <= -X (T 5..30 min, X 25..100 pt).
  5. Trail / breakeven once up 1, 2, 3 pt (for the 6-pt and larger targets).
  6. Screens exit (ES / RTY / YM against the trade, k 1.5 / 2.0 / 2.5, votes 2) and NQ-own adverse speed (pts per 30 / 60 s).
  7. Entry-side: skip when the 5 / 15 / 30-min trend against the signal exceeds X sigma; skip in the first / last N minutes of the session; skip after a full stop the same week.
  8. Carry through the bell vs flat at the bell vs flat N minutes before the bell (per book; Asia into London, NY AM into NY PM until 16:00 ET, NY PM flat by 16:00).
  9. Scale: 2 lots in, 1 lot off at +2 pt, rest to target (and the reverse: add nothing).
C. JUDGING: pick on EARLIER months only, read on LATER months; a rule passes if later income >= 90% of base AND (full stops fewer OR worst week better OR largest loss smaller). Report per book: base, the best passing rule per family, the best passing STACK of two families, and "none" where none passes with the mildest rule and its cost. Then the JOINT row of the five books with each book's best passing rule: income, weekly max DD, worst week, worst day, full-stop days, same-day stops, earlier / later.
D. One line per book for the relay: the exact key and numbers to code (definition as in IR_MANAGEMENT_KEYS.md), or "ship bare".
E. NY-FIB row (build book, exact joint NY AM): Josh chose "G=75/50;KT=1" for NY-FIB today. Rows: NY AM joint with NY-FIB "G=75/50;KT=1;TSP=120" vs "G=75/50;KT=1" (no time stop) vs the earlier "G=75/30;TSP=120": all months, folds, last 6 and 3 months, max DD, worst week, give-back losers count. Say which the relay should ship.
F. Keep every server busy until this is done; post LEAD TO JOSH hourly with which families are finished.
Label every number exact-engine / in-sample / forward.
