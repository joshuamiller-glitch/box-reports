# SIZING ORDER EFFECT v2: LOW DEFINED BY THE ER AT ENTRY (EX-NYPM, 12 Dec 2026)
Supersedes the LOW definition of NYNP_SIZING_ORDER_EFFECT_EXNYPM.md (that file defined LOW by label lots below the top size). Here LOW = the trade's label lots below the top lot size AND ER(20) below the session threshold (0.30 NY AM, 0.40 NY PM), ER replicated from the 1-minute NQ close resampled to 5-minute bars labelled by open, last closed bar at or before the entry minute. Path (tape), NOT exact; 32 tested weeks, 2,890 trades, fees not scaled.
CHECKS: ER-high agrees with label-high on 98.1% of trades; LOW share by label 74.1%, by ER 72.1%, by both 72.1% (every ER-LOW trade is also label-LOW). So the redefinition changes the share by two points.

| book | trades | ER-LOW | income exact order | income relay order | relay minus exact (v2) | (v1 definition) |
|---|---|---|---|---|---|---|
| NY-NODE | 574 | 381 | +102,554 | +92,977 | -9,576 | -8,258 |
| NY-OFI | 306 | 189 | -62,016 | -70,700 | -8,684 | -9,813 |
| NY-BOLL | 85 | 59 | +1,763 | +15,593 | +13,830 | +14,218 |
| NY-FIB | 487 | 300 | +82,058 | +112,349 | +30,290 | +24,622 |
| konmc01 | 102 | 71 | +536 | -5,086 | -5,623 | -9,043 |
| NP-DELTA | 343 | 286 | +78,900 | +144,837 | +65,937 | +68,588 |
| NP-DOW | 175 | 145 | -24,887 | -43,922 | -19,035 | -15,503 |
| NP-BOND | 115 | 91 | +75,904 | +122,450 | +46,546 | +46,546 |
| EMA, konma04, NK2, NPA04 | | | unchanged | unchanged | 0 | 0 |

Session: NY AM income +239.2k exact order vs +259.4k relay order (+20.2k); worst day -29.7k vs -30.9k; 15 worst days -239.5k vs -293.6k. NY PM income +141.5k vs +234.9k (+93.4k); worst day -18.0k vs -29.0k; 15 worst days -185.0k vs -282.4k.
STABILITY (relay minus exact, first 16 vs last 16 of the 32 weeks): NY AM +9.2k / +11.1k (same sign; 56% of weeks positive). NY PM -1.3k / +94.7k: NO. The whole NY PM relay-order gain sits in the last 16 weeks and is flat to slightly negative before; 53% of weeks positive.
READ: the NY PM gain (+93k) shrinks by only 6k under the exact LOW definition, so it is not a definition artefact, but by the stability rule (sign flips between halves) it is NOT a lead: it is a recent-period effect on DELTA and BOND, and the worst days deepen by 11k (worst day) and 97k (15 worst days). NY AM is small (+20k over 32 weeks, 8 of 12 books differ) and same-signed in both halves, but its 15 worst days deepen by 54k. Neither order is priced by the exact cells except the exact one. The choice is a risk decision, not a profit lead.


SUPERSEDED NOTE (EX-NYPM, 12 Dec 19:02Z): relay directive 1915Z closed question 47: the live order is cap first (order B = the exact order). Order-A (relay order) columns in this file are retired; the exact-order columns stand. See the _v3 / _v2 files named in MORNING.md.
