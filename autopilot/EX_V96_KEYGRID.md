# EX-GATE: wide key grid for the v96 add books (order 2243Z; research only)

STATUS (written at queue time; results below are appended when the rows land): 8,124 exact rows / 202 sets queued at class -5 (TL3_EXG_KG_<book>_<form>_TG, clones of TL3_EXF_R116_AS_A4_TG for V2_pnf_7_1 (MF10), V3B16 (MF11), V3C18d15 (MF12) and of TL3_EXF_R99_NP_NPA02_x4_TG for NPA02 (MF30)); reader code/exit_refit/kg_read.py; builder code/exit_refit/build_kg_rows.py.
Forms (all implementable by the live manager keys ls_mgr gb / tr / cutat, ir_mgr similar):
- PROFIT SIDE give-back gb [arm, keep]: V3B16 and NPA02 full grid arm 50 / 60 / 70 / 80 / 90 / 95% of target x keep 40 / 50 / 60 / 70 / 80 / 90% (36 each); V3C18d15 arm 50 / 60 / 70 x keep 60 / 70 / 80 (centre of the current G50_67 grid, 9); V2_pnf_7_1 arm 50 / 60 / 70 x keep 70 / 80 / 90 (centre G50_75, 9).
- BREAK-EVEN lock: gb [arm 30 / 50 / 70% of target, keep 0.0] (the stop goes to entry once the arm is hit), 3 per book.
- TRAIL: tr [arm 50 / 75% of target, trail 50 / 75 / 100% of the stop], 6 per book.
- TARGET EXTENSION with a trail: events target x1.5 (rr x1.5) with tr [arm 50 / 75%, 1.0], 2 per book.
- LOSS SIDE cut key cutat [minutes, R]: V3B16 and NPA02: minutes 5 / 10 / 15 / 30 / 45 x R 0.25 / 0.38 / 0.50 / 0.63 / 0.75 (25 each); V3C18d15 and V2: minutes 5 / 15 / 45 x R 0.25 / 0.50 / 0.75 (9 each).
- NEEDS A NEW RULE (not built): time-decay tightening (stop tightens by a factor after N minutes): not a manager key of ls_mgr / ir_mgr (the nearest keys are cutat and stuck).
- Existing keys of the base set stay on the other side: V2 keeps cutat [15, 0.5] while the profit grid varies, and its gb while the cut grid varies; V3C18d15 keeps gb [0.5, 0.67] while the cut grid varies; V3B16 and NPA02 start from no keys.

## COARSE GRID RESULT (V3B16 and NPA02; all 30 sets landed 3 Dec ~23:00Z; exact, TG, caps scaled, whole book v96; CSV session_proc/EX_V96_KEYGRID_coarse.csv)
v96 plain: +4,367k (100%) / DD 28.5k / ww -17.4k / wd -24.8k / score 153.2. Each set replaces the book's keys in its session set; every other book unchanged. Luck column = the delta vs plain on the decided rule (tiny deltas make it meaningless: shown for the record).
| Book | Form | Income % | DD | Worst week | Worst day | Score | Cost vs plain |
|---|---|---|---|---|---|---|---|
| V3B16 | plain (no key) | 100.0 | 28.5k | -17.4k | -24.8k | 153.2 | - |
| V3B16 | PROFIT gb arm 90 keep 70 (gA90K70) | 99.9 | 28.5k | -17.4k | -24.8k | 153.1 | -0.1% income, DD and ww unchanged |
| V3B16 | gb arm 90 keep 50 / arm 90 keep 90 / arm 70 keep 70 | 99.9 / 99.7 / 99.6 | 28.5k | -17.4k | -24.8k | 153.1 / 152.8 / 152.5 | -0.1 to -0.4% |
| V3B16 | gb arm 50 keep 50 | 99.5 | 28.5k | -17.3k | -24.8k | 152.3 | -0.5% income, ww +0.1k (the only ww gain) |
| V3B16 | gb arm 50 keep 70 / keep 90 | 99.5 / 99.4 | 28.5k | -18.6k / -18.1k | | 152.4 / 152.3 | ww 0.7-1.2k worse |
| V3B16 | trail armed 50% trailing 75% (tr50k75) | 99.9 | 28.5k | -17.4k | -24.8k | 152.9 | -0.1% |
| V3B16 | break-even lock 50% (be50) | 99.7 | 28.5k | -17.4k | -24.8k | 152.6 | -0.3% |
| V3B16 | target x1.5 + trail armed 50% (ext15tr50) | 100.2 | 28.5k | -18.8k | -24.8k | 153.4 | +0.2% income, ww 1.4k WORSE |
| V3B16 | LOSS cut 15 min R 0.50 (cut15r50) | 99.9 | 28.5k | -17.4k | -24.8k | 153.0 | -0.1% |
| V3B16 | cut 15 min R 0.75 / R 0.25 | 99.8 / 99.4 | 28.5k | -17.4k | -24.8k | 152.9 / 152.2 | -0.2% / -0.6% |
| NPA02 | plain | 100.0 | 28.5k | -17.4k | -24.8k | 153.2 | - |
| NPA02 | PROFIT target x1.5 + trail armed 50% (ext15tr50) | 100.0 | 28.0k | -17.2k | -25.5k | 155.9 | DD -0.5k, ww +0.2k, income unchanged, worst day 0.7k worse |
| NPA02 | gb arm 90 keep 50 | 99.9 | 28.5k | -17.9k | -24.8k | 153.1 | ww 0.5k worse |
| NPA02 | gb arm 50 / 70 keep 50 | 99.2 / 99.5 | 28.5k | -18.5k / -18.4k | | 151.9 / 152.4 | ww 1.0-1.1k worse |
| NPA02 | gb keep 70 / 90 arms 50-90 | 98.5-100.0 | 29.1k | -17.7k to -18.5k | | 147.8-150.1 | DD +0.6k worse |
| NPA02 | trail 50 / 75 (tr50k75) | 99.4 | 28.5k | -18.1k | | 152.3 | ww 0.7k worse |
| NPA02 | break-even lock 50% (be50) | 99.5 | 28.5k | -18.0k | | 152.3 | ww 0.6k worse |
| NPA02 | LOSS cut 15 min R 0.75 (cut15r75) | 100.0 | 28.4k | -17.4k | -24.8k | 153.7 | DD -0.1k, free |
| NPA02 | cut 15 min R 0.50 / R 0.25 | 99.9 / 99.8 | 28.4k | -18.1k / -18.5k | | 153.5 / 153.3 | ww 0.7-1.1k worse |

