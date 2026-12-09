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
