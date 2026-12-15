VOID for the earlier PAY columns (inflated PAY outcome, exit price not counted): do not install any pack built from the earlier version of this page; the corrected table below supersedes it.
# NY AM interval and persistence table (EX-NYPM, order 0245Z / 0310Z, 15 Dec 2026)

Corrected version (supersedes the earlier page): PAY outcome from EX-GATE helper pay_right (exit price counted as a final row), the same definition as EX-LON. NY AM: NO PAY cell reaches 0.80 pooled in any form (best pooled 0.735 at persistence 60 s, 0.742 in the last six months on 62 fires; persistence 30 s 0.724 / 0.767); PROTECT_ALT never above 0.68: no NY AM profit-taking pack.

Saved out-of-fold calibrated odds expanded to wall seconds (carry-forward), lines as already chosen (PAY 0.60, PROTECT_ALT 0.65; TIGHTEN has no chosen line so plain 0.70 is shown for information only, and TIGHTEN is not in the pack), veto kept, no new training, no line search. Check-interval form: decide only at t = 30 / 45 / 60 s multiples after the fill, a rung acts if its vote holds at that second. Persistence form: every second, the vote must hold for 30 / 45 / 60 consecutive wall seconds (gap resets). Per cell: fires per 100 trades; Target trades touched per 100 trades; share of fires where the rung was right (PAY: no new best by more than 0.1 R afterwards; PROTECT_ALT: halved before a new best AND the trade does not end at the Target; TIGHTEN: the tightened stop is hit and the bare trade makes no new best afterwards). Odds above the state baseline; no income claim. Book / cross column: blank for NY PM (the book and other markets did not pass the gate on the profit questions); for NY AM the book adds about 0.002 log-loss on new best (not yet in a pack).

## CORRECTED (PAY outcome = EX-GATE helper pay_right, exit price counted; state counted as one voter, S = 3 of state + 4)

### NY AM PAY, LAST SIX MONTHS (2026-06-14 on) (line 0.6)

| form | fires per 100 trades | Target trades touched per 100 | share right | fires | + book / cross |
|---|---|---|---|---|---|
| run K = 5 s | 16.6 | 5.0 | 0.662 | 160 | |
| check every 30 s | 15.9 | 4.8 | 0.675 | 154 | |
| check every 45 s | 14.5 | 4.2 | 0.693 | 140 | |
| check every 60 s | 14.1 | 4.2 | 0.684 | 136 | |
| persist 30 s | 9.3 | 2.6 | 0.767 | 90 | |
| persist 45 s | 7.3 | 2.3 | 0.746 | 71 | |
| persist 60 s | 6.4 | 2.2 | 0.742 | 62 | |

### NY AM PROTECT_ALT, LAST SIX MONTHS (2026-06-14 on) (line 0.65)

| form | fires per 100 trades | Target trades touched per 100 | share right | fires | + book / cross |
|---|---|---|---|---|---|
| run K = 5 s | 48.8 | 19.3 | 0.490 | 471 | |
| check every 30 s | 45.5 | 17.1 | 0.514 | 440 | |
| check every 45 s | 43.6 | 16.1 | 0.532 | 421 | |
| check every 60 s | 40.3 | 14.5 | 0.524 | 389 | |
| persist 30 s | 27.5 | 7.6 | 0.602 | 266 | |
| persist 45 s | 21.1 | 4.8 | 0.623 | 204 | |
| persist 60 s | 16.8 | 3.0 | 0.673 | 162 | |

### NY AM TIGHTEN, LAST SIX MONTHS (2026-06-14 on) (line 0.7)

| form | fires per 100 trades | Target trades touched per 100 | share right | fires | + book / cross |
|---|---|---|---|---|---|
| run K = 5 s | 49.7 | 16.1 | 0.460 | 480 | |
| check every 30 s | 45.5 | 14.0 | 0.464 | 440 | |
| check every 45 s | 43.9 | 13.1 | 0.469 | 424 | |
| check every 60 s | 41.5 | 12.5 | 0.471 | 401 | |
| persist 30 s | 34.4 | 9.6 | 0.479 | 332 | |
| persist 45 s | 29.6 | 7.9 | 0.486 | 286 | |
| persist 60 s | 25.6 | 6.4 | 0.506 | 247 | |

### NY AM PAY, ALL MONTHS (line 0.6)

| form | fires per 100 trades | Target trades touched per 100 | share right | fires | + book / cross |
|---|---|---|---|---|---|
| run K = 5 s | 17.4 | 5.1 | 0.642 | 737 | |
| check every 30 s | 16.5 | 4.8 | 0.651 | 702 | |
| check every 45 s | 15.1 | 4.5 | 0.675 | 640 | |
| check every 60 s | 14.7 | 4.5 | 0.665 | 626 | |
| persist 30 s | 10.2 | 3.4 | 0.724 | 435 | |
| persist 45 s | 8.5 | 2.9 | 0.726 | 361 | |
| persist 60 s | 7.3 | 2.4 | 0.735 | 310 | |

### NY AM PROTECT_ALT, ALL MONTHS (line 0.65)

| form | fires per 100 trades | Target trades touched per 100 | share right | fires | + book / cross |
|---|---|---|---|---|---|
| run K = 5 s | 56.3 | 19.4 | 0.532 | 2390 | |
| check every 30 s | 53.6 | 18.0 | 0.535 | 2275 | |
| check every 45 s | 51.2 | 16.9 | 0.556 | 2172 | |
| check every 60 s | 48.2 | 15.6 | 0.547 | 2045 | |
| persist 30 s | 35.2 | 9.2 | 0.611 | 1494 | |
| persist 45 s | 28.4 | 6.4 | 0.646 | 1207 | |
| persist 60 s | 23.6 | 4.7 | 0.677 | 1000 | |

### NY AM TIGHTEN, ALL MONTHS (line 0.7)

| form | fires per 100 trades | Target trades touched per 100 | share right | fires | + book / cross |
|---|---|---|---|---|---|
| run K = 5 s | 50.8 | 12.8 | 0.464 | 2156 | |
| check every 30 s | 47.4 | 11.4 | 0.472 | 2014 | |
| check every 45 s | 46.2 | 11.0 | 0.478 | 1963 | |
| check every 60 s | 44.2 | 10.2 | 0.485 | 1876 | |
| persist 30 s | 38.4 | 8.1 | 0.496 | 1630 | |
| persist 45 s | 34.1 | 6.6 | 0.502 | 1447 | |
| persist 60 s | 30.2 | 5.4 | 0.506 | 1283 | |

