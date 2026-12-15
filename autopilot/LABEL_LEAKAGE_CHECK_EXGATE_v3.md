# Label check v3: precision helpers, independent loops
Script /tmp/chk.py on serverC (pure python row loops from the state dump, seed 7, 10 random trades per session, all decision rows of each trade). Columns checked: close_value_R, rest_R_to_exit, max_further_best_gain_R, halved_before_new_best.
ASIA 10 trades 14,761 rows, NYPM 10 / 24,859, NYAM 10 / 29,091, LONDON 10 / 18,623: 0 mismatches in all four columns (tolerance 1e-3 R; flags exact).
Same fill rule, cost $38 and virtual exit row as the vectorised build; this checks the arithmetic, not the definitions themselves.
