# IRS_CAUSAL_STOPS (agent IRS_, relay order 2018Z): stop management and variable stops re-run on the CAUSAL basis (research only)
**Label: CAUSAL (event timestamps +1 s: the Z sets of IR_CAUSAL_RERUN.md / IRX_ENGINE_VS_TAPE.md; my stop-rule sets are built on the same +1 s event files), EXACT ENGINE, 2 lots, each book alone, engine fee, IN-SAMPLE (one 42-month history). EARLIER 2023-04..2025-09 = pick, LATER 2025-10..2026-10 = read. All earlier IRS pages (IRS_STOP_MGMT, IRS_VAR_STOPS, IRS_SHIPPED_VARSTOPS) are pre-fix and superseded by this page.** Fixed base = the causal set of the same bracket: NY09 4/150 IRX_Z10, NY09 6/150 IRZ_N9_6_150, NY06-D 4/150 IRZ_N6_4_150, AS02 6/150 IRX_Z06, NP01 6/150 IRZ_NP_6_150, NP01 4/150 IRX_Z12, F006 25/120 IRX_Z05, F005 12/150 IRX_Z04, AS07 15/150 IRX_Z19, F001 25/90 IRX_Z13, F024 25/90 IRX_Z14, AS06 4/150 IRX_Z11 (screens exit).
Pass test: LATER net >= 90% of fixed AND (LATER full stops lower OR worst week better OR largest loss smaller); eligible only if it passes the same test on EARLIER; PICK = best EARLIER net / weekly DD. "LOWERS WORST WEEK ON BOTH HALVES AND KEEPS >=97% NET" is the drawdown-first screen (worst week better than fixed on EARLIER and on LATER, net >= 97% of fixed on both). WW = worst week, DD = weekly max drawdown (Sunday weeks of daily sums), FS = exits at the resting stop at a loss per 100 trades.
Families: initial stop k x ATR(14) (k 2-5; NQ 1-min, 3-min, 5-min bars, 1-min ATR(60), session-so-far 1-min mean true range; 300-400% = k 3-4; the book's own bar row ATR is NOT available for these sets (no stored row file) and was not tested); structure stops (last confirmed swing N = 3/5/8 on 1-/5-min bars, session / prior-day / Asia / overnight extreme, buffer 0.25/0.5 ATR; volume-profile node NOT built); chandelier k 2-5 / swing / PSAR trail (3-min ATR(14) of the book-independent 3-min bar file, trail only in profit, ratchet, 5 s check on the 1 s clock); time stops (hard exit at 10/20/30/45/60 min; cut at T if down X pt); break-even (stop to entry once up 25/50/75% of the target) and step-down (stop to -0.5 R / -0.25 R / entry at 25/50/75% of the target); tstep (every 5/10/15 min by 10/25/33% of the stop); xs screens exit (ES/RTY/YM 2 of 3 against by 1.5/2.0/2.5 sigma, from 2023-09). Definitions as in IRS_SHIPPED_VARSTOPS.md and IR_MANAGEMENT_KEYS.md.
## STATUS (21:24Z): chandelier, hold, tstep, break-even / step-down, xs finished on all 12 causal books; k x ATR, structure and cut-at-T rows running (class -3, about 45k set-months); this table is partial for those families
```

### NY09 4/150 (IRX_Z10) CAUSAL, exact engine, in-sample
FIXED  EARLIER +15086 / WW -6452 / DD -9152 / FS 1.1 per100 / maxloss -5997
       LATER   +19867 / WW -5765 / DD -5765 / FS 0.6 per100 / maxloss -5922
       ALL     +34953 / WW -6452 / DD -9152 / FS 0.9 per100 / maxloss -5997
LOWERS WORST WEEK ON BOTH HALVES AND KEEPS >=97% NET ON BOTH: am3_45(atr), am5_4(atr), am1_5(atr), am3_5(atr), p15f10(tstep), am5_45(atr), am5_5(atr), p10f10(tstep)
   am3_45: E +20211 / WW -5167 / DD -6792 / FS 2.1 per100 / maxloss -5602 | L +22362 / WW -3269 / DD -3269 / FS 0.6 per100 / maxloss -3742
   am5_4: E +19171 / WW -5507 / DD -7152 / FS 2.4 per100 / maxloss -6132 | L +21622 / WW -4009 / DD -4009 / FS 0.6 per100 / maxloss -4482
  atr: 35 rules, 9 E-qualified, 7 also LATER-pass; PICK am3_45 E +20211 / WW -5167 / DD -6792 / FS 2.1 per100 / maxloss -5602 | L +22362 / WW -3269 / DD -3269 / FS 0.6 per100 / maxloss -3742 -> PASS BEATS(L ratio 6.8 vs 3.4)
  be: 4 rules, none passes on EARLIER
  chand: 9 rules, none passes on EARLIER
  hold: 5 rules, none passes on EARLIER
  tstep: 9 rules, 3 E-qualified, 3 also LATER-pass; PICK p15f10 E +17626 / WW -5785 / DD -8632 / FS 1.1 per100 / maxloss -5972 | L +20760 / WW -4872 / DD -4872 / FS 0.0 per100 / maxloss -5187 -> PASS BEATS(L ratio 4.3 vs 3.4)
  xs: 3 rules, 1 E-qualified, 0 also LATER-pass; PICK xs25v2 E +18764 / WW -5785 / DD -9107 / FS 0.8 per100 / maxloss -5997 | L +10792 / WW -5765 / DD -5765 / FS 0.6 per100 / maxloss -5922 -> FAIL

### NY09 6/150 (IRZ_N9_6_150) CAUSAL, exact engine, in-sample
FIXED  EARLIER +36617 / WW -6272 / DD -9844 / FS 1.1 per100 / maxloss -5997
       LATER   +25589 / WW -5685 / DD -9306 / FS 1.1 per100 / maxloss -6002
       ALL     +62206 / WW -6272 / DD -9844 / FS 1.1 per100 / maxloss -6002
LOWERS WORST WEEK ON BOTH HALVES AND KEEPS >=97% NET ON BOTH: none
  be: 4 rules, none passes on EARLIER
  chand: 9 rules, none passes on EARLIER
  hold: 5 rules, none passes on EARLIER
  tstep: 9 rules, 3 E-qualified, 0 also LATER-pass; PICK p15f25 E +35677 / WW -5705 / DD -7979 / FS 1.7 per100 / maxloss -5972 | L +21630 / WW -3769 / DD -5760 / FS 2.3 per100 / maxloss -4482 -> FAIL
  xs: 3 rules, none passes on EARLIER

### NY06-D 4/150 (IRZ_N6_4_150) CAUSAL, exact engine, in-sample
FIXED  EARLIER +27764 / WW -3427 / DD -3766 / FS 0.0 per100 / maxloss -3742
       LATER   +10776 / WW -1952 / DD -1952 / FS 0.0 per100 / maxloss -1952
       ALL     +38541 / WW -3427 / DD -3766 / FS 0.0 per100 / maxloss -3742
LOWERS WORST WEEK ON BOTH HALVES AND KEEPS >=97% NET ON BOTH: none
  be: 4 rules, none passes on EARLIER
  chand: 9 rules, none passes on EARLIER
  hold: 5 rules, 2 E-qualified, 2 also LATER-pass; PICK h60 E +26284 / WW -2857 / DD -4011 / FS 0.0 per100 / maxloss -3167 | L +10821 / WW -1907 / DD -1907 / FS 0.0 per100 / maxloss -1907 -> PASS BEATS(L ratio 5.7 vs 5.5)
  tstep: 9 rules, 4 E-qualified, 0 also LATER-pass; PICK p15f10 E +27444 / WW -2827 / DD -3246 / FS 0.4 per100 / maxloss -3142 | L +10776 / WW -1952 / DD -1952 / FS 0.0 per100 / maxloss -1952 -> FAIL
  xs: 3 rules, none passes on EARLIER

### AS02 6/150 (IRX_Z06) CAUSAL, exact engine, in-sample
FIXED  EARLIER +22996 / WW -2342 / DD -5542 / FS 0.0 per100 / maxloss -2377
       LATER   +15749 / WW -5254 / DD -5254 / FS 0.6 per100 / maxloss -5967
       ALL     +38745 / WW -5254 / DD -5542 / FS 0.2 per100 / maxloss -5967
LOWERS WORST WEEK ON BOTH HALVES AND KEEPS >=97% NET ON BOTH: none
  be: 4 rules, none passes on EARLIER
  chand: 9 rules, none passes on EARLIER
  hold: 5 rules, none passes on EARLIER
  tstep: 9 rules, none passes on EARLIER
  xs: 3 rules, none passes on EARLIER

### NP01 6/150 (IRZ_NP_6_150) CAUSAL, exact engine, in-sample
FIXED  EARLIER +22962 / WW -2827 / DD -2827 / FS 0.0 per100 / maxloss -2827
       LATER   +8614 / WW -1872 / DD -1872 / FS 0.0 per100 / maxloss -2342
       ALL     +31576 / WW -2827 / DD -2827 / FS 0.0 per100 / maxloss -2827
LOWERS WORST WEEK ON BOTH HALVES AND KEEPS >=97% NET ON BOTH: none
  be: 4 rules, none passes on EARLIER
  chand: 9 rules, none passes on EARLIER
  hold: 5 rules, none passes on EARLIER
  tstep: 9 rules, none passes on EARLIER
  xs: 3 rules, none passes on EARLIER

### NP01 4/150 (IRX_Z12) CAUSAL, exact engine, in-sample
FIXED  EARLIER +15285 / WW -2827 / DD -2827 / FS 0.0 per100 / maxloss -2827
       LATER   +7675 / WW 0 / DD 0 / FS 0.0 per100 / maxloss -222
       ALL     +22959 / WW -2827 / DD -2827 / FS 0.0 per100 / maxloss -2827
LOWERS WORST WEEK ON BOTH HALVES AND KEEPS >=97% NET ON BOTH: none
  be: 4 rules, none passes on EARLIER
  chand: 9 rules, 1 E-qualified, 0 also LATER-pass; PICK ch4 E +15555 / WW -2557 / DD -2557 / FS 0.8 per100 / maxloss -2872 | L +7675 / WW 0 / DD 0 / FS 0.0 per100 / maxloss -222 -> FAIL
  hold: 5 rules, 1 E-qualified, 0 also LATER-pass; PICK h60 E +14320 / WW -997 / DD -997 / FS 0.0 per100 / maxloss -1222 | L +7675 / WW 0 / DD 0 / FS 0.0 per100 / maxloss -222 -> FAIL
  tstep: 9 rules, 2 E-qualified, 0 also LATER-pass; PICK p15f10 E +17250 / WW -907 / DD -907 / FS 0.8 per100 / maxloss -1177 | L +7675 / WW 0 / DD 0 / FS 0.0 per100 / maxloss -222 -> FAIL
  xs: 3 rules, none passes on EARLIER

### F006 25/120 (IRX_Z05) CAUSAL, exact engine, in-sample
FIXED  EARLIER +59271 / WW -7219 / DD -7219 / FS 1.7 per100 / maxloss -4807
       LATER   +28110 / WW -10327 / DD -13482 / FS 9.1 per100 / maxloss -4822
       ALL     +87382 / WW -10327 / DD -13482 / FS 4.7 per100 / maxloss -4822
LOWERS WORST WEEK ON BOTH HALVES AND KEEPS >=97% NET ON BOTH: none
  be: 4 rules, none passes on EARLIER
  chand: 9 rules, none passes on EARLIER
  hold: 5 rules, none passes on EARLIER
  tstep: 9 rules, none passes on EARLIER
  xs: 3 rules, 2 E-qualified, 0 also LATER-pass; PICK xs25v2 E +56737 / WW -7219 / DD -7219 / FS 0.8 per100 / maxloss -4807 | L +22116 / WW -10327 / DD -15995 / FS 6.9 per100 / maxloss -4822 -> FAIL

### F005 12/150 (IRX_Z04) CAUSAL, exact engine, in-sample
FIXED  EARLIER +56616 / WW -6539 / DD -8085 / FS 0.0 per100 / maxloss -3182
       LATER   +24683 / WW -10099 / DD -23182 / FS 3.7 per100 / maxloss -5997
       ALL     +81299 / WW -10099 / DD -23182 / FS 1.6 per100 / maxloss -5997
LOWERS WORST WEEK ON BOTH HALVES AND KEEPS >=97% NET ON BOTH: none
  be: 4 rules, none passes on EARLIER
  chand: 9 rules, none passes on EARLIER
  hold: 5 rules, none passes on EARLIER
  tstep: 9 rules, none passes on EARLIER
  xs: 2 rules, none passes on EARLIER

### AS07 15/150 (IRX_Z19) CAUSAL, exact engine, in-sample
FIXED  EARLIER +19719 / WW -6467 / DD -7835 / FS 1.0 per100 / maxloss -6007
       LATER   +31107 / WW -5310 / DD -7199 / FS 2.6 per100 / maxloss -5997
       ALL     +50826 / WW -6467 / DD -9256 / FS 1.8 per100 / maxloss -6007
LOWERS WORST WEEK ON BOTH HALVES AND KEEPS >=97% NET ON BOTH: none
  be: 4 rules, none passes on EARLIER
  chand: 9 rules, none passes on EARLIER
  hold: 5 rules, none passes on EARLIER
  tstep: 9 rules, none passes on EARLIER
  xs: 3 rules, 3 E-qualified, 0 also LATER-pass; PICK xs15v2 E +27524 / WW -4629 / DD -5854 / FS 0.0 per100 / maxloss -2697 | L -17401 / WW -17823 / DD -22909 / FS 0.0 per100 / maxloss -5177 -> FAIL

### F001 25/90 (IRX_Z13) CAUSAL, exact engine, in-sample
FIXED  EARLIER +274706 / WW -10246 / DD -18826 / FS 12.0 per100 / maxloss -3607
       LATER   +48489 / WW -13966 / DD -23232 / FS 17.0 per100 / maxloss -3667
       ALL     +323195 / WW -13966 / DD -23232 / FS 13.8 per100 / maxloss -3667
LOWERS WORST WEEK ON BOTH HALVES AND KEEPS >=97% NET ON BOTH: none
  be: 4 rules, 1 E-qualified, 0 also LATER-pass; PICK bs75 E +260163 / WW -12759 / DD -32363 / FS 10.8 per100 / maxloss -3607 | L +25801 / WW -14691 / DD -26077 / FS 16.7 per100 / maxloss -3632 -> FAIL
  chand: 9 rules, none passes on EARLIER
  hold: 5 rules, 2 E-qualified, 0 also LATER-pass; PICK h45 E +276936 / WW -10670 / DD -16546 / FS 8.4 per100 / maxloss -3607 | L +38662 / WW -12151 / DD -33215 / FS 16.2 per100 / maxloss -3667 -> FAIL
  tstep: 9 rules, none passes on EARLIER
  xs: 3 rules, none passes on EARLIER

### F024 25/90 (IRX_Z14) CAUSAL, exact engine, in-sample
FIXED  EARLIER +125919 / WW -11009 / DD -25102 / FS 11.7 per100 / maxloss -3612
       LATER   +55410 / WW -6607 / DD -19881 / FS 16.4 per100 / maxloss -3632
       ALL     +181329 / WW -11009 / DD -25102 / FS 13.1 per100 / maxloss -3632
LOWERS WORST WEEK ON BOTH HALVES AND KEEPS >=97% NET ON BOTH: none
  be: 4 rules, none passes on EARLIER
  chand: 9 rules, none passes on EARLIER
  hold: 5 rules, none passes on EARLIER
  tstep: 9 rules, 1 E-qualified, 1 also LATER-pass; PICK p15f10 E +118856 / WW -10482 / DD -21303 / FS 16.6 per100 / maxloss -3602 | L +55150 / WW -6607 / DD -16296 / FS 17.8 per100 / maxloss -3617 -> PASS BEATS(L ratio 3.4 vs 2.8)
  xs: 3 rules, none passes on EARLIER

### AS06 4/150 (xs) (IRX_Z11) CAUSAL, exact engine, in-sample
FIXED  EARLIER +26133 / WW -5860 / DD -6639 / FS 0.2 per100 / maxloss -6022
       LATER   +3608 / WW -10749 / DD -16275 / FS 1.5 per100 / maxloss -6022
       ALL     +29741 / WW -10749 / DD -16275 / FS 0.7 per100 / maxloss -6022
LOWERS WORST WEEK ON BOTH HALVES AND KEEPS >=97% NET ON BOTH: none
  atr: 22 rules, none passes on EARLIER
  be: 4 rules, none passes on EARLIER
  chand: 9 rules, none passes on EARLIER
  hold: 5 rules, none passes on EARLIER
  tstep: 9 rules, none passes on EARLIER
  xs: 3 rules, 1 E-qualified, 1 also LATER-pass; PICK xs20v2 E +24119 / WW -1930 / DD -2292 / FS 0.0 per100 / maxloss -2152 | L +4571 / WW -6122 / DD -9932 / FS 0.3 per100 / maxloss -5942 -> PASS BEATS(L ratio 0.5 vs 0.2)
```
## L2-structure stops: what stored depth is missing (do NOT buy; sizes are rough)
- Per-second table tables/NQ/1s (and 100ms): sizes of the 10 best levels each side (bsz1-10 / asz1-10), counts, imbalance, top-of-book prices only; NO price per level; 2023-02..2026-10 (+ Nov ext). So a wall cannot be located in price.
- Raw mbp-10 (price AND size of 10 levels): only 30 weekly slices (2023-03-06..2026-09-15, not every day) + NQ_mbp10_extra (4-hour slices 2026-11-12..27). Ten price levels in a normal NQ book cover about 2.5 pt, so a persisted wall 10-150 pt away (order 1703Z X = 10..150) is outside mbp-10 whatever the dates: mbp-10 can only test walls within about 2-3 pt of the market (microstructure stops, not 20-150 pt stop placement).
- Raw MBO (every order, from which the FULL book to any depth can be rebuilt): only 78 daily files, 2026-08-02..2026-10-30 (247 GB) + Nov 1-4: about 3 months, i.e. about 100-200 trades per book: too short to pick earlier / read later.
- To make walls 10-150 pt away testable: Databento GLBX.MDP3 schema **mbo** for NQ (all months 2023-04..2026-07, about 39 months not held), reduced to the entry windows of the books (Asia 18:00-02:00 ET, NY AM 09:30-12:00 ET, NY PM 12:00-16:00 ET; about 8-10 hours of the 23) the volume scales from the held 247 GB per 3 months to roughly 1.2-1.5 TB compressed for the 39 missing months (about 3 TB for full days); cheaper partial option: mbo only for the minutes around each book's signals (a 10-15 minute window around each signal time of the books, the signal times are already stored) which would be far smaller (tens of GB, not measured); a fixed snapshot schema with more levels does not exist (Databento sells mbp-1, mbp-10 and mbo; no mbp-50). Price not quoted here; no purchase made.
