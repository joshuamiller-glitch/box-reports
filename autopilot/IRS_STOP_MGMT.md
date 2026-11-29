# IRS_STOP_MGMT (agent IRS_, order 1616Z 29 Nov 2026): stop management for the five tonight-build books, EXACT ENGINE (research only)
**Label: every number EXACT-ENGINE, 2 lots, each book ALONE, run-merged events as built, engine fee basis ($2.36 per 2-lot trade; the tick tape would subtract $7.32 per trade). EARLIER = entries 2023-04..2025-09 (rule PICKED here), LATER = 2025-10..2026-10 (rule READ here, "forward" = later in time, NOT out-of-sample proof). Pass test (order C): LATER income >= 90% of base AND (LATER full stops fewer OR LATER worst week better OR LATER largest loss smaller). Pick = among rules that pass the same test on EARLIER, the best EARLIER income / weekly max DD. Full stop = exit named Stop with loss >= 0.75 x the stop (tightened-stop exits are NOT counted; this differs from the earlier W-PLAN-AS count that included them). Weekly DD = cumulative weekly (Sunday) sums of daily P&L. Code: code/irs/ (IRS_build, IRS_score, IRS_report, IRS_joint); table outputs/irs/IRS_table.csv. Sets TL3_DX_<S>_IRS<BOOK>_<code>_A.**
**Reproduction check (NY09, vs IR_NY09_PROTECT_EXACT.md): stop 120 = 646 trades / +46,300 / DD -6,672; tstep 15 min 25% = +38,035 / DD -7,577; tstep 10 min 25% = +34,255 / DD -7,577; the manager switched on with nothing firing (code chk) = the bare set on all 5 books. The grids use the existing engine keys (ir_mgr tstop / cutat / tstep / step / spd / xs, ls_mgr gb) and event-file variants (stop_pts, exit_ts, dropped signals); nothing replayed outside the engine.**

## STATUS (update 16:47Z)
Finished: 1 stop distance, 2 hold time (hard exit), 3 tstep, 8 carry / bell. Queued / running: 4 cut-at-T-if-down-X (also covers "time exit only when under water by X"), 5 breakeven / trail, 6 screens and NQ speed, 7 entry side (trend, first / last N min), 9 scale-out (new key, see below). Stacks and JOINT follow when the families finish.
Not expressible with existing keys: **family 9 scale-out** (no key sells part at a PROFIT point): added ONE new manager key (code/irs/IRS_mgr.py, class IRS on ir_mgr, 'part' action as the validated half-lot cut) - queued, leg audit to follow. "Skip after a full stop the same week" is done POST-HOC on the engine trades (no engine key; it drops later trades of the week, slot effects ignored). Trail by points behind the best is expressed as the engine's give-back ratchet (gb: keep 50 / 75% of the peak once up 1 / 2 / 3 pt), plus breakeven (stop to entry once up 1 / 2 / 3 pt).

