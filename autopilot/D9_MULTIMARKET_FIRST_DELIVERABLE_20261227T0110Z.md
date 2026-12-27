# D9 multi-market discovery: first deliverable (stage 1), version 20261227T0110Z

Research only; points and ticks only; public file: no currency, no personal identifiers, no hosts, no paths, no agent names. Every row is an ESTIMATE from delivered files (file id beside each fact); 'pending' where no file holds the figure. Grade WEAK throughout. No expensive run has been started for this programme beyond the generic ES grid that was already running; no ES result has been read.

## Answer 1. Exactly which instruments do we own data for?
Inventory file 2b29f78a (39 rows: 28 held, none omitted, 11 not held).

| Tier | Instruments | Data | Coverage |
|---|---|---|---|
| Order-by-order tables (trade side, bid and ask each second and at 100 ms, 10 book levels each side with order counts) | NQ, ES, RTY | 1-second, 100 ms, 1-minute and tape tables | NQ 2023-02-01 to 2026-11-05; ES and RTY 2023-08-01 to 2026-10-30 |
| 1-second bars with volume, no trade side | ZN, CL, GC | 1-second bars | 2023-02 to 2026-10-12 |
| 1-minute bars only | YM, ZB, ZF, ZT, NKD, 6E, 6J, 6A, 6B, 6C, SI, PL, HG, NG, HO, RB, ZC, ZS, ZW, LE, HE (21) | 1-minute bars with volume | 2013-01-02 to 2026-10-16 (13.8 years); gaps 18 to 133 weekdays |
| Excluded from search | MBT | bars from 2026-10-12 | under 2 years |
| NOT HELD (nothing is bought) | UB, ZQ, SR3, 6S, 6N, 6M; micro index futures as separate series; BTC bars (earlier results exist, raw bars not located); ZL, ZM, KC, CC, CT, SB, VX | each row says what would be needed | none |

Correction to the owner's list: SI, NG, 6B, ZT and ZF are held (1-minute bars from 2013). Roll handling: continuous front contract as delivered, no adjustment (37 to 250 contract changes). Round-trip cost is a convention of 2 ticks for every instrument except NQ (not measured elsewhere). Scheduled-event data: 562 US scheduled releases, Treasury auctions, central-bank speeches and earnings, 2024-10-01 to 2026-12-23; a volatility-index history is held. Level-1 displayed size and spread by session are in the inventory for NQ, ES and RTY (the NQ figures look unusual and are not used for capacity until checked).

## Answer 2. Which have been researched as directly traded markets?
Prior-work audits: files 0e2d0654 (relative-value and carry), 2ab5ec87 (events and families), 357d37f9 (transfer and predictor use). Rule used for 'completed': the instrument's own series generates the signal and is traded, with a family-level null over a grid of at least 5 qualifying cells.

| Instrument | Families in the 1,763 table | Own-signal (sweep study 8 x 108 cells, plus Phase II outright 2) | Pair / spread leg | New 1-second families |
|---|---|---|---|---|
| ES | 50 | 10 | 40 | 12 |
| RTY | 46 | 10 | 36 | 8 |
| YM | 44 | 8 | 36 | 0 |
| ZN | 48 | 10 | 38 | 6 |
| ZB | 16 | 8 | 8 | 0 |
| GC | 34 | 10 | 24 | 4 |
| CL | 16 | 10 | 6 | 6 |
| 6E | 22 | 10 | 12 | 0 |
| 6J | 38 | 10 | 28 | 0 |
| ZT, ZF, UB, SI, NG, 6B and the other held instruments | not found in any held file | none | none | none |

Note: the Phase II outright own-signal families are first builds that the registry marks void (1-tick builds); the sweep-rejection study is the completed part. All figures are counts of families and cells, not results.

