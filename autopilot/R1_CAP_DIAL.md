LEAD DECISION 12 Dec: THE WHOLE-BOOK ASYMMETRIC DAY CAP (12k / 6k at -20k, state across all books) IN THIS FILE IS RESEARCH ONLY: NOT IN THE BUILD. THE BUILD HAS NO DAY-STATE CAP FOR ASIA / LONDON; FOR NY THE OPTION IS EX-NYPM'S NY-DAY CAP 10k / 5k AT -10k (worst-day option). CAP-DIAL LABEL: this file = the whole-book asymmetric cap, plan lots, nominal exits, 22 books (10k / 5k keeps 47 percent of bare income); JOSH_DECISIONS.md = the CORE recipe (flat 10k for Asia / London + NY day cap 10k / 5k + clip + T1 on three books; 10k keeps 53 percent; with LO-CRUDE on its inferred live exit 59 percent). The two tables are different designs, not different engines.

# R1 CAP DIAL (W-OPS, 12 Dec 2026; research only)

## (2) THE CAP DIAL FOR JOSH: the asymmetric cap (base cap, the low leg = half the base once the trading day's closed result is -20k or worse), objective columns first, income last


### TAPE 12 MONTHS (22 books, plan lots)

| design | largest loss | full-stop $ | days below half | worst day | longest run (days) | max drawdown | income | income kept vs bare |
|---|---|---|---|---|---|---|---|---|
| BARE | -43316 | -61826890 | 44.4% | -363450 | -829037 | 928149 | 10914694 | 100% |
| flat cap 10k | -9953 | -34538979 | 40.6% | -207492 | -336507 | 528316 | 6037917 | 55% |
| asym 8.0k / 4.0k at -20k | -8024 | -23641370 | 42.9% | -90540 | -175719 | 303246 | 4149547 | 38% |
| asym 10.0k / 5.0k at -20k | -9953 | -29237969 | 43.8% | -120132 | -219333 | 379216 | 5083914 | 47% |
| asym 12.0k / 6.0k at -20k | -12048 | -33649221 | 45.1% | -141272 | -251444 | 432970 | 5996112 | 55% |
| asym 15.0k / 7.5k at -20k | -14477 | -39116430 | 45.1% | -163572 | -292826 | 517273 | 6995611 | 64% |
| asym 21.6k / 10.8k at -20k | -21687 | -49078900 | 45.6% | -219629 | -412191 | 673168 | 8746972 | 80% |

### AFTER SELECTION (entries from 31 Oct 2026, KO-RVWB from 13 Nov)

| design | largest loss | full-stop $ | days below half | worst day | longest run (days) | max drawdown | income | income kept vs bare |
|---|---|---|---|---|---|---|---|---|
| BARE | -43316 | -7330736 | 56.0% | -332991 | -460492 | 587628 | 347250 | 100% |
| flat cap 10k | -9953 | -4104862 | 47.8% | -245582 | -326094 | 417297 | 264939 | 76% |
| asym 8.0k / 4.0k at -20k | -8024 | -2686028 | 50.0% | -115551 | -175284 | 232781 | 197119 | 57% |
| asym 10.0k / 5.0k at -20k | -9953 | -3292877 | 54.5% | -153480 | -221353 | 296249 | 219795 | 63% |
| asym 12.0k / 6.0k at -20k | -12048 | -3796619 | 63.6% | -182958 | -262766 | 339732 | 213546 | 61% |
| asym 15.0k / 7.5k at -20k | -14477 | -4403970 | 65.2% | -213595 | -306413 | 404407 | 206417 | 59% |
| asym 21.6k / 10.8k at -20k | -21687 | -5706054 | 65.2% | -305419 | -432571 | 575895 | 188961 | 54% |

### LIVE 23 Nov - 11 Dec 2026 (the 333 live fills of the table books; live lots; gross dollars)

