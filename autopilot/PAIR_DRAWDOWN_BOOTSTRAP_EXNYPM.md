# PAIR DRAWDOWN BOOTSTRAP AND WL05 DRAWDOWN (EX-NYPM, 12 Dec 2026; DESCRIPTION; max drawdown = largest peak-to-trough fall of the cumulative series (per-night for the pair, per-week for WL05); BOOTSTRAP: circular blocks of 5 nights (4 weeks), the SAME resampled blocks for base and variant (paired), 10,000 resamples; the difference = max DD base - max DD variant (positive = the variant cuts the drawdown); P(cut) = share of resamples with a positive cut; the resampling keeps local order inside blocks but mixes block order: the max DD of a resampled path is a bootstrap quantity, not the observed one)

## PAIR on KC10 (cap 10k + live clip: the Sunday base), 69 nights (2026-09-01 to 2026-12-09)
| period | nights | income base | income pair | pair - base | max DD base | max DD pair | DD cut observed | bootstrap 90% interval of the DD cut | P(DD cut > 0) |
|---|---|---|---|---|---|---|---|---|---|
| ALL | 69 | +90724 | +118240 | +27516 | 104494 | 108029 | -3535 | -18764 to +78593 | 0.77 |
| first 44 nights | 44 | +100618 | +88282 | -12336 | 104494 | 108029 | -3535 | -22465 to +13547 | 0.43 |
| last 25 nights | 25 | -9894 | +29958 | +39852 | 83128 | 48498 | +34630 | -2688 to +95948 | 0.94 |

## PAIR on PLAIN K10 (no clip), 69 nights (2026-09-01 to 2026-12-09)
| period | nights | income base | income pair | pair - base | max DD base | max DD pair | DD cut observed | bootstrap 90% interval of the DD cut | P(DD cut > 0) |
|---|---|---|---|---|---|---|---|---|---|
| ALL | 69 | +76542 | +123029 | +46487 | 123901 | 115405 | +8496 | -19132 to +102116 | 0.79 |
| first 44 nights | 44 | +111085 | +93836 | -17249 | 111869 | 115405 | -3536 | -27073 to +12894 | 0.39 |
| last 25 nights | 25 | -34543 | +29193 | +63736 | 113368 | 50096 | +63272 | -7516 to +121260 | 0.92 |

## WL05 (BE0 exact weekly rows) on NODE and OFI: max drawdown of the cumulative WEEKLY series (32 sampled weeks sorted by date: they are not contiguous, so the drawdown is a drawdown of the sampled weeks, not of the calendar)
| book | max DD base (weekly) | max DD with WL05 | cut observed | bootstrap 90% interval (block 4 weeks) | P(cut > 0) | first 16 weeks cut | last 16 weeks cut |
|---|---|---|---|---|---|---|---|
| NY-NODE | 23936 | 18956 | +4980 | -449 to +15385 | 0.93 | +4980 | +8661 |
| NY-OFI | 88282 | 69152 | +19130 | -3710 to +26181 | 0.85 | +6590 | +7541 |
| NY-BOLL | 17966 | 19886 | -1920 | -3810 to +4698 | 0.52 | -1920 | +0 |
| NP-DOW | 72313 | 68124 | +4189 | -2840 to +24091 | 0.83 | +2030 | +7396 |
| NP-DELTA | 48946 | 49816 | -870 | -10577 to +2880 | 0.21 | -1810 | -4520 |

READ: see tables: a positive cut with P(cut > 0) high and the same sign in both periods is the robust claim; income effects that live in one period only are regime-dependent. The weekly WL05 drawdown is coarse (a week is the unit).