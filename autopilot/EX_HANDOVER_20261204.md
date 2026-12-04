# EX_HANDOVER_20261204 - hand-over page for Josh and the relay (EX-FIT, 2026-12-04, research only, nothing here changes the live build)

## 1. The build today (v104 as the relay coded it) against the tested row (v102c)
v104 = v102 with NY-FIB on the corrected scale and NPA10 on its plain bracket: that is exactly the tested row v102c (exact engine, 38 months, 2023-09..2026-10): income +4,308k, worst drawdown 27.8k, worst week -19.2k, worst day -23.6k. The old "tested v102" (+4,357k / 24.4k / -15.9k) was flattered by an old-scale NY-FIB series; use v102c.
| difference between the live build and the tested row | measured cost |
|---|---|
| NY-FIB on the corrected scale (the live one) vs the old events | -1.1% income, DD +3.4k, ww -3.3k, all in 2025-11..2026-05: ALREADY IN v102c |
| NPA10 plain bracket (the relay's earlier K10J keys) | K10J cost about -3k income, DD / ww unchanged; v104 is plain = tested |
| chop (a) rule semantics: count only entries that pass later checks | 0 (identical series) |
| chop (a): sizer reductions counted in the 3 halving slots | between cap 2 and cap 4: worst ww -1.7k, DD 0, income +0.4% |
| chop (a): count rebuilt from the trade log after a restart | cannot be replayed; bounded by the same cap 2-4 range |
| Asia 15-minute delay | no-op: MX02 / N0083 start 60 min, V3B16 about 65, N0122 60 (the triggers' own warm-up) |
| NPA04 coded OFF | the tested row has NPA04 OFF too (the optional add is item 6) |

## 2. The six actions, in order of value, with the evidence level
| # | action | what the numbers say on v102c | evidence | forward weeks (11-16..12-02, partial book, 13 days) |
|---|---|---|---|---|
| 1 | V3B16 key: change the as-built G90/70 + cut15 to G50/75 + cut15 (or plain) | DD 27.8k -> 26.0k (G50/75) / 26.7k (plain); income 99.7% / 100.1%; protection on every book kept with G50/75 | THIN: the gain is one day (2026-03-25, -3.6k) - alone it fails held-out (4/10) and WF (49%); with NPA04 plain it passes (9/9, WF 64%) | G50/75 + cut15 +3.1k, lots 2 + key +4.7k; plain = as built (no change) |
| 2 | NPA10 plain bracket | same DD / ww as the K10J keys, +3k income | DONE in v104; neutral | NPA10 itself -1.3k, off +1.4k |
| 3 | BOND skip: revert candidate (skip OFF) | whole book DD 27.3k vs 27.8k, ww -17.0k vs -19.2k, income +0.2%, wd -24.0k vs -23.6k (EX-NYPM) | THIN: a ww gain, wd and DD give back; not separable from noise | not testable (no forward BOND events) |
| 4 | NY AM sizer 0.30: confirm | 0.30 = 27.8k; 0.40 = 26.7k but income -3.8% and walk-forward 31 / 19 / 0%; 0.35 = 28.5k; no longer a DD optimum on v102c, still the best income | THIN: confirm, do not move | 0.40 +1.5k forward, -14.3k in Nov 5-13: mixed |
| 5 | NY-FIB stays x2 | lots 1: DD 25.7k, income -2.4%, but one episode (2026-02), nested test no gain (ratio 1.005), 4 better / 3 worse episodes; off is worse (28.9k, -6.6%); NMA04 off / triple are cut candidates that FAIL held-out, WF and nested | NOISE for the cuts: keep x2 | NY-FIB lots 1 +1.9k forward but -4.6k in Nov 5-13; NMA04 off -3.4k, triple -2.4k: contradicted |
| 6 | NPA04 plain: optional income add | +1.2% income, DD 26.8k (-1.0k), held-out 9 / 9, luck 24, WF 69 / 88 / 100: the most validated in-sample addition | VALIDATED in-sample (alone it is the component that holds) | NPA04 x2 add -1.4k on 29 trades: weakly contradicted |
Also tested, not recommended: NY-FIB lots 1 + NMA04 off + NMD03 +1 (97.5% income, DD 24.4k): fails held-out 4/7, WF 46% and the nested test; best-of-24 joint row (triple off, skip ON, NPA04 plain, V3B16 x2: 25.9k, 99.9%): passes held-out / luck / WF but the V3B16 x2 part is the same one day; NFA x1 add (+110k, DD 24.65k): fails the knock-out and the first-half fit; every "replace NY-FIB" swap is worse (DD 32.6-38.2k).

## 3. What is NOT done or unknown
- NP-BOND, NP-DOW and V2_pnf_7_1 forward events are not rebuilt (their last events are 11-03, 11-11 and 11-08): the forward weeks omit them, and the BOND skip / dial cannot be tested forward. NP-BOND shows 0 events in 11-05..11-13: unexplained.
- LNA03 events are an approximation (88% of history reproduced), LNH07 near-exact.
- UW range forecast ends 11-12: EX-GATE says the v102 managers never read it, so no effect on the rows.
- MX02 / MX16 / N0122 as live rules vs the tested events: the engine reproduces the stored events exactly, but the relay's live implementation of these cells was not compared event by event (first-entry times are the check: MX02 / N0083 not before 19:00:01 ET, V3B16 not before about 19:05).
- Restart rebuild of the counters (chop slots, 3-stops halt, one-full-stop day cap): cannot be replayed in the research engine.
- Replica check against the relay's live logs (11-06 / 09 / 10): not completed in this session.
- Protection forms for NMA06 and NMD03 (no profit protection today): not built. L2 books (NYC17) cannot be rebuilt after 11-05.
- Forward weeks cover 11-05..12-02 with the partial book; 202612 carry and the NY PM BOND / DOW trades are missing.

## 4. The risk picture
- Planning drawdown (block-resampling of the in-sample weeks, v102c, median / p90 / p99): 12 months x1 = 31.9 / 42.6 / 52.8k; x2 = 62.0 / 84.4 / 108.1k; x3 = 93.2 / 125.6 / 161.6k; x5 = 154.9 / 209.4 / 269.2k. 6 months x1 = 27.1 / 38.7 / 51.0k; 24 months x1 = 36.5 / 45.7 / 57.5k. The historic maximum (27.8k) is the median of a one-year draw: expect a worse drawdown than the table's "tested" number within a year.
- Forward weeks (13 trading days from 11-16, same books): net -5.2k by exit day (-7.5k by entry) = 4.2nd percentile of the in-sample 13-day windows (the in-sample worst was -33.9k; 4 of 100 blocks are lower); DD 19.0k = 84th percentile. NY AM (-12.2k, 3.4th percentile) and NY PM (-6.5k, 2.3rd) are both in their bottom 4%: YELLOW FLAG for NY; Asia +15.2k and London -1.6k are normal; the worst day (12-01, -16.7k) was an Asia and London whipsaw.
- Most DD cuts tested are single-day / single-episode effects (V3B16 2026-03-25, NY-FIB lots 1 on 2026-02, NMD03 three trades): none passes the gates as a stable cut except NPA04 plain.

## 5. Open decisions for Josh (one list)
1. L2 / NYC17: not validated (the live-style build fails the knock-out) and L2 data stops at 11-05: leave out?
2. NPA04 plain: on (income +1.2%, DD -1.0k, in-sample validated, forward slightly negative) or stay off?
3. V3B16 key: keep the as-built G90/70 or move to G50/75 + cut15 (cost 0.3% income, one-day DD benefit)?
4. Scale choice: x1 (planning DD 12m p50 / p99 = 31.9 / 52.8k) or a ladder step (x2 = 62.0 / 108.1k): the income doubles, so does the drawdown.
5. NY watch: both NY sessions are in their bottom 4% for 13 days: a watch / reduction rule for NY AM (the chop rule did not help in the forward weeks: off +2.9k) or leave it as built?
6. BOND skip off / NY AM sizer: move or stay? (evidence thin; recommendation: stay).

## UPDATE (2026-12-04, late): forward numbers, NMD03 options, data gap
- Whole-book forward 11-16..12-02 (EX-GATE, entries from 11-16, exact engine on the extended store): net -6.3k, DD 19.5k WITHOUT V2_pnf_7_1 and without NP-BOND / NP-DOW; with V2_pnf_7_1 modelled (approximate): net -9.4k, DD 21.8k, worst day -14.5k (12-01). My exit-day view of the 19 built books: -5.2k, DD 19.0k = 4.2nd percentile of the in-sample 13-day windows (in-sample worst -33.9k).
- NMD03 x16 (three forward stops -11.3k, live 12-03 pair -10.3k): in-sample gates keep x16; cuts to x8 / x10 / x12 give -3.1 / -3.0 / -2.4k DD at 93.4 / 95.0 / 96.7% income and fail held-out and equal-DD WF; forward favours the cut (x8 -7.1k against -12.9k); freed lots to NMC01 / NMA06 are worse; per-trade loss keys (15 / 30 / 60 minute cuts) never act (median hold 2.3 minutes; every loss is a stop capped at 4.8k at 16 lots; 1-minute cut DD -1.6k fails the gates); one full stop per day / skip-after-stop windows lower no DD and never act forward. The stake is the only NMD03 lever: a decision for Josh (x8: -3.1k DD, -6.6% income in-sample, +5.7k forward).
- Data gap: NP-DOW / NP-BOND forward events cannot be rebuilt because the YM / ZN 1-minute data stops at 11-13 (YM) and 11-10 (ZN); a question is posted to the relay. V3C131 / V3C120 forward add rows are running at EX-GATE.

CONVENTION AND CORRECTION: every forward number in this page is net = gross - $4.84 per lot (the standard fee, same as the in-sample series), by entry date from 11-16 (exit-day gives the same 88 NY AM / 300 whole-book trades). The 0.6k gap between my first NY AM forward base (-12,244) and EX-GATE's (-12,863) was only the fee: the engine's own net_fee column charges $1.18 per lot. My earlier forward percentile statement (-5.2k, 4.2nd percentile) is replaced by: 13-day forward net -7.5k, DD 19.5k, worst day -16.9k = 3.6th percentile of the in-sample 13-day windows (NY AM -12.9k, 3.0th; NY PM -6.6k, 2.3rd; Asia +13.9k; London -1.9k).

## UPDATE 3 (2026-12-04, evening): v105 is the base (loaded 14:28Z)
- The tested row for the live build is v105 = v102c + V3B16 key G50 / 75 + cut15 R0.5: income +4,296k, DD 26.03k, ww -18.03k, wd -23.64k, L13 +447k, L26 +899k (EX_V105_BASE.md). Planning DD at x1 / x2 / x3 / x5, 12 months, median / p90 / p99: 31.4 / 41.9 / 52.4k, 61.2 / 82.7 / 105.6k, 92.1 / 125.2 / 157.8k, 153.1 / 207.2 / 264.2k (6 months x1 26.7 / 38.2 / 49.4k; 24 months x1 35.7 / 45.3 / 56.4k). Ladder DD x2 / x3 / x5 = 50.1 / 75.6 / 123.8k. Forward 11-16..12-02: v105 -4.4k (DD 20.7k) against v102c -7.5k (19.5k), partial composition (no NP-BOND / NP-DOW forward, V2 not modelled).
- Of the six relay actions: DONE in v105: (1) the V3B16 key change to G50 / 75 + cut15, (2) NPA10 plain. Confirmed as built: (4) NY AM sizer 0.30, (5) NY-FIB x2. OPEN: (3) BOND skip revert candidate (thin), (6) NPA04 plain on / off (coded OFF; in-sample the best validated add: +1.2% income, DD -1.0k, held-out 9 / 9, WF 69 / 88 / 100; forward weakly negative: Josh decides).
- OPTIONAL ADD: LNG03 x2, the London fade. In v105 (exact): ext15tr50 x2 +4,349k (+53k), DD 25.12k (-0.9k), ww -17.39k (+0.6k), wd -23.19k; plain x2 +4,340k, DD 25.00k; held-out 9 / 8, luck 28-29, WF 61-67% (above the 58% bar); on the ladder the add lowers DD by 3.4 / 4.6k at x2 / x3 (ext15tr50 x2: 46.4k vs 50.1k at x2). Forward 11-16..12-02, 15 trades: plain -1.1k, ext15tr50 +1.2k, cut5r25 -3.3k (inconclusive). Evidence level: in-sample passes the gates; forward neutral; London has no fade in the mix today. The relay needs the pack for the ext15tr50 form (bar time_m_2, tape-run feature, filters ema100 + B_heikin, bracket stop 30 / target 60, trail 0.5 / 1.0): see the LNG03 build pack requested in order 1545Z item 2.
