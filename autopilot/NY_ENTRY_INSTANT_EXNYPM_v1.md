# NY entry-instant decision as its own label (EX-NYPM, 13 Dec 2026; relay 1512Z C2 / lead item 3)
Label: "the trade ends in a full stop", predicted from the FIRST 20 SECONDS after the fill only (9 readings: fill latency, signed flow 5 and 20 s, print count, move at 10 and 20 s, adverse and favourable excursion, largest print) plus the entry basics (side, book, ET minute, target over stop) and the six desk-state inputs; boosted classifier; the decision is taken at the 60-second step (the first step in EX-GATE's tables), once per trade. Exact K10 table sums per FIXED training end 2025-12 / 2026-03 / 2026-06 (all test months / last 13 weeks / last 8 weeks); causal: the 20-second readings use prints up to the fill + 20 s, all before the 60-second decision; about 230 cells looked at; chain.
| session | action | dial | end 2025-12 | end 2026-03 | end 2026-06 |
|---|---|---|---|---|---|
| NYPM | cut half | LOW | -8.6k / -7.6k / -4.1k | -8.2k / -2.9k / -0.5k | -4.2k / -2.0k / -2.2k |
| NYPM | cut two thirds | LOW | -2.9k / -7.7k / -4.1k | -7.3k / -2.5k / -0.5k | -3.6k / -2.1k / -2.2k |
| NYPM | stop -0.5R | LOW | -4.7k / -4.6k / -1.9k | -12.3k / +1.8k / -0.3k | +0.1k / +1.6k / -2.2k |
| NYAM | cut half | LOW | -23.7k / -15.0k / -6.1k | -15.6k / -7.2k / +0.3k | -1.3k / -6.9k / +2.4k |
| NYAM | cut two thirds | LOW | -19.7k / -17.1k / -5.9k | -25.3k / -6.5k / +1.8k | -21.5k / -23.9k / -6.4k |
| NYAM | stop -0.5R | LOW | +11.8k / -10.9k / -3.4k | -21.1k / -17.4k / -2.2k | -3.0k / -21.4k / -0.5k |
MEDIUM is negative in almost every cell (NY PM cut half -16.5k / -22.9k / -10.3k, NY AM cut two thirds -40.2k / -85.5k). Verdict: NO READ for the entry-instant label in either session: the first 20 seconds carry no information beyond what the 60-second and later decisions already use. Not offered; no flag files.
