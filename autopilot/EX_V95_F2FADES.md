# EX_V95_F2FADES (EX-FIT, 3 Dec 2026): EX-GATE's F2PASL20 (NY AM), F2DIB240 (Asia), F2KAGI14 (London) as exact stack adds on v93 / v95

Exact TG, caps lots-scaled, events from HF_F2PASL20 / F2DIB240 / F2KAGI14 (EX-GATE's tape event files; their own 1-lot exact rows were not needed). F2DIB240: stream MF13 in the Asia joint A4 (TL3_EXF_R140_AS_A4_dib{1,2,4}_TG), 15-minute delay applied, stack cap 1,000 x (28 + lots), plain LS bracket rr 4.0 (stop 30 / target 120), same consec-3 and sizer tags; F2KAGI14: London set + stream (TL3_EXF_R140_LO_kagi{1,2,4}_TG, cap 21,600 x (14 + lots) / 14, rr 1.0); F2PASL20: NY AM extra cell (TL3_EXF_R140_NY93_pasl{1,2,4}_SN_TG, caps x L/22, 9:00-11:59 entries). % column is vs v93 income. Asia dib is only on v95 (A4 base). v95 = +4,368k / DD 28.5k / ww -17.4k / 153.2. Code r140_sets.py, r141_read.py.
```

=== on v93: +3832k DD 30.9k ww -22.8k score 124.1 ===
| row | income | % v93 | DD | worst week | worst day | L13 DD / L26 DD | score | held-out score / DD | luck |
|---|---|---|---|---|---|---|---|---|---|
| LON kagi_14 x1 | +3884k | 101.3% | 39.6k | -23.3k | -33.1k | 21.7k / 39.6k | 98.1 | 0/10, 0/10 | 1/30 |
| NY AM pasl_20 x1 | +3995k | 104.2% | 32.2k | -19.4k | -30.8k | 27.4k / 30.8k | 124.2 | 5/10, 3/10 | 18/30 |
| LON kagi_14 x2 | +3898k | 101.7% | 41.2k | -24.2k | -33.1k | 21.0k / 41.2k | 94.5 | 0/10, 0/10 | 3/30 |
| NY AM pasl_20 x2 | +4052k | 105.7% | 34.0k | -21.7k | -30.8k | 33.0k / 33.0k | 119.3 | 3/10, 1/10 | 23/30 |
| LON kagi_14 x4 | +3965k | 103.5% | 55.0k | -25.6k | -37.9k | 23.1k / 55.0k | 72.1 | 0/10, 0/10 | 8/30 |
| NY AM pasl_20 x4 | +4272k | 111.5% | 43.9k | -28.8k | -33.2k | 42.9k / 42.9k | 97.3 | 0/10, 0/10 | 21/30 |

=== on v95: +4368k DD 28.5k ww -17.4k score 153.2 ===
| row | income | % v93 | DD | worst week | worst day | L13 DD / L26 DD | score | held-out score / DD | luck |
|---|---|---|---|---|---|---|---|---|---|
| ASIA dib_240 x1 | +4495k | 102.9% | 29.5k | -18.6k | -25.6k | 25.5k / 25.5k | 152.3 | 5/10, 4/10 | 7/30 |
| LON kagi_14 x1 | +4419k | 101.2% | 32.1k | -19.9k | -27.7k | 22.2k / 27.7k | 137.6 | 3/10, 3/10 | 6/30 |
| NY AM pasl_20 x1 | +4530k | 103.7% | 33.2k | -18.7k | -27.5k | 24.2k / 25.4k | 136.4 | 2/10, 2/10 | 15/30 |
| ASIA dib_240 x2 | +4519k | 103.5% | 29.5k | -18.6k | -25.8k | 25.5k / 25.5k | 153.1 | 5/10, 4/10 | 8/30 |
| LON kagi_14 x2 | +4434k | 101.5% | 33.5k | -19.9k | -27.7k | 22.3k / 27.7k | 132.4 | 3/10, 3/10 | 7/30 |
| NY AM pasl_20 x2 | +4588k | 105.0% | 33.2k | -17.2k | -27.5k | 27.7k / 27.7k | 138.1 | 2/10, 0/10 | 24/30 |
| ASIA dib_240 x4 | +4670k | 106.9% | 30.5k | -20.2k | -26.7k | 29.1k / 29.1k | 153.0 | 4/10, 1/10 | 19/30 |
| LON kagi_14 x4 | +4500k | 103.0% | 41.8k | -22.9k | -32.5k | 24.6k / 35.2k | 107.5 | 0/10, 0/10 | 18/30 |
| NY AM pasl_20 x4 | +4808k | 110.1% | 42.4k | -23.1k | -30.1k | 37.6k / 37.6k | 113.3 | 0/10, 0/10 | 24/30 |

```
Reading: all three FAIL on both bases. London kagi_14: DD +1.2k..+26k (v93: 39.6-55.0k; v95: 32.1-41.8k), held-out 0-3/10, luck 1-18/30. NY AM pasl_20: DD +1.3k..+13.9k, worst week better at 1-2 lots (v93 -19.4k, v95 -17.2k to -18.7k) but L13 DD 24-43k, held-out 0-5/10, luck 15-24/30. Asia dib_240: DD +1.0k..+2.0k (29.5-30.5k), ww -18.6k, held-out 4-5/10, luck 7-19/30. None cuts DD; the tape plateaus do not survive the exact whole-book test with the stack caps and halts.