## Raw per-book / per-family read (families 1, 2, 3, 8 so far)
```

### NY09
BASE all months: E 469 tr / +26948 / DD -9057 / WW -5780 / WD -5977 / FS 4 | L 175 tr / +11997 / DD -5805 / WW -5805 / WD -5835 / FS 2 | ALL 644 tr / +38945 / DD -9057 / WW -5780 / WD -5977 / FS 6
F1stop: 6 rules done; EARLIER-qualified 5; of those LATER-pass 4
  PICK(E) s75: E 471 tr / +31433 / DD -5432 / WW -5432 / WD -3002 / FS 8 | L 177 tr / +13842 / DD -4054 / WW -4054 / WD -2902 / FS 4 | LATER PASS ['ww', 'wt']
  best E-qualified that also passes L: s75: L 177 tr / +13842 / DD -4054 / WW -4054 / WD -2902 / FS 4
F2hold: 8 rules done; EARLIER-qualified 0; of those LATER-pass 0
  none qualifies on EARLIER; mildest by income: h90: ALL 644 tr / +38030 / DD -9057 / WW -5780 / WD -5977 / FS 6 vs base ALL 644 tr / +38945 / DD -9057 / WW -5780 / WD -5977 / FS 6
F3tstep: 9 rules done; EARLIER-qualified 3; of those LATER-pass 3
  PICK(E) p15f10: E 469 tr / +28693 / DD -8167 / WW -5780 / WD -5780 / FS 3 | L 176 tr / +11375 / DD -4907 / WW -4907 / WD -5245 / FS 1 | LATER PASS ['fs', 'ww', 'wt']
  best E-qualified that also passes L: p15f25: L 177 tr / +12752 / DD -4019 / WW -4019 / WD -4315 / FS 0
F8carry: 5 rules done; EARLIER-qualified 2; of those LATER-pass 0
  PICK(E) pre60: E 349 tr / +27176 / DD -6451 / WW -5662 / WD -5977 / FS 2 | L 129 tr / +4321 / DD -8468 / WW -5805 / WD -5835 / FS 2 | LATER FAIL []

### N6G2
BASE all months: E 262 tr / +32722 / DD -3736 / WW -2592 / WD -2912 / FS 0 | L 84 tr / +11167 / DD -1862 / WW -1862 / WD -1862 / FS 0 | ALL 346 tr / +43888 / DD -3736 / WW -2592 / WD -2912 / FS 0
F1stop: 6 rules done; EARLIER-qualified 0; of those LATER-pass 0
  none qualifies on EARLIER; mildest by income: s200: ALL 346 tr / +43888 / DD -3736 / WW -2592 / WD -2912 / FS 0 vs base ALL 346 tr / +43888 / DD -3736 / WW -2592 / WD -2912 / FS 0
F2hold: 8 rules done; EARLIER-qualified 1; of those LATER-pass 0
  PICK(E) h90: E 262 tr / +32037 / DD -2981 / WW -2722 / WD -2722 / FS 0 | L 84 tr / +11167 / DD -1862 / WW -1862 / WD -1862 / FS 0 | LATER FAIL []
F3tstep: 9 rules done; EARLIER-qualified 3; of those LATER-pass 2
  PICK(E) p15f10: E 262 tr / +31792 / DD -3226 / WW -2722 / WD -2722 / FS 0 | L 84 tr / +11167 / DD -1862 / WW -1862 / WD -1862 / FS 0 | LATER FAIL []
  best E-qualified that also passes L: p10f25: L 84 tr / +11557 / DD -1472 / WW -1472 / WD -1472 / FS 0
F8carry: 5 rules done; EARLIER-qualified 3; of those LATER-pass 3
  PICK(E) cu: E 262 tr / +41332 / DD 0 / WW 0 / WD 153 / FS 0 | L 84 tr / +13187 / DD 0 / WW 0 / WD 153 / FS 0 | LATER PASS ['ww', 'wt']
  best E-qualified that also passes L: c30: L 84 tr / +13187 / DD 0 / WW 0 / WD 153 / FS 0

### AS02
BASE all months: E 260 tr / +18536 / DD -4992 / WW -4992 / WD -5705 / FS 1 | L 174 tr / +20164 / DD -3925 / WW -3925 / WD -3952 / FS 0 | ALL 434 tr / +38701 / DD -4992 / WW -4992 / WD -5705 / FS 1
F1stop: 6 rules done; EARLIER-qualified 0; of those LATER-pass 0
  none qualifies on EARLIER; mildest by income: s200: ALL 433 tr / +36408 / DD -7284 / WW -7284 / WD -7997 / FS 1 vs base ALL 434 tr / +38701 / DD -4992 / WW -4992 / WD -5705 / FS 1
F2hold: 8 rules done; EARLIER-qualified 0; of those LATER-pass 0
  none qualifies on EARLIER; mildest by income: h90: ALL 445 tr / +16435 / DD -9175 / WW -5977 / WD -5705 / FS 1 vs base ALL 434 tr / +38701 / DD -4992 / WW -4992 / WD -5705 / FS 1
F3tstep: 9 rules done; EARLIER-qualified 0; of those LATER-pass 0
  none qualifies on EARLIER; mildest by income: p15f10: ALL 442 tr / +25462 / DD -7029 / WW -6947 / WD -5150 / FS 2 vs base ALL 434 tr / +38701 / DD -4992 / WW -4992 / WD -5705 / FS 1
F4cut: 17 rules done; EARLIER-qualified 3; of those LATER-pass 0
  PICK(E) u5x50: E 260 tr / +22386 / DD -4865 / WW -2227 / WD -2302 / FS 0 | L 174 tr / +20164 / DD -3925 / WW -3925 / WD -3952 / FS 0 | LATER FAIL []
F8carry: 5 rules done; EARLIER-qualified 0; of those LATER-pass 0
  none qualifies on EARLIER; mildest by income: pre30: ALL 404 tr / +46542 / DD -4992 / WW -4992 / WD -5705 / FS 1 vs base ALL 434 tr / +38701 / DD -4992 / WW -4992 / WD -5705 / FS 1

### AS06
BASE all months: E 467 tr / +34583 / DD -2785 / WW -2637 / WD -2952 / FS 0 | L 325 tr / +18978 / DD -9477 / WW -5352 / WD -6007 / FS 3 | ALL 792 tr / +53561 / DD -9477 / WW -5352 / WD -6007 / FS 3
F1stop: 6 rules done; EARLIER-qualified 0; of those LATER-pass 0
  none qualifies on EARLIER; mildest by income: s100: ALL 795 tr / +48364 / DD -5511 / WW -3362 / WD -4002 / FS 9 vs base ALL 792 tr / +53561 / DD -9477 / WW -5352 / WD -6007 / FS 3
F2hold: 8 rules done; EARLIER-qualified 0; of those LATER-pass 0
  none qualifies on EARLIER; mildest by income: h90: ALL 805 tr / +32350 / DD -9779 / WW -5422 / WD -6007 / FS 1 vs base ALL 792 tr / +53561 / DD -9477 / WW -5352 / WD -6007 / FS 3
F3tstep: 9 rules done; EARLIER-qualified 0; of those LATER-pass 0
  none qualifies on EARLIER; mildest by income: p15f10: ALL 806 tr / +36783 / DD -9139 / WW -6167 / WD -5377 / FS 1 vs base ALL 792 tr / +53561 / DD -9477 / WW -5352 / WD -6007 / FS 3
F8carry: 5 rules done; EARLIER-qualified 2; of those LATER-pass 0
  PICK(E) pre15: E 458 tr / +34674 / DD -2895 / WW -2597 / WD -2912 / FS 0 | L 317 tr / +18342 / DD -9477 / WW -5352 / WD -6007 / FS 3 | LATER FAIL []

### NP01
BASE all months: E 123 tr / +10515 / DD -4352 / WW -4352 / WD -4352 / FS 0 | L 51 tr / +5005 / DD -2019 / WW -2019 / WD -2492 / FS 0 | ALL 174 tr / +15519 / DD -4352 / WW -4352 / WD -4352 / FS 0
F1stop: 6 rules done; EARLIER-qualified 1; of those LATER-pass 0
  PICK(E) s120: E 123 tr / +10595 / DD -4272 / WW -4272 / WD -4272 / FS 1 | L 51 tr / +2755 / DD -4269 / WW -4269 / WD -4742 / FS 1 | LATER FAIL []
F2hold: 8 rules done; EARLIER-qualified 0; of those LATER-pass 0
  none qualifies on EARLIER; mildest by income: h90: ALL 176 tr / +15605 / DD -4352 / WW -4352 / WD -4352 / FS 0 vs base ALL 174 tr / +15519 / DD -4352 / WW -4352 / WD -4352 / FS 0
F3tstep: 9 rules done; EARLIER-qualified 2; of those LATER-pass 0
  PICK(E) p15f10: E 125 tr / +12560 / DD -4272 / WW -4272 / WD -4272 / FS 1 | L 51 tr / +2495 / DD -4529 / WW -4529 / WD -5002 / FS 0 | LATER FAIL []
F8carry: 3 rules done; EARLIER-qualified 3; of those LATER-pass 1
  PICK(E) pre30: E 112 tr / +12316 / DD -1882 / WW -1882 / WD -1882 / FS 0 | L 45 tr / +2929 / DD -3559 / WW -3559 / WD -4032 / FS 0 | LATER FAIL []
  best E-qualified that also passes L: pre60: L 40 tr / +6326 / DD 0 / WW 0 / WD 153 / FS 0
```
