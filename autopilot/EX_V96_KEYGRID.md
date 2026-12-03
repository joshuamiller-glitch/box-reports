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
