# EX-GATE: verdicts on EX-FIT's v98 (= v97F) leads, exact Asia-set adds (first read 4 Dec 00:55Z; PLSW and OOS17 and the rest of PLBAR still landing)

Base v98 = v97F: TL3_EXF_R182_AS_B16_EXG_TG + LO_TG + R90_NY_f2d16n0_SN_TG + TL3_EXF_R220_NP_DOW75_BONDskip_TG: +4,347k / DD 26.0k / ww -17.6k / wd -25.8k (EX-FIT). Leads are Asia-session cells (entries 18-23 and 0-1 ET), built as an Asia-set add stream (Asia 15-min delay, Asia stack loss cap 28,000 + 1,000 per lot, dl_joint tags, plain LS manager) with 17 forms: sets TL3_EXG_LD_<cell>_<form>_TG. Exact, TG, 37 months, in-sample. Luck = decided rule on the row's whole-book delta (bar 27 of 30); held-out 10 splits (score, DD); knock-out on the row's delta by half-year (H0 / H1 / H2). Reader code/exit_refit/lead_read.py; CSV session_proc/EX_V98_LEADS.csv.

## MX17 x1 (all 17 forms landed)
Plain: income 102.0% / DD 25.7k (EX-FIT linear 24.9k) / ww -17.9k (0.3k worse) / wd -24.3k (1.5k better) / luck 29 / held-out 9 / 9; delta by half-year H0 / H1 / H2 = +22.1 / +25.1 / +8.2k: knock-out FAIL (H2 = 37% of H0).
| Form | Income % | DD | Worst week | Worst day | Luck | Held-out | Knock-out | Delta H0 / H1 / H2 (k$) |
|---|---|---|---|---|---|---|---|---|
| plain | 102.0 | 25.7k | -17.9k | -24.3k | 29 | 9 / 9 | FAIL | +22.1 / +25.1 / +8.2 |
| BEST profit side: break-even lock 50% | 101.1 | 25.2k | -17.4k | -24.3k | 30 | 9 / 9 | FAIL (H0 -0.5k) | -0.5 / +15.1 / +10.7 |
| give-back arm 70 keep 50 | 101.4 | 25.7k | -16.7k | -24.3k | 29 | 9 / 9 | PASS | +8.9 / +14.7 / +9.3 |
| give-back arm 90 keep 50 | 101.7 | 25.7k | -17.0k | -24.3k | 29 | 9 / 9 | PASS | +14.2 / +21.3 / +11.1 |
| give-back arm 50 keep 90 | 100.3 | 25.7k | -16.7k | -25.1k | 29 | 9 / 9 | FAIL | -12.6 / +11.8 / +1.0 |
| loss side: cut 15 min R 0.75 | 102.0 | 25.7k | -17.9k | -24.3k | 29 | 9 / 9 | FAIL | = plain |
Nested pick over the 17 forms (inside training): score 9 / DD 9 of 10. Forward test (fit on the older half, judge the newer): picks be50 -> judge-window DD 24.3k vs 25.8k plain, but ww -12.9k vs -10.5k (worse), income 101.0%, score 101.3 vs 94.2; reverse (fit P1+P0, judge P4+P3+P2) picks target x1.5 + trail: judge DD 27.1k vs 26.0k (worse), ww -15.9k vs -17.0k (better).
VERDICT MX17: a real but small DD lead (-0.3k to -0.8k exact, not the -1.1k of the linear screen), holds out 9 / 9 and luck 29-30, but the knock-out fails on plain because H2 (2025-04..10) earns only 37% of H0 (its recent half-year is the strong one: +22k), and the best profit-side forms flip H0 to zero or negative. Best form that passes the knock-out: give-back arm 90 keep 50 (income 101.7%, DD 25.7k, ww -17.0k +0.6k vs v98, luck 29, held-out 9 / 9). Walk-forward mixed: NOT a pass. Weak lead.

## NT8_PL_BAR_rv_10_7 x2 (7 of 17 forms landed)
Plain: income 99.8% / DD 25.2k (-0.8k) / ww -18.3k (0.7k worse) / wd -25.2k / luck 30 / held-out 9 / 9; delta H0 / H1 / H2 = -10.0 / -2.5 / +6.4k: knock-out FAIL, and the recent half-years LOSE. The give-back forms landed so far (arm 50 / 70 x keep 50 / 70 / 90) are all worse (DD 25.6-25.8k, income 95.6-99.2%, held-out 3-8 / 9). The linear screen's DD gain (24.9k at 98.9%) is half real (25.2k) but the add loses money in the last two half-years: not a candidate. More forms landing.

## NT8_PL_SW_L5R10 x2 and OOS17 x2 (Asia rebuild): not yet landed.
