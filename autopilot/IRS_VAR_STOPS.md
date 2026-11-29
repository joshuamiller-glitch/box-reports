# IRS_VAR_STOPS (agent IRS_, orders 1706Z / 1712Z / 1703Z): variable stops on the 10-25 pt inverted-R books, EXACT ENGINE (research only)
**Label: EXACT-ENGINE, 2 lots, each book ALONE, engine fee basis. EARLIER 2023-04..2025-09 = PICK, LATER 2025-10..2026-10 = READ (forward in time, not out-of-sample proof; all picks in-sample on one 42-month history). Fixed base = the book's own set as found (stop 150 on all eleven). Pass test: LATER income >= 90% of fixed AND (full stops per 100 lower OR worst week better OR largest loss smaller). Pick = best EARLIER income / weekly max DD among rules that pass the test on EARLIER. BEATS-FIXED = picked rule passes on LATER AND its LATER income/DD ratio is above the fixed stop's. Full stop = exit named Stop at a loss (tightened-stop exits have their own names). Weekly DD / WW (worst week) in dollars from daily sums by Sunday week.**
**Books:** IRL_N9_12_150, IRX_AS07, IRL_A2_10_150, IRX_NP02, IRX_LO02, IRL_N6_10_150, IRL_A6_12_150 (run-merged confirmed pool) + IRN_AS008, IRN_AS038, IRN_NP017, IRN_NP025 (NOT confirmed buildable). **Definitions (code/irs/IRS_var.py):** ATR = Wilder ATR(14) of NQ 1-minute (m1) / 5-minute (m5) bars completed before the signal second, or (ss) mean 1-minute true range since the session open (needs 10 bars). Initial stop = k x ATR (k 2-5 step .5), floor 15 pt, cap 600 pt, fixed for the trade (per-event stop_pts in the events file, the mechanism of the earlier IRX_N9ATR6 exact row). Structure stop = distance from the signal-second price to the last CONFIRMED swing low (long) / high (short) with N = 3 / 5 / 8 bars each side on 1- or 5-minute bars (must be at least 15 pt away, else the previous swing), or to the session extreme so far, prior trading-day extreme (18:00 ET day), Asia (18:00-02:00 ET) extreme, overnight (18:00-09:30 ET) extreme, plus 0.25 / 0.5 x ATR buffer; when no valid level exists the book's fixed 150 is used (fallback share in outputs ev/*.stat.json). Moving: chandelier k x ATR of the book's own bars (key chand, only in profit, ratchet), swing / PSAR trail of the book's own bars, tstep, xs (existing ir_mgr keys, definitions in IR_MANAGEMENT_KEYS.md).
**NOT EXPRESSIBLE / NOT DONE:** L2 stop behind a persisted wall 10-150 pt away (1703Z item 1-3, 6): the stored 1-second table has sizes of 10 levels but no level prices and 10 levels cover about 2.5 pt, so a wall 10-150 pt away is not visible: needs the full book (raw mbp-10 per entry), not simulated. L2 imbalance / sweep exits near the trade exist as ir_mgr keys (imb, sup2, swp, abs2) from the earlier inverted-R work and are NOT part of this sweep. Vol-regime stop, VWAP band, profile node, volatility expansion, delta, partial: after the 21:00Z delivery.
## STATUS (19:25Z): shipped-bracket books finished (see IRS_SHIPPED_VARSTOPS.md); 11 other books: k x ATR + chandelier finished, structure / tstep / xs still running at low priority
```

### IRL_A2_10_150  FIXED BASE: 419 tr +31976 DD -11656 WW -6999 FS/100 1.0 maxloss -5957 avgloss -1346 posweeks 73% | LATER 166 tr +12273 DD -10371 WW -6999 FS/100 1.2 maxloss -5937 avgloss -1937 posweeks 76% | yearly {2023: 8264, 2024: 4953, 2025: 8969, 2026: 9790}
atr: 21 done, E-qualified 0, of those LATER-pass 0
  none qualifies on EARLIER; highest income am5_5: 425 tr +26472 DD -13608 WW -8734 FS/100 6.4 maxloss -9927 avgloss -1354 posweeks 72%
chand: 9 done, E-qualified 1, of those LATER-pass 0
  PICK(E) ch5  E: 271 tr +25215 DD -4361 WW -4352 FS/100 16.2 maxloss -5937 avgloss -812 posweeks 68%
      L: 174 tr +10664 DD -11969 WW -6297 FS/100 8.6 maxloss -5027 avgloss -1544 posweeks 75% FAIL  yearly {2023: 5700, 2024: 6364, 2025: 15232, 2026: 8583}

### IRL_A6_12_150  FIXED BASE: 785 tr +75027 DD -16605 WW -8199 FS/100 1.9 maxloss -6072 avgloss -1771 posweeks 67% | LATER 327 tr +30448 DD -16605 WW -8199 FS/100 3.7 maxloss -6072 avgloss -3296 posweeks 66% | yearly {2023: 11668, 2024: 8685, 2025: 34896, 2026: 19779}
atr: 21 done, E-qualified 6, of those LATER-pass 1
  PICK(E) am5_25  E: 492 tr +48879 DD -4240 WW -3097 FS/100 23.0 maxloss -4337 avgloss -848 posweeks 67%
      L: 344 tr +19503 DD -6531 WW -5694 FS/100 14.2 maxloss -6197 avgloss -2136 posweeks 58% FAIL  yearly {2023: 6404, 2024: 9694, 2025: 40315, 2026: 11969}
chand: 9 done, E-qualified 0, of those LATER-pass 0
  none qualifies on EARLIER; highest income ch5: 826 tr +69196 DD -9848 WW -8199 FS/100 18.0 maxloss -6072 avgloss -1261 posweeks 66%

### IRL_A6_20_120  FIXED BASE: 770 tr +119213 DD -13508 WW -10169 FS/100 4.7 maxloss -4817 avgloss -1873 posweeks 64% | LATER 321 tr +56572 DD -13508 WW -10169 FS/100 7.5 maxloss -4817 avgloss -2964 posweeks 66% | yearly {2023: 17880, 2024: 21899, 2025: 35053, 2026: 44381}
atr: 21 done, E-qualified 5, of those LATER-pass 1
  PICK(E) am5_35  E: 475 tr +82119 DD -6585 WW -4937 FS/100 20.0 maxloss -6052 avgloss -1092 posweeks 67%
      L: 333 tr +43044 DD -12846 WW -8624 FS/100 13.8 maxloss -8657 avgloss -2676 posweeks 64% FAIL  yearly {2023: 13536, 2024: 31933, 2025: 50185, 2026: 29510}
chand: 9 done, E-qualified 0, of those LATER-pass 0
  none qualifies on EARLIER; highest income ch5: 816 tr +100534 DD -16261 WW -9469 FS/100 27.0 maxloss -4807 avgloss -1227 posweeks 65%
struct: 28 done, E-qualified 13, of those LATER-pass 9
  PICK(E) swm1_8_05  E: 478 tr +76922 DD -6427 WW -4727 FS/100 22.4 maxloss -4257 avgloss -984 posweeks 63%
      L: 337 tr +33840 DD -17928 WW -9994 FS/100 20.2 maxloss -6297 avgloss -1988 posweeks 72% FAIL  yearly {2023: 17146, 2024: 23778, 2025: 50902, 2026: 18935}
tstep: 9 done, E-qualified 0, of those LATER-pass 0
  none qualifies on EARLIER; highest income p15f10: 809 tr +100511 DD -12301 WW -8534 FS/100 15.8 maxloss -4762 avgloss -1250 posweeks 61%
xs: 3 done, E-qualified 3, of those LATER-pass 1
  PICK(E) xs25v2  E: 387 tr +63532 DD -8412 WW -5597 FS/100 1.3 maxloss -4812 avgloss -1338 posweeks 67%
      L: 330 tr +60781 DD -9496 WW -6804 FS/100 5.2 maxloss -4807 avgloss -2224 posweeks 66% PASS BEATS-FIXED(L ratio 6.40 vs 4.19)  yearly {2023: 12913, 2024: 21312, 2025: 41338, 2026: 48749}

### IRL_N6_10_150  FIXED BASE: 325 tr +46228 DD -11974 WW -8557 FS/100 0.9 maxloss -5982 avgloss -2441 posweeks 84% | LATER 81 tr +18979 DD -5152 WW -5127 FS/100 1.2 maxloss -5927 avgloss -2895 posweeks 90% | yearly {2023: 7347, 2024: 1728, 2025: 18201, 2026: 18952}
atr: 21 done, E-qualified 9, of those LATER-pass 4
  PICK(E) am1_2  E: 253 tr +27418 DD -3413 WW -2994 FS/100 20.2 maxloss -1887 avgloss -1000 posweeks 66%
      L: 82 tr +4831 DD -4617 WW -3410 FS/100 17.1 maxloss -3802 avgloss -1583 posweeks 71% FAIL  yearly {2023: 1133, 2024: 6246, 2025: 17994, 2026: 6877}
chand: 9 done, E-qualified 3, of those LATER-pass 3
  PICK(E) ch3  E: 247 tr +28617 DD -6591 WW -5997 FS/100 8.5 maxloss -4127 avgloss -1902 posweeks 79%
      L: 81 tr +18429 DD -4867 WW -3420 FS/100 3.7 maxloss -4202 avgloss -3032 posweeks 90% PASS BEATS-FIXED(L ratio 3.79 vs 3.68)  yearly {2023: 5097, 2024: 3641, 2025: 23586, 2026: 14722}

### IRL_N9_12_150  FIXED BASE: 592 tr +96158 DD -9427 WW -5914 FS/100 2.4 maxloss -6012 avgloss -2475 posweeks 78% | LATER 166 tr +26698 DD -9375 WW -5967 FS/100 3.0 maxloss -5992 avgloss -3907 posweeks 80% | yearly {2023: 27311, 2024: 14297, 2025: 22259, 2026: 32291}
atr: 21 done, E-qualified 5, of those LATER-pass 3
  PICK(E) am5_4  E: 427 tr +64777 DD -6332 WW -5247 FS/100 5.4 maxloss -6132 avgloss -1832 posweeks 73%
      L: 167 tr +25996 DD -10767 WW -7899 FS/100 4.2 maxloss -10287 avgloss -4006 posweeks 78% FAIL  yearly {2023: 17731, 2024: 23514, 2025: 14501, 2026: 35026}
chand: 9 done, E-qualified 3, of those LATER-pass 3
  PICK(E) ch4  E: 428 tr +63765 DD -6402 WW -5460 FS/100 6.5 maxloss -6012 avgloss -1819 posweeks 75%
      L: 167 tr +29076 DD -6139 WW -5572 FS/100 4.8 maxloss -5992 avgloss -3424 posweeks 76% PASS BEATS-FIXED(L ratio 4.74 vs 2.85)  yearly {2023: 24969, 2024: 14194, 2025: 23641, 2026: 30036}
struct: 28 done, E-qualified 11, of those LATER-pass 9
  PICK(E) swm5_3_05  E: 428 tr +79760 DD -7330 WW -5352 FS/100 4.0 maxloss -6307 avgloss -1738 posweeks 76%
      L: 167 tr +37496 DD -9629 WW -5195 FS/100 4.2 maxloss -5677 avgloss -3047 posweeks 80% PASS BEATS-FIXED(L ratio 3.89 vs 2.85)  yearly {2023: 35136, 2024: 13757, 2025: 29831, 2026: 38531}
tstep: 7 done, E-qualified 2, of those LATER-pass 2
  PICK(E) p15f10  E: 427 tr +79462 DD -5817 WW -5460 FS/100 2.8 maxloss -6012 avgloss -1952 posweeks 77%
      L: 167 tr +31496 DD -5911 WW -4807 FS/100 4.8 maxloss -5402 avgloss -3547 posweeks 78% PASS BEATS-FIXED(L ratio 5.33 vs 2.85)  yearly {2023: 30926, 2024: 19384, 2025: 25451, 2026: 35196}

### IRL_N9_15_120  FIXED BASE: 576 tr +125986 DD -7538 WW -5332 FS/100 3.6 maxloss -4807 avgloss -2223 posweeks 75% | LATER 163 tr +29230 DD -7202 WW -4807 FS/100 6.7 maxloss -4807 avgloss -3666 posweeks 76% | yearly {2023: 35965, 2024: 33551, 2025: 26998, 2026: 29471}
atr: 21 done, E-qualified 0, of those LATER-pass 0
  none qualifies on EARLIER; highest income am5_5: 576 tr +119926 DD -8632 WW -7082 FS/100 3.3 maxloss -7082 avgloss -2125 posweeks 76%
chand: 9 done, E-qualified 0, of those LATER-pass 0
  none qualifies on EARLIER; highest income swg1: 581 tr +108654 DD -7346 WW -5277 FS/100 9.8 maxloss -4802 avgloss -1931 posweeks 73%
struct: 40 done, E-qualified 2, of those LATER-pass 2
  PICK(E) onightm5_05  E: 412 tr +98008 DD -7052 WW -5550 FS/100 2.2 maxloss -6147 avgloss -1814 posweeks 75%
      L: 162 tr +48743 DD -6057 WW -6057 FS/100 3.7 maxloss -6057 avgloss -2838 posweeks 80% PASS BEATS-FIXED(L ratio 8.05 vs 4.06)  yearly {2023: 39885, 2024: 25534, 2025: 32041, 2026: 49291}
tstep: 9 done, E-qualified 0, of those LATER-pass 0
  none qualifies on EARLIER; highest income p15f10: 576 tr +119951 DD -9825 WW -6587 FS/100 5.7 maxloss -4802 avgloss -2228 posweeks 74%
xs: 3 done, E-qualified 0, of those LATER-pass 0
  none qualifies on EARLIER; highest income xs25v2: 508 tr +98281 DD -9792 WW -5274 FS/100 2.8 maxloss -4807 avgloss -1727 posweeks 70%

### IRL_NP_6_150  FIXED BASE: 172 tr +26059 DD -4192 WW -4192 FS/100 0.0 maxloss -4667 avgloss -1619 posweeks 93% | LATER 50 tr +8202 DD -1779 WW -1779 FS/100 0.0 maxloss -2492 avgloss -996 posweeks 93% | yearly {2023: 7139, 2024: 9312, 2025: 3312, 2026: 6296}
atr: 21 done, E-qualified 0, of those LATER-pass 0
  none qualifies on EARLIER; highest income am5_5: 172 tr +25864 DD -4387 WW -4387 FS/100 0.6 maxloss -4862 avgloss -1643 posweeks 93%
chand: 9 done, E-qualified 0, of those LATER-pass 0
  none qualifies on EARLIER; highest income ch5: 173 tr +19832 DD -4192 WW -4192 FS/100 1.7 maxloss -4667 avgloss -1894 posweeks 92%
struct: 28 done, E-qualified 0, of those LATER-pass 0
  none qualifies on EARLIER; highest income pdaym1_025: 172 tr +26059 DD -4192 WW -4192 FS/100 0.0 maxloss -4667 avgloss -1619 posweeks 93%
tstep: 9 done, E-qualified 1, of those LATER-pass 0
  PICK(E) p15f10  E: 123 tr +17565 DD -4112 WW -4112 FS/100 2.4 maxloss -4587 avgloss -1709 posweeks 94%
      L: 50 tr +5692 DD -4289 WW -4289 FS/100 0.0 maxloss -5002 avgloss -1832 posweeks 93% FAIL  yearly {2023: 7139, 2024: 10420, 2025: 1912, 2026: 3786}
xs: 3 done, E-qualified 0, of those LATER-pass 0
  none qualifies on EARLIER; highest income xs25v2: 161 tr +15495 DD -6357 WW -4192 FS/100 0.0 maxloss -4667 avgloss -1282 posweeks 87%

### IRN_AS008  FIXED BASE: 403 tr +78174 DD -4104 WW -3612 FS/100 0.5 maxloss -5992 avgloss -1097 posweeks 80% | LATER 190 tr +43037 DD -4104 WW -3612 FS/100 1.1 maxloss -5992 avgloss -2316 posweeks 84% | yearly {2023: 1139, 2024: 15717, 2025: 23405, 2026: 37914}
atr: 21 done, E-qualified 0, of those LATER-pass 0
  none qualifies on EARLIER; highest income am5_5: 409 tr +69095 DD -6208 WW -3262 FS/100 5.6 maxloss -5442 avgloss -1164 posweeks 77%
chand: 9 done, E-qualified 0, of those LATER-pass 0
  none qualifies on EARLIER; highest income ch35: 447 tr +61120 DD -5743 WW -2962 FS/100 19.9 maxloss -2812 avgloss -694 posweeks 74%

### IRN_AS038  FIXED BASE: 310 tr +61598 DD -8786 WW -5769 FS/100 0.6 maxloss -5942 avgloss -1023 posweeks 72% | LATER 115 tr +35669 DD -5827 WW -5769 FS/100 1.7 maxloss -5942 avgloss -2369 posweeks 85% | yearly {2023: -5235, 2024: 14702, 2025: 18110, 2026: 34022}
atr: 21 done, E-qualified 0, of those LATER-pass 0
  none qualifies on EARLIER; highest income am5_3: 314 tr +38049 DD -7949 WW -4884 FS/100 18.5 maxloss -3722 avgloss -1036 posweeks 64%
chand: 9 done, E-qualified 0, of those LATER-pass 0
  none qualifies on EARLIER; highest income ch45: 314 tr +48139 DD -6930 WW -5099 FS/100 24.8 maxloss -3572 avgloss -768 posweeks 65%

### IRN_NP017  FIXED BASE: 518 tr +69048 DD -21507 WW -5977 FS/100 2.9 maxloss -6007 avgloss -2228 posweeks 74% | LATER 149 tr +28293 DD -11270 WW -5897 FS/100 4.0 maxloss -6007 avgloss -2935 posweeks 75% | yearly {2023: 21874, 2024: 4537, 2025: 9435, 2026: 33202}
atr: 21 done, E-qualified 2, of those LATER-pass 2
  PICK(E) am1_4  E: 403 tr +38034 DD -10333 WW -5292 FS/100 19.9 maxloss -7682 avgloss -1323 posweeks 65%
      L: 155 tr +27879 DD -5172 WW -5172 FS/100 13.5 maxloss -5177 avgloss -1867 posweeks 73% PASS BEATS-FIXED(L ratio 5.39 vs 2.51)  yearly {2023: 8376, 2024: 20462, 2025: 6981, 2026: 30095}
chand: 9 done, E-qualified 1, of those LATER-pass 1
  PICK(E) swg1  E: 415 tr +37176 DD -6165 WW -4009 FS/100 24.8 maxloss -6007 avgloss -1037 posweeks 64%
      L: 154 tr +30082 DD -6261 WW -5405 FS/100 12.3 maxloss -5997 avgloss -1641 posweeks 73% PASS BEATS-FIXED(L ratio 4.80 vs 2.51)  yearly {2023: 8244, 2024: 18788, 2025: 7959, 2026: 32267}

### IRN_NP025  FIXED BASE: 497 tr +65917 DD -8487 WW -8487 FS/100 2.0 maxloss -6002 avgloss -2524 posweeks 79% | LATER 112 tr +21001 DD -8065 WW -8065 FS/100 2.7 maxloss -6002 avgloss -2773 posweeks 85% | yearly {2023: 1534, 2024: 32186, 2025: 11424, 2026: 20774}
atr: 21 done, E-qualified 6, of those LATER-pass 4
  PICK(E) ass_35  E: 385 tr +43196 DD -5734 WW -3597 FS/100 20.5 maxloss -3647 avgloss -1216 posweeks 67%
      L: 112 tr +12596 DD -6680 WW -3752 FS/100 16.1 maxloss -4712 avgloss -1796 posweeks 65% FAIL  yearly {2023: 5514, 2024: 27176, 2025: 13749, 2026: 9354}
chand: 9 done, E-qualified 1, of those LATER-pass 0
  PICK(E) ch4  E: 385 tr +41326 DD -8734 WW -5239 FS/100 9.6 maxloss -5982 avgloss -2113 posweeks 71%
      L: 112 tr +18381 DD -8065 WW -8065 FS/100 5.4 maxloss -6002 avgloss -3035 posweeks 85% FAIL  yearly {2023: 4794, 2024: 29436, 2025: 7324, 2026: 18154}

### IRX_AS02  FIXED BASE: 434 tr +38701 DD -4992 WW -4992 FS/100 0.2 maxloss -5937 avgloss -1074 posweeks 81% | LATER 174 tr +20164 DD -3925 WW -3925 FS/100 0.0 maxloss -3952 avgloss -1273 posweeks 84% | yearly {2023: 4722, 2024: 5371, 2025: 11875, 2026: 16733}
atr: 21 done, E-qualified 0, of those LATER-pass 0
  none qualifies on EARLIER; highest income am5_5: 436 tr +26786 DD -9214 WW -9214 FS/100 3.7 maxloss -9927 avgloss -1266 posweeks 80%
chand: 9 done, E-qualified 0, of those LATER-pass 0
  none qualifies on EARLIER; highest income ch5: 451 tr +26451 DD -6297 WW -6297 FS/100 6.7 maxloss -5937 avgloss -1083 posweeks 76%
struct: 28 done, E-qualified 0, of those LATER-pass 0
  none qualifies on EARLIER; highest income pdaym1_025: 434 tr +38631 DD -4992 WW -4992 FS/100 0.5 maxloss -5937 avgloss -1076 posweeks 81%
tstep: 9 done, E-qualified 0, of those LATER-pass 0
  none qualifies on EARLIER; highest income p15f10: 442 tr +25462 DD -7029 WW -6947 FS/100 3.4 maxloss -4837 avgloss -1023 posweeks 77%
xs: 3 done, E-qualified 1, of those LATER-pass 0
  PICK(E) xs25v2  E: 227 tr +17584 DD -5250 WW -4992 FS/100 0.4 maxloss -5937 avgloss -932 posweeks 80%
      L: 174 tr +14409 DD -4215 WW -3835 FS/100 0.0 maxloss -3952 avgloss -1179 posweeks 80% FAIL  yearly {2023: 4052, 2024: 6303, 2025: 9830, 2026: 11808}

### IRX_AS07  FIXED BASE: 440 tr +73827 DD -9046 WW -6017 FS/100 1.8 maxloss -6017 avgloss -1741 posweeks 76% | LATER 231 tr +35875 DD -8886 WW -5952 FS/100 3.0 maxloss -5997 avgloss -3044 posweeks 72% | yearly {2023: 4495, 2024: 13857, 2025: 20256, 2026: 35219}
atr: 21 done, E-qualified 4, of those LATER-pass 0
  PICK(E) am5_35  E: 216 tr +43000 DD -5466 WW -2874 FS/100 11.1 maxloss -3112 avgloss -836 posweeks 77%
      L: 240 tr +26664 DD -7998 WW -6027 FS/100 11.7 maxloss -6027 avgloss -2182 posweeks 64% FAIL  yearly {2023: 3813, 2024: 20290, 2025: 19699, 2026: 25862}
chand: 9 done, E-qualified 0, of those LATER-pass 0
  none qualifies on EARLIER; highest income ch5: 453 tr +53411 DD -11600 WW -7790 FS/100 15.9 maxloss -6017 avgloss -1323 posweeks 69%
struct: 4 done, E-qualified 1, of those LATER-pass 1
  PICK(E) swm1_8_025  E: 217 tr +35668 DD -5179 WW -4372 FS/100 14.7 maxloss -4357 avgloss -782 posweeks 74%
      L: 246 tr +33729 DD -6579 WW -5238 FS/100 17.1 maxloss -4642 avgloss -1462 posweeks 72% PASS BEATS-FIXED(L ratio 5.13 vs 4.04)  yearly {2023: 2198, 2024: 12475, 2025: 23692, 2026: 31033}

### IRX_F005  FIXED BASE: 762 tr +115697 DD -13760 WW -7812 FS/100 1.2 maxloss -6022 avgloss -1306 posweeks 71% | LATER 327 tr +46938 DD -13760 WW -7812 FS/100 2.8 maxloss -6022 avgloss -2674 posweeks 72% | yearly {2023: 11259, 2024: 23759, 2025: 38689, 2026: 41990}
atr: 21 done, E-qualified 0, of those LATER-pass 0
  none qualifies on EARLIER; highest income am5_45: 788 tr +79300 DD -8739 WW -6109 FS/100 8.4 maxloss -6997 avgloss -1376 posweeks 65%
chand: 9 done, E-qualified 0, of those LATER-pass 0
  none qualifies on EARLIER; highest income swg1: 790 tr +80506 DD -11640 WW -8267 FS/100 24.6 maxloss -5997 avgloss -763 posweeks 68%
struct: 28 done, E-qualified 0, of those LATER-pass 0
  none qualifies on EARLIER; highest income pdaym5_05: 761 tr +108224 DD -15225 WW -8198 FS/100 2.4 maxloss -11367 avgloss -1355 posweeks 71%
tstep: 9 done, E-qualified 0, of those LATER-pass 0
  none qualifies on EARLIER; highest income p15f10: 788 tr +56360 DD -15105 WW -10129 FS/100 8.5 maxloss -5322 avgloss -1131 posweeks 60%
xs: 3 done, E-qualified 0, of those LATER-pass 0
  none qualifies on EARLIER; highest income xs25v2: 702 tr +79503 DD -14482 WW -8442 FS/100 0.9 maxloss -6022 avgloss -1343 posweeks 68%

### IRX_F006  FIXED BASE: 500 tr +127730 DD -10437 WW -10437 FS/100 3.8 maxloss -4832 avgloss -1718 posweeks 73% | LATER 200 tr +56538 DD -10437 WW -10437 FS/100 7.0 maxloss -4832 avgloss -3067 posweeks 74% | yearly {2023: 8516, 2024: 44703, 2025: 18237, 2026: 56274}
atr: 21 done, E-qualified 5, of those LATER-pass 2
  PICK(E) am5_3  E: 313 tr +74051 DD -4929 WW -4929 FS/100 23.6 maxloss -4377 avgloss -958 posweeks 70%
      L: 217 tr +51218 DD -10990 WW -8416 FS/100 18.4 maxloss -7387 avgloss -2361 posweeks 70% PASS  yearly {2023: 14702, 2024: 34746, 2025: 24638, 2026: 51183}
chand: 9 done, E-qualified 0, of those LATER-pass 0
  none qualifies on EARLIER; highest income ch5: 543 tr +105614 DD -8152 WW -8152 FS/100 29.7 maxloss -4812 avgloss -1104 posweeks 64%
struct: 32 done, E-qualified 18, of those LATER-pass 14
  PICK(E) sextm1_05c150  E: 310 tr +65698 DD -4606 WW -4107 FS/100 10.3 maxloss -6027 avgloss -1127 posweeks 68%
      L: 207 tr +55666 DD -8592 WW -8592 FS/100 15.0 maxloss -5987 avgloss -2197 posweeks 68% PASS BEATS-FIXED(L ratio 6.48 vs 5.42)  yearly {2023: 9926, 2024: 35109, 2025: 21958, 2026: 54372}
tstep: 9 done, E-qualified 0, of those LATER-pass 0
  none qualifies on EARLIER; highest income p15f10: 531 tr +102652 DD -20591 WW -7034 FS/100 13.4 maxloss -4347 avgloss -1202 posweeks 67%
xs: 3 done, E-qualified 2, of those LATER-pass 1
  PICK(E) xs20v2  E: 249 tr +72452 DD -7149 WW -7149 FS/100 0.0 maxloss -4132 avgloss -1013 posweeks 76%
      L: 207 tr +34726 DD -10437 WW -10437 FS/100 4.8 maxloss -4832 avgloss -2115 posweeks 66% FAIL  yearly {2023: 2854, 2024: 42751, 2025: 30232, 2026: 31342}

### IRX_LO02  FIXED BASE: 693 tr +92415 DD -12137 WW -5139 FS/100 1.3 maxloss -6007 avgloss -1568 posweeks 66% | LATER 230 tr +36202 DD -12137 WW -4757 FS/100 3.0 maxloss -6007 avgloss -2831 posweeks 67% | yearly {2023: 4028, 2024: 26573, 2025: 30643, 2026: 31170}
atr: 21 done, E-qualified 0, of those LATER-pass 0
  none qualifies on EARLIER; highest income am5_5: 696 tr +81067 DD -11509 WW -5077 FS/100 11.2 maxloss -6267 avgloss -1411 posweeks 62%
chand: 9 done, E-qualified 0, of those LATER-pass 0
  none qualifies on EARLIER; highest income ch5: 703 tr +70896 DD -15767 WW -7832 FS/100 18.6 maxloss -6007 avgloss -1253 posweeks 60%

### IRX_N6G2  FIXED BASE: 346 tr +43888 DD -3736 WW -2592 FS/100 0.0 maxloss -2912 avgloss -1361 posweeks 96% | LATER 84 tr +11167 DD -1862 WW -1862 FS/100 0.0 maxloss -1862 avgloss -1862 posweeks 98% | yearly {2023: 4871, 2024: 14432, 2025: 16247, 2026: 8339}
atr: 21 done, E-qualified 2, of those LATER-pass 0
  PICK(E) am1_5  E: 262 tr +29802 DD -3666 WW -2562 FS/100 1.5 maxloss -2812 avgloss -1490 posweeks 95%
      L: 84 tr +11167 DD -1862 WW -1862 FS/100 0.0 maxloss -1862 avgloss -1862 posweeks 98% FAIL  yearly {2023: 3661, 2024: 14432, 2025: 14537, 2026: 8339}
chand: 9 done, E-qualified 0, of those LATER-pass 0
  none qualifies on EARLIER; highest income ch5: 346 tr +43888 DD -3736 WW -2592 FS/100 0.0 maxloss -2912 avgloss -1361 posweeks 96%
struct: 28 done, E-qualified 0, of those LATER-pass 0
  none qualifies on EARLIER; highest income onightm5_025: 346 tr +41518 DD -3736 WW -2592 FS/100 0.3 maxloss -2912 avgloss -1467 posweeks 95%
tstep: 9 done, E-qualified 3, of those LATER-pass 2
  PICK(E) p15f10  E: 262 tr +31792 DD -3226 WW -2722 FS/100 0.4 maxloss -2722 avgloss -1432 posweeks 96%
      L: 84 tr +11167 DD -1862 WW -1862 FS/100 0.0 maxloss -1862 avgloss -1862 posweeks 98% FAIL  yearly {2023: 3941, 2024: 14432, 2025: 16247, 2026: 8339}
xs: 3 done, E-qualified 0, of those LATER-pass 0
  none qualifies on EARLIER; highest income xs25v2: 299 tr +35999 DD -1862 WW -1862 FS/100 0.0 maxloss -1862 avgloss -1078 posweeks 94%

### IRX_NP02  FIXED BASE: 190 tr +50967 DD -8872 WW -6002 FS/100 2.1 maxloss -6037 avgloss -1841 posweeks 77% | LATER 74 tr +18420 DD -5907 WW -4875 FS/100 2.7 maxloss -5972 avgloss -1904 posweeks 73% | yearly {2023: -422, 2024: 8621, 2025: 33187, 2026: 9581}
atr: 21 done, E-qualified 4, of those LATER-pass 0
  PICK(E) am5_4  E: 117 tr +37939 DD -6030 WW -4369 FS/100 7.7 maxloss -4622 avgloss -1616 posweeks 79%
      L: 74 tr +20685 DD -6837 WW -5805 FS/100 5.4 maxloss -6807 avgloss -1778 posweeks 73% FAIL  yearly {2023: 2896, 2024: 10696, 2025: 27637, 2026: 17396}
chand: 9 done, E-qualified 0, of those LATER-pass 0
  none qualifies on EARLIER; highest income ch45: 196 tr +36597 DD -9389 WW -6002 FS/100 14.3 maxloss -6002 avgloss -1749 posweeks 72%
```
