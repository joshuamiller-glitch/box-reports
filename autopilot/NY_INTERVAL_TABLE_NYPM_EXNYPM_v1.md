# NY PM interval and persistence table (EX-NYPM, order 0245Z / 0310Z, 15 Dec 2026)

**WARNING (15 Dec, EX-NYPM): the PAY "share right" column on this page is SUPERSEDED. It did not count the exit price as a final row (Target exits reached after the last decision row were scored right) and overstates PAY. EX-GATE helper pay_right (exit counted) gives NY PM PAY persist 60 s 0.734 pooled / 0.524 last six months. Corrected tables follow; the PROTECT_ALT and TIGHTEN columns and fires per 100 are unaffected.**

Saved out-of-fold calibrated odds expanded to wall seconds (carry-forward), lines as already chosen (PAY 0.60, PROTECT_ALT 0.65; TIGHTEN has no chosen line so plain 0.70 is shown for information only, and TIGHTEN is not in the pack), veto kept, no new training, no line search. Check-interval form: decide only at t = 30 / 45 / 60 s multiples after the fill, a rung acts if its vote holds at that second. Persistence form: every second, the vote must hold for 30 / 45 / 60 consecutive wall seconds (gap resets). Per cell: fires per 100 trades; Target trades touched per 100 trades; share of fires where the rung was right (PAY: no new best by more than 0.1 R afterwards; PROTECT_ALT: halved before a new best AND the trade does not end at the Target; TIGHTEN: the tightened stop is hit and the bare trade makes no new best afterwards). Odds above the state baseline; no income claim. Book / cross column: blank for NY PM (the book and other markets did not pass the gate on the profit questions); for NY AM the book adds about 0.002 log-loss on new best (not yet in a pack).

## STATE EXCLUDED from the voters (S = 3 of path, flow, linear, stack)

### NY PM PAY, LAST SIX MONTHS (2026-06-14 on) (line 0.6)

| form | fires per 100 trades | Target trades touched per 100 | share right | fires | + book / cross |
|---|---|---|---|---|---|
| run K = 5 s | 11.4 | 4.0 | 0.825 | 57 | |
| check every 30 s | 10.8 | 3.8 | 0.796 | 54 | |
| check every 45 s | 9.8 | 3.8 | 0.796 | 49 | |
| check every 60 s | 9.6 | 3.6 | 0.833 | 48 | |
| persist 30 s | 6.8 | 2.4 | 0.824 | 34 | |
| persist 45 s | 5.6 | 1.6 | 0.786 | 28 | |
| persist 60 s | 4.2 | 1.2 | 0.762 | 21 | |

### NY PM PROTECT_ALT, LAST SIX MONTHS (2026-06-14 on) (line 0.65)

| form | fires per 100 trades | Target trades touched per 100 | share right | fires | + book / cross |
|---|---|---|---|---|---|
| run K = 5 s | 67.1 | 23.0 | 0.510 | 335 | |
| check every 30 s | 63.9 | 21.4 | 0.527 | 319 | |
| check every 45 s | 60.3 | 20.6 | 0.518 | 301 | |
| check every 60 s | 59.7 | 19.2 | 0.540 | 298 | |
| persist 30 s | 46.7 | 15.2 | 0.554 | 233 | |
| persist 45 s | 38.5 | 11.6 | 0.604 | 192 | |
| persist 60 s | 31.9 | 8.8 | 0.610 | 159 | |

### NY PM TIGHTEN, LAST SIX MONTHS (2026-06-14 on) (line 0.7)

| form | fires per 100 trades | Target trades touched per 100 | share right | fires | + book / cross |
|---|---|---|---|---|---|
| run K = 5 s | 62.9 | 19.4 | 0.522 | 314 | |
| check every 30 s | 57.9 | 17.0 | 0.547 | 289 | |
| check every 45 s | 56.1 | 16.6 | 0.525 | 280 | |
| check every 60 s | 52.9 | 15.2 | 0.530 | 264 | |
| persist 30 s | 41.3 | 11.2 | 0.519 | 206 | |
| persist 45 s | 36.7 | 9.2 | 0.552 | 183 | |
| persist 60 s | 31.7 | 8.2 | 0.551 | 158 | |

### NY PM PAY, ALL MONTHS (line 0.6)

| form | fires per 100 trades | Target trades touched per 100 | share right | fires | + book / cross |
|---|---|---|---|---|---|
| run K = 5 s | 12.0 | 3.0 | 0.809 | 314 | |
| check every 30 s | 11.0 | 2.7 | 0.819 | 287 | |
| check every 45 s | 10.3 | 2.6 | 0.825 | 269 | |
| check every 60 s | 9.7 | 2.4 | 0.835 | 254 | |
| persist 30 s | 7.4 | 1.9 | 0.865 | 193 | |
| persist 45 s | 5.8 | 1.3 | 0.867 | 150 | |
| persist 60 s | 4.9 | 1.0 | 0.883 | 128 | |

### NY PM PROTECT_ALT, ALL MONTHS (line 0.65)

| form | fires per 100 trades | Target trades touched per 100 | share right | fires | + book / cross |
|---|---|---|---|---|---|
| run K = 5 s | 67.0 | 16.7 | 0.606 | 1747 | |
| check every 30 s | 64.6 | 15.7 | 0.599 | 1685 | |
| check every 45 s | 62.3 | 14.8 | 0.613 | 1624 | |
| check every 60 s | 60.5 | 14.0 | 0.603 | 1578 | |
| persist 30 s | 48.8 | 10.7 | 0.630 | 1274 | |
| persist 45 s | 41.0 | 8.2 | 0.664 | 1070 | |
| persist 60 s | 35.5 | 6.2 | 0.688 | 927 | |

