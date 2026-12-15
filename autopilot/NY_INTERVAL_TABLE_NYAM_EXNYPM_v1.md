# NY AM interval and persistence table (EX-NYPM, order 0245Z / 0310Z, 15 Dec 2026)

**WARNING (15 Dec, EX-NYPM): the PAY "share right" column on this page is SUPERSEDED. It did not count the exit price as a final row (Target exits reached after the last decision row were scored right) and overstates PAY. EX-GATE helper pay_right (exit counted) gives NY PM PAY persist 60 s 0.734 pooled / 0.524 last six months. Corrected tables follow; the PROTECT_ALT and TIGHTEN columns and fires per 100 are unaffected.**

Saved out-of-fold calibrated odds expanded to wall seconds (carry-forward), lines as already chosen (PAY 0.60, PROTECT_ALT 0.65; TIGHTEN has no chosen line so plain 0.70 is shown for information only, and TIGHTEN is not in the pack), veto kept, no new training, no line search. Check-interval form: decide only at t = 30 / 45 / 60 s multiples after the fill, a rung acts if its vote holds at that second. Persistence form: every second, the vote must hold for 30 / 45 / 60 consecutive wall seconds (gap resets). Per cell: fires per 100 trades; Target trades touched per 100 trades; share of fires where the rung was right (PAY: no new best by more than 0.1 R afterwards; PROTECT_ALT: halved before a new best AND the trade does not end at the Target; TIGHTEN: the tightened stop is hit and the bare trade makes no new best afterwards). Odds above the state baseline; no income claim. Book / cross column: blank for NY PM (the book and other markets did not pass the gate on the profit questions); for NY AM the book adds about 0.002 log-loss on new best (not yet in a pack).

## STATE EXCLUDED from the voters (S = 3 of path, flow, linear, stack)

### NY AM PAY, LAST SIX MONTHS (2026-06-14 on) (line 0.6)

| form | fires per 100 trades | Target trades touched per 100 | share right | fires | + book / cross |
|---|---|---|---|---|---|
| run K = 5 s | 16.4 | 5.0 | 0.772 | 158 | |
| check every 30 s | 15.8 | 4.8 | 0.791 | 153 | |
| check every 45 s | 14.3 | 4.2 | 0.819 | 138 | |
| check every 60 s | 14.0 | 4.2 | 0.807 | 135 | |
| persist 30 s | 8.9 | 2.6 | 0.884 | 86 | |
| persist 45 s | 7.1 | 2.3 | 0.899 | 69 | |
| persist 60 s | 6.3 | 2.2 | 0.902 | 61 | |

### NY AM PROTECT_ALT, LAST SIX MONTHS (2026-06-14 on) (line 0.65)

| form | fires per 100 trades | Target trades touched per 100 | share right | fires | + book / cross |
|---|---|---|---|---|---|
| run K = 5 s | 49.0 | 19.5 | 0.486 | 473 | |
| check every 30 s | 45.7 | 17.2 | 0.512 | 441 | |
| check every 45 s | 43.6 | 16.1 | 0.532 | 421 | |
| check every 60 s | 40.4 | 14.6 | 0.526 | 390 | |
| persist 30 s | 27.5 | 7.6 | 0.602 | 266 | |
| persist 45 s | 21.1 | 4.8 | 0.623 | 204 | |
| persist 60 s | 16.8 | 3.0 | 0.673 | 162 | |

### NY AM TIGHTEN, LAST SIX MONTHS (2026-06-14 on) (line 0.7)

| form | fires per 100 trades | Target trades touched per 100 | share right | fires | + book / cross |
|---|---|---|---|---|---|
| run K = 5 s | 50.1 | 16.4 | 0.452 | 484 | |
| check every 30 s | 45.5 | 14.0 | 0.464 | 440 | |
| check every 45 s | 43.7 | 12.9 | 0.472 | 422 | |
| check every 60 s | 41.3 | 12.4 | 0.471 | 399 | |
| persist 30 s | 34.3 | 9.5 | 0.480 | 331 | |
| persist 45 s | 29.3 | 7.8 | 0.484 | 283 | |
| persist 60 s | 25.4 | 6.3 | 0.510 | 245 | |

### NY AM PAY, ALL MONTHS (line 0.6)

| form | fires per 100 trades | Target trades touched per 100 | share right | fires | + book / cross |
|---|---|---|---|---|---|
| run K = 5 s | 17.1 | 5.1 | 0.803 | 725 | |
| check every 30 s | 16.3 | 4.8 | 0.812 | 690 | |
| check every 45 s | 14.9 | 4.5 | 0.834 | 631 | |
| check every 60 s | 14.6 | 4.5 | 0.825 | 618 | |
| persist 30 s | 9.9 | 3.4 | 0.891 | 422 | |
| persist 45 s | 8.3 | 2.9 | 0.912 | 352 | |
| persist 60 s | 7.0 | 2.4 | 0.909 | 298 | |

### NY AM PROTECT_ALT, ALL MONTHS (line 0.65)

| form | fires per 100 trades | Target trades touched per 100 | share right | fires | + book / cross |
|---|---|---|---|---|---|
| run K = 5 s | 56.4 | 19.4 | 0.531 | 2394 | |
| check every 30 s | 53.7 | 18.1 | 0.533 | 2279 | |
| check every 45 s | 51.2 | 16.9 | 0.555 | 2173 | |
| check every 60 s | 48.2 | 15.7 | 0.546 | 2047 | |
| persist 30 s | 35.2 | 9.2 | 0.610 | 1496 | |
| persist 45 s | 28.4 | 6.4 | 0.646 | 1207 | |
| persist 60 s | 23.6 | 4.7 | 0.677 | 1000 | |

### NY AM TIGHTEN, ALL MONTHS (line 0.7)

| form | fires per 100 trades | Target trades touched per 100 | share right | fires | + book / cross |
|---|---|---|---|---|---|
| run K = 5 s | 51.0 | 12.9 | 0.461 | 2167 | |
| check every 30 s | 47.1 | 11.1 | 0.473 | 2001 | |
| check every 45 s | 46.0 | 10.7 | 0.480 | 1952 | |
| check every 60 s | 43.9 | 9.9 | 0.486 | 1863 | |
| persist 30 s | 38.3 | 7.9 | 0.498 | 1624 | |
| persist 45 s | 33.8 | 6.5 | 0.501 | 1436 | |
| persist 60 s | 29.9 | 5.2 | 0.509 | 1269 | |

## STATE COUNTED AS ONE VOTER (S = 3 of state + 4)
not yet computed

