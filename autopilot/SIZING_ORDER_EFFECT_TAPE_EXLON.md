# SIZING ORDER EFFECT ON THE TAPE (EX-LON, 12 Dec 2026; relay question 47; chain, per-lot results of the 32-week engine tape at CAP-10k lots with the clip; ORDER A (the relay's wording) = ER half of plan, then cap, then clip: LOW = min(plan LOW, cap); ORDER B (the exact engine) = cap, then ER half, then clip: LOW = round half up of min(plan HIGH, cap) / 2; HIGH entries are identical in both; clip: KO-FIB range2 > 15, AS-RSI > 30 halves round half up)

## LOTS PER BOOK (LOW-size entries; HIGH-size identical in A and B)
| book | plan LOW / HIGH | cap | LOW lots A (relay order) | LOW lots B (exact order) | HIGH lots | LOW entries | share of entries |
|---|---|---|---|---|---|---|---|
| AS-FADE | 2 / 3 | 3 | 2 | 2 | 3 | 512 | 82% |
| AS-PNF | 9 / 18 | 11 | 9 | 6 | 11 | 247 | 83% |
| AS-RSI | 9 / 18 | 8 | 8 | 4 | 8 | 118 | 79% |
| KO-FADE | 3 / 6 | 6 | 3 | 3 | 6 | 81 | 74% |
| KO-FIB | 9 / 18 | 16 | 9 | 8 | 16 | 309 | 85% |
| KO-RVWB | 9 / 18 | 8 | 8 | 4 | 8 | 287 | 73% |
| KO-V3B16 | 5 / 9 | 8 | 5 | 4 | 8 | 76 | 75% |
| LO-BOND | 3 / 6 | 4 | 3 | 2 | 4 | 276 | 74% |
| LO-CRUDE | 12 / 24 | 5 | 5 | 3 | 5 | 178 | 78% |
| kolnb09 | 3 / 6 | 6 | 3 | 3 | 6 | 144 | 80% |

## LAST 25 SESSIONS OF THE TAPE (Asia + London)
| book / group | income A | income B | B - A | worst day A | worst day B | max drawdown A | max drawdown B | biggest single loss A | biggest single loss B |
|---|---|---|---|---|---|---|---|---|---|
| AS-FADE | -28070 | -28070 | +0 | -10040 | -10040 | 36850 | 36850 | -2820 | -2820 |
| AS-PNF | -21864 | -17467 | +4397 | -16278 | -13518 | 31615 | 26261 | -10008 | -10008 |
| AS-RSI | -23843 | -15678 | +8165 | -12434 | -8646 | 28470 | 16264 | -9679 | -9559 |
| KO-FADE | +25494 | +25494 | +0 | -6134 | -6134 | 6134 | 6134 | -4709 | -4709 |
| KO-FIB | +2595 | +4876 | +2282 | -13722 | -11938 | 22501 | 20035 | -9757 | -9757 |
| KO-RVWB | +9847 | +2069 | -7777 | -31875 | -15937 | 88646 | 57862 | -9679 | -9559 |
| KO-V3B16 | +15243 | +12548 | -2695 | -3119 | -3119 | 3342 | 3119 | -4974 | -3979 |
| LO-BOND | -11143 | -4701 | +6442 | -9954 | -5119 | 22174 | 13265 | -7260 | -4840 |
| LO-CRUDE | -15095 | -10736 | +4359 | -7336 | -7111 | 23570 | 16986 | -9049 | -8974 |
| kolnb09 | +8466 | +8466 | +0 | -3630 | -3630 | 3630 | 3630 | -3630 | -3630 |
| ALL TEN BOOKS | -38370 | -23198 | +15172 | -69974 | -44531 | 189266 | 114147 | -10008 | -10008 |

## ALL 32 WEEKS
| book / group | income A | income B | B - A | worst day A | worst day B | max drawdown A | max drawdown B | biggest single loss A | biggest single loss B |
|---|---|---|---|---|---|---|---|---|---|
| AS-FADE | -17825 | -17825 | +0 | -10040 | -10040 | 36850 | 36850 | -2820 | -2820 |
| AS-PNF | +171522 | +149653 | -21869 | -22399 | -16651 | 70359 | 51212 | -10008 | -10008 |
| AS-RSI | +88349 | +48619 | -39730 | -12434 | -8646 | 34609 | 23553 | -9679 | -9559 |
| KO-FADE | +82623 | +82623 | +0 | -6134 | -6134 | 20741 | 20741 | -5069 | -5069 |
| KO-FIB | +4459 | +4016 | -443 | -24674 | -24074 | 97638 | 91739 | -9757 | -9757 |
| KO-RVWB | +227925 | +127913 | -100012 | -33042 | -16521 | 88646 | 57862 | -9919 | -9719 |
| KO-V3B16 | +96161 | +83370 | -12791 | -11738 | -11118 | 11861 | 11217 | -9679 | -9679 |
| LO-BOND | +33705 | +35055 | +1350 | -19288 | -18991 | 51009 | 39361 | -9519 | -9519 |
| LO-CRUDE | +37428 | +24103 | -13324 | -8283 | -7111 | 39282 | 28333 | -9074 | -8974 |
| kolnb09 | -36505 | -36505 | +0 | -9090 | -9090 | 48601 | 48601 | -7319 | -7319 |
| ALL TEN BOOKS | +687842 | +501022 | -186820 | -69974 | -44531 | 189266 | 114147 | -10008 | -10008 |

## THE 15 WORST DAYS (all ten books)
Sum of the 15 worst days: A -562543, B -433932 (B - A +128611); the same 15 days in both orders: 13 of 15; worst single day A -69974 (2026-11-09), B -44531 (2026-11-09).
Share of the 15 worst days loss that comes from LOW-size entries (order A): 76%; HIGH-size: 24% (losing trades only): the order changes only the LOW-size tickets, so the worst days move by the LOW-size part.

READING: ORDER MATTERS ONLY WHERE THE CAP BINDS ON THE HIGH PLAN: KO-RVWB, AS-RSI (cap 8 < plan HIGH 18: A gives LOW 8, B gives 4), AS-PNF (cap 11: A 9, B 6), KO-FIB (cap 16: A 9, B 8), KO-V3B16 (A 5, B 4), LO-CRUDE (cap 5: A 5, B 3), LO-BOND (cap 4: A 3, B 2); kolnb09 and AS-FADE / KO-FADE are the same in both orders (the cap does not bind the HIGH plan). The exact engine order (B) gives SMALLER LOW-size tickets: less income and a smaller worst day / drawdown than the relay's wording (A).