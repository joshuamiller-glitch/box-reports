# ASIA_LONDON_MATCH_HONEST_EXLON_v1: the match rate, step by step, with the steps taken after seeing the misses (EX-LON; research only; lead 18:12Z)

## Reconciliation (143 vs 148)
Both are right for different files. **143 of 238** is my message at the trade-list delivery (ASIA_LONDON_TRADE_LISTS_FOR_RELAY_EXLON_v1): it already included the nightly-chain KO streams and AS-NR7 (22 of 33) but NOT the two KO-FIB engine changes (KO-FIB 13 of 27). **148 of 238** is Asia_London_book_match_v3.csv (also v2): the same files plus KO-FIB 18 of 27 (+5): Asia 96 of 165, London 52 of 73, exits within 10 / 60 s 115 / 119. EX-GATE's v7 figures are correct for v3. Steps: A 128 -> B 143 -> C 145 -> D 148 (columns below). Window 11-23 23:00 .. 12-10 06:00 UTC, builds <= v130, same book / side, entry within 61 s (that tolerance was fixed from the start).

## Per book (live entries; matches after each step; the last column says which steps were decided after seeing the misses)
| session | book | live entries | A: engine rules only | B: + nightly-chain KO streams | C: + KO-FIB no day halt | D: + KO-FIB no mxre block | roster mask (matches) | exits within 10 / 60 s | decided after seeing the misses |
|---|---|---|---|---|---|---|---|---|---|
| ASIA | AS-DEPTH | 23 | 3 | 3 | 3 | 3 | - | 2 / 2 | rule (relay: dev_follow L200 z2.0) |
| ASIA | AS-FADE | 8 | 5 | 5 | 5 | 5 | same as D (mask removes engine-only entries only) | 4 / 4 | - |
| ASIA | AS-NR7 | 33 | 22 | 22 | 22 | 22 | same as D (mask removes engine-only entries only) | 18 / 18 | stream parameters (stop 40 from relay, target 80 and lots 6 from live labels) |
| ASIA | AS-PIV | 7 | 0 | 0 | 0 | 0 | - | 0 / 0 | - |
| ASIA | AS-PNF | 19 | 19 | 19 | 19 | 19 | - | 17 / 18 | - |
| ASIA | AS-RSI | 9 | 4 | 4 | 4 | 4 | same as D (mask removes engine-only entries only) | 2 / 3 | - |
| ASIA | AS-VBAND | 1 | 0 | 0 | 0 | 0 | - | 0 / 0 | - |
| ASIA | KO-FADE | 5 | 4 | 4 | 4 | 4 | - | 3 / 3 | - |
| ASIA | KO-FIB | 27 | 13 | 13 | 15 | 18 | - | 11 / 11 | C and D |
| LONDON | KO-LNG03 | 5 | 0 | 0 | 0 | 0 | - | 0 / 0 | - |
| ASIA | KO-RVWB | 1 | 1 | 1 | 1 | 1 | same as D (mask removes engine-only entries only) | 0 / 0 | - |
| ASIA | KO-V2PNF | 1 | 0 | 0 | 0 | 0 | - | 0 / 0 | - |
| ASIA | KO-V3B16 | 2 | 0 | 0 | 0 | 0 | - | 0 / 0 | - |
| ASIA | KO-V3C18 | 7 | 4 | 6 | 6 | 6 | - | 5 / 5 | B |
| ASIA | KO-VW10 | 14 | 9 | 11 | 11 | 11 | - | 10 / 11 | B |
| ASIA | KO-VW15 | 4 | 3 | 3 | 3 | 3 | - | 2 / 2 | B (no change) |
| ASIA | KO-VW30B | 4 | 0 | 0 | 0 | 0 | - | 0 / 0 | - |
| LONDON | LO-BOND | 6 | 6 | 6 | 6 | 6 | - | 2 / 2 | - |
| LONDON | LO-CRUDE | 8 | 8 | 8 | 8 | 8 | - | 4 / 4 | - |
| LONDON | LO-IMB | 9 | 0 | 0 | 0 | 0 | - | 0 / 0 | - |
| LONDON | kolna03 | 3 | 2 | 2 | 2 | 2 | - | 2 / 2 | - |
| LONDON | kolnb04 | 6 | 2 | 2 | 2 | 2 | - | 2 / 2 | - |
| LONDON | kolnb07 | 14 | 10 | 14 | 14 | 14 | - | 13 / 14 | B |
| LONDON | kolnb09 | 9 | 6 | 9 | 9 | 9 | - | 8 / 8 | B |
| LONDON | kolnc08 | 3 | 1 | 2 | 2 | 2 | - | 2 / 2 | B |
| LONDON | kolnh07 | 10 | 6 | 9 | 9 | 9 | - | 8 / 8 | B |
| **ASIA total** | | 165 | 87 | 91 | 93 | 96 | | 74 / 77 | |
| **LONDON total** | | 73 | 41 | 52 | 52 | 52 | | 41 / 42 | |
| **Asia + London** | | 238 | 128 | 143 | 145 | 148 | | 115 / 119 | |

