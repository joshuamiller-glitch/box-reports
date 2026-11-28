# SUNDAY R6 ONE-RE-ENTRY VECTOR (W-SUNDAY-MX)

RULE (code/th_sunday/mx_algo.py, mode one_new_extreme, sesskey): for each managed book, when its trade closes on its RATCHETED resting stop (exit name Stop after the manager moved the stop), a later SAME-DIRECTION entry of the same book in the same trading session is blocked unless (i) it is the first such re-entry of the session for that book (used 0 of 1) and (ii) at the entry second the last print is at or above the highest print (long) / at or below the lowest print (short) since the session start. Session = 18:00 ET to the next 02:00 ET; session key = (ET time - 18:00).date, so entries after midnight belong to the session that began the evening before. Other-direction entries, and entries after exits that were not ratcheted stops, are untouched. Causal: only prints up to the entry second.

### BLOCKED re-entry: book MF1, LONG 3 lots; prior trade exited on the ratcheted Stop at 2026-09-30 20:05:11 ET (epoch s 1790813111, 30795.00, gross $1590)
Re-entry signal in the build at 2026-09-30 20:40:08 ET (epoch s 1790815208), build fill 30746.33. Session start 2026-09-30 18:00 ET (epoch s 1790805600). Session high since the start up to the entry second: 30825.00; last print before the entry 30744.50 -> NOT at the extreme. Rule decision: BLOCKED (first re-entry of the session for this book: as per the engine rows (the row is missing in the ONE set)).
Check: build set TL3_DX_AS_R6_BUILD month 202610 trade present in TL3_DX_AS_R6_BUILD_ONE: NO (removed by the rule).

### ALLOWED: no example found in the engine months

