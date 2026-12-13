**RETRACTED NY AM ROWS (13 Dec): the NY AM results in this file used the opening-range input built from bars AFTER the entry (look-ahead for entries 09:30-10:00). With a causal rebuild the NYAM tighten_pre -0.5R desk-state cell is LOW -96.1k / MEDIUM -65.2k (K10 table) instead of +22.5k / +55.0k. Do NOT use any NYAM desk-state / range row in this file or its K15 replays. NY PM rows are unaffected by the leak (entries at or after 12:00).**

# Desk-state + session-range inputs before the half (EX-NYPM, 13 Dec 2026; exact K10, rolling 2026 incl Dec, LOW / MEDIUM gain, months positive, last 8 weeks)
New inputs (entry-time, from data on the box): DS_n_before, DS_stops_before, DS_min_since_stop, DS_pnl_before, DS_open_same, DS_open_opp (what the other books of the session did before this entry: count, full stops so far, minutes since the last full stop, base P&L so far, same-side and opposite-side positions still open); RG_pos, RG_range_R, RG_vwap_R, RG_or_R, RG_prior_close_R, RG_prior_hi_R, RG_prior_lo_R (entry vs the RTH range so far, VWAP, opening range, prior-day close/high/low, in stops; NQ 1-minute bars). Script feat2.py. Same full-stop classifier, with vs without the 13 inputs (one run each; NY AM cells exceed 10,000 rows so seed matters: 3-seed check running).
| cell | without LOW / MEDIUM / last8 L,M | with LOW / MEDIUM / last8 L,M |
|---|---|---|
| NYAM tighten_pre -0.5R | -123.6k (4/12) / -108.0k (5/12) / +3.1k, +31.0k | -27.5k (5/11) / +55.5k (9/12) / +27.9k, +33.7k |
| NYAM tighten_pre -0.25R | -107.3k / -160.4k / +8.9k, +25.1k | -8.4k (7/11) / +1.3k (5/12) / +15.3k, +30.5k |
| NYAM cut_half | -81.0k / -74.4k / -1.7k, +14.9k | -2.3k (6/12) / -18.9k (5/12) / +5.3k, +19.8k |
| NYPM cut_half | +17.5k (8/11) / +12.9k / -7.7k, -18.3k | +24.6k (10/11) / +4.4k (8/12) / -5.1k, -10.3k |
| NYPM tighten_pre -0.25R | +20.2k / +36.8k / +0.3k, -29.1k | +34.1k (7/11) / +32.7k / -5.0k, -22.0k |
| NYPM tighten_pre -0.5R | -11.7k / +32.7k / -18.9k, -24.5k | +19.3k (7/11) / +3.9k / -11.7k, -22.2k |
Reading: the first NY AM before-the-half cell that is positive in both recent windows is tighten_pre -0.5R at MEDIUM (+55.5k, 9/12 months, last 8 weeks +33.7k) with these inputs; NY AM LOW stays negative. NY PM LOW improves, MEDIUM mixed. Seed check and EX-GATE K15 replay pending: a LEAD, not a seat.

## 3-seed check of the NYAM cells with the desk-state / range inputs (exact K10 rolling 2026 incl Dec; LOW / MEDIUM per seed 0 / 1 / 2; last 8 weeks)
- tighten_pre -0.5R: LOW -10.9k / +32.3k / +35.0k; MEDIUM +15.1k / +39.0k / +18.7k (7/12, 9/12, 8/12 months positive; last 8 weeks +41.2k / +31.7k / +27.5k). The 3-seed AVERAGE: LOW +22.5k (7/11, last8 +23.9k), MEDIUM +55.0k (8/12, last8 +35.1k). MEDIUM positive in every seed: LEAD. Flag file NY_CHALLENGER_FLAGS_NYAM_tighten_pre_deskrange3seeds_EXNYPM_v1.csv.
- tighten_pre -0.25R: LOW +71.0k / +38.5k / -0.8k, MEDIUM -25.1k / +6.1k / +34.6k: seed-unstable, not offered.
- cut_half: LOW +15.8k / +14.0k / -5.4k, MEDIUM -6.8k / -19.2k / -19.8k: not offered.