### NY PM TIGHTEN, ALL MONTHS (line 0.7)

| form | fires per 100 trades | Target trades touched per 100 | share right | fires | + book / cross |
|---|---|---|---|---|---|
| run K = 5 s | 54.3 | 12.5 | 0.530 | 1416 | |
| check every 30 s | 49.6 | 11.0 | 0.531 | 1293 | |
| check every 45 s | 47.7 | 10.4 | 0.525 | 1245 | |
| check every 60 s | 45.8 | 9.5 | 0.540 | 1194 | |
| persist 30 s | 37.4 | 7.4 | 0.532 | 975 | |
| persist 45 s | 33.2 | 6.3 | 0.547 | 867 | |
| persist 60 s | 29.2 | 5.1 | 0.552 | 762 | |

## STATE COUNTED AS ONE VOTER (S = 3 of state + 4)

### NY PM PAY, LAST SIX MONTHS (2026-06-14 on) (line 0.6)

| form | fires per 100 trades | Target trades touched per 100 | share right | fires | + book / cross |
|---|---|---|---|---|---|
| run K = 5 s | 11.4 | 4.0 | 0.825 | 57 | |
| check every 30 s | 10.8 | 3.8 | 0.796 | 54 | |
| check every 45 s | 9.8 | 3.8 | 0.796 | 49 | |
| check every 60 s | 9.6 | 3.6 | 0.833 | 48 | |
| persist 30 s | 6.8 | 2.4 | 0.824 | 34 | |
| persist 45 s | 5.6 | 1.6 | 0.786 | 28 | |
| persist 60 s | 4.2 | 1.2 | 0.762 | 21 | |

### NY PM PROTECT_ALT, LAST SIX MONTHS (2026-06-14 on) (line 0.65)

| form | fires per 100 trades | Target trades touched per 100 | share right | fires | + book / cross |
|---|---|---|---|---|---|
| run K = 5 s | 67.1 | 23.0 | 0.510 | 335 | |
| check every 30 s | 63.9 | 21.4 | 0.527 | 319 | |
| check every 45 s | 60.3 | 20.6 | 0.518 | 301 | |
| check every 60 s | 59.7 | 19.2 | 0.540 | 298 | |
| persist 30 s | 46.7 | 15.2 | 0.554 | 233 | |
| persist 45 s | 38.5 | 11.6 | 0.604 | 192 | |
| persist 60 s | 31.9 | 8.8 | 0.610 | 159 | |

### NY PM TIGHTEN, LAST SIX MONTHS (2026-06-14 on) (line 0.7)

| form | fires per 100 trades | Target trades touched per 100 | share right | fires | + book / cross |
|---|---|---|---|---|---|
| run K = 5 s | 63.3 | 19.6 | 0.506 | 316 | |
| check every 30 s | 58.9 | 17.6 | 0.537 | 294 | |
| check every 45 s | 56.9 | 16.8 | 0.521 | 284 | |
| check every 60 s | 54.3 | 15.6 | 0.524 | 271 | |
| persist 30 s | 43.9 | 11.6 | 0.521 | 219 | |
| persist 45 s | 39.1 | 9.4 | 0.549 | 195 | |
| persist 60 s | 34.1 | 8.4 | 0.553 | 170 | |

### NY PM PAY, ALL MONTHS (line 0.6)

| form | fires per 100 trades | Target trades touched per 100 | share right | fires | + book / cross |
|---|---|---|---|---|---|
| run K = 5 s | 12.0 | 3.0 | 0.809 | 314 | |
| check every 30 s | 11.0 | 2.7 | 0.819 | 287 | |
| check every 45 s | 10.3 | 2.6 | 0.825 | 269 | |
| check every 60 s | 9.7 | 2.4 | 0.835 | 254 | |
| persist 30 s | 7.4 | 1.9 | 0.865 | 193 | |
| persist 45 s | 5.8 | 1.3 | 0.867 | 150 | |
| persist 60 s | 4.9 | 1.0 | 0.883 | 128 | |

### NY PM PROTECT_ALT, ALL MONTHS (line 0.65)

| form | fires per 100 trades | Target trades touched per 100 | share right | fires | + book / cross |
|---|---|---|---|---|---|
| run K = 5 s | 67.0 | 16.7 | 0.606 | 1747 | |
| check every 30 s | 64.6 | 15.7 | 0.599 | 1685 | |
| check every 45 s | 62.3 | 14.8 | 0.613 | 1624 | |
| check every 60 s | 60.5 | 14.0 | 0.603 | 1578 | |
| persist 30 s | 48.8 | 10.7 | 0.630 | 1274 | |
| persist 45 s | 41.0 | 8.2 | 0.664 | 1070 | |
| persist 60 s | 35.5 | 6.2 | 0.688 | 927 | |

### NY PM TIGHTEN, ALL MONTHS (line 0.7)

| form | fires per 100 trades | Target trades touched per 100 | share right | fires | + book / cross |
|---|---|---|---|---|---|
| run K = 5 s | 54.9 | 12.4 | 0.521 | 1432 | |
| check every 30 s | 51.6 | 11.3 | 0.529 | 1347 | |
| check every 45 s | 49.5 | 10.7 | 0.527 | 1290 | |
| check every 60 s | 47.9 | 9.9 | 0.536 | 1250 | |
| persist 30 s | 39.1 | 7.7 | 0.532 | 1021 | |
| persist 45 s | 34.7 | 6.6 | 0.547 | 906 | |
| persist 60 s | 30.6 | 5.4 | 0.555 | 798 | |

