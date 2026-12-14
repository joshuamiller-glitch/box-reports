# EXGATE_V2_C_LABELS_AND_TAPE_INPUTS_SPEC_v1 (22:36Z): C1 pressure flip, C2 absorbed, C3 pulled (LABELS, strictly after the row) and the NQ-own tape input tables (INPUTS, strictly before the row)
FILES (separate, as ordered): LABELS autopilot/EXGATE_V2_C_LABELS_{ASIA,NYPM,NYAM,LONDON}_v1.parquet (and serverC /mnt/l2/l2vast/_exgate_v157/V2_C_LABELS_<SESSION>_v1.parquet); INPUTS serverC /mnt/l2/l2vast/_exgate_v157/V2_TAPE_INPUTS_{ASIA,NYPM,NYAM,LONDON}_v1.parquet (0.17-0.43 GB each; kept on serverC because the box-1 disk is 98% full: members train on serverC; ask and I copy). Per-second master arrays they come from: serverC /mnt/l2/l2vast/_exgate_v157/secmaster/*.npy (SEC0 = 1717113600, one float32 per second to 2026-11-06). Same rows and keys as the other V2 files: (book, entry_ns, t_wall, row); labels carry w_trade and roll_day; both files carry roll_day; has_table in the label file says whether the NQ tables cover that second.
COVERAGE: the NQ tape and 1-second book tables end 2026-11-05: rows with a clock second after that (about 1-2.5% of rows) have inputs NaN and labels -3. Everything is joined on the bare trade's own fill second and each row's wall time (clock second = entry second + t_wall); the decision grid (2.1 s) caveat applies: each row takes the value of its own clock second.
## INPUTS (strictly causal: only seconds <= clock - 1; 'need side' = the support side: bid levels 1-3 for longs, ask levels 1-3 for shorts; signed so that + = in the trade's favour)
- ti_cumdelta_fill (contracts) and ti_cumdelta_fill_n (divided by the volume of the 30 minutes before the fill): aggressor-signed volume (buy minus sell, x side) cumulated from the fill second to clock - 1. ti_cumdelta_open and ti_cumdelta_open_n (divided by the volume since the session open): the same since the session open (Asia 18:00 ET, London 02:00, NY AM 08:30, NY PM 12:00).
- Trade-size mix over the last 30 and 120 s: ti_ge5_share_<W>, ti_ge20_share_<W> (share of volume in prints of >= 5 and >= 20 contracts), ti_avg_size_<W> (volume / prints), ti_pps_<W> (prints per second), ti_nge20_<W> (count of prints >= 20). Time between prints: ti_pps_30 / ti_pps_120 and ti_since_last_print_ms (milliseconds from the last print before the row to the row's clock second; no staleness NaN: it is the age itself).
- Book resilience after a sweep: the most recent sweep (a sweep = a trade that cleared one or more price levels on one side, from tables/NQ/sweeps) that ended at or before clock - 1 within the last 120 s: ti_sweep_age_s, ti_sweep_nlev (levels consumed), ti_sweep_vol, ti_sweep_dir (+1 = the sweep ran in the trade's direction, -1 against), ti_sweep_refill_ms (time until the cleared level refilled, from the sweep table; NaN when it did not refill or there was no sweep in 120 s). ti_touch_ratio = the need-side touch size at clock - 1 divided by its mean over the previous 120 s; ti_need3 = need-side size over levels 1-3 at clock - 1.
## LABELS (strictly after the row; windows start at clock + 1)
- C1 PRESSURE FLIP: c1_imb = (aggressor volume against the trade - volume for it) / total volume over the next 30 s; c1_move_R = the lowest open result in the next 30 s relative to now, in R. Label c1 = 1 if c1_imb is above the SESSION's 75th percentile (pooled over all rows of the session, roll days excluded: threshold 0.115 NY PM; printed per session below) AND the price moves >= 0.05 R against within 30 s (the relay's p90 and 0.15 R gave 0.4-3.3% base rates and are kept as c1_strict); -3 = no table, windows past the trade's end are NaN.
- C2 ABSORBED: eligible only on rows that are a NEW BEST (record) with the whole 20 s window inside the trade (1.2-1.7% of rows): c2_vol_at_best = contracts traded AT the best price in the next 20 s (tape), c2_nonewbest_20 = no new best in the next 20 s. c2 (relay: volume above the session p90 and no new best) has base rates 0.1-0.5% and c2_absorbed_p75 (volume above p75) 0.3-1.1%: C2 CANNOT be brought into 15-85% because only 14-21% of new-best rows go 20 s without a new best (c2_stall20: 0.136-0.205) and the volume condition cuts it further; the continuous c2_vol_at_best is the usable target; sample is small (eligible rows 1.2-1.7% of rows).
- C3 PULLED: the need-side resting size (levels 1-3) falls to <= r x its size at clock - 1 within 5 s AND the price moves >= 0.05 R against within the next 10 s: c3_r50 (relay: halves), c3_r70, c3_r80 (size to 80%); c3 = c3_r80 (chosen to bring the base rate above 15% where possible); continuous c3_minratio (minimum size over the next 5 s / size now) and c3_follow_R_<r>. -2 = baseline size 0, -3 = no table.
## BASE RATES per session (eligible rows; trade-weighted; roll days excluded) and the thresholds that follow from the 15-85% rule

### 
ASIA rows 15754191 with table 97.5% thresholds: session p90 of 30 s against-imbalance 0.459, of volume at the best price in 20 s 7.0 | 150 s
C1 pressure flip (imbalance > session p75 AND 0.05 R against in 30 s)    eligible rows 99.6% base rate 0.149
C1 strict (p90, 0.15 R)                                                  eligible rows 99.6% base rate 0.016
C2 absorbed relay def (vol > p90, no new best 20 s)                      eligible rows 1.7% base rate 0.004
C2 absorbed (vol > p75, no new best 20 s)                                eligible rows 1.7% base rate 0.011
C2 record row not extended within 20 s                                   eligible rows 1.7% base rate 0.205
C3 pulled relay def (size halves in 5 s, 0.05 R follow in 10 s)          eligible rows 92.4% base rate 0.052
C3 pulled (size to 70% in 5 s, 0.05 R follow in 10 s)                    eligible rows 92.4% base rate 0.105
C3 pulled (size to 80% in 5 s, 0.05 R follow in 10 s)                    eligible rows 92.4% base rate 0.147

### 
NYPM rows 9582840 with table 99.2% thresholds: session p90 of 30 s against-imbalance 0.211, of volume at the best price in 20 s 29.0 | 89 s
C1 pressure flip (imbalance > session p75 AND 0.05 R against in 30 s)    eligible rows 99.4% base rate 0.187
C1 strict (p90, 0.15 R)                                                  eligible rows 99.4% base rate 0.033
C2 absorbed relay def (vol > p90, no new best 20 s)                      eligible rows 1.2% base rate 0.002
C2 absorbed (vol > p75, no new best 20 s)                                eligible rows 1.2% base rate 0.005
C2 record row not extended within 20 s                                   eligible rows 1.2% base rate 0.160
C3 pulled relay def (size halves in 5 s, 0.05 R follow in 10 s)          eligible rows 99.7% base rate 0.027
C3 pulled (size to 70% in 5 s, 0.05 R follow in 10 s)                    eligible rows 99.7% base rate 0.103
C3 pulled (size to 80% in 5 s, 0.05 R follow in 10 s)                    eligible rows 99.7% base rate 0.159

### 
NYAM rows 10147648 with table 98.7% thresholds: session p90 of 30 s against-imbalance 0.187, of volume at the best price in 20 s 35.0 | 105 s
C1 pressure flip (imbalance > session p75 AND 0.05 R against in 30 s)    eligible rows 99.0% base rate 0.191
C1 strict (p90, 0.15 R)                                                  eligible rows 99.0% base rate 0.033
C2 absorbed relay def (vol > p90, no new best 20 s)                      eligible rows 1.5% base rate 0.001
C2 absorbed (vol > p75, no new best 20 s)                                eligible rows 1.5% base rate 0.003
C2 record row not extended within 20 s                                   eligible rows 1.5% base rate 0.136
C3 pulled relay def (size halves in 5 s, 0.05 R follow in 10 s)          eligible rows 99.6% base rate 0.045
C3 pulled (size to 70% in 5 s, 0.05 R follow in 10 s)                    eligible rows 99.6% base rate 0.131
C3 pulled (size to 80% in 5 s, 0.05 R follow in 10 s)                    eligible rows 99.6% base rate 0.190

### 
LONDON rows 5510361 with table 99.0% thresholds: session p90 of 30 s against-imbalance 0.366, of volume at the best price in 20 s 8.0 | 70 s
C1 pressure flip (imbalance > session p75 AND 0.05 R against in 30 s)    eligible rows 99.3% base rate 0.090
C1 strict (p90, 0.15 R)                                                  eligible rows 99.3% base rate 0.004
C2 absorbed relay def (vol > p90, no new best 20 s)                      eligible rows 1.7% base rate 0.005
C2 absorbed (vol > p75, no new best 20 s)                                eligible rows 1.7% base rate 0.010
C2 record row not extended within 20 s                                   eligible rows 1.7% base rate 0.178
C3 pulled relay def (size halves in 5 s, 0.05 R follow in 10 s)          eligible rows 96.4% base rate 0.018
C3 pulled (size to 70% in 5 s, 0.05 R follow in 10 s)                    eligible rows 96.4% base rate 0.041
C3 pulled (size to 80% in 5 s, 0.05 R follow in 10 s)                    eligible rows 96.4% base rate 0.058

SELECTED: C1 = p75 / 0.05 R (Asia 0.149, NY PM 0.187, NY AM 0.191, London 0.090: London stays below 15% at that setting and is 'rare'); C3 = r80 (Asia 0.147, NY PM 0.159, NY AM 0.190, London 0.058: London stays 'rare'); C2 cannot be moved into the band (above). The relay's literal definitions are in the files as c1_strict, c2, c3_r50.
INPUT SUMMARY (trade-weighted; typical scale) printed per session at the end of each run: cumulative delta since the fill: median 90 contracts (NY PM), normalised median 0.004; size mix: 12% of volume in prints >= 5 (30 s), 0.6% in prints >= 20; prints per second about 6.7-8.4; median time since the last print 184 ms; the last sweep within 120 s on almost every row (age median 0 s, 1.1 levels, median refill 0.8 ms: most sweeps are one-level and refill at once; the size of the signal is in the large sweeps).
