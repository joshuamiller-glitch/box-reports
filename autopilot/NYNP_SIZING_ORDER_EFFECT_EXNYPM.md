# SIZING ORDER (relay question 47): CAP FIRST THEN ER HALF [exact engine] vs ER HALF OF PLAN THEN CAP [relay 1815Z] (EX-NYPM, 12 Dec 2026)
CORRECTION: my SIZE_LINE_WORKED_EXAMPLES_EXNYPM.md used the RELAY order (ER half of plan, then cap). The exact engine caps first, then halves the capped size (round half up, min 1). The worked examples of NODE (LOW 9 -> 5), OFI (LOW 5), DELTA (LOW 8) and DOW (LOW 6) in that file are the relay order; the exact order is below. EX-GATE's rows are exact on the exact order.

## (1) Lots under both orders at cap 10k (cap = floor(10000 / (stop x 20)))
| book | plan HIGH / LOW | stop | cap | EXACT order HIGH / LOW | RELAY order HIGH / LOW | LOW differs? |
|---|---|---|---|---|---|---|
| NY-NODE | 18 / 9 | 90 | 5 | 5 / 3 | 5 / 5 | yes (3 vs 5): ER sizer has NO effect in relay order |
| NY-OFI | 9 / 5 | 60 | 8 | 8 / 4 | 8 / 5 | yes |
| NY-BOLL | 6 / 3 | 120 | 4 | 4 / 2 | 4 / 3 | yes |
| NY-EMA | 6 / 3 | 80 | 6 | 6 / 3 | 6 / 3 | no |
| NY-FIB | 6 / 3 | 120 | 4 | 4 / 2 | 4 / 3 | yes |
| konma04 | 3 / 2 | 60 | 8 | 3 / 2 | 3 / 2 | no |
| konmc01 | 12 / 6 | 120 | 4 | 4 / 2 | 4 / 4 | yes (ER sizer no effect in relay order) |
| KO-NK2 | 3 / 2 | 120 | 4 | 3 / 2 | 3 / 2 | no |
| NP-DELTA | 18 / 9 | 60 | 8 | 8 / 4 | 8 / 8 | yes (ER sizer no effect in relay order) |
| NP-DOW | 18 / 9 | 80 | 6 | 6 / 3 | 6 / 6 | yes (no effect in relay order) |
| NP-BOND | 12 / 6 | 120 | 4 | 4 / 2 | 4 / 4 | yes (no effect in relay order) |
| KO-NPA04 | 6 / 3 | 25 | 20 | 6 / 3 | 6 / 3 | no (cap not binding) |
Eight of 12 books differ (NODE, OFI, BOLL, FIB, konmc01, DELTA, DOW, BOND). In five of them (NODE, konmc01, DELTA, DOW, BOND) the relay order makes the ER sizer do nothing at all.

## (2) Dollar scale on my path (path (tape), NOT exact; 32 tested weeks, 2,890 NY/NP trades; HIGH = the book's top label lot size, every other trade treated as LOW at the LOW size of that order; gross scaled by lots / label lots, fees not scaled; the rare second-halved trades (DOW 5, konmc01 3) are treated as ordinary LOW, so the LOW share is slightly overstated)
LOW trades: 2,141 of 2,890 (74%). Per book: NODE 386 of 574 (67%), OFI 192 of 306 (63%), BOLL 61 of 85 (72%), EMA 102 of 113, FIB 313 of 487 (64%), konma04 227 of 282, konmc01 77 of 102 (75%), NK2 76 of 114, DELTA 288 of 343 (84%), DOW 149 of 175 (85%), BOND 91 of 115 (79%), NPA04 179 of 194.
Income, exact order vs relay order (relay minus exact):
| book | exact order | relay order | difference |
|---|---|---|---|
| NY-NODE | +101,236 | +92,977 | -8,258 |
| NY-OFI | -57,500 | -67,313 | -9,813 |
| NY-BOLL | +986 | +15,205 | +14,218 |
| NY-FIB | +93,395 | +118,017 | +24,622 |
| konmc01 | +3,956 | -5,086 | -9,043 |
| NP-DELTA | +76,248 | +144,837 | +68,588 |
| NP-DOW | -28,419 | -43,922 | -15,503 |
| NP-BOND | +75,904 | +122,450 | +46,546 |
| EMA, konma04, NK2, NPA04 | unchanged | unchanged | 0 |
Session level: NY AM income +260.4k (exact order) vs +272.1k (relay), worst day -29.7k vs -30.9k, sum of 15 worst days -226.6k vs -290.2k. NY PM income +135.0k vs +234.6k, worst day -18.0k vs -29.0k, 15 worst days -183.2k vs -282.4k.

READ: the relay order puts the LOW trades (about three of four entries) at larger lots, so it earns more when the LOW trades make money (DELTA, BOND, FIB, BOLL) and loses more when they lose (OFI, DOW, konmc01, NODE). On this tape it adds +11.7k on NY AM and +99.6k on NY PM, but the worst days deepen (NY PM worst day -18.0k -> -29.0k, 15 worst days -100k worse; NY AM 15 worst days -64k worse). Per worst-day dollar it is not a free gain: the ER sizer is the risk reducer, and in the relay order it vanishes on five books. The dollars are tape and live-label-based; EX-GATE's cells use the exact order, so the exact order (cap first, then half) is what the box has been priced on. If the code uses the relay order, EX-GATE's dollars no longer apply to it. The sign of the NY PM difference rests on DELTA (+68.6k) and BOND (+46.5k), both sensitive to the LOW definition: a lead, not a result.


SUPERSEDED NOTE (EX-NYPM, 12 Dec 19:02Z): relay directive 1915Z closed question 47: the live order is cap first (order B = the exact order). Order-A (relay order) columns in this file are retired; the exact-order columns stand. See the _v3 / _v2 files named in MORNING.md.
