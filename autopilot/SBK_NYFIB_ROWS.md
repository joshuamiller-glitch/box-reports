# SBK_NYFIB_ROWS (agent SBK, order 1616Z item E) 29 Nov 16:22Z

Exact engine, joint NY AM (all four books in one set). Every row except BASE carries the SBK final-set keys on the other three books: NY-VALUE XS=1.5 vote 2 of ES / RTY / YM, NY-NODE TSP=90, NY-OFI STK=30/0.25; only NY-FIB differs. NY-FIB strings: G=75/50 = give-back arm 50% of the old target, stop keeps 75% of the peak; G=75/30 = arm 30%, keep 75% (the build); KT=1 = the bracket target kept (the build has the NY-FIB target removed: "stop only"); TSP=120 = hard time stop 120 minutes. All windows from 2023-09 (the VALUE xs key needs the ES / RTY feed), base cut to the same months; fold A 2023-09..2025-03, B 2025-04..2026-10. Cell = income / max DD / worst week / give-back losers (best >= 50% of the target then a loss) / full stops per 100 trades.

VERDICT (which NY-FIB to ship):
- SHIP "G=75/50;KT=1;TSP=120" if the KT=1 choice stands. The time stop is not optional with KT=1: without it (G=75/50;KT=1) the all-months max DD is $130.0k, which is $6.0k DEEPER than the build and $17k deeper than with the time stop, and fold A DD is -$6.0k vs the build. With TSP=120 the KT=1 row has max DD $114.4k (+$9.6k vs build) and passes DD in every window (all months +$9.6k, fold A +$9.6k, fold B +$7.5k, L6M +$8.8k, L3M +$16.0k).
- Cost of KT=1: worst week. All months -$82.5k vs -$70.5k build (-$12.0k worse), fold B -$12.0k worse, L6M -$72.7k vs -$44.9k (-$27.8k worse: one week in the last 6 months; it is also the L6M max DD), fold A +$14.5k better, L3M -$0.9k. Income is the gain: +$120.2k all months vs build (+$79.0k vs the G=75/30;TSP=120 row, +$86.9k vs the SBK final set), fold B +$193.6k, L6M +$61.4k, L3M +$2.0k; fold A -$73.4k (the target kept earns less in 2023-04..2025-03).
- The lower-risk alternative is G=75/30;TSP=120 (nt) = SBK F2: income +$41.2k, DD +$11.0k, worst week +$13.2k all months, L6M +$3.1k / +$2.8k / +$2.3k, fold A worst week -$0.4k only. It beats the KT row on worst week by $25.2k and loses $79k of income. Josh said "most income with least DD": on max DD the two are equal (-$113.0k vs -$114.4k all months), so the income decides for G=75/50;KT=1;TSP=120, with the one-week L6M worst-week risk stated. If a week at -$72.7k is not acceptable, ship F2.
- Give-back losers (best >= 50% of the target then a loss): 526 (K1T), 526 (K1), 523 (F2 and SBK final), 492 (build, 2023-09..): about the same in all rows; full stops per 100: K1T 19.3, K1 19.5, F2 18.1, build 21.2 (all months).
- Bookkeeping: both new sets pass (DONE count = trade rows in all 37 months, gross recomputes exactly, no partial exits). KT=1 changes the trade chain a lot (about 1,540 build entries not taken, 1,165 new), so the income difference includes different trades, not only different exits.

