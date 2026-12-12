# PAIR COUNT: PER-BOOK VARIANTS (EX-LON, 12 Dec 2026; my tape, 62 common nights vs EX-GATE KC10 n_dropped / n_halved; each variant changes the counting rule for ONE book (or two) and keeps the strict spec rule for the others)

| variant | nights matching (of 62) | dropped (exact 159) | halved (exact 77) |
|---|---|---|---|
| strict spec | 58 | 153 | 83 |
| AS-FADE: Stop-word lock exits counted at ratio >= 0.40, others strict | 41 | 228 | 93 |
| AS-FADE: Stop-word lock exits counted at ratio >= 0.45, others strict | 42 | 217 | 90 |
| AS-FADE: Stop-word lock exits counted at ratio >= 0.50, others strict | 52 | 176 | 76 |
| KO-RVWB: time exit (UWTime) at ratio >= 0.85 counted, others strict | 50 | 185 | 93 |
| KO-RVWB: any exit word at ratio >= 0.85, others strict | 49 | 187 | 93 |
| AS-FADE lock (0.45) + KO-RVWB time exit (0.85) | 37 | 243 | 93 |
| AS-FADE: ANY stop-order exit counts (ratio > 0) | 37 | 246 | 93 |
| KO-FIB: Stop-word ratio >= 0.45, others strict | 58 | 153 | 83 |
| KO-RVWB: Stop-word ratio >= 0.45, others strict | 52 | 169 | 85 |
| AS-PNF: Stop-word ratio >= 0.45, others strict | 50 | 168 | 87 |
| AS-RSI: Stop-word ratio >= 0.45, others strict | 57 | 158 | 79 |
| KO-FADE: Stop-word ratio >= 0.45, others strict | 57 | 156 | 82 |

BEST: strict spec with 58 of 62.
Nights still mismatching under the best variant: 2026-10-14 (dropped 6/7, halved 3/2), 2026-11-17 (dropped 8/9, halved 4/3), 2026-11-20 (dropped 10/13, halved 4/1), 2026-11-24 (dropped 4/5, halved 4/3)

READING: no variant reaches 62. No per-book counting variant fits 62 of 62; the strict spec rule is the best or tied-best, and the gains of any single-book change are at most 0 nights while hurting others. So there is NO evidence of a per-book counting key in EX-GATE's engine from these 62 nights; the six entries are most likely explained by a runner exit price / exit clock difference or the re-sequenced entries (n_new) that the tape does not contain.

NOTE FOR THE RELAY (item 2): code the spec rule as written. Expect the live counts to differ from the exact rows by about 1 to 3 entries on roughly 6% of nights (4 of 62 tape nights, 6 entries), always in the direction that the exact engine drops a signal that a strict recount from the live exit log halves; the recount from the exit log (checklist row 5) is the live truth; a count that is HIGHER than the recount, or a signal taken inside a pause the recount shows, is the FAIL, not a one-entry difference.