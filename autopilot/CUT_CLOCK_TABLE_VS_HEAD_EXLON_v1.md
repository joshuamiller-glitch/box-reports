# Clock-state table against the stop-300 head, Asia and London early cut (EX-LON v1)

Research only, no profit tables. Question (lead 00:35Z): does the stop-300 head beat a plain CLOCK-STATE lookup? The clock table: P(stop within 300 s) by book x minutes-since-entry bucket (edges 1, 2, 3, 5, 8, 12, 20, 30, 45, 60, 90, 120, 180 min) x unrealised-R bucket (edges -1, -0.5, -0.25, 0, 0.25, 0.5, 1, 2), fold-weighted training average with a shrink to the book mean (500 weight units), trained on the rows before the window, same label as the head (stop_300). Same fire rule for all rows: K = 5 consecutive seconds, once per trade, the line chosen so that the first-fire rate over the test trades is the stop-300 head's (Asia 0.158, London 0.156); the single-score rows have no second member. Every row carries "fires asked / fires with a defined right" (right = EX-GATE cut_right, exit counted). Shrunk right (k = 25) is toward the random-second right of the same window (seed 0 only).

## Asia: train before 2026-06-15, test from 2026-07-01 (1817 test trades)

| row | fires asked / defined | defined share | right | shrunk right (k = 25) | median fire s |
|---|---|---|---|---|---|
| stop-300 head (trees + logistic) | 287 / 218 | 0.76 | 0.876 | 0.841 | 292 |
| clock-state table (book x minutes-since-entry x open R) | 318 / 259 | 0.81 | 0.819 | 0.794 | 303 |
| live set (stored out-of-fold scores) | 288 / 235 | 0.82 | 0.766 | 0.744 | 1101 |
| state-only table (open R x progress x age, own rate) | 484 / 292 | 0.60 | 0.781 | 0.762 | 148 |
| random second | 288 / 248 | 0.86 | 0.536 | 0.536 | 895 |

## Asia: train before 2026-10-20, test from 2026-11-01 (465 test trades)

| row | fires asked / defined | defined share | right | shrunk right (k = 25) | median fire s |
|---|---|---|---|---|---|
| stop-300 head (trees + logistic) | 74 / 50 | 0.68 | 0.920 | 0.802 | 251 |
| clock-state table (book x minutes-since-entry x open R) | 75 / 56 | 0.75 | 0.839 | 0.755 | 208 |
| live set (stored out-of-fold scores) | 73 / 54 | 0.74 | 0.815 | 0.736 | 457 |
| state-only table (open R x progress x age, own rate) | 26 / 3 | 0.12 | 0.667 | 0.577 | 117 |
| random second | 73 / 53 | 0.73 | 0.566 | 0.566 | 316 |

## Asia: train before 2026-11-05, test 2026-11-05..12-09 (465 test trades)

| row | fires asked / defined | defined share | right | shrunk right (k = 25) | median fire s |
|---|---|---|---|---|---|
| stop-300 head (trees + logistic) | 73 / 50 | 0.68 | 0.920 | 0.802 | 266 |
| clock-state table (book x minutes-since-entry x open R) | 75 / 56 | 0.75 | 0.839 | 0.755 | 208 |
| live set (stored out-of-fold scores) | 73 / 54 | 0.74 | 0.815 | 0.736 | 457 |
| state-only table (open R x progress x age, own rate) | 173 / 100 | 0.58 | 0.800 | 0.753 | 122 |
| random second | 73 / 53 | 0.73 | 0.566 | 0.566 | 316 |

## London: train before 2026-02-19, test from 2026-02-19 (1253 test trades)

