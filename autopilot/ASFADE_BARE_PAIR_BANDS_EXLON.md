# AS-FADE AT 3 LOTS (BARE, LIVE) vs THE EXACT KC10 CELL (EX-LON, 12 Dec 2026; relay 1915Z: AS-FADE has NO ER half, 3 lots on every entry; the exact cell halves LOW-ER AS-FADE entries to 2 lots; chain estimate on EX-GATE's exact trade lists: each AS-FADE trade rescaled to the live lots (per-lot result x live lots), pair-halved entries 3 -> 2 live instead of 2 -> 1 / 3 -> 2 exact; path effects (stack / loss layers) ignored; the pair counts stops by price, not lots, so the ARMED NIGHTS, the dropped / halved entry counts and the timing are UNCHANGED: 31 armed of 69, 18 of the last 25)

AS-FADE entries in the exact base: 349 over 69 nights (293 with 2 lots = 84 percent, 56 with 3 lots); last 25 nights 199 entries (174 at 2 lots = 87 percent). The first-night sheets / bands built on the exact or tape AS-FADE lots (FIRST_NIGHT_EXACT_BOOK_BANDS_EXLON_v2 / v3: lots 2 / 2 / 3 median 2; FIRST_NIGHT_COMPARISON_SHEET_EXLON v1-v3: LOW 2 / HIGH 3) are wrong for the live build: expected AS-FADE lots_traded = 3 on every entry (2 after the pair half from the third counted stop).

## LAST 25 NIGHTS
| series (exact nights, AS-FADE rescaled to 3 lots) | sum | mean per night | median | p10 | p90 | worst night | negative nights | max nightly drawdown |
|---|---|---|---|---|---|---|---|---|
| C exact (cap + clip, no pair) | -9894 | -396 | -2440 | -23865 | +23658 | -35878 | 13 of 25 | 83128 |
| C live rules | -21706 | -868 | -350 | -23799 | +23399 | -40898 | 13 of 25 | 96830 |
| D exact (Sunday build, with the pair) | +29958 | +1198 | -2440 | -15201 | +24492 | -21960 | 14 of 25 | 48498 |
| D live rules (AS-FADE bare 3 lots) | +23213 | +929 | -2440 | -16403 | +24788 | -20990 | 14 of 25 | 58800 |
| pair delta D - C, exact | +39852 | +1594 | +135 | -5323 | +8724 | -23904 | 5 of 25 | 24772 |
| pair delta D - C, live rules | +44920 | +1797 | +283 | -5137 | +9778 | -24744 | 5 of 25 | 25994 |

## ALL 69 NIGHTS
| series (exact nights, AS-FADE rescaled to 3 lots) | sum | mean per night | median | p10 | p90 | worst night | negative nights | max nightly drawdown |
|---|---|---|---|---|---|---|---|---|
| C exact (cap + clip, no pair) | +90724 | +1315 | +1873 | -24552 | +28436 | -35878 | 34 of 69 | 104494 |
| C live rules | +91786 | +1330 | +1803 | -24767 | +29238 | -40898 | 34 of 69 | 106620 |
| D exact (Sunday build, with the pair) | +118240 | +1714 | -2195 | -19720 | +28436 | -34573 | 36 of 69 | 108029 |
| D live rules (AS-FADE bare 3 lots) | +123882 | +1795 | -2195 | -20205 | +29238 | -33120 | 36 of 69 | 107762 |
| pair delta D - C, exact | +27516 | +399 | +0 | -4396 | +6254 | -23904 | 10 of 69 | 24772 |
| pair delta D - C, live rules | +32096 | +465 | +0 | -4084 | +6312 | -24744 | 10 of 69 | 25994 |

READING: AS-FADE at 3 lots on every entry moves the Sunday build D by -6745 over the last 25 nights and +5642 over 69 nights (AS-FADE is a net-negative book in the recent regime: its trades lose, so larger lots lose more); the pair delta (D - C) moves from +39852 to +44920 (last 25) because the pair drops / halves 3-lot AS-FADE entries that are worth more in absolute terms; the worst night moves from -21960 to -20990; ARMED NIGHTS, counts, timing: unchanged. EX-GATE exact AS-FADE-bare KC10 cell: requested.