Columns: **A** = engine rules only: the stream the pack / K15 files give (K15 'N' files for the Asia books, FM_S070 streams for the KO books, the London live-like copy for LO-CRUDE / LO-BOND), the per-build key strings of the relay table (AS-PNF early string and no one-re-entry rule before the v41 boundary 11-29 22:00 UTC, AS-RSI lock, KO-FIB / KO-FADE strings from v61 / v63 applied back), the engine's own one-re-entry rule and 3-stops halt, no roster mask. **B** = the KO streams swapped for the nightly-chain streams (FM_S070 -> R870 / R960; EX-GATE's pointer after the stream-end gaps showed). **C** = KO-FIB without the 3-consecutive-stops day halt. **D** = C plus KO-FIB without the one-re-entry block (= v3). **Roster mask**: it removes engine entries only (AS-FADE 128 -> 9, AS-NR7 85 -> 39, AS-RSI 17 -> 9, KO-RVWB 58 -> 3 engine trades), so it changes no match count; it is LIVE-INFORMED (keeps a default-OFF entry only on a day the live log shows the book) and is not part of any number above.

## What is honestly "engine rules only"
- Asia, books with an event stream and no live-derived parameter: A = 62 of 165 (AS-PNF 19, AS-RSI 4, AS-FADE 5, KO-FIB 13, KO-FADE 4, KO-RVWB 1, KO-V3B16 0, KO-VW10 9, KO-VW15 3, KO-V3C18 4): EX-GATE's ~64 agrees to within 2. Adding AS-NR7 (22, whose stream parameters are partly live-read: stop 40 from the relay table, target 80 and the 6 base lots read from live labels / base_lots) and AS-DEPTH (3, not usable) gives 87. London: A = 41 of 73.
- Steps decided AFTER seeing the misses (do not read them as predictions): **C and D** (found by classifying the 14 KO-FIB misses; sources and caveats in ASIA_MATCH_STEP_EXLON_v1b: no day halt is documented live, the mxre exemption for KO-FIB is a proxy for the live 'ratcheted-stop only' definition); **B** (chosen after the KO streams were seen to end before the live entries; the nightly chain is the production stream builder, but it was kept because it matched better: 27 -> 38 of 45 London KO, 16 -> 20 of 25 Asia KO); the **AS-NR7 and AS-DEPTH stream parameters**; the **v41 boundary and the early AS-PNF string** (the relay table's per-build values, the boundary time read from the live build log after the AS-PNF 25 Nov gap was seen: 12 -> 18 of 19 earlier); the **roster mask** (live-informed, matches unchanged).
- Not tested out of sample: all rates are in-sample on the 23 Nov - 10 Dec window, 238 live entries, one pass; none of A..D is a forecast of the next weeks.
- Asia give-back decision for the relay: keep the published pack.
