# SHRINK_CHECK_EXGATE_v1 (EX-GATE, 1725Z addendum; k = 25, not searched; research only)
Rule: shrunk = (right fires + 25 x pooled share) / (fires + 25), pooled share = the right share of the loosest line of that rung in the pack's own interval table (the largest sample for the action). Dial pick as the builders do it: among the cells with at least 30 fires, the one with the most fires whose share is at or above the floor (0.70 / 0.80 / 0.85); here the 'shrunk' pick applies the floor to the shrunk share. Fires = fires per 100 x trades / 100 (trades: NY PM 2,608, NY AM 4,245, London 2,799, Asia 7,107; rounding). Every cell, raw / fires / shrunk: SHRINK_CELLS_EXGATE_v1.csv; both picks per dial: SHRINK_DIALS_EXGATE_v1.csv. NOT rebuilt: only 'would the dial change'.
| pack | rung / dial | raw pick: line, share, fires (shrunk) | shrunk pick | changes? |
|---|---|---|---|---|
| NY PM r3fs | PAY LOW | 0.60, 0.760, 50 (0.760) | same | no |
| NY PM r3fs | PAY MEDIUM | 0.65, 0.839, 31 (0.804) | same (0.804 just clears 0.80) | no, but marginal; last six months 3 fires |
| NY PM r3fs | PAY HIGH | silent | silent | no |
| NY PM r3fs | PROTECT LOW | 0.65, 0.720, 397 (0.717) | same | no |
| NY PM r3fs | PROTECT MEDIUM | 0.75, 0.826, 69 (0.782) | SILENT (0.782 < 0.80; no other cell) | YES: dial goes silent |
| NY PM r3fs | PROTECT HIGH | silent | silent | no |
| NY PM r2 (superseded) | PAY HIGH | 0.75, 0.853, 34 (0.803) | SILENT | yes (r2 only) |
| NY AM r2 (r3fs not landed yet) | PAY MEDIUM | 0.65, 0.803, 228 (0.796) | 0.70, 0.892, 158 (0.871) | YES: line 0.65 -> 0.70 |
| NY AM r2 | PROTECT HIGH | 0.85, 0.873, 102 (0.828) | SILENT | YES: dial goes silent |
| NY AM r2 | PAY LOW / HIGH, PROTECT LOW / MEDIUM | unchanged | | no |
| London r6b | all PAY and PROTECT dials | PAY 0.60 / 0.70 / 0.70 (741 / 490 / 490 fires, shrunk 0.700 / 0.871 / 0.871); PROTECT LOW 0.70 (785, 0.710), MEDIUM and HIGH silent | same | no (cells are large) |
| Asia r6b / r6d (identical tables) | PAY LOW 0.65 (1,360 fires, 0.704), MEDIUM 0.80 (264, 0.808), HIGH 0.90 (74 fires, raw 0.932, shrunk 0.853); PROTECT LOW 0.70 (3,495, 0.704), MEDIUM 0.85 (870, 0.804), HIGH silent | same | no (HIGH PAY 0.90 clears 0.85 by 0.003 after shrinkage: marginal) |
| NY AM r3fs (landed 16:55Z; fires 4,245 basis) | PAY LOW / MEDIUM | 0.60, 0.808, 151 (0.808) both | same | no |
| NY AM r3fs | PAY HIGH | 0.70, 0.971, 35 (0.903) | same | no (35 fires; 9 in the last six months) |
| NY AM r3fs | PROTECT LOW / MEDIUM | 0.60, 0.749, 561 (0.749) / 0.70, 0.840, 262 (0.832) | same | no |
| NY AM r3fs | PROTECT HIGH | 0.75, 0.859, 163 (0.844) | 0.80, 0.877, 106 (0.853) | YES: line 0.75 -> 0.80 |
| Asia r6e | not landed | | | to add on arrival |
Read: the shrinkage matters only where fires are few: NY PM PROTECT MEDIUM (69 fires) and NY AM PROTECT HIGH (102 fires) would go silent, NY AM PAY MEDIUM would move to the tighter 0.70 line, and the NY PM PAY cells (50 / 31 fires) pass only marginally (MEDIUM 0.804 against 0.80). Asia and London dials do not change. Caveats: the pooled share is the loosest line of the same table (a definition I chose; with only two PAY lines in NY PM r3fs the cell shrinks toward itself, so its shrunk share is the raw one); the interval tables carry no per-trade clustering, so the fire counts are fires, not independent trades; the last-six-months shares are shown raw in the interval tables and not shrunk here.
