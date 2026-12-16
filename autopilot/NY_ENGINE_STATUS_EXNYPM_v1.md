# NY_ENGINE_STATUS_EXNYPM_v1: the NY gap in one table: live entries, signal-level and engine-level match, what is missing (EX-NYPM, 16 Dec 2026; research only)

Window: 23 Nov to the engine end (NY AM 9 Dec 15:43 UTC, NY PM 8 Dec 17:56 UTC). Live = LIVE_TRADES_WITH_EXITS_RELAY_0630Z.csv (NY AM 115 entries, NY PM 42). Match = same book and side, entry within 60 s of the live fill. Signal level = the event stream replayed with ONE position per book and the live exits as slot (NY_ENGINE_FIX_EXNYPM_v4 method). Engine level = the exact engine (K15 copy, live-like rules of NY_ENGINE_LIVELIKE_EXNYPM_v1 for the books it covers; plain manager for NY-BLOCK and NY-AVWAP; the engine run for NY-BOLL / NY-EMA is the registry cell on rebuilt bars).

## NY AM
| book (live id) | live | signal level | engine level | what is missing |
|---|---|---|---|---|
| NY-FIB (L43f0cbfb) | 42 | 27 | 25 | events after 7 Dec (9 live entries; needs the live pnf box of 8 and 9 Dec), 4 signal misses, 3 blocked by the daily cap of the engine |
| NY-NODE (Le4fede95) | 11 | 8 | 8 | NODE gating spec (relay C4); 3 live entries with no signal; engine takes 74 (roster) |
| konma04 (KO_NMA04) | 11 | 10 | 10 | 1 signal miss |
| KO-NK2 | 2 | 2 | 2 | none |
| konmc01 (KO_NMC01) | 2 | 2 | 2 | none |
| konma06 (KO_NMA06) | 6 | 6 | 6 | manager keys (assumed plain) |
| konmd03 (KO_NMD03) | 4 | 3 | 3 | manager keys; 1 signal miss |
| KO-NFA | 3 | 2 | 2 | 1 signal miss; manager key gb 0.5 / 0.9 used |
| KO-NMU10 | 2 | 2 | 2 | manager keys (assumed plain) |
| NY-BLOCK (L8cfda948) | 10 | 8 | 8 | manager keys (plain used); 2 signal misses; cell rebuilt on replica days |
| NY-AVWAP (L64390867) | 2 | 2 | 2 | manager keys (plain used); registry cell reproduces both |
| NY-BOLL (L4407508c) | 3 | 1 (n 20 variant 2, selected on 3 entries) | 1 | the live cell: registry n 30 / k 1.5 / N 2 matches 1 of 3; spec fields from the relay (E bar spec) |
| NY-EMA (L39287638) | 1 | 0 | 0 | the live cell: no neighbour (48 variants) matches the one live entry; spec fields |
| NY-OFI (Lf0346d55) | 5 | 0 | no stream in the engine | OFI bar / book feature spec (relay E1 / E2): the rebuilt cell has 32 events in the window and matches none |
| NY-VA (B7bfd33b7) | 6 | no events in the window | none | spec (registry found = false); stream ends 13 Nov |
| NY-OPEN (Bf428c4a1) | 1 | no events | none | spec; stream ends 12 Nov |
| NY-VWAP (L7cc56d99) | 2 | no events | none | spec; stream ends 13 Nov |
| NY-RETEST (L8f11883e) | 1 | no events | none | spec; stream ends 12 Nov |
| NY-YEN (Lbb254083) | 1 | no events | none | spec; stream ends 9 Nov |
| total | 115 | 73 (63%) | 71 (62%) | the 47 K15 / 50 dcap-off lab-book figures are the five first rows |

## NY PM
| book (live id) | live | signal level | engine level | what is missing |
|---|---|---|---|---|
| NP-DELTA (L2c6916a5) | 3 | 3 | 3 | the live NP-DELTA limits (relay C5): engine takes 42 entries |
| KO-NPA02 (KO_PACK_NPA02x4) | 7 | 7 | 7 | manager keys (plain per the pack) |
| KO-NPA10 (KO_PACK_NPA10x2) | 1 | 1 | 1 | none |
| NP-DOW (L4bdd521a) | 11 | no events after 11 Nov | none | entry condition at the 30-minute bar closes (relay H2): not recoverable from NQ or YM returns |
| NP-ATR (L52359bf4) | 10 | no events | none | spec; stream in the engine sets, no events after Nov |
| NP-MACD (L6d238076) | 6 | no events | none | spec; stream ends 13 Nov |
| NP-BOND (L8e0bf58c) | 2 | no events after 3 Nov | none | spec and the live bucket volume per day |
| KO-NPA04 (KO_PACK_NPA04x4) | 2 | stream ends 13 Nov | none | nightly stream not built (pack names an appended source) |
| total | 42 | 11 (26%) | 11 (26%) | |

## Cross-checks on the generators
- The nightly KO streams (/mnt/l2/l2vast/_nightly/events/streams, to 9 Dec) against EX-LON's FM_S070_<id> pack streams (to 4 / 7 Dec; /mnt/l2/l2vast/_major_f/ev): the two agree on the events and differ by a constant second, FM = nightly minus 1 s (FM stamps the signal second, the nightly file signal + 1; for konma06 648 of 655 matched events differ by exactly -1 s, 6 by 0, 1 by +1). Counts in the overlap, nightly / FM: konma04 1,567 / 1,563 (to 4 Dec), konma06 660 / 656 (to 7 Dec), konmc01 686 / 686, konmd03 528 / 529, KO-NMU10 563 / 563, KO-NFA 1,086 / 1,085, KO-NK2 716 / 712, KO-NPA02 1,341 / 1,338, KO-NPA10 619 / 619; within 2 s: 98 to 100 percent of the nightly events in every book (KO-NMU10 549 of 563). Nothing differs by more than a few events; the engine runs use the nightly streams because they reach 9 Dec.
- Engine variants of the live-like copy (last-fill vs whole-trade reading of 'full stop'): identical entries.

## Files
Pages: NY_ENGINE_FIX v1 to v4, NY_ENGINE_REENTRY v2, NY_ENGINE_LESS_BOOKS v1 to v3, NY_ENGINE_BLOCK v1, ENGINE_RULES_VS_LIVE v1, ENGINE_FIX_RECIPE v1, NY_ENGINE_LIVELIKE v1 (outputs/ top level). Sets and engine outputs on serverC /mnt/l2/l2vast/_exnypm_box1/engrun.
