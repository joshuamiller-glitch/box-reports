# EX_LNB04_DIAL (EX-LON, 5 Dec; research only; relay order 09:20Z (A)): the London quiet-session skip on LNB04, exact definition, code-ready rule, signal table, gates

STOPPED on Josh's order (09:20Z): the slippage / latency study of Asia / London (job s7_slip.py killed; no further rows; its partial output is a LABEL only and is not used). No new sweeps.

## 1. Exact definition (the rule that the exact rows R950 ran)
Book: LNB04 = London tag MF13 of TL3_EXF_R490_LO_LNG03_ext15tr50_x2_TG (2 lots at x1; entry signal events = the book's event file, ts = signal close + 1 s). State: the NQ range so far in the London session against the median of the same elapsed range over the previous 20 weekdays.
- Price series: the NQ 1-minute close (store column NQ_c of /mnt/l2/l2vast/_dynexit/feeds/xmkt_YYYY-MM.parquet; one row per minute; the row label `sec` is the END second of the minute: NQ_c(sec) = the mid at second `sec`, verified against the per-second mid: 31549.0 vs 31549.25 at the label second, 31548.0 one second earlier).
- Range from which bar to which bar: from the 1-minute close that ends 02:00:00 ET of the signal's own date (the first London minute, session start) up to the 1-minute close that ends at (signal second - 60 s), i.e. every 1-minute close with 02:00:00 <= sec <= t - 60 where t = the signal bar close second (the signal bar's last minute is NOT used: one full minute of lag). cur = max - min of those closes (points). Elapsed = t - 02:00:00 ET.
- Threshold look-back: the SAME window (02:00:00 + 0 .. 02:00:00 + elapsed - 60 s) is measured on each of the previous 20 weekdays (taken from the previous 28 calendar days, Mon-Fri, no holiday calendar: a day with no feed gives no value); med = the median of the available values (at least 8, else the dial is OFF and the trade is taken); ratio = cur / med.
- Rule: SKIP the entry when ratio <= 0.585, else take it as built. 0.585 = the 20th percentile of the ratios of LNB04's own trades over 2023-04..2026-10 (592 trades; 130 of the 696 signal events are skipped = 18.7%); fixed constant (the held-out rows below re-derive the quantile on the training blocks only).
- As of which bar close: evaluated once, at the signal bar close, before the order is sent. Other books, exits and layers are unchanged (the skipped event does not trade, so the same-day state of the book changes accordingly in the exact engine).
Code-ready:
```
def lnb04_skip(t_sig_s, nq_close_1m):          # nq_close_1m: dict sec(end of minute) -> NQ close; t_sig_s = signal bar close, epoch s, ET London session
    s0 = epoch(date_ET(t_sig_s) 02:00:00 ET); el = t_sig_s - s0
    def rng(s): xs = [nq_close_1m[x] for x in range(s, s + el - 60 + 1, 60) if x in nq_close_1m]; return (max(xs) - min(xs)) if len(xs) > 3 else None
    cur = rng(s0); prev = [rng(s0 - 86400*d) for d in range(1, 29) if weekday(s0 - 86400*d) < 5][:20]; prev = [p for p in prev if p is not None]
    if cur is None or len(prev) < 8: return False                  # dial off
    return cur / median(prev) <= 0.585                              # True = skip the entry
```
Data hole: the tick store has no London bars 2026-11-02..11-05 and the xmkt file ends 2026-11-13 09:00 UTC: a signal inside a hole gets no value (taken).

## 2. Signal table: the 3 most recent London sessions with LNB04 signals (11-10, 11-11, 11-13), per signal
| session date | signal close (ET) | side | minutes since 02:00 | 1-min closes in the range | prior sessions used | range so far (pts) | median of the same elapsed range (pts) | ratio | rule (ratio <= 0.585) |
|---|---|---|---|---|---|---|---|---|---|
| 2026-11-10 | 03:39:18 | -1 | 99 | 99 | 19 | 107.5 | 114.25 | 0.941 | take |
| 2026-11-10 | 06:59:55 | 1 | 299 | 299 | 19 | 157.0 | 190.75 | 0.823 | take |
| 2026-11-11 | 02:48:16 | -1 | 48 | 48 | 19 | 55.5 | 72.75 | 0.763 | take |
| 2026-11-11 | 05:01:50 | 1 | 181 | 181 | 19 | 141.5 | 164.75 | 0.859 | take |
| 2026-11-11 | 08:01:04 | -1 | 361 | 361 | 19 | 213.0 | 223.75 | 0.952 | take |
| 2026-11-13 | 03:24:33 | -1 | 84 | 84 | 19 | nan | 109.25 | nan | take |