BEST SETTING PER BOOK (coarse grid; the fine grid and the confirmations of V3C18d15 / V2 follow):
- V3B16: no tested key changes the whole-book DD (28.5k in all 15 forms) or worst week by more than +-0.1k except the ones that deepen it; the best-evidenced pair is PROFIT gb [arm 90%, keep 70%] (a near-target lock) + LOSS cut 15 min / R 0.50: each costs 0.1% of income and changes neither DD nor worst week: weak evidence, 'near-neutral'. The only forms with any worst-week gain (arm 50 keep 50, +0.1k) cost 0.5% of income. V3B16 is a book whose stops are not in the DD-defining episodes of v96, so its keys cannot show a whole-book effect.
- NPA02: PROFIT target x1.5 + trail armed 50% (tr [0.5, 1.0] on a target 1.5x the current one): the only form that lowers DD (28.5k to 28.0k) and worst week (-17.4k to -17.2k) at unchanged income (luck of its delta 26; held-out not run); cost: the worst day gets 0.7k worse (-25.5k). LOSS cut 15 min R 0.75 is free (DD 28.4k, income 100.0%); R 0.50 and 0.25 deepen the worst week by 0.7-1.1k.
- Live-manager notes: gb [arm, keep], tr [arm, k], cutat [minutes, R] are keys of ls_mgr; NPA02 sits in the NY PM set whose managers are ir_mgr (MF2 / MF3): the exact add uses a plain LS manager stream (MF30 / MF31), so a tr key and a 1.5x target on NPA02 are a plain-bracket form that EX-NYPM must confirm the live NP manager can run (flag: tr on ir_mgr unverified). Time-decay tightening: needs a new rule (see the status note above); not built.

## FULL GRID READ at 23:5xZ (158 of 202 sets landed; V3B16, V3C18d15 and V2 grids complete, NPA02 partial: profit 25 of 47 sets, loss 3 of 25; CSV session_proc/EX_V96_KEYGRID_full.csv)
Plain v96: DD 28.5k / ww -17.4k / wd -24.8k / score 153.2. Best by (DD, worst week, income); cost vs plain shown.
| Book | Side | Best form | Income % | DD | Worst week | Worst day | Score | Cost / reading |
|---|---|---|---|---|---|---|---|---|
| V3B16 (72 sets, complete) | profit | gb arm 50 keep 50 (only ww gain) | 99.5 | 28.5k | -17.3k | -24.8k | 152.3 | -0.5% income for +0.1k ww; give-back arm 95 keep 40 / 50 = inert (100.0%, identical to plain) |
| V3B16 | loss | cut 30 min R 0.63 | 100.1 | 28.5k | -17.4k | -24.8k | 153.3 | free, no whole-book effect (all 25 cut forms leave DD and ww unchanged) |
| V3C18d15 (29 sets, complete; current gb arm 50 keep 67) | loss | CUT 5 min R 0.25 | 100.1 | 27.6k | -17.0k | -25.8k | 158.2 | DD -0.9k, ww +0.4k, income +0.1%, luck 30; worst day 1.0k worse. cut 15 min R 0.25: DD 28.2k, ww -17.0k, wd -24.4k |
| V3C18d15 | profit | gb arm 70 keep 80 (replaces arm 50 keep 67) | 100.9 | 28.5k | -17.4k | -24.8k | 154.5 | +0.9% income, DD and ww unchanged; luck 14 |
| V2_pnf_7_1 (29 sets, complete; current gb arm 50 keep 75 + cut 15 / 0.5) | profit | gb arm 70 keep 90 | 100.6 | 28.5k | -16.9k | -24.8k | 154.1 | +0.5k ww, +0.6% income; luck 16 |
| V2_pnf_7_1 | loss | none beats the current cut 15 min R 0.50 | 100.0 | 28.5k | -17.4k | -24.8k | 153.2 | the 9 cut forms are within +-0.1% and DD / ww flat |
| NPA02 (partial) | profit | target x1.5 + trail armed 50% (ext15tr50) | 100.0 | 28.0k | -17.2k | -25.5k | 155.9 | the only form that lowers DD so far (-0.5k); worst day 0.7k worse |
| NPA02 (partial) | loss | cut 15 min R 0.75 | 100.0 | 28.4k | -17.4k | -24.8k | 153.7 | free (-0.1k DD); R 0.50 / 0.25 deepen ww by 0.7-1.1k |
Reading: the loss-side cut at 5 minutes with a small R threshold (V3C18d15 cut 5 min / R 0.25) is the only key in the wide grid that lowers the whole-book DD by about 1k; the profit-side keys of V3B16, V2 and V3C18d15 do not change DD (their stops are not in the DD-defining episodes) and buy at most +0.5k of worst week or +0.9% income. The remaining ~44 NPA02 sets (and the last class -3 rows) are still landing.
