# Source-audit issue table, box side (page-safe version)
Status: PRELIMINARY, WEAK, audited: no. Research only; no production change. Points and contracts only. 'Build items 1 to 5' means the five items numbered in the review of the research build; line numbers and source details are not repeated here. Each item: evidence from the research engine and files, status, impact on the benchmark conclusions, the outstanding simulation test for the relay, the proposed correction.

## 1a MNQ partial-entry protection (protective stop after a partial fill of the micro entry)
- Evidence: not on the box: NT8 source and SIM only; the research lane ledger has no order-level fill states
- Status: UNRESOLVED
- Impact on benchmark conclusions: none on net conclusions; the lane rows assume full fills and stops from the fill
- Outstanding SIM test (relay): relay: SIM trace of 1 of 4 filled, delayed remainder, cancelled or rejected remainder, lost cancel acknowledgement, late fill during close; report seconds and contracts unprotected for each
- Proposed correction: requires relay source or NT8 SIM; remedy to be proposed and SIM-tested by the relay (stop on the filled quantity at once, resized on each fill)

## 1b NQ delayed cancel and double fill during the close fallback
- Evidence: not on the box
- Status: UNRESOLVED
- Impact on benchmark conclusions: the benchmark assumes the cancel round trip completes and one market order closes the position (convention c); no double-fill state is modelled
- Outstanding SIM test (relay): relay: SIM test of a delayed cancel acknowledgement followed by the close, count positions left open or doubled
- Proposed correction: requires relay source or NT8 SIM

## 2 TARGETLESS BOOKS (AS-PNF, NY-NODE first; also NY-OFI, NP-DOW, NP-BOND, LO-BOND = keep-target 0 in the relay key table as coded)
- Evidence: replay engine: production reconstruction leaves these six books without a resting target (zero target exits in its ledger); E4 and bare IMPOSE the bracket target on them (AS-PNF 227 of 495 E4 trades exit at the target, NY-NODE 914 of 1,225). At production lots the six books earn 4.15 gross per contract in E4 (62,874 net) against 1.41 in the production reconstruction (15,291 net); the 15 fixed-target books 5.60 against 1.70
- Status: CONFIRMED (engine behaviour); the live key table list UNVERIFIED
- Impact on benchmark conclusions: the E4 and bare rows are NOT like for like with production on these books (a target production does not have); the E4-versus-production gap on the six books is not an exit-technique difference alone; the E4 specification says the bracket stays on every book
- Outstanding SIM test (relay): relay: confirm per book that the live order set has no target (AS-PNF, NY-NODE) and list the exits that remain; the adaptive analyst: peak give-back by group
- Proposed correction: report E4 and bare rows with a no-target variant for these six books (E4 without the target, remaining exits: stop, scratch, cut, session end) before any claim that E4 beats production on them; not run yet

## 3 TREND (TrendBlock 3 and 15 minute settings, exemptions, overrides, swing-trendline voters, micro signals)
- Evidence: the replay engine has NO TrendBlock and no trendline filter; the candidate signals are the rows of the chain table (21,118 signals to 2026-10-16), IDENTICAL in production reconstruction, E4 and bare; the chain table carries layers 2, 4 to 10 (clip, chop, books-agree cut, quiet-day, late entry, zone) and no trend column; whether the signals already embed a trend block is UNVERIFIED. Entries by style on identical days (production lots): traded 16,006 production reconstruction, 13,781 E4, 13,756 bare; the difference is eligibility from longer holds: book busy blocks 772 (production reconstruction), 2,341 (E4), 2,346 (bare); agree blocks 765, 1,284, 1,313
- Status: UNRESOLVED (filter presence); CONFIRMED (identical candidate lists, hold-length eligibility effect)
- Impact on benchmark conclusions: if the live TrendBlock removes entries, ALL rows contain trades the live build would not take; E4 and production would be affected equally only if the filter sits in the signals; E4 trades 2,225 fewer entries than production because positions are held longer (stop, target or session end only), which shifts its income through eligibility, not through the exits
- Outstanding SIM test (relay): relay: with TrendBlock on, log per signal the TrendBlock decision and exemption for one SIM week and compare with the chain candidates; confirm per-book routing and whether E4 disables only structural trailing exits
- Proposed correction: run the benchmark with the TrendBlock decision per signal once the relay supplies the per-signal log; until then label every row as without TrendBlock

## 4a EQRISK25 ROUNDING (build: nearest, halves up; E4 specification and benchmark: floor)
- Evidence: the simulator uses FLOOR: max(1, floor(140.625 / S)) in all D8BENCH v2 / v2b / v3 rows; the earlier pre-D8BENCH rows (risk140, r33, r40) used nearest and are superseded; floor and nearest differ on six books: KO-FIB (stop 30: 4 against 5), KO-NPA04 (25: 5 against 6), NP-DOW and NY-EMA (80: 1 against 2), LO-CRUDE and NY-NODE (90: 1 against 2); same for the other 15 books (stops 45, 60, 65, 120). Re-run E4 equal-risk 25 (touch1, delay 1.0 s, flatten c): FLOOR 76,505 / closing drawdown 4,008 / worst week -2,961; NEAREST 81,147 / 4,363 / -3,048 (+6.1 percent net, +8.9 percent drawdown); bare 76,458 / 4,503 / -3,086 against 80,850 / 4,971 / -3,195; production reconstruction 21,502 / 1,901 / -1,284 against 22,248 / 2,026 / -1,441
- Status: CONFIRMED (simulator floor; build nearest per the review, UNVERIFIED by the box)
- Impact on benchmark conclusions: every equal-risk row (equal-risk 25, 33, 40 ladders, the owner Income Stability configuration) depends on the rule: nearest gives about 6 percent more net and 9 percent more drawdown for E4; conclusions by ordering of E4 against bare and production do not change
- Outstanding SIM test (relay): relay: confirm the live rounding and the stop used for sizing (120 / 25 / 120 for the three books)
- Proposed correction: make the research rows and the build use the SAME rule: if live is nearest, re-issue the equal-risk rows with nearest (numbers above); if live is floor, correct the build; label both until fixed