| row | fires asked / defined | defined share | right | shrunk right (k = 25) | median fire s |
|---|---|---|---|---|---|
| stop-300 head (trees + logistic) | 195 / 187 | 0.96 | 0.545 | 0.540 | 419 |
| clock-state table (book x minutes-since-entry x open R) | 192 / 187 | 0.97 | 0.556 | 0.550 | 366 |
| live set (stored out-of-fold scores) | 195 / 189 | 0.97 | 0.550 | 0.544 | 2104 |
| state-only table (open R x progress x age, own rate) | 111 / 110 | 0.99 | 0.227 | 0.278 | 488 |
| random second | 197 / 190 | 0.96 | 0.500 | 0.500 | 922 |

## London: train before 2026-06-15, test from 2026-06-15 (684 test trades)

| row | fires asked / defined | defined share | right | shrunk right (k = 25) | median fire s |
|---|---|---|---|---|---|
| stop-300 head (trees + logistic) | 106 / 101 | 0.95 | 0.554 | 0.537 | 568 |
| clock-state table (book x minutes-since-entry x open R) | 91 / 89 | 0.98 | 0.618 | 0.585 | 583 |
| live set (stored out-of-fold scores) | 107 / 103 | 0.96 | 0.553 | 0.536 | 1994 |
| state-only table (open R x progress x age, own rate) | 66 / 66 | 1.00 | 0.227 | 0.293 | 508 |
| random second | 107 / 103 | 0.96 | 0.466 | 0.466 | 925 |

## London: train before 2026-11-05, test 2026-11-05..12-09 (60 test trades)

| row | fires asked / defined | defined share | right | shrunk right (k = 25) | median fire s |
|---|---|---|---|---|---|
| stop-300 head (trees + logistic) | 10 / 9 | 0.90 | 0.778 | 0.778 | 603 |
| clock-state table (book x minutes-since-entry x open R) | 9 / 9 | 1.00 | 0.667 | 0.748 | 618 |
| live set (stored out-of-fold scores) | 10 / 9 | 0.90 | 0.778 | 0.778 | 327 |
| state-only table (open R x progress x age, own rate) | 11 / 11 | 1.00 | 0.455 | 0.679 | 191 |
| random second | 10 / 9 | 0.90 | 0.778 | 0.778 | 358 |

## Reading

- **Asia: the clock-state table carries most of the skill, the head adds about +0.06 to +0.08.** Right share on the defined fires, window 1 / 2 / 3: head 0.876 / 0.920 / 0.920, clock table 0.819 / 0.839 / 0.839, live set 0.766 / 0.815 / 0.815, random second 0.536 / 0.566 / 0.566. A table of only book x minutes-since-entry x open result is already +0.28 over a random second and above the live set (+0.05 / +0.02 / +0.02); the head is above the clock table in all three windows, by +0.057, +0.081, +0.081 (on 218 / 50 / 50 defined fires: the second and third windows are the same 465 trades and the same fires, so they are one measurement, not two). The defined share is 0.68 to 0.81 for the Asia rows, so the gaps are on 68 to 81 % of the asked fires. Shrunk right (k = 25) head 0.841 / 0.802 / 0.802 against clock 0.794 / 0.755 / 0.755.
- **London: the clock table equals the head and the live set** (0.556 / 0.618 against 0.545 / 0.554 and 0.550 / 0.553; random second 0.50 / 0.47): no clear skill beyond the clock; the third window has 9 to 10 asked fires and says nothing.
- Answer to the question: yes in Asia, the head beats the plain clock table (small, 0.06 to 0.08, windows 2 and 3 are one measurement); no in London. The clock explains most of the lift of the early-cut layer over a random second.
- The state-only rows here (open R x progress x age, no book) are a different table; the 26 / 3 row of window 2 is a rate that the 168-cell table cannot reach (asked 26 against 73).
- Not tested: the clock table with side; the table on the take layer (the take pseudo-forward page shows state-only equal to the retrained model there).

Files: /mnt/l2/l2vast/_work_exlon/EARLYCUTK_{AS,LO}_cut3_<window>.json; script early_cut_clock.py.
