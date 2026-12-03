# EX_V95_ASIA (EX-FIT, 3 Dec 2026; order 2230Z): v95 = v93 + V3C18d15 x4 (G50_67) + V3B16 x3 plain + V2_pnf_7_1 x3 (G50_75 + C15_50)

## Answers (checked in the set JSON and engine code)
1. STACK CAP: TL3_EXF_R116_AS_A4_TG (the Asia set of this build) has stack_caps loss = 28,000 = 1,000 x 28 Asia lots (18 base + 3 + 3 + 4; formula 18,000 x 28 / 18); lay_hooks stack_caps sums the BOOKED DAY P&L (x.day_pnl) of every listed tag, here all seven books (MF1-4 + MF10 V2, MF11 V3B16, MF12 V3C18d15), and day-halts every listed book (exits, DayHalt) when the sum <= -28,000. The same tag list carries the consec N = 3 halt (dl_joint, per-book stop run of 3 full stops) and sizer_hooks thr 0.4 / lo 0.5 (tags '*'); all three add books have 15-minute delay (open filter on entries 18:00-18:15), no full-stop day cap on V2 (dcap exists only on the NY books).
2. KEY FORMS (th_ls/ls_mgr.py): gb [arm, keep] = 'peaklock': once the best open profit >= arm x old target distance the RESTING STOP ratchets to keep the stated share of the peak; the TARGET STAYS in force (events carry target points; V2 120 / 120, V3C18d15 120 / 15 rr 8, V3B16 60 / 60). V3C18d15 = gb [0.5, 0.67] (arm 50%, keep 67%), V2 = gb [0.5, 0.75] + cutat [15, 0.5]; cutat = ONE check 15 minutes after the fill: if open R <= -0.5 (R = initial risk = stop distance, i.e. open loss >= 60 points on V2's 120-point stop) leave at market; same rule and same code as N0122's cutat [15, 0.5]. V3B16 = plain bracket 60 / 60, its event time exit.
3. EXACT ROWS (exact TG, caps lots-scaled; v93 +3,832k / DD 30.9k / ww -22.8k / wd -28.3k / L13 DD 23.1k / L26 DD 30.9k / 124.1):
```
(i) v95 no NPA02 x1 +4252k (111.0% v93) DD 28.5k (x1.00) ww -16.1k wd -25.9k score 149.0 | L13 +462k DD 22.0k | L26 +905k DD 25.9k | held-out 10/10, 7/10 | luck 30/30
(i) v95 no NPA02 x2 +8270k (215.8% v93) DD 57.6k (x2.02) ww -29.0k wd -51.0k score 143.6
(i) v95 no NPA02 x3 +12482k (325.7% v93) DD 90.1k (x3.16) ww -48.1k wd -76.9k score 138.6
(i) v95 no NPA02 x5 +20637k (538.5% v93) DD 150.3k (x5.27) ww -81.9k wd -127.9k score 137.3
(ii) v95 + NPA02 x4 x1 +4368k (114.0% v93) DD 28.5k (x1.00) ww -17.4k wd -24.8k score 153.2 | L13 +482k DD 21.9k | L26 +931k DD 23.0k | held-out 10/10, 7/10 | luck 30/30
(ii) v95 + NPA02 x4 x2 +8455k (220.6% v93) DD 57.6k (x2.02) ww -34.1k wd -48.0k score 146.8
(ii) v95 + NPA02 x4 x3 +12857k (335.5% v93) DD 86.1k (x3.02) ww -50.9k wd -72.2k score 149.3
(ii) v95 + NPA02 x4 x5 +21291k (555.6% v93) DD 143.7k (x5.04) ww -84.8k wd -120.3k score 148.2

```
WF (a) equal-DD (67 periods): (i) 78% all / 96% L26 / 100% L13; (ii) 82% / 96% / 100% (strict 34-43%). Nested over the 9 final-stack rows (EX_V93_FINALSTACK.md): DD 7/10, mean -7.1%. Luck 30/30 both. v84-base robustness (EX_V93_FINALSTACK.md): the adds do NOT pass luck on v84; treat as v93-specific.
Reading: (i) no NPA02: +4,252k (+11.0%) / DD 28.5k (-7.8%) / ww -16.1k (6.7k better) / wd -25.9k / L13 DD 22.0k / L26 DD 25.9k; (ii) with NPA02 x4: +4,368k (+14.0%) / DD 28.5k / ww -17.4k / wd -24.8k / L13 21.9k / L26 23.0k / 153.2. NPA02 adds income and L26 DD, not max DD.