| session date | time ET | range so far | median | ratio | state |
(11-13: the feed stops at 09:00 UTC, no ratio; none of the recent signals is a quiet-session skip.) Checkpoint values every 30-60 minutes of 11-10 and 11-11 (ratio of the range so far to the median): 11-10 0.97 / 0.98 / 0.95 / 0.90 / 1.09 / 0.95 / 0.86 / 0.82 / 0.70; 11-11 0.62 / 0.72 / 0.89 / 1.22 / 0.90 / 0.86 / 0.95 / 1.07 / 0.95 (02:31 .. 08:01): 11-11 at 02:31 is the nearest to the threshold (0.62 against 0.585) and no signal fell there.

## 3. Gates and ladder on v111 (exact R950 sets, x1 / x2 / x3 / x5; whole-book change vs v111 23.25 / 46.50 / 69.03 / 114.76k DD; worst day -22.24 / -43.78 / -66.57 / -110.36k)
| item | EX-LON (R950, 5 Dec) | EX-FIT strict stack (as relayed) |
|---|---|---|
| income | +9k at x1 | n/a |
| DD change x1 / x2 / x3 / x5 | -0.28 / -0.6 / -0.5 / -0.8k | -0.28 / -0.58 / -0.54 / -0.75k |
| worst day, worst week | unchanged at every size | n/a |
| held-out (score / DD of 10) | 10 / 8 | 10 / 10 |
| luck (30 date shifts) | 30 | 30 |
| walk-forward | 70 / 62 / 77 | 85 / 92 / 92 |
| nested | the family choice is unstable (4-8 different dials per book in training); LNB04 picks nq_rng lo20 / lo33 in 2 of 4 training sets | 1.000 |
| 10 deepest episodes | 3 better, 0 worse (the other 7 contain no skipped event) | n/a |
| 60 worst days | +5.9k | n/a |
| day-shift placebo | 1 of 12 shifts as good (best of 1,624 dials) | 1 of 12 |
| neighbour label | not run (no new sweeps); the screen's picks for LNB04 contain nq_rng lo20 and lo33 | n/a |
Added here: the exact signal count (130 of 696 events skipped), the as-of definition and signal table above, and the data-hole rule. Label: placebo 1 of 12 (not significant after the family size of 1,624); an NQ-own state, no other market feed needed.

## 4. (C) Asia replacement search, final line
N0122 (MF3) -> FDT06 (time_m_15 round-reject INV e_t20_s15) at 1 lot: income -46k, DD -0.11k at x1, ladder DD +0.8 / -0.1 / -0.9k, worst day +2.2 / +4.0 / +6.2k better at x2 / x3 / x5, held-out 7 / 7, graft knock-out fail, WF 63 / 46 / 38: a candidate, not a pick. Full table: autopilot/EX_FADES.md, section REPLACEMENT SEARCH.

## 5. Mid vs last-trade check (relay 12:35Z small check, 12:28Z)
The R950 rows used the xmkt NQ_c 1-minute close (tick-grid values = last-trade close). Recomputed on all 696 LNB04 signal events with the per-second NQ mid taken at the minute-end second as the 1-minute close (same window, same 20-weekday median, same 0.585): valid ratios 680 (last-trade) / 674 (mid); skips 130 / 130; 10 events change decision (5 skip -> take, 5 take -> skip); the ratio differs by a median 0.009 (p95 0.053, max 0.33). 7 of the 10 flipped events have a trade; their P&L sums to +2.1k. First-order whole-book effect (trades of the skipped events removed from the v111 daily series, fee convention of fitlib): last-trade dial DD 22.97k (v111 23.25k), income +11.8k; mid dial DD 22.97k, income +14.4k: the flips change nothing in the DD and add +2.6k of income: no decision of the rule that matters to the DD depends on mid versus last-trade. Code code/state_dials/s9_lnb04_mid.py.
