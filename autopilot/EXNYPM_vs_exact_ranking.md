# EX-NYPM vs EXACT: DO THE TWO ENGINES RANK THE PIECES THE SAME? (12 Dec 2026; piece-vs-piece ranking, not absolute numbers: the exact engine's set is EX-GATE's tested NY AM set (8 books incl. NMA06 NMD03 NFA NMU10) and PM set, mine is the path set of the relay's books; windows: exact 'selection history' 2024-07..2026-10 vs my 12 months, and the unselected 1 Nov-9 Dec on both). Pieces: cap = flat cap 10k; LK = stop to entry at T/3, no cap; LKC = cap + stop to entry; PRX / PRH / PRC = cap + the plain rule (best >= T/6 and open <= -0.4 R) closing all / selling half / half + the rest out at entry; ALL = cap + plain rule close + stop to entry. Max drawdown ordering (lowest = best) and the rank correlation (Spearman) of the two orderings; then income and worst day.

READING (plain): (1) THE TWO ENGINES AGREE ON WHAT COSTS INCOME: over the long window the income ordering matches almost exactly (AM Spearman 0.98, PM 0.90: bare > stop-to-entry alone > flat cap > plain-rule pieces > the combined rule), and on the worst day (AM 0.69, PM 0.60 long; 0.83 / 0.86 unselected). (2) THEY DISAGREE ON DRAWDOWN: on the AM selection history the exact engine has the plain-rule pieces PRH / PRC / LKC / ALL just below the flat cap (74-80 vs 81) but PRX and LK ABOVE it (121, 129: they do not reduce the fall), while my tape puts every piece below the cap (Spearman 0.14); on PM the exact engine says NO piece beats the flat cap on drawdown over the history (cap 63; LKC 70, PRC 65, ALL 80) while my tape has LKC slightly below it (109 vs 111): both agree the cap alone does most of the work and the extra pieces are small. (3) The sign of the stop-to-entry on income in the six unselected weeks differs (exact AM: LKC +80.0 vs cap +72.5; mine 47.8 vs 168.6): the long window agrees (both fall), the six weeks are noise. WHAT IT MEANS FOR THE BUILD: the base build (cap + tightening + optional T2 on two no-target books) rests on the cap doing most of the work, which both engines support; my tape OVERSTATES the drawdown benefit of every piece beyond the cap (PRX, LK) relative to the exact engine, so quote my piece-vs-piece drawdown gains as upper bounds and the exact engine's as the reference.

## AM_unsel (exact vs mine UNSELECTED 1 Nov-9 Dec | NY AM all 8 books)
- DRAWDOWN order, exact (best first): ALL 47 < LKC 50 < PRX 51 < PRC 60 < PRH 67 < cap 81 < bare 102 < LK 120 || mine: PRH 63 < PRC 67 < LKC 68 < PRX 71 < ALL 75 < cap 79 < LK 180 < bare 308 || Spearman 0.52
- WORST DAY: Spearman 0.83 ; INCOME: Spearman -0.33 (exact income order high to low: LK > bare > ALL > PRX > LKC > cap > PRH > PRC || mine: bare > cap > PRH > PRC > PRX > ALL > LKC > LK)
- PIECES BELOW THE FLAT CAP ON DRAWDOWN: exact ['LKC', 'PRC', 'ALL', 'PRH', 'PRX'] ; mine ['LKC', 'PRC', 'ALL', 'PRH', 'PRX']

## AM_hist (exact vs mine 12 MONTHS | NY AM all 8 books)
- DRAWDOWN order, exact (best first): PRH 74 < LKC 77 < PRC 77 < ALL 80 < cap 81 < PRX 121 < bare 124 < LK 129 || mine: LKC 292 < ALL 370 < LK 403 < PRX 409 < PRC 429 < PRH 444 < cap 480 < bare 683 || Spearman 0.14
- WORST DAY: Spearman 0.69 ; INCOME: Spearman 0.98 (exact income order high to low: bare > LK > cap > PRH > PRC > LKC > PRX > ALL || mine: bare > LK > cap > PRH > LKC > PRC > PRX > ALL)
- PIECES BELOW THE FLAT CAP ON DRAWDOWN: exact ['LKC', 'PRC', 'ALL', 'PRH'] ; mine ['LK', 'LKC', 'PRC', 'ALL', 'PRH', 'PRX']

## PM_unsel (exact vs mine UNSELECTED 1 Nov-9 Dec | NY PM 4 books)
- DRAWDOWN order, exact (best first): ALL 28 < PRC 31 < LKC 33 < PRX 33 < LK 37 < cap 44 < bare 60 || mine: LKC 60 < ALL 69 < cap 73 < PRC 80 < PRX 83 < LK 124 < bare 156 || Spearman 0.58
- WORST DAY: Spearman 0.86 ; INCOME: Spearman 0.70 (exact income order high to low: LK > bare > LKC > cap > ALL > PRC > PRX || mine: bare > cap > LK > LKC > PRC > PRX > ALL)
- PIECES BELOW THE FLAT CAP ON DRAWDOWN: exact ['LK', 'LKC', 'PRC', 'ALL', 'PRX'] ; mine ['LKC', 'ALL']

## PM_hist (exact vs mine 12 MONTHS | NY PM 4 books)
- DRAWDOWN order, exact (best first): cap 63 < PRC 65 < LKC 70 < ALL 80 < bare 167 < LK 187 || mine: LKC 109 < cap 111 < ALL 112 < PRC 113 < LK 298 < bare 298 || Spearman 0.66
- WORST DAY: Spearman 0.60 ; INCOME: Spearman 0.90 (exact income order high to low: bare > LK > cap > PRC > LKC || mine: bare > LK > cap > LKC > PRC)
- PIECES BELOW THE FLAT CAP ON DRAWDOWN: exact [] ; mine ['LKC']
