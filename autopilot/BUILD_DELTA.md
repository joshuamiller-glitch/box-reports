# BUILD DELTA: WHAT IS NEW vs WHAT IS ALREADY LIVE FOR THE CORE RECIPE (W-OPS, 12 Dec 2026, 04:02Z; research only; tape-level; script BUILD_DELTA.py)
## (a) ALREADY IN v157 (live today; W-OPS does not have the code: definitions below are as reported, UNCONFIRMED)
- THE FAST-MARKET CLIP: reported by EX-LON as live on KO-FIB (first entry halved when the recent range is large). The exact definition (bars vs 120 s of prints, threshold, factor, which books) is relay question 1. The tape tests use: range of the two completed 1-minute NQ bars before the fill's minute above R / 2 -> first entry x 0.5 (round half up, min 1). If the live clip is a different rule, the increments below for the clip steps change.
- The relay also says the partial / checklist / guard pieces are live: W-OPS has no definitions of them (the live exit words in the public file are Stop, Target, ExitRatchet, ReadsOut, Take, ReadsTake, Bell): ANY T1-LIKE PARTIAL ALREADY LIVE MUST BE LISTED BY THE RELAY (relay question: is there a sell-half or partial at a fraction of the stop against today; at what level; on which books?).
## (b) NEW PIECES THE RELAY MUST BUILD (CORE recipe)
1. THE DOLLAR CAP: lots = max(1, min(plan lots, floor(CAP / (stop points x 20)))), CAP = 10,000 (Josh's dial: 8k-21.6k), every book of the table (the table's stop in points; for NP-WICK the per-trade stop). Plan lots from the relay table. Integer lots, never below 1.
2. T1 SELL HALF AT -R/2 on AS-RSI, LO-CRUDE, LO-BOND ONLY: once per trade, at the first print where the open result is at or below -R/2 (long: price <= fill - R/2; short: price >= fill + R/2) sell floor(N / 2) lots of the open lots N (N >= 2); with 1 lot: move the stop to (price at that print) - R/4 on the losing side (never looser). The rest keeps its stop and target. AS-PNF: cap only. KO-FIB / KO-FADE (runners): no T1.
3. THE NY ASYMMETRIC CAP ON THE WHOLE NY DAY: NY books (AM + PM): cap 10,000 normally, 5,000 once the NY day's CLOSED result (sum of fully exited NY trades since 23:00Z, at the lots they traded, AM and PM together, no open P/L) is at or below -10,000 at the moment of the entry; same lots formula.
4. THE CLIP EXTENDED to KO-RVWB and AS-RSI (KO-FIB already has it): same rule as the live clip (whatever it is).
5. OPTIONAL: T2 stop-to-entry +1 point at best >= T/3 on NY-OFI and NY-NODE (NP-DOW off).
## (c) PIECES TO TURN OFF OR NOT BUILD
- S2 PM step-in (not supported by either engine); S3 at 8k and S4 at +50k (near no-ops exactly; the relay struck S3 and S4); the day-state half size; Shannon / fill-VWAP exits; the asymmetric whole-book day cap is NOT part of the CORE (the NY day cap is). IF v157 ALREADY HAS A DAY-STATE HALVING OR A SMALLER-ENTRY-AFTER-LOSS RULE (S3 / S4-like): RELAY MUST SAY: W-OPS cannot tell; if it exists it is kept as live unless the exact rows say otherwise (the CORE was tested without it).
## (d) THE INCREMENT OVER WHAT THE RELAY ALREADY RUNS (the clip on KO-FIB is the baseline; the live row adds NO second clip)
Equal-income delta (worst day / run / max drawdown, dollars, positive = better) is against the cap-only ladder of the same window WITH the same clip; each step adds one piece to the previous line; S0 is the book as run today (no dollar cap, plan lots, clip on KO-FIB).
### TAPE 12 MONTHS (baseline = bare book with the clip on KO-FIB, as live today; ladder = cap-only with the same clip)
| step | largest loss | worst day | max drawdown | income | equal-income delta vs cap-only ladder (worst day / run / max DD) |
|---|---|---|---|---|---|
| STEP A as live today: no cap (plan lots) + clip on KO-FIB | -43316 | -347119 | 905532 | 11076501 | -57921 / -52479 / -116352 |
| STEP B + dollar cap 10k (all books) | -9953 | -151433 | 507291 | 6181745 | +0 / +0 / +0 |
| STEP C + T1 sell half at -R/2 (AS-RSI, LO-CRUDE, LO-BOND) | -9953 | -147188 | 481566 | 6070480 | +1296 / +4268 / +14784 |
| STEP D + NY asymmetric cap 10k/5k whole NY day | -9953 | -124088 | 450381 | 5834939 | +18156 / +15290 / +22810 |
| STEP E + extend the clip to KO-RVWB, AS-RSI | -9953 | -124088 | 443073 | 5812612 | +17564 / +17653 / +27923 |
| STEP F + T2 on NY-OFI / NY-NODE (optional) | -9953 | -128168 | 368552 | 5985815 | +18073 / +36850 / +119474 |
### AFTER SELECTION (baseline = bare book with the clip on KO-FIB, as live today; ladder = cap-only with the same clip)
| step | largest loss | worst day | max drawdown | income | equal-income delta vs cap-only ladder (worst day / run / max DD) |
|---|---|---|---|---|---|
| STEP A as live today: no cap (plan lots) + clip on KO-FIB | -43316 | -269926 | 549451 | 351522 | -27204 / -161059 / -156974 |
| STEP B + dollar cap 10k (all books) | -9953 | -189524 | 314512 | 268736 | +0 / +0 / +0 |
| STEP C + T1 sell half at -R/2 (AS-RSI, LO-CRUDE, LO-BOND) | -9953 | -178931 | 290494 | 285874 | +24047 / +27627 / +43928 |
| STEP D + NY asymmetric cap 10k/5k whole NY day | -9953 | -139134 | 267480 | 333094 | +94367 / +102717 / +111629 |
| STEP E + extend the clip to KO-RVWB, AS-RSI | -9953 | -124646 | 248173 | 329776 | +107274 / +90893 / +128672 |
| STEP F + T2 on NY-OFI / NY-NODE (optional) | -9953 | -100459 | 235411 | 302589 | +115641 / +97244 / +118429 |
### LIVE 23 Nov - 11 Dec (333 fills; the live fills ALREADY contain v157: NO second clip is added; the live row of S0 is the live dollars as traded; ladder = cap-only)
| step | largest loss | worst day | max drawdown | income | equal-income delta vs cap-only ladder (worst day / run / max DD) |
|---|---|---|---|---|---|
| STEP A live as traded (v157 inside) | -16420 | -19945 | 68495 | 214695 | +4673 / +4673 / -3265 |
| STEP B + dollar cap 10k (all books) | -10349 | -13737 | 45682 | 192577 | +0 / +0 / +0 |
| STEP C + T1 sell half at -R/2 (AS-RSI, LO-CRUDE, LO-BOND) | -10349 | -13737 | 45682 | 193869 | +5012 / +5012 / +7630 |
| STEP D + NY asymmetric cap 10k/5k whole NY day | -10349 | -6195 | 37839 | 202913 | +18310 / +18310 / +26501 |
| STEP F + T2 on NY-OFI / NY-NODE (optional) | -10349 | -7386 | 37839 | 222935 | +17232 / +17232 / +27391 |

