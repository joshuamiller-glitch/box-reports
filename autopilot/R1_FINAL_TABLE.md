# R1 FINAL TABLE (W-OPS, 12 Dec 2026; research only; ONE PAGE): the designs side by side on the same trades
Engine: autopilot/R1_ENGINE.py (22 of the relay's 25 books on the tape; plan lots; causal state; integer lots round half up; no-target books exit at their reference distance; costs 0.242 pt per lot). Columns: largest loss, full-stop dollars (COMPLETE stop-outs only: a sell half turns a stop into a partial), days below half peak, worst day, LONGEST LOSING RUN in two labelled forms (TRADE SEQUENCE = the worst sum of consecutive losing closed trades; DAYS = the worst sum of consecutive losing trading days), MAX DRAWDOWN of the closed-trade equity, income last. The equal-income delta is design minus the cap-only frontier of the SAME trades at the design's income (positive = better: worst day, run in days, max drawdown); ABOVE = better than the frontier on worst day and max drawdown, BELOW = worse on both. "Given back" is not recomputed in this engine (n/a). EX-LON V3 applies to the Asia / London books and EX-NYPM R1' to the NY books, each with its own state, concatenated.

### A. TAPE, 12 MONTHS (9 Dec 2025 - 11 Dec 2026), 22 books, 12,766 trades

| design | largest loss | full-stop $ | given back $ | days below half | worst day | longest losing run: TRADE SEQUENCE $ | longest losing run: DAYS $ | MAX DRAWDOWN | income | equal-income delta vs cap-only: worst day / run (days) / max DD |
|---|---|---|---|---|---|---|---|---|---|---|
| BARE | -43316 | -61826890 | n/a | 44.4% | -363450 | -175500 | -829037 | 928149 | 10914694 | -57921 / -390780 / -115317 |
| CAP 10k only | -9953 | -34538979 | n/a | 40.6% | -207492 | -111600 | -336507 | 528316 | 6037917 | +0 / +0 / +0 |
| R1-core | -9953 | -16957070 | n/a | 39.7% | -141439 | -81183 | -234915 | 367719 | 4352391 | +1195 / +1677 / -13620 mixed |
| R1-core + T2 on NY AM | -9953 | -12859268 | n/a | 39.0% | -112919 | -81183 | -232307 | 323159 | 4301217 | +27885 / +1300 / +25935 ABOVE |
| R1-full (+T4) | -9953 | -14432498 | n/a | 39.0% | -139478 | -81183 | -255877 | 332615 | 4022123 | -8656 / -38547 / -10812 BELOW |
| asymmetric cap alone 12k/6k at -20k (whole-book day state) | -12048 | -33649221 | n/a | 45.1% | -141272 | -110681 | -251444 | 432970 | 5996112 | +64554 / +82564 / +90907 ABOVE |
| EX-LON V3 (Asia/London) + EX-NYPM R1' (NY) | -11763 | -10938508 | n/a | 43.9% | -111901 | -67172 | -236935 | 380365 | 4951926 | +52322 / +34677 / +32657 ABOVE |

### B. AFTER SELECTION (entries from 31 Oct 2026, KO-RVWB from 13 Nov; state carries over from the full run)

| design | largest loss | full-stop $ | given back $ | days below half | worst day | longest losing run: TRADE SEQUENCE $ | longest losing run: DAYS $ | MAX DRAWDOWN | income | equal-income delta vs cap-only: worst day / run (days) / max DD |
|---|---|---|---|---|---|---|---|---|---|---|
| BARE | -43316 | -7330736 | n/a | 56.0% | -332991 | -167342 | -460492 | 587628 | 347250 | -27203 / -140473 / -83605 |
| CAP 10k only | -9953 | -4104862 | n/a | 47.8% | -245582 | -109500 | -326094 | 417297 | 264939 | +0 / +0 / +0 |
| R1-core | -9677 | -1961712 | n/a | 40.0% | -160805 | -81183 | -233254 | 306652 | 210293 | +14493 / +5786 / -2931 mixed |
| R1-core + T2 on NY AM | -9677 | -1644032 | n/a | 31.6% | -113595 | -81183 | -230646 | 299299 | 174384 | +14460 / -56147 / -73947 mixed |
| R1-full (+T4) | -9677 | -1770487 | n/a | 38.1% | -161345 | -81183 | -254046 | 325682 | 180729 | -23563 / -66706 / -86410 BELOW |
| asymmetric cap alone 12k/6k at -20k (whole-book day state) | -12048 | -3796619 | n/a | 63.6% | -182958 | -110681 | -262766 | 339732 | 213546 | -3871 / -18391 / -28937 BELOW |
| EX-LON V3 (Asia/London) + EX-NYPM R1' (NY) | -10039 | -987837 | n/a | 50.0% | -91188 | -67172 | -127223 | 224213 | 284533 | +173166 / +220415 / +220660 ABOVE |

### C. LIVE, 23 Nov - 11 Dec 2026: the 333 live fills of the 25-book table, live lots, per-second tape paths (217 fills of books that are off in the build are not scored)

| design | largest loss | full-stop $ | given back $ | days below half | worst day | longest losing run: TRADE SEQUENCE $ | longest losing run: DAYS $ | MAX DRAWDOWN | income | equal-income delta vs cap-only: worst day / run (days) / max DD |
|---|---|---|---|---|---|---|---|---|---|---|
| BARE (live as traded) | -16420 | -454650 | n/a | 28.6% | -19945 | -38310 | -19945 | 68495 | 214695 | +0 / +0 / +0 |
| CAP 10k only | -10349 | -381144 | n/a | 35.7% | -13737 | -25618 | -13737 | 45682 | 192577 | +0 / +0 / +0 |
| R1-core | -10349 | -278092 | n/a | 50.0% | -17406 | -25618 | -17406 | 47711 | 169039 | -9850 / -9850 / -10259 BELOW |
| R1-core + T2 on NY AM | -10349 | -241231 | n/a | 50.0% | -21278 | -25618 | -21278 | 51583 | 175070 | -13158 / -13158 / -13205 BELOW |
| R1-full (+T4) | -10349 | -252709 | n/a | 42.9% | -16061 | -25618 | -16061 | 47678 | 170198 | -8397 / -8397 / -10048 BELOW |
| asymmetric cap alone 12k/6k at -20k (whole-book day state) | -12936 | -412726 | n/a | 28.6% | -23077 | -28427 | -23077 | 54311 | 187117 | -9104 / -9104 / -7391 BELOW |
| EX-LON V3 (Asia/London) + EX-NYPM R1' (NY) | -9640 | -148240 | n/a | 30.8% | -18565 | -21882 | -18565 | 38923 | 153248 | -12370 / -12370 / -4386 BELOW |

BRACKET CHECK (W-OPS, 03:29Z 12 Dec, after the EX-NYPM 03:28Z correction): R1_ENGINE.py's book constants (the BT table: session, stop, target, reference distance, plan lots, pace) were compared programmatically with the 25-row table of DIRECTIVE_20261212_0235Z.md section 1: 25 of 25 rows IDENTICAL (NP-DOW 80 / none (40 ref), NP-BOND 120 / none (120 ref), LO-BOND 120 / none (60 ref), AS-PNF 45 / none, LO-IMB 45 / none, NP-WICK 26.5 / 63 ...). The stored NY price paths run to the full relay stop (NP-DOW paths reach -80 in 10 percent of trades, NP-BOND -120 in 50 percent; the engine trims the path at its own table stop / target): so NO number in this file, R1_CAP_DIAL.md, R1_HARM_PAGE.md or R1_BY_MONTH.md used EX-NYPM's 40 / 60 path brackets and NONE needs a re-run. The rows labelled 'EX-NYPM R1'' here are MY ENGINE's implementation of his rules on the relay table, not his posted numbers (his corrected ones: 12 months 50% income | +24.7k worst day | +82.1k max drawdown; after selection 65% | +66.6k | +64.5k).
