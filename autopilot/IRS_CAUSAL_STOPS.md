# IRS_CAUSAL_STOPS (agent IRS_, relay order 2018Z): stop management and variable stops re-run on the CAUSAL basis (research only)
**Label: CAUSAL (event timestamps +1 s: the Z sets of IR_CAUSAL_RERUN.md / IRX_ENGINE_VS_TAPE.md; my stop-rule sets are built on the same +1 s event files), EXACT ENGINE, 2 lots, each book alone, engine fee, IN-SAMPLE (one 42-month history). EARLIER 2023-04..2025-09 = pick, LATER 2025-10..2026-10 = read. All earlier IRS pages (IRS_STOP_MGMT, IRS_VAR_STOPS, IRS_SHIPPED_VARSTOPS) are pre-fix and superseded by this page.** Fixed base = the causal set of the same bracket: NY09 4/150 IRX_Z10, NY09 6/150 IRZ_N9_6_150, NY06-D 4/150 IRZ_N6_4_150, AS02 6/150 IRX_Z06, NP01 6/150 IRZ_NP_6_150, NP01 4/150 IRX_Z12, F006 25/120 IRX_Z05, F005 12/150 IRX_Z04, AS07 15/150 IRX_Z19, F001 25/90 IRX_Z13, F024 25/90 IRX_Z14, AS06 4/150 IRX_Z11 (screens exit).
Pass test: LATER net >= 90% of fixed AND (LATER full stops lower OR worst week better OR largest loss smaller); eligible only if it passes the same test on EARLIER; PICK = best EARLIER net / weekly DD. "LOWERS WORST WEEK ON BOTH HALVES AND KEEPS >=97% NET" is the drawdown-first screen (worst week better than fixed on EARLIER and on LATER, net >= 97% of fixed on both). WW = worst week, DD = weekly max drawdown (Sunday weeks of daily sums), FS = exits at the resting stop at a loss per 100 trades.
Families: initial stop k x ATR(14) (k 2-5; NQ 1-min, 3-min, 5-min bars, 1-min ATR(60), session-so-far 1-min mean true range; 300-400% = k 3-4; the book's own bar row ATR is NOT available for these sets (no stored row file) and was not tested); structure stops (last confirmed swing N = 3/5/8 on 1-/5-min bars, session / prior-day / Asia / overnight extreme, buffer 0.25/0.5 ATR; volume-profile node NOT built); chandelier k 2-5 / swing / PSAR trail (3-min ATR(14) of the book-independent 3-min bar file, trail only in profit, ratchet, 5 s check on the 1 s clock); time stops (hard exit at 10/20/30/45/60 min; cut at T if down X pt); break-even (stop to entry once up 25/50/75% of the target) and step-down (stop to -0.5 R / -0.25 R / entry at 25/50/75% of the target); tstep (every 5/10/15 min by 10/25/33% of the stop); xs screens exit (ES/RTY/YM 2 of 3 against by 1.5/2.0/2.5 sigma, from 2023-09). Definitions as in IRS_SHIPPED_VARSTOPS.md and IR_MANAGEMENT_KEYS.md.
## STATUS (00:38Z): ALL families finished on the 12 causal books; item 6 (tstep 15 min / 10% and 3-min ATR x 4 / 4.5 / 5) finished on 15 further accepted books (Y03 Y12 Y13 Y20 Y21 Y23 Z02 Z03 Z07 Z08 Z09 Z15 Z19 Z21 Z22)
```

### NY09 4/150 (IRX_Z10) CAUSAL, exact engine, in-sample
FIXED  EARLIER +15086 / WW -6452 / DD -9152 / FS 1.1 per100 / maxloss -5997
       LATER   +19867 / WW -5765 / DD -5765 / FS 0.6 per100 / maxloss -5922
       ALL     +34953 / WW -6452 / DD -9152 / FS 0.9 per100 / maxloss -5997
LOWERS WORST WEEK ON BOTH HALVES AND KEEPS >=97% NET ON BOTH: swm5_3_05(struct), swm5_5_05(struct), am3_45(atr), swm5_8_05(struct), am5_4(atr), am1_5(atr), am3_5(atr), p15f10(tstep)
   swm5_3_05: E +26076 / WW -4659 / DD -6461 / FS 1.9 per100 / maxloss -4517 | L +22862 / WW -2769 / DD -2769 / FS 0.6 per100 / maxloss -3242
   swm5_5_05: E +24061 / WW -4597 / DD -6461 / FS 2.1 per100 / maxloss -5857 | L +22427 / WW -3204 / DD -3204 / FS 0.6 per100 / maxloss -3677
  atr: 35 rules, 9 E-qualified, 7 also LATER-pass; PICK am3_45 E +20211 / WW -5167 / DD -6792 / FS 2.1 per100 / maxloss -5602 | L +22362 / WW -3269 / DD -3269 / FS 0.6 per100 / maxloss -3742 -> PASS BEATS(L ratio 6.8 vs 3.4)
  be: 4 rules, none passes on EARLIER
  chand: 9 rules, none passes on EARLIER
  cut: 16 rules, 2 E-qualified, 2 also LATER-pass; PICK u15x75 E +15346 / WW -6452 / DD -8073 / FS 0.6 per100 / maxloss -5972 | L +22427 / WW -3204 / DD -3204 / FS 0.0 per100 / maxloss -3677 -> PASS BEATS(L ratio 7.0 vs 3.4)
  hold: 5 rules, none passes on EARLIER
  struct: 40 rules, 23 E-qualified, 9 also LATER-pass; PICK swm5_3_05 E +26076 / WW -4659 / DD -6461 / FS 1.9 per100 / maxloss -4517 | L +22862 / WW -2769 / DD -2769 / FS 0.6 per100 / maxloss -3242 -> PASS BEATS(L ratio 8.3 vs 3.4)
  tstep: 9 rules, 3 E-qualified, 3 also LATER-pass; PICK p15f10 E +17626 / WW -5785 / DD -8632 / FS 1.1 per100 / maxloss -5972 | L +20760 / WW -4872 / DD -4872 / FS 0.0 per100 / maxloss -5187 -> PASS BEATS(L ratio 4.3 vs 3.4)
  xs: 3 rules, 1 E-qualified, 0 also LATER-pass; PICK xs25v2 E +18764 / WW -5785 / DD -9107 / FS 0.8 per100 / maxloss -5997 | L +10792 / WW -5765 / DD -5765 / FS 0.6 per100 / maxloss -5922 -> FAIL

### NY09 6/150 (IRZ_N9_6_150) CAUSAL, exact engine, in-sample
FIXED  EARLIER +36617 / WW -6272 / DD -9844 / FS 1.1 per100 / maxloss -5997
       LATER   +25589 / WW -5685 / DD -9306 / FS 1.1 per100 / maxloss -6002
       ALL     +62206 / WW -6272 / DD -9844 / FS 1.1 per100 / maxloss -6002
LOWERS WORST WEEK ON BOTH HALVES AND KEEPS >=97% NET ON BOTH: swm5_5_05(struct), swm5_3_05(struct), swm5_8_05(struct), sextm1_05(struct)
   swm5_5_05: E +45487 / WW -4277 / DD -7296 / FS 2.4 per100 / maxloss -5857 | L +28980 / WW -2964 / DD -4625 / FS 1.1 per100 / maxloss -4042
   swm5_3_05: E +47502 / WW -4499 / DD -5956 / FS 2.2 per100 / maxloss -4517 | L +25390 / WW -4829 / DD -4829 / FS 1.7 per100 / maxloss -4042
  atr: 35 rules, 4 E-qualified, 0 also LATER-pass; PICK am3_45 E +35462 / WW -5867 / DD -7224 / FS 2.8 per100 / maxloss -5602 | L +19025 / WW -7987 / DD -10070 / FS 2.3 per100 / maxloss -9422 -> FAIL
  be: 4 rules, none passes on EARLIER
  chand: 9 rules, none passes on EARLIER
  cut: 16 rules, 4 E-qualified, 2 also LATER-pass; PICK u15x75 E +33482 / WW -6272 / DD -8254 / FS 0.7 per100 / maxloss -5972 | L +28310 / WW -4567 / DD -6585 / FS 0.6 per100 / maxloss -6002 -> PASS BEATS(L ratio 4.3 vs 2.7)
  hold: 5 rules, none passes on EARLIER
  struct: 40 rules, 24 E-qualified, 12 also LATER-pass; PICK onightm5_05 E +46502 / WW -5052 / DD -5803 / FS 1.5 per100 / maxloss -5997 | L +25219 / WW -6265 / DD -7926 / FS 1.1 per100 / maxloss -6502 -> FAIL
  tstep: 9 rules, 3 E-qualified, 0 also LATER-pass; PICK p15f25 E +35677 / WW -5705 / DD -7979 / FS 1.7 per100 / maxloss -5972 | L +21630 / WW -3769 / DD -5760 / FS 2.3 per100 / maxloss -4482 -> FAIL
  xs: 3 rules, none passes on EARLIER

### NY06-D 4/150 (IRZ_N6_4_150) CAUSAL, exact engine, in-sample
FIXED  EARLIER +27764 / WW -3427 / DD -3766 / FS 0.0 per100 / maxloss -3742
       LATER   +10776 / WW -1952 / DD -1952 / FS 0.0 per100 / maxloss -1952
       ALL     +38541 / WW -3427 / DD -3766 / FS 0.0 per100 / maxloss -3742
LOWERS WORST WEEK ON BOTH HALVES AND KEEPS >=97% NET ON BOTH: none
  atr: 35 rules, none passes on EARLIER
  be: 4 rules, none passes on EARLIER
  chand: 9 rules, none passes on EARLIER
  cut: 16 rules, 5 E-qualified, 3 also LATER-pass; PICK u30x25 E +27229 / WW -2462 / DD -2526 / FS 0.0 per100 / maxloss -2777 | L +10019 / WW -1472 / DD -1472 / FS 0.0 per100 / maxloss -1472 -> PASS BEATS(L ratio 6.8 vs 5.5)
  hold: 5 rules, 2 E-qualified, 2 also LATER-pass; PICK h60 E +26284 / WW -2857 / DD -4011 / FS 0.0 per100 / maxloss -3167 | L +10821 / WW -1907 / DD -1907 / FS 0.0 per100 / maxloss -1907 -> PASS BEATS(L ratio 5.7 vs 5.5)
  struct: 40 rules, 1 E-qualified, 0 also LATER-pass; PICK onightm5_025 E +25279 / WW -2612 / DD -3766 / FS 1.1 per100 / maxloss -2922 | L +10776 / WW -1952 / DD -1952 / FS 0.0 per100 / maxloss -1952 -> FAIL
  tstep: 9 rules, 4 E-qualified, 0 also LATER-pass; PICK p15f10 E +27444 / WW -2827 / DD -3246 / FS 0.4 per100 / maxloss -3142 | L +10776 / WW -1952 / DD -1952 / FS 0.0 per100 / maxloss -1952 -> FAIL
  xs: 3 rules, none passes on EARLIER

### AS02 6/150 (IRX_Z06) CAUSAL, exact engine, in-sample
FIXED  EARLIER +22996 / WW -2342 / DD -5542 / FS 0.0 per100 / maxloss -2377
       LATER   +15749 / WW -5254 / DD -5254 / FS 0.6 per100 / maxloss -5967
       ALL     +38745 / WW -5254 / DD -5542 / FS 0.2 per100 / maxloss -5967
LOWERS WORST WEEK ON BOTH HALVES AND KEEPS >=97% NET ON BOTH: none
  atr: 35 rules, none passes on EARLIER
  be: 4 rules, none passes on EARLIER
  chand: 9 rules, none passes on EARLIER
  cut: 16 rules, none passes on EARLIER
  hold: 5 rules, none passes on EARLIER
  struct: 40 rules, 3 E-qualified, 0 also LATER-pass; PICK swm5_3_025 E +21975 / WW -1664 / DD -2419 / FS 8.1 per100 / maxloss -2377 | L +5650 / WW -4544 / DD -4794 / FS 7.2 per100 / maxloss -5247 -> FAIL
  tstep: 9 rules, none passes on EARLIER
  xs: 3 rules, none passes on EARLIER

### NP01 6/150 (IRZ_NP_6_150) CAUSAL, exact engine, in-sample
FIXED  EARLIER +22962 / WW -2827 / DD -2827 / FS 0.0 per100 / maxloss -2827
       LATER   +8614 / WW -1872 / DD -1872 / FS 0.0 per100 / maxloss -2342
       ALL     +31576 / WW -2827 / DD -2827 / FS 0.0 per100 / maxloss -2827
LOWERS WORST WEEK ON BOTH HALVES AND KEEPS >=97% NET ON BOTH: none
  atr: 35 rules, none passes on EARLIER
  be: 4 rules, none passes on EARLIER
  chand: 9 rules, none passes on EARLIER
  cut: 16 rules, 1 E-qualified, 0 also LATER-pass; PICK u60x25 E +22497 / WW -1647 / DD -1647 / FS 0.0 per100 / maxloss -1647 | L +8614 / WW -1872 / DD -1872 / FS 0.0 per100 / maxloss -2342 -> FAIL
  hold: 5 rules, none passes on EARLIER
  struct: 40 rules, none passes on EARLIER
  tstep: 9 rules, none passes on EARLIER
  xs: 3 rules, none passes on EARLIER

### NP01 4/150 (IRX_Z12) CAUSAL, exact engine, in-sample
FIXED  EARLIER +15285 / WW -2827 / DD -2827 / FS 0.0 per100 / maxloss -2827
       LATER   +7675 / WW 0 / DD 0 / FS 0.0 per100 / maxloss -222
       ALL     +22959 / WW -2827 / DD -2827 / FS 0.0 per100 / maxloss -2827
LOWERS WORST WEEK ON BOTH HALVES AND KEEPS >=97% NET ON BOTH: none
  atr: 35 rules, none passes on EARLIER
  be: 4 rules, none passes on EARLIER
  chand: 9 rules, 1 E-qualified, 0 also LATER-pass; PICK ch4 E +15555 / WW -2557 / DD -2557 / FS 0.8 per100 / maxloss -2872 | L +7675 / WW 0 / DD 0 / FS 0.0 per100 / maxloss -222 -> FAIL
  cut: 16 rules, 2 E-qualified, 0 also LATER-pass; PICK u60x25 E +17205 / WW -907 / DD -907 / FS 0.0 per100 / maxloss -1222 | L +7675 / WW 0 / DD 0 / FS 0.0 per100 / maxloss -222 -> FAIL
  hold: 5 rules, 1 E-qualified, 0 also LATER-pass; PICK h60 E +14320 / WW -997 / DD -997 / FS 0.0 per100 / maxloss -1222 | L +7675 / WW 0 / DD 0 / FS 0.0 per100 / maxloss -222 -> FAIL
  struct: 40 rules, none passes on EARLIER
  tstep: 9 rules, 2 E-qualified, 0 also LATER-pass; PICK p15f10 E +17250 / WW -907 / DD -907 / FS 0.8 per100 / maxloss -1177 | L +7675 / WW 0 / DD 0 / FS 0.0 per100 / maxloss -222 -> FAIL
  xs: 3 rules, none passes on EARLIER

### F006 25/120 (IRX_Z05) CAUSAL, exact engine, in-sample
FIXED  EARLIER +59271 / WW -7219 / DD -7219 / FS 1.7 per100 / maxloss -4807
       LATER   +28110 / WW -10327 / DD -13482 / FS 9.1 per100 / maxloss -4822
       ALL     +87382 / WW -10327 / DD -13482 / FS 4.7 per100 / maxloss -4822
LOWERS WORST WEEK ON BOTH HALVES AND KEEPS >=97% NET ON BOTH: am5_4(atr)
   am5_4: E +59300 / WW -5919 / DD -7716 / FS 17.0 per100 / maxloss -6037 | L +50158 / WW -9907 / DD -9907 / FS 13.1 per100 / maxloss -5732
  atr: 35 rules, 7 E-qualified, 4 also LATER-pass; PICK am5_45 E +64913 / WW -6399 / DD -6737 / FS 13.8 per100 / maxloss -6637 | L +59302 / WW -11582 / DD -11648 / FS 10.2 per100 / maxloss -6362 -> FAIL
  be: 4 rules, none passes on EARLIER
  chand: 9 rules, none passes on EARLIER
  cut: 16 rules, 5 E-qualified, 4 also LATER-pass; PICK u15x50 E +61509 / WW -7219 / DD -7219 / FS 0.7 per100 / maxloss -4807 | L +29830 / WW -10327 / DD -13360 / FS 7.0 per100 / maxloss -4822 -> PASS BEATS(L ratio 2.2 vs 2.1)
  hold: 5 rules, none passes on EARLIER
  struct: 40 rules, 2 E-qualified, 0 also LATER-pass; PICK swm5_5_025 E +53740 / WW -7089 / DD -7297 / FS 12.1 per100 / maxloss -5977 | L +34824 / WW -13847 / DD -13847 / FS 16.2 per100 / maxloss -9557 -> FAIL
  tstep: 9 rules, none passes on EARLIER
  xs: 3 rules, 2 E-qualified, 0 also LATER-pass; PICK xs25v2 E +56737 / WW -7219 / DD -7219 / FS 0.8 per100 / maxloss -4807 | L +22116 / WW -10327 / DD -15995 / FS 6.9 per100 / maxloss -4822 -> FAIL

### F005 12/150 (IRX_Z04) CAUSAL, exact engine, in-sample
FIXED  EARLIER +56616 / WW -6539 / DD -8085 / FS 0.0 per100 / maxloss -3182
       LATER   +24683 / WW -10099 / DD -23182 / FS 3.7 per100 / maxloss -5997
       ALL     +81299 / WW -10099 / DD -23182 / FS 1.6 per100 / maxloss -5997
LOWERS WORST WEEK ON BOTH HALVES AND KEEPS >=97% NET ON BOTH: none
  atr: 35 rules, none passes on EARLIER
  be: 4 rules, none passes on EARLIER
  chand: 9 rules, none passes on EARLIER
  cut: 16 rules, 2 E-qualified, 2 also LATER-pass; PICK u30x50 E +54116 / WW -6539 / DD -8085 / FS 0.0 per100 / maxloss -3092 | L +31049 / WW -9309 / DD -16234 / FS 0.9 per100 / maxloss -5992 -> PASS BEATS(L ratio 1.9 vs 1.1)
  hold: 5 rules, none passes on EARLIER
  struct: 40 rules, none passes on EARLIER
  tstep: 9 rules, none passes on EARLIER
  xs: 3 rules, none passes on EARLIER

### AS07 15/150 (IRX_Z19) CAUSAL, exact engine, in-sample
FIXED  EARLIER +19719 / WW -6467 / DD -7835 / FS 1.0 per100 / maxloss -6007
       LATER   +31107 / WW -5310 / DD -7199 / FS 2.6 per100 / maxloss -5997
       ALL     +50826 / WW -6467 / DD -9256 / FS 1.8 per100 / maxloss -6007
LOWERS WORST WEEK ON BOTH HALVES AND KEEPS >=97% NET ON BOTH: swm1_8_05(struct), swm1_8_025(struct), sextm5_05(struct), asiam5_05(struct), onightm5_05(struct), onightm5_05c200(struct), asiam5_05c200(struct), sextm5_05c200(struct)
   swm1_8_05: E +23220 / WW -6232 / DD -7458 / FS 15.3 per100 / maxloss -5457 | L +36372 / WW -3462 / DD -5488 / FS 16.3 per100 / maxloss -4607
   swm1_8_025: E +21690 / WW -5697 / DD -6773 / FS 16.2 per100 / maxloss -5362 | L +33547 / WW -3392 / DD -4993 / FS 17.6 per100 / maxloss -4462
  atr: 35 rules, 5 E-qualified, 0 also LATER-pass; PICK am1_4 E +19799 / WW -2919 / DD -5039 / FS 28.7 per100 / maxloss -2397 | L -7260 / WW -11780 / DD -15143 / FS 31.0 per100 / maxloss -4432 -> FAIL
  be: 4 rules, none passes on EARLIER
  chand: 9 rules, none passes on EARLIER
  cut: 16 rules, 5 E-qualified, 3 also LATER-pass; PICK u60x25 E +23495 / WW -4032 / DD -5259 / FS 0.0 per100 / maxloss -4137 | L +15603 / WW -6011 / DD -10875 / FS 1.3 per100 / maxloss -5997 -> FAIL
  hold: 5 rules, none passes on EARLIER
  struct: 40 rules, 29 E-qualified, 27 also LATER-pass; PICK swm1_8_025 E +21690 / WW -5697 / DD -6773 / FS 16.2 per100 / maxloss -5362 | L +33547 / WW -3392 / DD -4993 / FS 17.6 per100 / maxloss -4462 -> PASS BEATS(L ratio 6.7 vs 4.3)
  tstep: 9 rules, none passes on EARLIER
  xs: 3 rules, 3 E-qualified, 0 also LATER-pass; PICK xs15v2 E +27524 / WW -4629 / DD -5854 / FS 0.0 per100 / maxloss -2697 | L -17401 / WW -17823 / DD -22909 / FS 0.0 per100 / maxloss -5177 -> FAIL

### F001 25/90 (IRX_Z13) CAUSAL, exact engine, in-sample
FIXED  EARLIER +274706 / WW -10246 / DD -18826 / FS 12.0 per100 / maxloss -3607
       LATER   +48489 / WW -13966 / DD -23232 / FS 17.0 per100 / maxloss -3667
       ALL     +323195 / WW -13966 / DD -23232 / FS 13.8 per100 / maxloss -3667
LOWERS WORST WEEK ON BOTH HALVES AND KEEPS >=97% NET ON BOTH: u30x50(cut)
   u30x50: E +291371 / WW -9434 / DD -15438 / FS 9.7 per100 / maxloss -3607 | L +66806 / WW -11753 / DD -20085 / FS 15.3 per100 / maxloss -3632
  atr: 35 rules, 3 E-qualified, 0 also LATER-pass; PICK am5_5 E +291584 / WW -15558 / DD -34111 / FS 9.6 per100 / maxloss -19222 | L -51602 / WW -27341 / DD -109143 / FS 8.6 per100 / maxloss -14387 -> FAIL
  be: 4 rules, 1 E-qualified, 0 also LATER-pass; PICK bs75 E +260163 / WW -12759 / DD -32363 / FS 10.8 per100 / maxloss -3607 | L +25801 / WW -14691 / DD -26077 / FS 16.7 per100 / maxloss -3632 -> FAIL
  chand: 9 rules, none passes on EARLIER
  cut: 16 rules, 10 E-qualified, 6 also LATER-pass; PICK u30x50 E +291371 / WW -9434 / DD -15438 / FS 9.7 per100 / maxloss -3607 | L +66806 / WW -11753 / DD -20085 / FS 15.3 per100 / maxloss -3632 -> PASS BEATS(L ratio 3.3 vs 2.1)
  hold: 5 rules, 2 E-qualified, 0 also LATER-pass; PICK h45 E +276936 / WW -10670 / DD -16546 / FS 8.4 per100 / maxloss -3607 | L +38662 / WW -12151 / DD -33215 / FS 16.2 per100 / maxloss -3667 -> FAIL
  struct: 40 rules, 18 E-qualified, 0 also LATER-pass; PICK asiam5_025 E +320923 / WW -11695 / DD -14295 / FS 11.8 per100 / maxloss -10382 | L +20399 / WW -24100 / DD -47183 / FS 10.4 per100 / maxloss -22617 -> FAIL
  tstep: 9 rules, none passes on EARLIER
  xs: 3 rules, none passes on EARLIER

### F024 25/90 (IRX_Z14) CAUSAL, exact engine, in-sample
FIXED  EARLIER +125919 / WW -11009 / DD -25102 / FS 11.7 per100 / maxloss -3612
       LATER   +55410 / WW -6607 / DD -19881 / FS 16.4 per100 / maxloss -3632
       ALL     +181329 / WW -11009 / DD -25102 / FS 13.1 per100 / maxloss -3632
LOWERS WORST WEEK ON BOTH HALVES AND KEEPS >=97% NET ON BOTH: none
  atr: 35 rules, 1 E-qualified, 1 also LATER-pass; PICK am3_5 E +121540 / WW -12843 / DD -24377 / FS 11.2 per100 / maxloss -23822 | L +56439 / WW -23277 / DD -27359 / FS 10.1 per100 / maxloss -10397 -> PASS
  be: 4 rules, none passes on EARLIER
  chand: 9 rules, none passes on EARLIER
  cut: 16 rules, 8 E-qualified, 4 also LATER-pass; PICK u60x50 E +125370 / WW -11009 / DD -23085 / FS 10.9 per100 / maxloss -3612 | L +55410 / WW -6607 / DD -19881 / FS 16.4 per100 / maxloss -3632 -> FAIL
  hold: 5 rules, none passes on EARLIER
  struct: 40 rules, 12 E-qualified, 12 also LATER-pass; PICK onightm1_05c150 E +116909 / WW -14469 / DD -25181 / FS 9.3 per100 / maxloss -6002 | L +80627 / WW -13942 / DD -14966 / FS 9.5 per100 / maxloss -6007 -> PASS BEATS(L ratio 5.4 vs 2.8)
  tstep: 9 rules, 1 E-qualified, 1 also LATER-pass; PICK p15f10 E +118856 / WW -10482 / DD -21303 / FS 16.6 per100 / maxloss -3602 | L +55150 / WW -6607 / DD -16296 / FS 17.8 per100 / maxloss -3617 -> PASS BEATS(L ratio 3.4 vs 2.8)
  xs: 3 rules, none passes on EARLIER

### AS06 4/150 (xs) (IRX_Z11) CAUSAL, exact engine, in-sample
FIXED  EARLIER +26133 / WW -5860 / DD -6639 / FS 0.2 per100 / maxloss -6022
       LATER   +3608 / WW -10749 / DD -16275 / FS 1.5 per100 / maxloss -6022
       ALL     +29741 / WW -10749 / DD -16275 / FS 0.7 per100 / maxloss -6022
LOWERS WORST WEEK ON BOTH HALVES AND KEEPS >=97% NET ON BOTH: u30x50(cut), sextm5_05(struct), asiam5_05(struct), onightm5_05(struct), onightm5_05c200(struct), asiam5_05c200(struct), sextm5_05c200(struct), sextm5_025(struct)
   u30x50: E +28496 / WW -4807 / DD -6639 / FS 0.0 per100 / maxloss -4807 | L +8026 / WW -7704 / DD -15782 / FS 0.3 per100 / maxloss -6007
   sextm5_05: E +25917 / WW -3425 / DD -5257 / FS 3.2 per100 / maxloss -3582 | L +6981 / WW -5302 / DD -6676 / FS 3.5 per100 / maxloss -5942
  atr: 35 rules, none passes on EARLIER
  be: 4 rules, none passes on EARLIER
  chand: 9 rules, none passes on EARLIER
  cut: 16 rules, 2 E-qualified, 1 also LATER-pass; PICK u30x50 E +28496 / WW -4807 / DD -6639 / FS 0.0 per100 / maxloss -4807 | L +8026 / WW -7704 / DD -15782 / FS 0.3 per100 / maxloss -6007 -> PASS BEATS(L ratio 0.5 vs 0.2)
  hold: 5 rules, none passes on EARLIER
  struct: 40 rules, 26 E-qualified, 15 also LATER-pass; PICK sextm5_025 E +27024 / WW -3345 / DD -5177 / FS 3.4 per100 / maxloss -3502 | L +5294 / WW -5302 / DD -8815 / FS 4.0 per100 / maxloss -5942 -> PASS BEATS(L ratio 0.6 vs 0.2)
  tstep: 9 rules, none passes on EARLIER
  xs: 3 rules, 1 E-qualified, 1 also LATER-pass; PICK xs20v2 E +24119 / WW -1930 / DD -2292 / FS 0.0 per100 / maxloss -2152 | L +4571 / WW -6122 / DD -9932 / FS 0.3 per100 / maxloss -5942 -> PASS BEATS(L ratio 0.5 vs 0.2)

### IRX_Y03 (new accept) (IRX_Y03) CAUSAL, exact engine, in-sample
FIXED  EARLIER +42193 / WW -4430 / DD -6522 / FS 0.3 per100 / maxloss -4822
       LATER   +12796 / WW -5350 / DD -8149 / FS 3.3 per100 / maxloss -4827
       ALL     +54989 / WW -5350 / DD -8149 / FS 1.5 per100 / maxloss -4827
LOWERS WORST WEEK ON BOTH HALVES AND KEEPS >=97% NET ON BOTH: none
  atr: 3 rules, none passes on EARLIER
  tstep: 1 rules, none passes on EARLIER

### IRX_Y12 (new accept) (IRX_Y12) CAUSAL, exact engine, in-sample
FIXED  EARLIER +56199 / WW -6539 / DD -6577 / FS 0.0 per100 / maxloss -3182
       LATER   +9884 / WW -7587 / DD -23815 / FS 5.2 per100 / maxloss -4827
       ALL     +66082 / WW -7587 / DD -23815 / FS 2.2 per100 / maxloss -4827
LOWERS WORST WEEK ON BOTH HALVES AND KEEPS >=97% NET ON BOTH: none
  atr: 3 rules, none passes on EARLIER
  tstep: 1 rules, none passes on EARLIER

### IRX_Y13 (new accept) (IRX_Y13) CAUSAL, exact engine, in-sample
FIXED  EARLIER +33738 / WW -2602 / DD -4826 / FS 0.0 per100 / maxloss -2907
       LATER   +14874 / WW -4480 / DD -8704 / FS 2.9 per100 / maxloss -4827
       ALL     +48612 / WW -4480 / DD -8704 / FS 1.2 per100 / maxloss -4827
LOWERS WORST WEEK ON BOTH HALVES AND KEEPS >=97% NET ON BOTH: none
  atr: 3 rules, none passes on EARLIER
  tstep: 1 rules, none passes on EARLIER

### IRX_Y20 (new accept) (IRX_Y20) CAUSAL, exact engine, in-sample
FIXED  EARLIER +17089 / WW -3419 / DD -7220 / FS 18.9 per100 / maxloss -3227
       LATER   +12704 / WW -3057 / DD -6443 / FS 10.7 per100 / maxloss -6507
       ALL     +29793 / WW -3419 / DD -7220 / FS 15.5 per100 / maxloss -6507
LOWERS WORST WEEK ON BOTH HALVES AND KEEPS >=97% NET ON BOTH: none
  atr: 3 rules, 2 E-qualified, 2 also LATER-pass; PICK am3_45 E +25329 / WW -3130 / DD -7423 / FS 14.9 per100 / maxloss -3637 | L +15619 / WW -3709 / DD -7388 / FS 8.7 per100 / maxloss -7277 -> PASS BEATS(L ratio 2.1 vs 2.0)
  tstep: 1 rules, none passes on EARLIER

### IRX_Y21 (new accept) (IRX_Y21) CAUSAL, exact engine, in-sample
FIXED  EARLIER +25329 / WW -3130 / DD -7423 / FS 14.9 per100 / maxloss -3637
       LATER   +15619 / WW -3709 / DD -7388 / FS 8.7 per100 / maxloss -7277
       ALL     +40948 / WW -3709 / DD -7423 / FS 12.3 per100 / maxloss -7277
LOWERS WORST WEEK ON BOTH HALVES AND KEEPS >=97% NET ON BOTH: none
  atr: 3 rules, 1 E-qualified, 0 also LATER-pass; PICK am3_5 E +24946 / WW -3645 / DD -8558 / FS 13.5 per100 / maxloss -4037 | L +13584 / WW -4554 / DD -9033 / FS 7.4 per100 / maxloss -8122 -> FAIL
  tstep: 1 rules, none passes on EARLIER

### IRX_Y23 (new accept) (IRX_Y23) CAUSAL, exact engine, in-sample
FIXED  EARLIER +4829 / WW -3162 / DD -14208 / FS 18.8 per100 / maxloss -2757
       LATER   +10380 / WW -6114 / DD -12548 / FS 8.2 per100 / maxloss -4982
       ALL     +15209 / WW -6114 / DD -14208 / FS 14.3 per100 / maxloss -4982
LOWERS WORST WEEK ON BOTH HALVES AND KEEPS >=97% NET ON BOTH: none
  atr: 3 rules, 1 E-qualified, 0 also LATER-pass; PICK am3_5 E +8524 / WW -3557 / DD -15195 / FS 14.9 per100 / maxloss -3062 | L +6665 / WW -6939 / DD -15628 / FS 7.9 per100 / maxloss -5727 -> FAIL
  tstep: 1 rules, 1 E-qualified, 1 also LATER-pass; PICK p15f10 E +8879 / WW -3692 / DD -10807 / FS 24.7 per100 / maxloss -2472 | L +11025 / WW -8979 / DD -14348 / FS 9.7 per100 / maxloss -3937 -> PASS

### IRX_Z02 (new accept) (IRX_Z02) CAUSAL, exact engine, in-sample
FIXED  EARLIER +30670 / WW -7997 / DD -13231 / FS 3.1 per100 / maxloss -5997
       LATER   +13848 / WW -7442 / DD -17642 / FS 5.2 per100 / maxloss -5977
       ALL     +44518 / WW -7997 / DD -17642 / FS 3.6 per100 / maxloss -5997
LOWERS WORST WEEK ON BOTH HALVES AND KEEPS >=97% NET ON BOTH: none
  atr: 3 rules, none passes on EARLIER
  tstep: 1 rules, 1 E-qualified, 1 also LATER-pass; PICK p15f10 E +35160 / WW -7467 / DD -13976 / FS 9.5 per100 / maxloss -5942 | L +16063 / WW -8537 / DD -16137 / FS 10.4 per100 / maxloss -5402 -> PASS BEATS(L ratio 1.0 vs 0.8)

### IRX_Z03 (new accept) (IRX_Z03) CAUSAL, exact engine, in-sample
FIXED  EARLIER +24350 / WW -6304 / DD -12856 / FS 3.6 per100 / maxloss -4817
       LATER   +9345 / WW -13216 / DD -40395 / FS 9.4 per100 / maxloss -4832
       ALL     +33695 / WW -13216 / DD -40395 / FS 6.0 per100 / maxloss -4832
LOWERS WORST WEEK ON BOTH HALVES AND KEEPS >=97% NET ON BOTH: none
  atr: 3 rules, none passes on EARLIER
  tstep: 1 rules, 1 E-qualified, 1 also LATER-pass; PICK p15f10 E +22587 / WW -4587 / DD -17679 / FS 18.1 per100 / maxloss -4332 | L +10424 / WW -6634 / DD -26154 / FS 18.9 per100 / maxloss -4637 -> PASS BEATS(L ratio 0.4 vs 0.2)

### IRX_Z07 (new accept) (IRX_Z07) CAUSAL, exact engine, in-sample
FIXED  EARLIER +131835 / WW -8648 / DD -24239 / FS 7.3 per100 / maxloss -3712
       LATER   +92780 / WW -13935 / DD -26285 / FS 15.8 per100 / maxloss -3652
       ALL     +224615 / WW -13935 / DD -26285 / FS 11.4 per100 / maxloss -3712
LOWERS WORST WEEK ON BOTH HALVES AND KEEPS >=97% NET ON BOTH: none
  atr: 3 rules, none passes on EARLIER
  tstep: 1 rules, none passes on EARLIER

### IRX_Z08 (new accept) (IRX_Z08) CAUSAL, exact engine, in-sample
FIXED  EARLIER +143368 / WW -11406 / DD -19365 / FS 1.7 per100 / maxloss -6032
       LATER   +7513 / WW -23360 / DD -44690 / FS 8.8 per100 / maxloss -6047
       ALL     +150880 / WW -23360 / DD -44690 / FS 4.9 per100 / maxloss -6047
LOWERS WORST WEEK ON BOTH HALVES AND KEEPS >=97% NET ON BOTH: none
  atr: 3 rules, none passes on EARLIER
  tstep: 1 rules, none passes on EARLIER

### IRX_Z09 (new accept) (IRX_Z09) CAUSAL, exact engine, in-sample
FIXED  EARLIER +16206 / WW -4802 / DD -10304 / FS 6.2 per100 / maxloss -4802
       LATER   +16711 / WW -4622 / DD -6887 / FS 4.3 per100 / maxloss -4652
       ALL     +32917 / WW -4802 / DD -10304 / FS 5.7 per100 / maxloss -4802
LOWERS WORST WEEK ON BOTH HALVES AND KEEPS >=97% NET ON BOTH: p15f10(tstep)
   p15f10: E +18043 / WW -4302 / DD -11103 / FS 11.5 per100 / maxloss -4302 | L +19796 / WW -2722 / DD -4292 / FS 6.5 per100 / maxloss -4312
  atr: 3 rules, none passes on EARLIER
  tstep: 1 rules, 1 E-qualified, 1 also LATER-pass; PICK p15f10 E +18043 / WW -4302 / DD -11103 / FS 11.5 per100 / maxloss -4302 | L +19796 / WW -2722 / DD -4292 / FS 6.5 per100 / maxloss -4312 -> PASS BEATS(L ratio 4.6 vs 2.4)

### IRX_Z15 (new accept) (IRX_Z15) CAUSAL, exact engine, in-sample
FIXED  EARLIER +86925 / WW -15371 / DD -17504 / FS 1.9 per100 / maxloss -6007
       LATER   +43045 / WW -20495 / DD -30056 / FS 7.6 per100 / maxloss -6052
       ALL     +129970 / WW -20495 / DD -30056 / FS 4.6 per100 / maxloss -6052
LOWERS WORST WEEK ON BOTH HALVES AND KEEPS >=97% NET ON BOTH: none
  atr: 3 rules, none passes on EARLIER
  tstep: 1 rules, none passes on EARLIER

### IRX_Z21 (new accept) (IRX_Z21) CAUSAL, exact engine, in-sample
FIXED  EARLIER +35675 / WW -4034 / DD -11357 / FS 0.9 per100 / maxloss -6022
       LATER   +8107 / WW -11950 / DD -13502 / FS 6.4 per100 / maxloss -6022
       ALL     +43782 / WW -11950 / DD -13502 / FS 3.1 per100 / maxloss -6022
LOWERS WORST WEEK ON BOTH HALVES AND KEEPS >=97% NET ON BOTH: none
  atr: 3 rules, none passes on EARLIER
  tstep: 1 rules, none passes on EARLIER

### IRX_Z22 (new accept) (IRX_Z22) CAUSAL, exact engine, in-sample
FIXED  EARLIER +33228 / WW -5597 / DD -10479 / FS 4.0 per100 / maxloss -4037
       LATER   +4673 / WW -11749 / DD -36459 / FS 12.4 per100 / maxloss -4037
       ALL     +37900 / WW -11749 / DD -36459 / FS 7.5 per100 / maxloss -4037
LOWERS WORST WEEK ON BOTH HALVES AND KEEPS >=97% NET ON BOTH: none
  atr: 3 rules, none passes on EARLIER
  tstep: 1 rules, none passes on EARLIER
```
## L2-structure stops: what stored depth is missing (do NOT buy; sizes are rough)
- Per-second table tables/NQ/1s (and 100ms): sizes of the 10 best levels each side (bsz1-10 / asz1-10), counts, imbalance, top-of-book prices only; NO price per level; 2023-02..2026-10 (+ Nov ext). So a wall cannot be located in price.
- Raw mbp-10 (price AND size of 10 levels): only 30 weekly slices (2023-03-06..2026-09-15, not every day) + NQ_mbp10_extra (4-hour slices 2026-11-12..27). Ten price levels in a normal NQ book cover about 2.5 pt, so a persisted wall 10-150 pt away (order 1703Z X = 10..150) is outside mbp-10 whatever the dates: mbp-10 can only test walls within about 2-3 pt of the market (microstructure stops, not 20-150 pt stop placement).
- Raw MBO (every order, from which the FULL book to any depth can be rebuilt): only 78 daily files, 2026-08-02..2026-10-30 (247 GB) + Nov 1-4: about 3 months, i.e. about 100-200 trades per book: too short to pick earlier / read later.
- To make walls 10-150 pt away testable: Databento GLBX.MDP3 schema **mbo** for NQ (all months 2023-04..2026-07, about 39 months not held), reduced to the entry windows of the books (Asia 18:00-02:00 ET, NY AM 09:30-12:00 ET, NY PM 12:00-16:00 ET; about 8-10 hours of the 23) the volume scales from the held 247 GB per 3 months to roughly 1.2-1.5 TB compressed for the 39 missing months (about 3 TB for full days); cheaper partial option: mbo only for the minutes around each book's signals (a 10-15 minute window around each signal time of the books, the signal times are already stored) which would be far smaller (tens of GB, not measured); a fixed snapshot schema with more levels does not exist (Databento sells mbp-1, mbp-10 and mbo; no mbp-50). Price not quoted here; no purchase made.
