# IRS_VAR_STOPS (agent IRS_, orders 1706Z / 1712Z / 1703Z): variable stops on the 10-25 pt inverted-R books, EXACT ENGINE (research only)
**Label: EXACT-ENGINE, 2 lots, each book ALONE, engine fee basis. EARLIER 2023-04..2025-09 = PICK, LATER 2025-10..2026-10 = READ (forward in time, not out-of-sample proof; all picks in-sample on one 42-month history). Fixed base = the book's own set as found (stop 150 on all eleven). Pass test: LATER income >= 90% of fixed AND (full stops per 100 lower OR worst week better OR largest loss smaller). Pick = best EARLIER income / weekly max DD among rules that pass the test on EARLIER. BEATS-FIXED = picked rule passes on LATER AND its LATER income/DD ratio is above the fixed stop's. Full stop = exit named Stop at a loss (tightened-stop exits have their own names). Weekly DD / WW (worst week) in dollars from daily sums by Sunday week.**
**Books:** IRL_N9_12_150, IRX_AS07, IRL_A2_10_150, IRX_NP02, IRX_LO02, IRL_N6_10_150, IRL_A6_12_150 (run-merged confirmed pool) + IRN_AS008, IRN_AS038, IRN_NP017, IRN_NP025 (NOT confirmed buildable). **Definitions (code/irs/IRS_var.py):** ATR = Wilder ATR(14) of NQ 1-minute (m1) / 5-minute (m5) bars completed before the signal second, or (ss) mean 1-minute true range since the session open (needs 10 bars). Initial stop = k x ATR (k 2-5 step .5), floor 15 pt, cap 600 pt, fixed for the trade (per-event stop_pts in the events file, the mechanism of the earlier IRX_N9ATR6 exact row). Structure stop = distance from the signal-second price to the last CONFIRMED swing low (long) / high (short) with N = 3 / 5 / 8 bars each side on 1- or 5-minute bars (must be at least 15 pt away, else the previous swing), or to the session extreme so far, prior trading-day extreme (18:00 ET day), Asia (18:00-02:00 ET) extreme, overnight (18:00-09:30 ET) extreme, plus 0.25 / 0.5 x ATR buffer; when no valid level exists the book's fixed 150 is used (fallback share in outputs ev/*.stat.json). Moving: chandelier k x ATR of the book's own bars (key chand, only in profit, ratchet), swing / PSAR trail of the book's own bars, tstep, xs (existing ir_mgr keys, definitions in IR_MANAGEMENT_KEYS.md).
**NOT EXPRESSIBLE / NOT DONE:** L2 stop behind a persisted wall 10-150 pt away (1703Z item 1-3, 6): the stored 1-second table has sizes of 10 levels but no level prices and 10 levels cover about 2.5 pt, so a wall 10-150 pt away is not visible: needs the full book (raw mbp-10 per entry), not simulated. L2 imbalance / sweep exits near the trade exist as ir_mgr keys (imb, sup2, swp, abs2) from the earlier inverted-R work and are NOT part of this sweep. Vol-regime stop, VWAP band, profile node, volatility expansion, delta, partial: after the 21:00Z delivery.
## STATUS (17:49Z): initial-stop families (k x ATR) and chandelier finished on the seven confirmed books; structure / tstep / xs / chand-swing-psar rows queued (class -3), the four pool books follow
```

### IRL_A2_10_150  FIXED BASE: 419 tr +31976 DD -11656 WW -6999 FS/100 1.0 maxloss -5957 avgloss -1346 posweeks 73% | LATER 166 tr +12273 DD -10371 WW -6999 FS/100 1.2 maxloss -5937 avgloss -1937 posweeks 76% | yearly {2023: 8264, 2024: 4953, 2025: 8969, 2026: 9790}
atr: 21 done, E-qualified 0, of those LATER-pass 0
  none qualifies on EARLIER; highest income am5_5: 425 tr +26472 DD -13608 WW -8734 FS/100 6.4 maxloss -9927 avgloss -1354 posweeks 72%
chand: 9 done, E-qualified 1, of those LATER-pass 0
  PICK(E) ch5  E: 271 tr +25215 DD -4361 WW -4352 FS/100 16.2 maxloss -5937 avgloss -812 posweeks 68%
      L: 174 tr +10664 DD -11969 WW -6297 FS/100 8.6 maxloss -5027 avgloss -1544 posweeks 75% FAIL  yearly {2023: 5700, 2024: 6364, 2025: 15232, 2026: 8583}

### IRL_A6_12_150  FIXED BASE: 785 tr +75027 DD -16605 WW -8199 FS/100 1.9 maxloss -6072 avgloss -1771 posweeks 67% | LATER 327 tr +30448 DD -16605 WW -8199 FS/100 3.7 maxloss -6072 avgloss -3296 posweeks 66% | yearly {2023: 11668, 2024: 8685, 2025: 34896, 2026: 19779}

### IRL_N6_10_150  FIXED BASE: 325 tr +46228 DD -11974 WW -8557 FS/100 0.9 maxloss -5982 avgloss -2441 posweeks 84% | LATER 81 tr +18979 DD -5152 WW -5127 FS/100 1.2 maxloss -5927 avgloss -2895 posweeks 90% | yearly {2023: 7347, 2024: 1728, 2025: 18201, 2026: 18952}
atr: 12 done, E-qualified 5, of those LATER-pass 1
  PICK(E) am1_2  E: 253 tr +27418 DD -3413 WW -2994 FS/100 20.2 maxloss -1887 avgloss -1000 posweeks 66%
      L: 82 tr +4831 DD -4617 WW -3410 FS/100 17.1 maxloss -3802 avgloss -1583 posweeks 71% FAIL  yearly {2023: 1133, 2024: 6246, 2025: 17994, 2026: 6877}

### IRL_N9_12_150  FIXED BASE: 592 tr +96158 DD -9427 WW -5914 FS/100 2.4 maxloss -6012 avgloss -2475 posweeks 78% | LATER 166 tr +26698 DD -9375 WW -5967 FS/100 3.0 maxloss -5992 avgloss -3907 posweeks 80% | yearly {2023: 27311, 2024: 14297, 2025: 22259, 2026: 32291}
atr: 21 done, E-qualified 5, of those LATER-pass 3
  PICK(E) am5_4  E: 427 tr +64777 DD -6332 WW -5247 FS/100 5.4 maxloss -6132 avgloss -1832 posweeks 73%
      L: 167 tr +25996 DD -10767 WW -7899 FS/100 4.2 maxloss -10287 avgloss -4006 posweeks 78% FAIL  yearly {2023: 17731, 2024: 23514, 2025: 14501, 2026: 35026}
chand: 9 done, E-qualified 3, of those LATER-pass 3
  PICK(E) ch4  E: 428 tr +63765 DD -6402 WW -5460 FS/100 6.5 maxloss -6012 avgloss -1819 posweeks 75%
      L: 167 tr +29076 DD -6139 WW -5572 FS/100 4.8 maxloss -5992 avgloss -3424 posweeks 76% PASS BEATS-FIXED(L ratio 4.74 vs 2.85)  yearly {2023: 24969, 2024: 14194, 2025: 23641, 2026: 30036}

### IRN_AS008  FIXED BASE: 403 tr +78174 DD -4104 WW -3612 FS/100 0.5 maxloss -5992 avgloss -1097 posweeks 80% | LATER 190 tr +43037 DD -4104 WW -3612 FS/100 1.1 maxloss -5992 avgloss -2316 posweeks 84% | yearly {2023: 1139, 2024: 15717, 2025: 23405, 2026: 37914}

### IRN_AS038  FIXED BASE: 310 tr +61598 DD -8786 WW -5769 FS/100 0.6 maxloss -5942 avgloss -1023 posweeks 72% | LATER 115 tr +35669 DD -5827 WW -5769 FS/100 1.7 maxloss -5942 avgloss -2369 posweeks 85% | yearly {2023: -5235, 2024: 14702, 2025: 18110, 2026: 34022}

### IRN_NP017  FIXED BASE: 518 tr +69048 DD -21507 WW -5977 FS/100 2.9 maxloss -6007 avgloss -2228 posweeks 74% | LATER 149 tr +28293 DD -11270 WW -5897 FS/100 4.0 maxloss -6007 avgloss -2935 posweeks 75% | yearly {2023: 21874, 2024: 4537, 2025: 9435, 2026: 33202}

### IRN_NP025  FIXED BASE: 497 tr +65917 DD -8487 WW -8487 FS/100 2.0 maxloss -6002 avgloss -2524 posweeks 79% | LATER 112 tr +21001 DD -8065 WW -8065 FS/100 2.7 maxloss -6002 avgloss -2773 posweeks 85% | yearly {2023: 1534, 2024: 32186, 2025: 11424, 2026: 20774}

### IRX_AS07  FIXED BASE: 440 tr +73827 DD -9046 WW -6017 FS/100 1.8 maxloss -6017 avgloss -1741 posweeks 76% | LATER 231 tr +35875 DD -8886 WW -5952 FS/100 3.0 maxloss -5997 avgloss -3044 posweeks 72% | yearly {2023: 4495, 2024: 13857, 2025: 20256, 2026: 35219}
atr: 21 done, E-qualified 4, of those LATER-pass 0
  PICK(E) am5_35  E: 216 tr +43000 DD -5466 WW -2874 FS/100 11.1 maxloss -3112 avgloss -836 posweeks 77%
      L: 240 tr +26664 DD -7998 WW -6027 FS/100 11.7 maxloss -6027 avgloss -2182 posweeks 64% FAIL  yearly {2023: 3813, 2024: 20290, 2025: 19699, 2026: 25862}
chand: 9 done, E-qualified 0, of those LATER-pass 0
  none qualifies on EARLIER; highest income ch5: 453 tr +53411 DD -11600 WW -7790 FS/100 15.9 maxloss -6017 avgloss -1323 posweeks 69%

### IRX_LO02  FIXED BASE: 693 tr +92415 DD -12137 WW -5139 FS/100 1.3 maxloss -6007 avgloss -1568 posweeks 66% | LATER 230 tr +36202 DD -12137 WW -4757 FS/100 3.0 maxloss -6007 avgloss -2831 posweeks 67% | yearly {2023: 4028, 2024: 26573, 2025: 30643, 2026: 31170}
atr: 21 done, E-qualified 0, of those LATER-pass 0
  none qualifies on EARLIER; highest income am5_5: 696 tr +81067 DD -11509 WW -5077 FS/100 11.2 maxloss -6267 avgloss -1411 posweeks 62%
chand: 9 done, E-qualified 0, of those LATER-pass 0
  none qualifies on EARLIER; highest income ch5: 703 tr +70896 DD -15767 WW -7832 FS/100 18.6 maxloss -6007 avgloss -1253 posweeks 60%

### IRX_NP02  FIXED BASE: 190 tr +50967 DD -8872 WW -6002 FS/100 2.1 maxloss -6037 avgloss -1841 posweeks 77% | LATER 74 tr +18420 DD -5907 WW -4875 FS/100 2.7 maxloss -5972 avgloss -1904 posweeks 73% | yearly {2023: -422, 2024: 8621, 2025: 33187, 2026: 9581}
atr: 21 done, E-qualified 4, of those LATER-pass 0
  PICK(E) am5_4  E: 117 tr +37939 DD -6030 WW -4369 FS/100 7.7 maxloss -4622 avgloss -1616 posweeks 79%
      L: 74 tr +20685 DD -6837 WW -5805 FS/100 5.4 maxloss -6807 avgloss -1778 posweeks 73% FAIL  yearly {2023: 2896, 2024: 10696, 2025: 27637, 2026: 17396}
chand: 9 done, E-qualified 0, of those LATER-pass 0
  none qualifies on EARLIER; highest income ch45: 196 tr +36597 DD -9389 WW -6002 FS/100 14.3 maxloss -6002 avgloss -1749 posweeks 72%
```
