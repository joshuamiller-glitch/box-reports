# EX-LON: do the London books have an MX16-style gap? (order 02:10Z 9 Dec; research only)
Method: each London book's events rebuilt from EX-FIT's corrected chain (rows_fx bars, probe tables to 12-08; LNG03 chain run by me on the same code: time_m_2, tape_run runv_fade 35511, ema100 + B_heikin, e_t40_s30), live variant strings (vr caps inside), exit 08:30 ET (LNA03 min(08:30, entry + 60 min)), LNB04 with the live quiet-London skip (ratio <= 0.585, 125 events skipped). Compared with the stored v114 London streams, 2023-09..2026-10, same side within 3 s; exact rows: v114 London set (x4 TL3_EXF_R960L_LNB04_L4_TG, x1 TL3_EXF_R950_LNB04_L1_TG) with one stream swapped (666 rows, TL3_EXL_LONR_*). Files: autopilot/lonr_results.csv, lonr_manifest.csv; code/ex_fit/lonr_build.py, lonr_read.py; serverC _exlon9/ (s20_cmp.py, cmp_by_month.csv).

| book | stored / rebuilt events | reproduced | London x4 income / DD / ww vs stored | x1 | verdict |
|---|---|---|---|---|---|
| LNC08 | 504 / 504 | 100% | 0.0 / 0.0 / 0.0 % | 0.0 / 0.0 / 0.0 | SAFE |
| LNB09 | 937 / 937 | 100% | 0.0 / 0.0 / 0.0 | 0.0 / 0.0 / 0.0 | SAFE |
| LNB07 | 1,218 / 1,218 | 100% | 0.0 / 0.0 / 0.0 | 0.0 / 0.0 / 0.0 | SAFE |
| LNH07 | 1,036 / 1,035 | 99.3% | -0.0 / 0.0 / 0.0 | -0.0 / 0.0 / 0.0 | SAFE |
| LNG03 | 738 / 735 | 99.5% | -0.9 / +5.9 / -0.3 | -0.8 / +0.3 / -0.3 | RESTATED by the strict rule (x4 DD +5.9% > 3%); x1 within 3% |
| LNA03 | 788 / 795 | 41.6% | +2.0 / +23.5 / -6.2 | +1.8 / +16.2 / -6.4 | RESTATED |
| LNB04 | 495 / 514 | 53.9% | -4.1 / +7.3 / -23.2 | -3.7 / +12.8 / -19.2 | RESTATED |

Stored London x4: +2,155.7k / DD 110.7k / ww -77.0k / wd -57.5k / L12M +881k / L6M +438k. All seven rebuilt (ALL7) x4: +2,091.9k (-3.0%) / DD 140.3k (+26.7%) / ww -56.9k (-26.1%) / wd -57.3k / L12M +967k / L6M +507k; x1: +578.9k (-2.7%) / DD 36.3k (+25.3%) / ww -15.7k. Restated pair only (RES2) x4: +2,111.0k (-2.1%) / DD 131.8k (+19.0%) / ww -54.3k; x1 +583.7k / 35.9k / -15.7k. So the stored London headline flattered DD by about 21% (x4: stored 110.7k vs 131.8k-140.3k rebuilt; relative to the rebuilt value) while income moves -2% to -3% and worst week is better by 26-29%.
Why: LNA03: stored events sit on the tm10 boundary + 1 s (06:50:01); the chain stamps the last print before the boundary (06:49:46); live LNA03 on 7 Dec matched the chain. LNB04: stored dlt_150 bars close at different prints than the corrected bars (55.6% of chain events within 3 s of a stored pre-skip event); the skip rule then removes 125 chain events.
Open (live source needed): (1) vr cap live ATR800 history from start-up 30-day bars: not modelled (chain uses continuous Wilder; affects only the first thousands of bars of a start-up, not 2023-09..2026-10); (2) tm10 close convention (boundary vs last print) and signal stamp; (3) dlt_150 completion rule; (4) any live London entry cutoff before 08:30 ET. The whole-book cumulative rows (LNA03, RES2, ALL7) are EX-GATE's.

## Update (Josh's live-source answers, part 1, 4:50Z 9 Dec)
- (7) ATR seeding: Wilder ATRs are seeded with the FIRST bar of the 30 loaded days and run forward; live vs the chain's continuous history differs in the vr cap only early in the loaded window: consistent with the 2023-09..2026-10 comparison being unaffected; to be noted for 2026-11-forward rows (no 2026-11 row built here).
- (8) LNA03 tm10 = 10-second bars, UTC epoch clock, a bar closes on the FIRST PRINT OF A LATER BUCKET (known at that print), session = session of the nominal end; the live 7 Dec trade (signal 09:38:53.560Z) matches the chain and not the stored boundary + 1 s events: LNA03 stays RESTATED, cause confirmed.
- (9) LNB04 dlt_150: exact-split delta bars, N = ceil(150 x day volume scale); whether the bar completes on the print that reaches N or the next print comes in part 2 (open).
- (13) Late-entry halving (London p75): CHECKED: neither the stored v114 London streams nor my LONR rows carry it (the exact London set has no hook for it; lots are constant per stream). I built LONRL variants: the rebuilt streams with lots = max(1, lots // 2) when the seconds to 08:30 ET at the signal < the p75 of the book's past winners' holding times (assumed pool: winners of the rebuilt chain trades with exit before the signal, expanding from 2023-04, rule off until 20 winners; the live seed is not known to me). Share of events halved: LNC08 69%, LNB09 38%, LNB07 48%, LNA03 15%, LNB04 58%, LNH07 60%, LNG03 40%. Rows: 4 sets (ALL7 / RES2, x4 / x1), 148 rows at EX-GATE; results to be added here. The stored vs rebuilt comparison above is therefore WITHOUT the live late-entry halving on both sides.
- (4)(10) London entry cutoff and the open half of (9): part 2 (not yet received).

## Late-entry halving rows (LONRL, 148 rows, exact; London part only; assumed pool: expanding winners of the rebuilt chain trades, off until 20 winners)
London set = v114 London with every stream rebuilt AND late-halved (LATE_ALL7) vs stored (no halving):
- x4: stored +2,155.7k / DD 110.7k / ww -77.0k / wd -57.5k / L12M +881k / L6M +438k; LATE_ALL7 +1,798.9k (-16.6%) / DD 114.0k (+3.0%) / ww -53.6k (-30%) / wd -52.7k / L12M +833k / L6M +393k. For comparison rebuilt without halving (ALL7): +2,091.9k / DD 140.3k / ww -56.9k. So the live late-entry rule takes about 14% of income off the rebuilt London and about 19% (140.3k -> 114.0k) off its DD.
- x1: stored +594.9k / DD 29.0k / ww -18.9k; LATE_ALL7 +539.7k (-9.3%) / DD 33.2k (+14.7%) / ww -14.5k / wd -13.2k / L12M +262k / L6M +131k (rebuilt without halving +578.9k / 36.3k).
- LATE_RES2 (only LNA03 and LNB04 halved, the rest stored): not the live configuration, shown in lonrl_results.csv for completeness.
Reading: against the stored London headline (no halving, stored events) the live-spec London has income -16.6% (x4) / -9.3% (x1) and DD +3.0% / +14.7%. The x4 number is the more useful one for the v116 whole-book restate; EX-GATE's own late-halving rows are the cross-check.