READ: (1) THE DOLLAR CAP IS THE BIG STEP (tape: worst day -347k to -151k, max drawdown 906k to 507k, income 11.08M to 6.18M; the cap-only ladder defines the zero line of the other steps). (2) OVER A CAP-ONLY BOOK WITH THE CLIP ON KO-FIB: T1 on three books adds +1.3k / +4.3k / +14.8k on the tape (+24.0k / +27.6k / +43.9k after selection; live +5.0k / +5.0k / +7.6k at no income cost live); THE NY ASYMMETRIC CAP is the biggest increment (tape +18.2k / +15.3k / +22.8k at the cumulative line, after selection +94.4k / +102.7k / +111.6k, live +18.3k / +18.3k / +26.5k); extending the clip to KO-RVWB and AS-RSI adds about nothing on the worst day (tape -0.6k, max DD +5.1k; after selection +12.9k / -11.8k / +17.0k): the CLIP'S VALUE IS KO-FIB, which already has it; T2 on NY-OFI / NY-NODE is the largest drawdown step (tape max DD +91.5k; after selection -10.2k; live +0.9k) and raises income (+0.17M on the tape). (3) IN OTHER WORDS: of the CORE the relay mostly needs to BUILD: the dollar cap and the NY asymmetric cap; T1 on three books; T2 optional; the clip extension is small. (4) CAVEATS: the exits of the no-target books are nominal in my engine; the live clip definition is unconfirmed; the live row's baseline contains whatever else v157 has (guard, partial, checklist) that W-OPS cannot see; tape not exact.
GLOSSARY (W-OPS $N): STEP A-5 are the build steps of this file (NOT the rules S2 / S3 / S4 of the earlier research, which are struck); R = the book's stop in points; cap = dollars of risk per entry; clip = half size when the last two minutes' range is above R/2; T1 = sell half at -R/2; T2 = stop to entry plus 1 point at best >= T/3; 'equal-income delta' = against a plain lower cap that makes the same income (positive = better); the worst day / run / max drawdown columns are tape; THE DRAWDOWN GAINS BEYOND THE CAP ARE TAPE UPPER BOUNDS (the exact engine does not confirm them on NY). The live exit words in the public file include Stop, Target, ExitRatchet, ReadsOut, Take, ReadsTake, Bell, Trail, GiveBack, NeverWorked, Cut, DayLoss. CAVEATS ADDED: the no-target books exit at a nominal reference distance in W-OPS's engine; 72 percent of the live fills are on older builds (v142+ is 28 percent of the Asia / London fills); on the inferred live LO-CRUDE exit T1 costs that book 22 percent of its income and the cap does not bind; the clip extension to KO-RVWB / AS-RSI is about zero in W-OPS's whole-book engine and +13.7k / +43.9k and +9.9k / +11.9k per book in EX-LON's.
