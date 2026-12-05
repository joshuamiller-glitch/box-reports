# EX_SIZER (EX-LON, 5 Dec; research only): the ER sizer on v111 Asia and London at x1 / x2 / x3 / x5, exact

Sets: Asia TL3_EXF_R454_AS_B16k_G50_75_cut15_TG (+ R490_AS_v105_L2 / L3 / L5), London TL3_EXF_R490_LO_LNG03_ext15tr50_x2_TG (+ R490_LO_LNG03ext_L2 / L3 / L5); the whole book is the exact sum of the four session sets with only the one session replaced (v111: NY AM = R830 A ladder, NY PM = NPA04 x2 ladder). Base v111 DD / ww / wd = 23.25 / -16.21 / -22.24k at x1; DD 46.50 / 69.03 / 114.76k and wd -43.78 / -66.57 / -110.36k at x2 / x3 / x5. Hooks: stage 1 = code/th_sizerx/sizer_hooks_x.py (this page's author; thr, lo, tags, round, n, vcut), stage 2 = EX-FIT's code/ex_fit/sizer2.py (big_lots / thr_big / lo_big). IDENTITY CHECK: the live setting through sizer_hooks_x reproduces the Asia and London v111 sets to the dollar at x1, x2, x3 (max daily difference $0.00). Settings changed ONE AT A TIME around the live sizer (thr 0.40, lo 0.5, half-up rounding, ER over 20 five-minute closes, no cut-off, all books): thr 0.30 / 0.35 / 0.45 / 0.50; rounding down / up / half-even; ER look-back 10 / 14 / 30; session-volatility cut-off 3 / 5 / 8 points (sizer applies only when the mean absolute 5-minute close change over the last 20 bars is >= the cut-off); lots-dependent (books with lots >= 3 / 4 / 6 / 8 get thr 0.3 / 0.5 and lo 0.33 / 0.67). 22 settings x 2 sessions x 4 scales = 176 exact sets (SELECTION COUNT 22 per session). Per-book exemptions: see the earlier layer audit (EX_LAYER_AUDIT.md: every one-book exemption raises DD, except NY PM MF31). Columns: x1 whole-book d income / DD / ww / wd (in parentheses the change vs v111); held-out score / DD (of 10); luck (of 30); WF a / b / c; the change vs v111 of DD / worst day / income at x2, x3, x5 (+ DD = worse). 'SCALE TRAP' = the DD is lower at x1 and higher at a larger size.

| session | setting | x1 d income / DD / ww / wd | held-out | luck | WF | x2 d DD / d wd / d income | x3 d DD / d wd / d income | x5 d DD / d wd / d income | scale label |
|---|---|---|---|---|---|---|---|---|---|
| AS | bl3lo67 | +174k / 24.74 (+1.49) / -17.52 (-1.32) / -23.63 (-1.39) | 10/5 | 30 | 64/62/62 | +8.8 / -4.3 / +521k | +11.3 / -4.8 / +694k | +20.1 / -9.2 / +1215k | worse at every size |
| AS | bl4lo33 | -174k / 24.45 (+1.20) / -16.70 (-0.50) / -23.04 (-0.81) | 6/5 | 30 | 58/50/31 | +3.0 / +0.5 / -521k | +4.6 / -0.3 / -753k | +7.3 / +0.2 / -1274k | worse at every size |
| AS | bl4t30 | +70k / 25.62 (+2.37) / -16.21 (+0.00) / -22.69 (-0.45) | 7/4 | 30 | 61/62/69 | +1.9 / -3.2 / +179k | +2.4 / -4.9 / +262k | +3.7 / -8.1 / +441k | worse at every size |
| AS | bl4t50 | -66k / 23.25 (+0.00) / -17.79 (-1.58) / -22.24 (+0.00) | 8/7 | 30 | 66/62/77 | -0.7 / -1.6 / -219k | -0.1 / -2.4 / -320k | -0.4 / -4.0 / -539k | mixed / flat |
| AS | bl4t50lo33 | -264k / 24.45 (+1.20) / -18.68 (-2.47) / -23.04 (-0.81) | 5/4 | 30 | 54/38/38 | +5.5 / -1.9 / -816k | +8.0 / -3.5 / -1191k | +13.3 / -5.3 / -2008k | worse at every size |
| AS | bl6lo33 | -129k / 23.13 (-0.12) / -16.01 (+0.19) / -22.09 (+0.15) | 10/10 | 30 | 70/69/62 | +3.9 / -0.7 / -404k | +4.6 / -0.3 / -753k | +7.3 / +0.2 / -1274k | SCALE TRAP (x1 lower, a larger size higher) |
| AS | bl6t50 | -41k / 23.44 (+0.19) / -17.79 (-1.58) / -22.24 (+0.00) | 8/7 | 30 | 64/62/77 | -1.0 / +0.0 / -183k | -0.1 / -2.4 / -320k | -0.4 / -4.0 / -539k | mixed / flat |
| AS | bl8t50lo33 | -70k / 24.21 (+0.96) / -16.98 (-0.78) / -22.24 (+0.00) | 7/6 | 30 | 69/65/77 | +1.0 / -0.7 / -518k | +5.5 / -1.5 / -1002k | +13.3 / -5.3 / -2008k | worse at every size |
| AS | id | +0k / 23.25 (+0.00) / -16.21 (+0.00) / -22.24 (+0.00) | 10/8 | 30 | 69/62/77 | +0.0 / +0.0 / +0k | +0.0 / +0.0 / +0k | +0.0 / +0.0 / +0k | identity |
| AS | n10 | +180k / 29.44 (+6.19) / -22.64 (-6.44) / -25.74 (-3.50) | 3/0 | 26 | 43/42/46 | +18.0 / -6.6 / +369k | +20.6 / -9.2 / +549k | +39.4 / -15.7 / +918k | worse at every size |
| AS | n14 | +50k / 24.09 (+0.83) / -19.54 (-3.34) / -22.84 (-0.60) | 7/5 | 30 | 63/62/62 | +7.5 / +0.3 / +112k | +5.0 / +2.0 / +162k | +13.3 / +2.2 / +275k | worse at every size |
| AS | n30 | -158k / 24.72 (+1.47) / -19.24 (-3.03) / -21.65 (+0.58) | 7/6 | 30 | 60/65/69 | +4.6 / +3.0 / -326k | +4.9 / +6.1 / -483k | +10.2 / +9.1 / -809k | worse at every size |
| AS | rd_down | -59k / 24.71 (+1.45) / -18.09 (-1.88) / -22.24 (+0.00) | 6/5 | 30 | 63/46/46 | +0.0 / +0.0 / +0k | -0.1 / +0.0 / -59k | -0.4 / +0.0 / -59k | mixed / flat |
| AS | rd_half_even | +0k / 23.25 (+0.00) / -16.21 (+0.00) / -22.24 (+0.00) | 10/8 | 30 | 69/62/77 | +0.0 / +0.0 / +0k | -0.1 / +0.0 / -59k | +0.0 / +0.0 / +0k | mixed / flat |
| AS | rd_up | +0k / 23.25 (+0.00) / -16.21 (+0.00) / -22.24 (+0.00) | 10/8 | 30 | 69/62/77 | +0.0 / +0.0 / +0k | +0.0 / +0.0 / +0k | +0.0 / +0.0 / +0k | mixed / flat |
| AS | thr30 | +82k / 24.29 (+1.04) / -15.73 (+0.48) / -23.86 (-1.62) | 8/6 | 30 | 64/65/69 | +1.9 / -3.2 / +179k | +2.4 / -4.9 / +262k | +3.7 / -8.1 / +441k | worse at every size |
| AS | thr35 | -0k / 23.25 (+0.00) / -16.53 (-0.32) / -22.69 (-0.45) | 10/7 | 30 | 63/54/54 | +4.2 / -0.9 / +7k | +6.2 / -1.3 / +7k | +10.4 / -2.2 / +14k | mixed / flat |
| AS | thr45 | -71k / 23.51 (+0.25) / -17.47 (-1.27) / -23.03 (-0.80) | 8/7 | 30 | 61/54/62 | +3.6 / -1.6 / -154k | +3.9 / -2.4 / -225k | +8.3 / -4.0 / -378k | worse at every size |
| AS | thr50 | -101k / 23.25 (+0.00) / -17.47 (-1.27) / -23.03 (-0.80) | 8/7 | 30 | 63/54/69 | -0.7 / -1.6 / -219k | -0.1 / -2.4 / -320k | -0.4 / -4.0 / -539k | mixed / flat |
| AS | vc3 | +71k / 27.49 (+4.24) / -20.51 (-4.31) / -22.67 (-0.44) | 6/3 | 28 | 55/65/77 | +2.7 / +0.0 / +146k | +6.4 / +0.0 / +217k | +9.7 / +0.0 / +363k | worse at every size |
| AS | vc5 | +203k / 28.88 (+5.63) / -18.78 (-2.57) / -24.03 (-1.79) | 0/0 | 22 | 45/38/54 | +10.9 / -0.0 / +421k | +17.8 / -1.1 / +625k | +24.2 / -0.9 / +1046k | worse at every size |
| AS | vc8 | +387k / 33.04 (+9.79) / -20.81 (-4.61) / -26.15 (-3.91) | 2/0 | 20 | 37/42/54 | +27.8 / -9.5 / +794k | +42.7 / -12.8 / +1182k | +70.6 / -22.3 / +1976k | worse at every size |
| LO | bl3lo67 | +34k / 23.89 (+0.64) / -16.97 (-0.76) / -23.39 (-1.15) | 7/5 | 30 | 64/50/54 | +4.3 / -0.8 / +337k | +5.1 / -1.9 / +371k | +8.3 / -2.7 / +707k | worse at every size |
| LO | bl4lo33 | -34k / 23.47 (+0.22) / -16.34 (-0.13) / -21.70 (+0.54) | 8/7 | 30 | 67/62/69 | +0.9 / +0.8 / -337k | -1.5 / +1.9 / -440k | -0.4 / +1.5 / -819k | mixed / flat |
| LO | bl4t30 | +16k / 25.42 (+2.17) / -17.73 (-1.52) / -22.24 (+0.00) | 7/5 | 30 | 61/42/31 | +2.9 / +0.0 / +189k | +4.9 / +0.0 / +270k | +7.0 / -0.0 / +472k | worse at every size |
| LO | bl4t50 | -7k / 23.25 (+0.00) / -16.21 (+0.00) / -22.24 (+0.00) | 10/7 | 30 | 70/65/77 | +0.8 / +0.0 / -113k | +0.0 / +0.0 / -169k | +0.1 / -0.0 / -311k | mixed / flat |
| LO | bl4t50lo33 | -44k / 25.23 (+1.97) / -15.84 (+0.36) / -21.64 (+0.60) | 7/5 | 30 | 67/69/77 | +2.8 / +0.8 / -502k | +0.8 / +1.9 / -667k | +13.6 / +1.5 / -1254k | worse at every size |
| LO | bl6lo33 | +0k / 23.25 (+0.00) / -16.21 (+0.00) / -22.24 (+0.00) | 10/8 | 30 | 69/62/77 | +0.8 / +1.0 / -104k | -1.5 / +1.9 / -440k | -2.7 / +2.7 / -777k | mixed / flat |
| LO | bl6t50 | +0k / 23.25 (+0.00) / -16.21 (+0.00) / -22.24 (+0.00) | 10/8 | 30 | 69/62/77 | +0.0 / +0.0 / -17k | +0.0 / +0.0 / -169k | +0.1 / -0.0 / -282k | mixed / flat |
| LO | bl8t50lo33 | +0k / 23.25 (+0.00) / -16.21 (+0.00) / -22.24 (+0.00) | 10/8 | 30 | 69/62/77 | +0.4 / +1.1 / -51k | -0.5 / +2.3 / -242k | +3.1 / +2.7 / -1169k | mixed / flat |
| LO | id | +0k / 23.25 (+0.00) / -16.21 (+0.00) / -22.24 (+0.00) | 10/8 | 30 | 69/62/77 | +0.0 / +0.0 / +0k | +0.0 / +0.0 / +0k | +0.0 / -0.0 / +0k | identity |
| LO | n10 | +98k / 26.54 (+3.29) / -15.80 (+0.40) / -22.24 (+0.00) | 5/3 | 29 | 52/35/31 | +5.5 / +0.0 / +226k | +10.9 / +0.0 / +325k | +17.1 / -0.0 / +551k | worse at every size |
| LO | n14 | +60k / 24.82 (+1.57) / -15.21 (+1.00) / -22.24 (+0.00) | 7/3 | 30 | 57/42/46 | +2.2 / +0.0 / +138k | +4.1 / +0.0 / +198k | +5.6 / -0.0 / +337k | worse at every size |
| LO | n30 | -23k / 24.16 (+0.91) / -15.63 (+0.58) / -22.44 (-0.20) | 8/6 | 30 | 67/65/69 | +4.5 / +0.0 / -44k | +0.4 / +0.0 / -67k | +4.3 / -0.0 / -112k | worse at every size |
| LO | rd_down | -70k / 22.97 (-0.28) / -17.22 (-1.01) / -22.24 (+0.00) | 10/10 | 30 | 75/81/77 | +0.0 / +0.0 / +0k | +2.3 / -1.2 / -112k | +2.3 / -1.2 / -112k | SCALE TRAP (x1 lower, a larger size higher) |
| LO | rd_half_even | +0k / 23.25 (+0.00) / -16.21 (+0.00) / -22.24 (+0.00) | 10/8 | 30 | 69/62/77 | +0.0 / +0.0 / +0k | +0.2 / +0.0 / -70k | +2.1 / -1.2 / -42k | mixed / flat |
| LO | rd_up | +0k / 23.25 (+0.00) / -16.21 (+0.00) / -22.24 (+0.00) | 10/8 | 30 | 69/62/77 | +0.0 / +0.0 / +0k | +0.0 / +0.0 / +0k | +0.0 / -0.0 / +0k | mixed / flat |
| LO | thr30 | +81k / 24.75 (+1.50) / -15.51 (+0.70) / -22.24 (+0.00) | 7/4 | 30 | 63/42/46 | +4.7 / +0.0 / +195k | +4.9 / +0.0 / +277k | +7.0 / -0.0 / +472k | worse at every size |
| LO | thr35 | +51k / 24.75 (+1.50) / -16.27 (-0.06) / -22.24 (+0.00) | 8/6 | 30 | 67/54/69 | +1.3 / +0.0 / +120k | +4.9 / +0.0 / +171k | +7.0 / -0.0 / +292k | worse at every size |
| LO | thr45 | -25k / 23.25 (+0.00) / -15.63 (+0.58) / -22.44 (-0.20) | 10/7 | 30 | 67/65/77 | -1.2 / +0.0 / -63k | -0.2 / +0.0 / -88k | -1.7 / -0.0 / -151k | mixed / flat |
| LO | thr50 | -56k / 24.16 (+0.91) / -16.13 (+0.07) / -22.24 (+0.00) | 8/6 | 30 | 66/65/77 | +0.8 / +0.0 / -127k | +0.0 / +0.0 / -183k | +0.1 / -0.0 / -311k | mixed / flat |
| LO | vc3 | +6k / 24.93 (+1.68) / -16.21 (+0.00) / -22.33 (-0.09) | 8/2 | 30 | 60/65/77 | +5.3 / +0.0 / +11k | +5.0 / +0.0 / +17k | +8.4 / -0.0 / +27k | worse at every size |
| LO | vc5 | +73k / 26.70 (+3.44) / -21.03 (-4.82) / -24.08 (-1.84) | 7/1 | 29 | 52/65/77 | +10.8 / -0.5 / +173k | +14.6 / -1.8 / +246k | +24.5 / -2.2 / +419k | worse at every size |
| LO | vc8 | +156k / 29.10 (+5.84) / -21.33 (-5.12) / -24.54 (-2.30) | 3/0 | 23 | 39/42/38 | +8.8 / -4.6 / +339k | +15.6 / -6.9 / +494k | +24.5 / -11.5 / +833k | worse at every size |

NESTED selection (pick the lowest-DD setting at income >= 97% of the v111 sizer on 3 of 5 blocks, read the whole-book DD on the 2 others; 10 splits; the candidates are every setting above + the live sizer):
| session | scale | picks | DD <= live sizer on the test blocks | mean test DD change vs the live sizer |
|---|---|---|---|---|
| AS | x1 | bl6lo33, id, thr30 | 4 / 10 | +2.4% |
| AS | x2 | bl4t50, bl6t50, id | 9 / 10 | -1.1% |
| AS | x3 | bl4t50, id, n14, rd_down | 6 / 10 | +1.1% |
| AS | x5 | bl4t30, bl4t50, id, n14, rd_down | 3 / 10 | +4.8% |
| LO | x1 | bl4lo33, bl6lo33, rd_down, thr35, thr45 | 5 / 10 | +2.5% |
| LO | x2 | bl6lo33, n10, thr45 | 8 / 10 | +0.4% |
| LO | x3 | bl4lo33, bl8t50lo33, n10, rd_half_even, thr45 | 5 / 10 | +1.5% |
| LO | x5 | bl4lo33, bl6lo33, id, rd_down, thr45 | 6 / 10 | +0.7% |
Reading.
1. The live sizer is a scale-stable local optimum in both sessions: no single change lowers the DD at all four sizes. Settings that look better at x1: Asia lots >= 6 get lo 0.33 (bl6lo33): DD -0.12k, held-out 10 / 10, WF 70 / 69 / 62, but +3.9 / +4.6 / +7.3k at x2 / x3 / x5 and -129k income = SCALE TRAP; London rounding DOWN (floor instead of half-up): DD -0.28k at x1, held-out 10 / 10, WF 75 / 81 / 77, but +0.0 / +2.3 / +2.3k at x2 / x3 / x5 with worst day -1.2k = SCALE TRAP (the strongest-looking x1 setting and the clearest trap: at x1 a 3-lot book is halved to 1 lot instead of 2; with more lots the extra halving is paid for in the trending days).
2. Threshold: a LOWER threshold (0.30 / 0.35: halve less often) adds income (+82k / +81k at x1) and costs DD at every size (+1.0k / +1.5k at x1, +1.9 to +7.0k at scale); a HIGHER one (0.45 / 0.50: halve more often) costs income (-25k to -101k) and the worst day (-0.8 to -4.0k at scale) without lowering the DD (Asia thr50: DD 0.0 / -0.7 / -0.1 / -0.4k): 0.40 is the optimum.
3. ER look-back: 20 is the optimum (10: DD +6.2k Asia / +3.3k London; 14: +0.8k / +1.6k; 30: +1.5k / +0.9k at x1, worse at scale).
4. Volatility cut-off (sizer only when the market is moving): worse everywhere (DD +4.2 to +9.8k Asia, +1.7 to +5.8k London at x1; +5 to +70k at scale): the sizer is most useful in quiet, mean-reverting stretches.
5. Rounding: round-up and half-even equal half-up in Asia (no 2.5-lot case); in London round-down is the trap above.
6. Lots-dependent (stage 2): London lots >= 4 with threshold 0.5: DD flat at all sizes (+0.0 / +0.8 / +0.0 / +0.1k), income -7k at x1, -113k / -169k / -311k at x2 / x3 / x5, worst day flat: no gain; Asia lots >= 4 with threshold 0.5: DD -0.7 / -0.1 / -0.4k at x2 / x3 / x5 (flat at x1), worst day -1.6 / -2.4 / -4.0k and income -66k to -539k: not a gain. Other lots-dependent forms are worse.
7. Nested selection (3 of 5 blocks pick, 2 test; 10 splits; candidates = all settings + the live sizer): the pick is the live sizer itself in most splits or a different setting each time: Asia x2 9 / 10 at or below the live DD (-1.1%, mostly 'id' and bl4t50 / bl6t50), x3 6 / 10 (+1.1%), x5 3 / 10 (+4.8%); London 5-8 / 10 (+0.4 to +2.5%): no setting is selected out of sample.
VERDICT: keep the live sizer (thr 0.40, half-up, ER 20 on 5-minute closes, lo 0.5, all books); the only settings that look better at x1 (London round-down, Asia lo 0.33 on lots >= 6) are scale traps; thresholds and look-back are at their optimum; a volatility cut-off is harmful. The sizer behaviour at 2+ lots: at x2 / x3 / x5 the books carry 2-5 times more lots, so the 'lots > 1' rule halves more entries (every 1-lot book at x1 becomes a 2-lot book at x2 and is cut to 1): the whole-book DD grows linearly with the size only because the sizer scales with it; no scale-dependent re-tuning is supported by the exact rows.