## 4b HALF and the fast-market clip
- Evidence: simulator f50 = round half up of 0.5 x lots after the per-entry risk cap AND the fast-market clip (the chain column lots_after2c; the clip fires on 13.2 percent of AS-RSI entries and 30.7 percent of KO-FIB entries), then every later cut applies (NY AM opposite-stop halving, books-agree x 0.667, NP-DOW quiet half, late entry, chop, zone). The build skips the clip (review): reading it as half of the pre-clip lots, E4 f50 would be 136,751 / 5,290 / -3,719 against 134,807 / 5,125 / -3,883 (+1.4 percent net) and production reconstruction 39,576 against 39,859 (-0.7 percent)
- Status: CONFIRMED (simulator applies the clip); the build reading UNVERIFIED
- Impact on benchmark conclusions: small (about 1 percent of net); concentrated on AS-RSI and KO-FIB entries
- Outstanding SIM test (relay): relay: confirm that HALF skips the clip and which later cuts still apply
- Proposed correction: align the research f50 with the build or the reverse; lots by book and route in the lots file

## 4c MNQ sizing
- Evidence: the lane ledger sizes micro contracts as share x 5,625 / stop with NEAREST rounding (halves up), minimum 1, in 92 percent of rows (floor in 23 percent: the rows where they coincide count in both; the remaining 8 percent follow neither rule: UNVERIFIED cause); no micro costs; no link to the NQ allocation
- Status: CONFIRMED (92 percent) / UNRESOLVED (8 percent)
- Impact on benchmark conclusions: the lane rows assume the lane sizing and are additive (separate ledger); MNQ costs absent
- Outstanding SIM test (relay): relay: confirm the micro rounding and the share by session; supply live micro fills
- Proposed correction: state the lane rounding in the dictionary (done: unverified list); re-run when the relay confirms

## 5a SCOPE: 21 books against all enabled books (33 enabled, 12 deferred), voter skip and gates, missing management components
- Evidence: scope table file: every benchmark row includes the 21 chain books only; committees absent; checklist only as one build in the production reconstruction; the voter skip as worded (London 3, NY AM 3, NY PM 4) and the gated-books rule are NOT implemented (nine paper books inside the books-agree step only); TrendBlock absent
- Status: CONFIRMED
- Impact on benchmark conclusions: all benchmark conclusions are for the 21-book chain without those components; the E4-versus-production comparison omits committees and the voter skip on both sides
- Outstanding SIM test (relay): relay: list the 33 enabled books and which of them are in the chain table
- Proposed correction: keep the scope table beside every headline; add the 12 books only if their ledgers are delivered

## 5b STARTUP DEFAULTS, simulation-only check, unknown selector fallback (as in the review)
- Evidence: not on the box
- Status: UNRESOLVED
- Impact on benchmark conclusions: none
- Outstanding SIM test (relay): relay: print the effective settings at startup in SIM and in a non-simulation mode; test an unknown selector and report the fallback; confirm that the simulation check covers every mode and not only adaptive SIM
- Proposed correction: requires relay source or NT8 SIM; in the research build the runner refuses unknown settings (no silent fallback) and says no live link exists

## Affected historical comparisons

- every equal-risk row (equal-risk 25 / 33 / 40 ladders, owner Income Stability configuration, E4 / bare / production reconstruction, frontier rows built on them): rounding floor (simulator) against nearest (build, per review). Size: E4 equal-risk 25: 76,505 -> 81,147 (+6.1 percent), closing drawdown 4,008 -> 4,363; bare 76,458 -> 80,850; production reconstruction 21,502 -> 22,248; 33 and 40 rows not re-run.
- every f50 row (E4, bare, production reconstruction, ladders at f50 and the 25 to 80 percent rows): fast-market clip skipped by the build HALF. Size: E4 f50 134,807 -> 136,751 (+1.4 percent), drawdown 5,125 -> 5,290; production reconstruction 39,859 -> 39,576.
- E4 / bare against production reconstruction on AS-PNF, NY-NODE, NY-OFI, NP-DOW, NP-BOND, LO-BOND: the replay gives them a bracket target in E4 and bare; production has none. Size: six-book net at production lots E4 62,874 against production reconstruction 15,291 (4.15 against 1.41 gross per contract); the milestone tables (architectures C to F against A and B), the retention-rule rows and the matched-income table carry the same difference.
- all NQ rows (every published level): TrendBlock or trendline entry filter if present in the live build and not already inside the chain candidate signals. Size: not measurable until the per-signal TrendBlock log exists; label all rows without TrendBlock.
- entry counts: production reconstruction 16,006 against E4 13,781 and bare 13,756 at production lots: eligibility from hold length (book busy and agree blocks). Size: 2,225 fewer E4 entries than production on identical candidates; the E4-versus-production income comparison includes this eligibility effect.
- micro lane rows (combined rows, cost sensitivity): lane rounding and costs unverified. Size: 8 percent of lane sizes follow neither rounding rule; micro costs absent.
- all rows: 21 of 33 enabled books; committees, voter skip as worded, gated books, 12 deferred books absent. Size: not measurable.