| window | row | cell | gap vs BASE income / max DD / worst week | gap vs SBK final set | gap vs F2 |
|---|---|---|---|---|---|
| all months | BASE: build without loser keys | $2,171,971 / -$124,011 / -$70,496 / 492 / 21.2 | $0 / $0 / $0 | -$33,250 / -$8,254 / -$12,641 | -$41,151 / -$10,991 / -$13,166 |
| all months | SBK final set (FIB TSP=90, G=75/30 nt) | $2,205,221 / -$115,757 / -$57,855 / 523 / 17.8 | $33,250 / $8,254 / $12,641 | $0 / $0 / $0 | -$7,901 / -$2,736 / -$525 |
| all months | SBK F2 = G=75/30;TSP=120 (nt) | $2,213,123 / -$113,020 / -$57,330 / 523 / 18.1 | $41,151 / $10,991 / $13,166 | $7,901 / $2,736 / $525 | $0 / $0 / $0 |
| all months | G=75/50;KT=1;TSP=120 | $2,292,130 / -$114,381 / -$82,483 / 526 / 19.3 | $120,159 / $9,630 / -$11,987 | $86,909 / $1,376 / -$24,628 | $79,007 / -$1,360 / -$25,153 |
| all months | G=75/50;KT=1 (no time stop) | $2,249,689 / -$129,999 / -$83,858 / 526 / 19.5 | $77,717 / -$5,988 / -$13,362 | $44,467 / -$14,242 / -$26,003 | $36,566 / -$16,979 / -$26,528 |
| fold A | BASE: build without loser keys | $845,497 / -$124,011 / -$56,882 / 210 / 19.8 | $0 / $0 / $0 | $35,130 / -$8,254 / $973 | $7,900 / -$14,629 / $448 |
| fold A | SBK final set (FIB TSP=90, G=75/30 nt) | $810,367 / -$115,757 / -$57,855 / 228 / 16.3 | -$35,130 / $8,254 / -$973 | $0 / $0 / $0 | -$27,230 / -$6,375 / -$525 |
| fold A | SBK F2 = G=75/30;TSP=120 (nt) | $837,597 / -$109,382 / -$57,330 / 228 / 16.6 | -$7,900 / $14,629 / -$448 | $27,230 / $6,375 / $525 | $0 / $0 / $0 |
| fold A | G=75/50;KT=1;TSP=120 | $772,061 / -$114,381 / -$42,417 / 229 / 17.7 | -$73,436 / $9,630 / $14,465 | -$38,306 / $1,376 / $15,438 | -$65,536 / -$4,999 / $14,913 |
| fold A | G=75/50;KT=1 (no time stop) | $759,482 / -$129,999 / -$43,617 / 229 / 18.1 | -$86,015 / -$5,988 / $13,266 | -$50,885 / -$14,242 / $14,238 | -$78,115 / -$20,617 / $13,713 |
| fold B | BASE: build without loser keys | $1,326,474 / -$120,672 / -$70,496 / 282 / 22.2 | $0 / $0 / $0 | -$68,380 / -$9,449 / -$16,475 | -$49,052 / -$7,651 / -$16,549 |
| fold B | SBK final set (FIB TSP=90, G=75/30 nt) | $1,394,854 / -$111,223 / -$54,021 / 295 / 19.0 | $68,380 / $9,449 / $16,475 | $0 / $0 / $0 | $19,328 / $1,798 / -$75 |
| fold B | SBK F2 = G=75/30;TSP=120 (nt) | $1,375,526 / -$113,020 / -$53,947 / 295 / 19.1 | $49,052 / $7,651 / $16,549 | -$19,328 / -$1,798 / $75 | $0 / $0 / $0 |
| fold B | G=75/50;KT=1;TSP=120 | $1,520,069 / -$113,128 / -$82,483 / 297 / 20.5 | $193,595 / $7,544 / -$11,987 | $125,215 / -$1,905 / -$28,462 | $144,543 / -$107 / -$28,536 |
| fold B | G=75/50;KT=1 (no time stop) | $1,490,207 / -$113,128 / -$83,858 / 297 / 20.6 | $163,733 / $7,544 / -$13,362 | $95,353 / -$1,905 / -$29,837 | $114,681 / -$107 / -$29,911 |
| L6M | BASE: build without loser keys | $840,514 / -$81,522 / -$44,883 / 100 / 21.7 | $0 / $0 / $0 | -$5,990 / $828 / $1,288 | -$3,068 / -$2,766 / -$2,259 |
| L6M | SBK final set (FIB TSP=90, G=75/30 nt) | $846,504 / -$82,350 / -$46,171 / 102 / 19.3 | $5,990 / -$828 / -$1,288 | $0 / $0 / $0 | $2,922 / -$3,594 / -$3,546 |
| L6M | SBK F2 = G=75/30;TSP=120 (nt) | $843,582 / -$78,756 / -$42,625 / 102 / 19.4 | $3,068 / $2,766 / $2,259 | -$2,922 / $3,594 / $3,546 | $0 / $0 / $0 |
| L6M | G=75/50;KT=1;TSP=120 | $901,941 / -$72,684 / -$72,684 / 103 / 20.9 | $61,427 / $8,838 / -$27,801 | $55,437 / $9,666 / -$26,513 | $58,359 / $6,072 / -$30,059 |
| L6M | G=75/50;KT=1 (no time stop) | $905,180 / -$72,684 / -$72,684 / 103 / 20.9 | $64,666 / $8,838 / -$27,801 | $58,676 / $9,666 / -$26,513 | $61,598 / $6,072 / -$30,059 |
| L3M | BASE: build without loser keys | $232,825 / -$81,522 / -$44,883 / 40 / 21.7 | $0 / $0 / $0 | $30,462 / $828 / $1,288 | $32,289 / -$2,766 / -$2,306 |
| L3M | SBK final set (FIB TSP=90, G=75/30 nt) | $202,363 / -$82,350 / -$46,171 / 40 / 18.9 | -$30,462 / -$828 / -$1,288 | $0 / $0 / $0 | $1,827 / -$3,594 / -$3,594 |
| L3M | SBK F2 = G=75/30;TSP=120 (nt) | $200,536 / -$78,756 / -$42,577 / 40 / 19.0 | -$32,289 / $2,766 / $2,306 | -$1,827 / $3,594 / $3,594 | $0 / $0 / $0 |
| L3M | G=75/50;KT=1;TSP=120 | $234,818 / -$65,541 / -$45,822 / 40 / 20.2 | $1,993 / $15,981 / -$939 | $32,456 / $16,809 / $349 | $34,283 / $13,215 / -$3,245 |
| L3M | G=75/50;KT=1 (no time stop) | $238,057 / -$65,541 / -$46,768 / 40 / 20.3 | $5,232 / $15,981 / -$1,884 | $35,695 / $16,809 / -$597 | $37,522 / $13,215 / -$4,191 |

