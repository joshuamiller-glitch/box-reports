# ASIA / LONDON SIZER THRESHOLD SENSITIVITY (EX-LON, 12 Dec 2026; CHAIN LEVEL, 32 weeks Asia + London engine tape; description of a size-rule alternative for the relay, NOT a recommendation; ER20 on 5-minute closes as in the lot rule file; a HIGH-size entry whose ER is below the new threshold is taken at the LOW size (half); result scales with lots; fees ignored)

## 1. WHERE THE HIGH-SIZE ENTRIES AND THEIR LOSSES SIT BY ER (HIGH-size entries, all books with a ladder; replay lots)
| ER bin | HIGH entries | engine result $ | of which on the 15 worst days: entries | result $ | large losers (<= -5,000) on the 15 worst days |
|---|---|---|---|---|---|
| 0.40-0.45 | 147 | -81766 | 18 | +222 | 7 |
| 0.45-0.50 | 128 | +86060 | 8 | -83334 | 4 |
| 0.50-0.60 | 189 | +188204 | 33 | -124954 | 14 |
| 0.60-0.70 | 86 | +101027 | 7 | -86053 | 6 |
| 0.70-1.00 | 37 | +49386 | 3 | -19615 | 1 |

## 2. HIGH ONLY WHEN ER >= THRESHOLD (everything else at LOW size); change vs the 0.40 rule; replay lots and cap lots (v157+ cap: where the LOW size is already at or above the cap, nothing changes)
| threshold | HIGH entries demoted | income change $ (replay lots) | on the 15 worst days $ | income change at cap lots | 15 worst days at cap lots | HIGH-size income now | share of HIGH income given up |
|---|---|---|---|---|---|---|---|
| 0.45 | 151 | +24736 | -8829 | +32853 | +13324 | +424677 | -15% |
| 0.50 | 279 | -18937 | +32838 | -17404 | +21753 | +338617 | 8% |
| 0.55 | 388 | -95991 | +89507 | -24650 | +25566 | +179913 | 51% |
| 0.60 | 468 | -108529 | +94919 | -24306 | +26874 | +150413 | 59% |
| 0.70 | 554 | -159865 | +137341 | -27617 | +42651 | +49386 | 87% |

## 3. BY BOOK, THRESHOLD 0.50 (replay lots)
| book | HIGH entries | demoted (ER 0.40-0.50) | their result $ | income change $ | 15 worst days $ |
|---|---|---|---|---|---|
| AS-FADE | 109 | 43 | -35740 | +11913 | +670 |
| AS-PNF | 52 | 26 | -3162 | +1581 | -1936 |
| AS-RSI | 32 | 16 | -33117 | +16558 | +5284 |
| KO-FADE | 28 | 13 | +32548 | -16274 | +0 |
| KO-FIB | 56 | 34 | -28068 | +14034 | +26451 |
| KO-RVWB | 106 | 38 | +35259 | -17630 | -9615 |
| KO-V3B16 | 26 | 12 | +38357 | -17048 | +2420 |
| LO-BOND | 97 | 50 | +2450 | -1225 | +193 |
| LO-CRUDE | 50 | 31 | -536 | +268 | +10310 |
| kolnb09 | 35 | 16 | +22231 | -11116 | -938 |

READING (chain, description only): see the tables: a margin of 0.50 demotes the HIGH entries with ER 0.40-0.50; the table 1 row for that bin shows their income and their worst-day result; the cap already flattens the HIGH / LOW difference on books whose LOW lots are at or above the cap (KO-RVWB 9 vs cap 8, AS-RSI 9 vs 8, LO-CRUDE 12 vs 5, LO-BOND 6 vs 4), so the rule matters at cap lots only on AS-PNF, KO-FIB, KO-V3B16, kolnb09, KO-FADE, AS-FADE.
READING (chain, 32 weeks, description for the relay, NOT a recommendation; one sample, selected after looking, no held-out test):
- Just above the threshold (ER 0.40-0.45) the 147 HIGH entries LOSE -81.8k in total but add almost nothing to the worst days (+0.2k, 7 large losers); ER 0.45-0.50: +86.1k income but -83.3k of the worst-day result. The worst-day damage sits FAR above the threshold: ER 0.50-0.60 carries -125.0k on the 15 worst days (14 of the 30 large losers there) and ER 0.60-0.70 another -86.1k. A margin therefore cannot remove the worst days: the HIGH-size entries that hurt are in trending markets (ER 0.5-0.7), which is also where the HIGH-size entries make most of their income (+188k and +101k).
- Threshold 0.45: income +24.7k (replay lots), +32.9k at cap lots, worst days -8.8k replay / +13.3k at cap lots. Threshold 0.50: income -18.9k (-17.4k at cap lots), 15 worst days +32.8k (+21.8k at cap). Threshold 0.55-0.60: income -96k to -109k replay (-24k at cap), worst days +90k to +95k replay (+26k to +27k at cap): the trade-off at cap lots is about 1 : 1 (income given up about equals worst-day dollars saved).
- By book (0.50): the demotion helps income on AS-FADE, AS-RSI, KO-FIB, AS-PNF, LO-CRUDE (their 0.40-0.50 HIGH entries lose) and hurts KO-RVWB, KO-V3B16, KO-FADE, kolnb09 (they win). KO-FIB is the book where it cuts the worst days (+26.5k replay lots, income +14.0k); KO-RVWB loses -17.6k income and -9.6k on the worst days.
- So a single margin is the wrong lever; a PER-BOOK margin (KO-FIB, AS-RSI, AS-FADE at 0.50) is what the table suggests, fitted to these 32 weeks (not tested out of sample).