## Answer 3. How thoroughly has each been investigated?
- Thorough enough to say 'nothing passed': none. No non-NQ family passes the adjusted test over the 1,763 families (smallest family p 0.092 for RTY to 0.999 for ZB); only one positive-mean family has an owner p below 0.05 (YM, p 0.028); the non-NQ families are mostly negative after a one-unit cost.
- Pair / spread research (13 pairs, 8 families each, 5 with a dispersion-gated variant): no pair passes BH or BY; NQ-ES, NQ-RTY and ES-RTY have valid 1-second builds; the other builds are void first builds. Tape re-pricing of three pair cells (ES, RTY, GC) shows each equal to the NQ momentum benchmark (excess +0.55, +4.37 and +0.57 NQ-notional points, intervals including zero except RTY's lower bound 0.12).
- Detection power per instrument: not measured before this programme; the power table is by pattern and stage (cell stage about 1.2 points per trade at 5 trades a week; adjusted pool of 100 about 3.6). Restated per instrument in answer 7.

## Answer 4. Which received only transferred NQ strategies?
- Transferred NQ rules (Phase II transfer test): ES (edge about a fifth of NQ), RTY (near nothing), cost-eaten; the source file is not held by the workers; relay figures.
- Predictor only (inputs to NQ decisions): ES, RTY, YM, ZN, GC, CL (state tables, correlation-break gates, feature scans: no result above the null).
- Transferred and superficial: YM (minute-bar window table, no tape on the box); ZN and CL have 1-second data but were not used in any own-signal tape work.

## Answer 5. Which markets remain substantially unexplored?
- ZT, ZF, UB (not held), SI, NG, 6B, PL, HG, HO, RB, grains, livestock, NKD: no research found.
- ZB, YM, 6E, 6J: sweep study and pairs only; no scheduled-event, settlement, opening-balance or profile family.
- All instruments: families A to O are unexplored as native searches except sweeps (D) and pair cells (relative value); not yet researched natively anywhere: opening auction and initial balance, overnight inventory, profile acceptance, volatility compression, order-flow exhaustion (only NQ has had it), scheduled events (the calendar exists), settlement and closing, historical analogs, instrument-specific structure.
- 26 relative-value pair rows are not covered: yield curve (ZN-ZF, ZF-ZT, ZB-ZF, ZB-ZT, butterflies; ZN-UB not held), gold-silver, gold-platinum, silver-platinum, gold-copper, silver-copper, currency pairs outside 6E-6J (6E-6B, 6A-6C, 6A-6J, 6B-6J, 6E-6A, 6C-6J), energy pairs, grains and livestock, NKD against NQ and ES, NQ or ES against ZB and 6E.

## Answer 6. Where are the most promising existing findings?
Nothing outside NQ is graded above WEAK and nothing passes the adjusted test. The least-negative items: (a) the NY AM follow of NQ against YM, ES and RTY in the correlation-break gate: promising but inconclusive (relative-value audit); (b) YM own-signal family with owner p 0.028 (one family of 44; not adjusted); (c) the three tape-re-priced pair cells equal the NQ momentum benchmark: no independent edge shown. Honest reading: the other instruments have been searched thinly and with low power, so 'no candidate' mostly means 'not detectable at this effort', not 'no edge'.

## Answer 7. Proposed research schedule
All times are estimates, not commitments; each step is gated by its own pre-registration hash.
- Stage 1 (now to about 02:00Z): inventory, prior-work audit, these answers. Done in this file.
- Stage 2, hypotheses pre-registered before screening: a hashed file of 260 instrument-specific families (families A to O; ES 20, RTY 20, YM 18, ZT, ZF, ZN, ZB, UB 18 each, GC, SI, CL, NG, 6E, 6J, 6B 16 each) was written at 2026-12-27 01:03:58 UTC (hash 2ff35a11); UB families cannot be built (not held), leaving 242. A buildability file (which families can be built at which resolution, which need the event calendar) follows. Each instrument is its own multiplicity pool of at most 20 families.
- Detection power stated before results (analytic, assumed sd 1.5 u per trade, 80% power, adjusted 0.10 within the pool): at 5 trades a week about 0.20 u per trade for a pool of 20 (0.22 u for 59); at 3 per week about 0.24 to 0.28 u; at 10 per week about 0.13 to 0.16 u (NQ-size edges are 0.15 to 0.2 u in each instrument's own volatility unit). Restated with the real per-trade dispersion once the ES series is available.
- Order: print-level with side first (ES, RTY), then print-level without side (ZN, GC, CL), then 1-minute instruments (YM, ZB, ZF, ZT, 6E, 6J, 6B, SI, NG and the rest), with the uncovered relative-value pairs in parallel. Flow and book families (H, I) only for ES and RTY.
- Stage 2 compute: ES first (engine already built; generic grid running); RTY about 3 hours later; ZN, GC, CL about 6 hours later; 1-minute instruments about 12 hours later. ETAs unknown beyond ES: they need the buildability file and the second analysis plan (to be hashed before any result is read).
- Stage 3 walk-forward (recent pick, 2-week refit, prior-years filter), stage 4 tick-level replay (only for ES and RTY and NQ where order-by-order tables exist; other instruments use 1-second bars with labelled fills), stage 5 combined portfolio at equal expected shortfall against the chain-on D8 reference with capacity in the instrument's own contracts, stage 6 frozen prospective observation from 2026-12-28 (needs a data refresh after 2026-10-16 for the print-level instruments).
- Risk unit used everywhere: each stream's own daily expected shortfall (mean of its worst 5% days, in its own points after its own cost) scaled to a multiple k = 0.25, 0.5, 1 of the chain-on D8 expected shortfall on the same window; no raw points are added across instruments.
- Dependencies: calendars for the scheduled-event and settlement families; data after 2026-10-16 for forward observation; nothing is bought.
