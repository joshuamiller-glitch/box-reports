# NY PM graded tightening with the monotone model as the gate, and the change-point variants (EX-NYPM, 13 Dec 2026; exact K10 table sums per FIXED training end 2025-12 / 2026-03 / 2026-06, columns all test months / last 13 weeks / last 8 weeks; 43 causal inputs; about 200 cells looked at; chain; K15 pending)
## Stops before the half, LOW dial (mono = monotone-constrained boosting, hgb = boosted classifier)
| action | kind | end 2025-12 | end 2026-03 | end 2026-06 |
|---|---|---|---|---|
| stop -0.25R | mono | +40.7k / +23.2k / +7.0k | +68.1k / +30.5k / +6.8k | +54.5k / +33.8k / +14.5k |
| stop -0.25R | hgb | +41.4k / +27.2k / +4.9k | +50.6k / +14.9k / -9.4k | +44.0k / +29.3k / +7.9k |
| stop -0.5R | mono | +11.0k / +7.4k / -5.4k | +45.0k / +8.2k / -13.4k | +26.1k / +11.9k / +0.3k |
| stop -0.75R | mono | +12.5k / +8.5k / -1.5k | +48.6k / +15.3k / +2.1k | +32.3k / +14.1k / +3.5k |
| stop -0.75R | hgb | +1.8k / +9.6k / +1.9k | +42.4k / +15.8k / +2.2k | +33.0k / +13.9k / +2.3k |
MEDIUM: stop -0.75R mono positive in every window and end (+16.5k / +16.1k / +4.0k; +40.8k / +16.5k / +2.8k; +35.8k / +16.8k / +4.0k); stop -0.25R and -0.5R MEDIUM are negative over the last 8 weeks (-17k to -30k).
Reading (K10 only): with the monotone gate the tight stop -0.25R is positive in every window and every end at LOW (the 8-week row +7.0k / +6.8k / +14.5k), and stop -0.75R is positive in all windows at both dials. Earlier K15 replays of NY PM stop forms (other models, tape and desk-range) were negative over 8 weeks at LOW, and K10 table sums are not additive in the engine: the K15 replay decides. Flag files for both: NY_CHALLENGER_FLAGS_NYPM_{tighten_pre_025, tighten_pre_075}_mono_v3_end{2025-12, 2026-03, 2026-06}_EXNYPM_v1.csv (worst day first).
## Change-point on NY PM (winner-path, loser-path, two-sided; 9 path inputs and 9 + desk/range; driving cut two thirds)
No read: the winner-path distance is negative at MEDIUM and small at LOW (all ends -1.9k to -14.9k at LOW over the test months), the loser-path distance (near the usual full-stop path) and the two-sided distance are negative or flat in most cells (two-sided LOW -8.2k / -3.3k / -0.5k; MEDIUM +23.5k in end 2026-03 only), and adding the desk and range inputs makes it worse. The classifier on the same inputs is stronger; the NY AM winner-path take stays the only change-point seat.
## Per book (cut two thirds, boosted classifier and monotone, LOW): NY_PM_PER_BOOK_CAUSAL_EXNYPM_v1.md
The model flags roughly half of the full stops on every NY PM book (e.g. NP-DELTA 42 of 85 for +69.4k with 24 winners cut for -62.4k, net +10.8k; KO-NPA04 32 of 62 for +15.6k and 11 winners for -12.0k, net 0.1k; NP-DOW 13 of 26 for +21.9k, 5 winners -10.2k; NP-BOND 10 of 26 for +11.5k, 2 winners -3.9k), with a net positive on the flagged trades of every book in the first end.
