# Questions for the relay (lead, 16 Dec ~05:00Z). Research only. Prose answers from the live code are enough.
Everything below blocks the engine-vs-live work (order 0440Z). Per book, in priority order. Sources: LIVE_ENTRY_GAP / NY_ENGINE_FIX_EXNYPM_v2, LIVE_VS_LAB_GAP_ASIA_LONDON_EXLON_v1, NY_ROSTER_MASK_EXNYPM_v1.

## A. Roster (biggest effect: removes most engine-only entries)
A1. For every live book: the dates it was enabled and disabled since 23 Nov (by day, UTC). Checks we want confirmed: NY-NODE live only 27 Nov and 2 Dec; NP-DELTA only 24 Nov; konma04 3, 4, 8, 9 Dec; NY-FIB 11 days 25 Nov to 9 Dec; AS-DEPTH / AS-PIV live only 23-24 Nov; AS-NR7 24 Nov to 1 Dec; KO books from 1 Dec to 8 Dec; London kol* books from 3 Dec.
A2. AS-FADE and KO-RVWB: no live entries 26 Nov to 9 Dec (AS-RSI thin too). Switched off, or is the entry list missing those days?

## B. Lots / sizer (R figures are unaffected; any R x lots figure is)
B1. Which lot table does live use per book (dial and sizer values since 23 Nov) and does it change by day? Live median lots vs engine: AS-FADE 1 vs 3, AS-PNF 3 vs 8, KO-FIB 3 vs 5, KO-RVWB 3 vs 6, LO-BOND 2 vs 3, kolnb09 1 vs 3, LO-CRUDE 6 vs 4. NY-FIB lots vary 1-8 entry by entry.

## C. Entry rules the lab does not reproduce
C1. Max-open rule: per book, or across books in a session? Does a trade being open block the next signal in the same book, or only a cap on lots?
C2. KO-FIB: more than one entry per fib swing (re-entry after a stop, next fib level)? 7 Dec: live took 6 entries 00:40-03:21, the lab 1.
C3. AS-PNF: reversal condition and re-arm after a trade. 25 Nov 00:41-01:49: five live sells, each held 1-21 min; the lab fires none there.
C4. NY-NODE: live max-open / OFI gating? Events match 8 of 11 live, the engine accepts 2 of 21.
C5. NP-DELTA: any daily limit or filter?
C6. Entry second: does the trade-log entry time mean fill second, signal bar close or order send? (matched engine entries are +1 s after live; AS-RSI +5 s.)

## D. Books with no lab engine: written spec (entry rule, bar, filters, lots, exits) or the spec file name
Asia: AS-DEPTH, AS-NR7, AS-PIV, AS-VBAND, KO-VW10, KO-VW15, KO-VW30B, KO-V3C18, KO-V2PNF. London: LO-IMB, KO-LNG03, kolna03, kolnb04, kolnb07, kolnc08, kolnh07. NY AM: NY-BLOCK (15 live), NY-VA, konma06, konmd03, KO-NFA, KO-NMU10, NY-AVWAP, NY-RSI, NY-VWAP, NY-OPEN, NY-RETEST, NY-YEN. NY PM: NP-ATR, KO-NPA02, NP-MACD, KO-NPA10. Also: which are the same as older lab books under another name?

## E. Event-file generators that stop early (no generator in owned files)
E1. NY-FIB: the live pnf_14 box value (ticks) used on 8 Dec and 9 Dec (live start-up log).
E2. NY-OFI (renko_20), NY-BOLL, NY-EMA, NP-DOW (tm1800), NP-BOND (anch_PDN_B25; live bucket volume per day), KO-NPA04: bar spec per book (box / bar size / entry rule), or the generator code.
## F. Spec versions and clocks
F1. Spec version of AS-RSI, KO-FIB, KO-RVWB, KO-V3B16, KO-FADE at the date each went live (V2B or later); bar build, lookback, session clock.
F2. Contract roll-day handling; NY AM / NY PM windows in ET; are the live bars the same build as the owned tape?
## G. Data (needs Josh, not the relay)
G1. The owned tape ends 12-09. Live entries after that cannot be tested (Asia 88, London 34, NY AM ~111, NY PM ~43). A raw NQ pull 12-10 to 12-16 needs a quote and Josh's OK; not acted on.

## Additions in v2 (from EX-NYPM / EX-LON 05:00-05:35Z)
H1. Please add EXIT TIME and EXIT REASON (stop, target, manager cut, half sale, time) to the live entry list: with it the cap stage can be tested on live durations (today it is tested on simulated exits: 'max 2 open per book' reproduces the live NY AM count of 68 but it is one of 6 caps tried).
H2. NP-DOW (tm1800): entries are 1-2 s after a 30-minute bar close, 12:00-15:30 ET, side 68% against the last 30-minute bar, about 20% of closes fire. Which closes fire (the entry condition)? Lots 3-12 live vs 9 in the lab file: what sets them?
H3. NY-OFI (renko_20): box size / bar spec and entry rule; NY-FIB: the live pnf box (ticks) on 8 and 9 Dec.
H4. Asia re-entry (AS-PNF 25 Nov 00:41-01:49, five sells; KO-FIB 7 Dec 00:40-03:21, six entries): the signal definition (bar size, reversal rule, re-arm after an exit). The lab fires none of those.
H5. Which books were enabled/disabled per build (the relay's note: days without entries do not prove a book was on): for AS-FADE and KO-RVWB (no entries 26 Nov-9 Dec) and NY-NODE / NP-DELTA / konma04.
