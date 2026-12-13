# NY AM before the half, CAUSAL inputs only (EX-NYPM, 13 Dec 2026; the void opening-range version is not used): boosted classifier (hgb) and monotone boosting (mono) on the 43 inputs (30 + 6 desk + 7 range, roll-fixed, true NY-FIB stop); exact K10 table sums per FIXED training end 2025-12 / 2026-03 / 2026-06 (all test months after the end / last 13 weeks / last 8 weeks); about 220 cells looked at; chain, K15 not requested
LOW dial (MEDIUM is negative in the totals for every action):
| action | kind | end 2025-12 | end 2026-03 | end 2026-06 |
|---|---|---|---|---|
| stop -0.5R | hgb | -116.7k / -37.3k / -7.1k | -79.7k / -24.5k / +1.1k | -28.0k / -6.4k / +9.4k |
| stop -0.5R | mono | -103.3k / -10.7k / +12.8k | -92.4k / -34.1k / -6.6k | -26.7k / -15.5k / +3.8k |
| stop -0.25R | hgb | -150.3k / -20.6k / -6.8k | -92.6k / -15.3k / -2.9k | -2.2k / -12.4k / -0.8k |
| stop -0.75R | hgb | -73.5k / +20.7k / +32.1k | -41.4k / +28.4k / +36.3k | +15.6k / +34.8k / +30.5k |
| stop -0.75R | mono | -81.1k / +15.2k / +32.1k | -39.9k / +29.5k / +28.0k | +16.2k / +25.3k / +28.6k |
| cut half | hgb / mono | -68.9k / -9.5k / +3.5k ; -34.9k / -8.0k / +7.0k | -70.8k / -9.1k / +2.9k ; -64.5k / -14.5k / 0 | -25.9k / -14.1k / -8.0k ; -26.4k / -7.4k / -2.1k |
| cut a third | hgb / mono | -43.0k / -2.7k / +2.5k ; -24.5k / -2.9k / +3.0k | -51.6k / -5.8k / +0.8k ; -45.1k / -10.0k / -1.4k | -16.6k / -7.1k / -6.0k ; -16.0k / -1.7k / -1.2k |
| cut two thirds | hgb / mono | -71.2k / -8.4k / +7.5k ; -52.4k / -14.3k / +4.0k | -83.7k / -10.9k / +4.9k ; -88.0k / -17.9k / -1.2k | -34.8k / -12.6k / -6.6k ; -17.0k / -5.8k / +0.4k |
## Reading
- With fully causal inputs NY AM before the half has NO seat: every total is negative except stop -0.75R in the last end. The big positive NY AM numbers of the morning (desk-state + opening range) were the look-ahead and are void, as already posted.
- Stop -0.75R is the only action positive over the last 13 and 8 weeks in every end (+15k to +36k), but it is negative over the full test months in two of three ends (-73.5k / -41.4k hgb): a recent-window pattern only, and a milder stop than -0.5R. No seat; a lead to watch only if it holds as the test months lengthen.
- Monotone limits do not repair NY AM the way they did NY PM; Cox, GRU and the stacks were not run here (no NY PM edge in the first place for them).
## Per book (1512Z C6): monotone, stop -0.75R, LOW, end 2025-12, test months 2026
NY_AM_PER_BOOK_CAUSAL_EXNYPM_v1.md: of 8 books, the model flags roughly half of the full stops before the half (NY-OFI 68 of 113, NY-FIB 75 of 146, NY-NODE 54 of 87, NY-EMA 20 of 28) for +77k to +107k each on the big books, and cuts winners at a cost of the same size (NY-OFI -117.6k, NY-FIB -138.1k, NY-NODE -80.2k): the net of every big book is about zero or negative.