| design | largest loss | full-stop $ | days below half | worst day | longest run (days) | max drawdown | income | income kept vs bare |
|---|---|---|---|---|---|---|---|---|
| BARE (live as traded) | -16420 | -454650 | 28.6% | -19945 | -19945 | 68495 | 214695 | 100% |
| flat cap 10k | -10349 | -381144 | 35.7% | -13737 | -13737 | 45682 | 192577 | 90% |
| asym 8.0k / 4.0k at -20k | -8408 | -346095 | 35.7% | -8882 | -8882 | 39632 | 180832 | 84% |
| asym 10.0k / 5.0k at -20k | -10349 | -381144 | 35.7% | -18773 | -18773 | 45682 | 187540 | 87% |
| asym 12.0k / 6.0k at -20k | -12936 | -412726 | 28.6% | -23077 | -23077 | 54311 | 187117 | 87% |
| asym 15.0k / 7.5k at -20k | -15523 | -445583 | 28.6% | -27893 | -27893 | 61533 | 191517 | 89% |
| asym 21.6k / 10.8k at -20k | -16420 | -454653 | 28.6% | -26783 | -26783 | 66618 | 205903 | 96% |

## (2b) THE RUNNER LINE ROW: asymmetric cap 15k / 7.5k at -20k with the runner books (target >= 2 x stop: KO-FIB, KO-FADE) NEVER tightened (held at the base cap)
| window | largest loss | full-stop $ | days below half | worst day | longest run (days) | max drawdown | income | income kept vs bare | equal-income delta vs cap-only (worst day / run / max DD) |
|---|---|---|---|---|---|---|---|---|---|
| TAPE 12 MONTHS | -14477 | n/a | 44.4% | -190954 | -349531 | 538477 | 7236831 | 66% | +51156 / +39881 / +102553 |
| AFTER SELECTION | -14477 | n/a | 63.6% | -240977 | -363118 | 474847 | 248575 | 72% | -17115 / -62834 / -91029 |
| LIVE 333 | -15523 | n/a | 28.6% | -27893 | -27893 | 61533 | 191517 | 89% | -10388 / -10388 / -9829 |
Round 4 of this row (R4_runner15.py): date-shifted states k = 1 / 2 / 5 / 10 / 20 lose the tape gain (+/-8k on the worst day, run -265k at k = 20); random tightening at the same 31% rate: the design better in 99% / 90% / 99% of 100 draws; bootstrap (500 week resamples) worst day +56k (+38k..+86k, positive in 100%), run +54k (-17k..+122k, 89%), max drawdown +61k (-43k..+188k, 81%): the tightest interval of the forms tested; AFTER SELECTION and LIVE it is BELOW the frontier.

BRACKET CHECK (W-OPS, 03:29Z 12 Dec, after the EX-NYPM 03:28Z correction): R1_ENGINE.py's book constants (the BT table: session, stop, target, reference distance, plan lots, pace) were compared programmatically with the 25-row table of DIRECTIVE_20261212_0235Z.md section 1: 25 of 25 rows IDENTICAL (NP-DOW 80 / none (40 ref), NP-BOND 120 / none (120 ref), LO-BOND 120 / none (60 ref), AS-PNF 45 / none, LO-IMB 45 / none, NP-WICK 26.5 / 63 ...). The stored NY price paths run to the full relay stop (NP-DOW paths reach -80 in 10 percent of trades, NP-BOND -120 in 50 percent; the engine trims the path at its own table stop / target): so NO number in this file, R1_CAP_DIAL.md, R1_HARM_PAGE.md or R1_BY_MONTH.md used EX-NYPM's 40 / 60 path brackets and NONE needs a re-run. The rows labelled 'EX-NYPM R1'' here are MY ENGINE's implementation of his rules on the relay table, not his posted numbers (his corrected ones: 12 months 50% income | +24.7k worst day | +82.1k max drawdown; after selection 65% | +66.6k | +64.5k).
