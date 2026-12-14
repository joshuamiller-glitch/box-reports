# NY_V2_UW_REVIEW_EXNYPM_v1 (EX-NYPM, 14 Dec 2026): review of NY_V2_UW_INPUT_LIST_PROPOSAL_WOPS_v1.md (reading plus small checks of the stored files; no endpoint called, no cores taken)
## Verdict in one line
The causal rule is right and conservative; ONE arithmetic error must be fixed before the inputs are final (Market Tide is CUMULATIVE, not per minute); the layout takes the extra inputs only as a new, refit pack (v2 folders), and the old packs keep working untouched.

## (1) Causal rule against how my NY tables are timed
- My NY tables: row t of a trade is the second t after the fill; the price is the last print at or before t; flow buckets are (t-1, t]; the absolute time is entry_ns + t s. Everything in a row uses prints up to and including t. The UW rule 'usable at t >= s + 60 s + 120 s (= s + 180 s), last usable row held' fits this exactly: the join key is entry_ns + t in UTC nanoseconds.
- Stamps differ by file: spot_1m and gflow0 carry UTC stamps (Z), Market Tide / etf_tide carry New York offsets (-05:00 / -04:00). Convert every stamp to UTC before the join (a missed daylight-saving offset is a one-hour look-ahead or look-back).
- spot_1m rows carry two stamps: start_time (the minute) and time (the vendor sample time inside the minute, e.g. start + 20 s, + 45.8 s, + 58 s). The rule 's + 180 s' keys on the minute start, so it is later than 'time + 120 s' by 0 to 60 s: conservative and causal. Keep it.
- Rows are not every minute: spot_1m NDX has 367-389 rows on a day with 390 minutes, so HOLD is not optional; the first row of a day can be 09:31 ET (not 06:30 as stated in section 2B on the days I read), so the '_ok' flag must be 0 until the first usable row.
- Daily series, prior-day only: correct. One addition: the percentage mapping Q x level / C uses the NQ close of D-1. My tape tables pick, per day, the most-traded contract, so on a roll week D-1 and D can be different contracts (about 1% apart). Map with the NQ price of day D itself at 09:30 ET (first print) and the NDX price of the same minute from ohlc1m, i.e. level_NQ = P_NQ(D, 09:30) x level / NDX(D, 09:30): only information available at 09:30 on D, same contract as the trade. Do NOT use the spot_1m 'price' field as the NDX close: it is the ATM STRIKE (24,780, 30,390: steps of 10-50 points, up to 0.1% = about 1 R of error).
- Normalisation on prior days only: correct. The stress L = 0 / 180 / 600 s: good.

## (2) Market Tide premium fields: CUMULATIVE since 09:30, not per minute
Checked on stored files (three days each; lag-1 autocorrelation of the minute series, first and last value):
- tide/_ (Market Tide): net_call_premium autocorrelation 0.995-0.999, net_put_premium 0.996-0.998, net_volume 0.998-0.999; ends drift smoothly (e.g. 2025-11-25: net_volume -51,880 at 09:30, +898,737 at 16:15). These are RUNNING TOTALS since 09:30. Rows run 09:30 to 16:15 ET (405-406 rows), not 16:14.
- etf_tide QQQ: autocorrelation 0.989-0.998, first values near zero (393, -262, -27 on two days): also cumulative.
- net_prem_ticks (QQQ) and nprem (NDX): per MINUTE (autocorrelation -0.26 to 0.18 for the net fields, volumes 0.2-0.65); these must be summed to get a running total.
- gflow0 (NDX, QQQ): per minute, 0DTE expiry only (expiry = the trade date); autocorrelation about 0 to 0.5 (delta) and 0.3-0.8 (vega); NDX gflow0 otm_* fields are 0 on many days (2025-11 onward). Stamps in UTC; NDX rows end 20:59-21:00Z (15:59 ET), QQQ 21:14Z.
So section 2C must read: uw_tide_net = clip(net_call_premium - net_put_premium, scale)/S_t using the file value AS IT IS (do not accumulate again); the change over N minutes is the difference of two cumulative values; S_t from the prior days' end-of-day value is right. For D (net_prem_ticks / nprem / gflow0) the cumulative sum since 09:30 stated in the proposal is the right operation.

## (3) Does the NY 33 + t_since_half design take extra inputs by name without changing the frozen layout?
- manifest.features is an ordered list. Trees and the linear anchor read inputs BY POSITION in that list (input_order manifest_position); the Mahalanobis and kNN members carry their own input_names (by_name) and ignore inputs they do not name.
- So an old pack keeps working unchanged: its own manifest lists its own features. An old member cannot be handed a longer vector by a consumer that builds the vector from the new manifest unless the new inputs are appended AT THE END and the consumer passes by name; the trees would simply never split on the extra columns, but the logistic anchor's coefficient vector has the old length and would not take the longer vector.
- Therefore V2 = NEW folders (bundle_every_second_{NP,NY}_{cut3,take,protect}_v2 or the next free name) with the 33 / 34 existing inputs first, in the same order, then the UW inputs appended at the end, every member refit (the existing members are not edited in place). The consumer already builds the vector by name from manifest.features, so no consumer change is needed beyond the longer list; the UW values must be supplied under the manifest names.
- Missing value: the frozen manifest has ONE convention, missing_value = 0.0 for every member (my V1 trees were trained with 0). The proposal says trees receive NaN where UW is missing: either V2 trains the trees with 0 plus the family flag (consistent with the frozen layout), or the manifest and the tree evaluator must be extended to NaN. I recommend 0 plus the '_ok' flags.

## (4) Concern list (non-causal risks and others)
1. Market Tide arithmetic (above): accumulating an already cumulative series would not be non-causal but would make the input noise; fix before any test.
2. Contract mapping on roll days (above): a mapping through the D-1 close mixes contracts; use the 09:30 D pair.
3. spot_1m 'price' is the ATM strike, not spot: do not use it as the NDX close.
4. UTC / New York offset stamps: convert before the join; test the join on one daylight-saving change week.
5. History versus live skew: the stored minute rows are as finally aggregated; the live stream delivers the same minute in pieces with a delay. Compare the recorded live days (2026-11-12 to 11-29) against the history rows of the same days minute by minute before the packs rely on L = 180 s; the 11-12 to 11-29 overlap is the only place to measure the skew.
6. gex_levels_oi for day D is an OI-based level; OI used on day D is published before the open, so it is usable pre-open on D; W-OPS's prior-day rule is stricter than needed (stale by one day) but causal; keep it, and state it.
7. Fold structure: keep the V1 fold assignment (month index mod 5) when rows before 2024-10 are dropped, otherwise the with / without comparison changes folds.
8. Dark pool and IV intraday: second pass, agreed (coverage 260 days).
9. FACT: the stored history ends 2026-11-12; V2 rows end there unless topped up (a purchase question for Josh, not mine); 'last 8 weeks' (from 2026-10-19) will have only about 3.5 weeks of UW inputs, and the live recorder days 11-12..11-29 have only aggregates and tide.
10. The shuffled-day control and the A / B / C split in the plan are good; add a control that ZEROES the UW inputs in the final scoring (same model) to show how much the score depends on them.
