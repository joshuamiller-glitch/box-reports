# EX_V104_RELAYQ - answers to the relay order 0710Z (items B, C, Asia open delay)

Research only, exact engine, base v102 (+4,357k / DD 24.4k / ww -15.9k / wd -23.6k). Code code/ex_fit/r431_sets.py, r432_npsz.py, sess_stop.py (new optional param count_one_lot).

## B. Chop (a): three semantic differences, one line each, with cost
1. Blocked entry still uses a halving slot (hook) vs relay counts only entries that pass the later checks (count-on-pass): exact row TL3_EXF_R411_NY_chop_cop_TG = identical series to the dollar (+0k, DD 24.4k, ww -15.9k): cost 0; no blocked entry ever used a slot in the 37 months.
2. Sizer reductions counted (relay) vs not counted (hook halves before the ER sizer and counts only its own halving): bracketed by the cap, cap 2 = +17k income / ww -17.7k (-1.7k worse) / DD 24.4k, cap 4 = -10k / ww unchanged / DD 24.4k; the exact "sizer reductions counted" row cannot be built in the hook (the ER sizer acts after it): if the relay count is STRICTER (uses extra slots) the cost is at most ww -1.7k, DD 0, income +0.4%.
3. Restart rebuild from the trade log (relay) vs in-memory count (hook): not testable in a replay (no restarts); the log holds every filled halving and every full stop, so a rebuild restores the count exactly; it can only differ if a restart falls between an entry's halving and its fill: bounded by cap 2-4 above (ww -1.7k worst case, DD 0).
4. (extra, order text "1-lot entries never counted as halved") the hook already does this (a 1-lot entry is never counted); the opposite semantics (a 1-lot entry uses a slot) is exact rows TL3_EXF_R431_NY_chop_one_TG and ..._one_cop_TG: QUEUED, result appended below when landed.

## C. NY PM ER sizer 0.5: NO
Exact rows (NY PM session replaced, other sessions v102): 0.4 tested / 0.5 / 0.3 / off. First half 2023-09..2025-04-29 / second half: DD 0.4 = 24.4k / 23.6k, 0.5 = 24.5k / 22.5k; Ulcer 0.4 = 6,814 / 6,958, 0.5 = 6,718 / 5,902 (income 0.5 = -3.0% on the second half, -2.0% first).
- Fit on the first half (lowest DD / Ulcer at income >= 97% of tested): picks 0.4 on both; 0.5 has Ulcer 6,718 vs 6,814 but its first-half income is 96.9% (just under the 97% bar) and DD 24.5k vs 24.4k.
- Fit on the second half (reverse): picks 0.5 on DD and Ulcer (read on the first half: DD 24.5k vs 24.4k, Ulcer 6,718 vs 6,814, income 97.0%).
One line: forward fit (first half) picks 0.4, reverse fit picks 0.5: the two directions disagree, so NO, stays parked at 0.4.

## Asia open delay rule (no entry in the first 15 min after 18:00 ET; 60 min for N0122)
Earliest event time after 18:00 ET over the whole event files (signal time; the entry is 1 s later), per stream: MX02 60 min; MX16 15; N0122 60 (the 60-minute delay IS baked in: 0 days below 60 min); N0083 60; V2_pnf_7_1 15; V3B16 65; V3C18d15 16. Zero days with an entry before 15 minutes in any stream.
Differences from the rule: MX02, N0083 (earliest 60, i.e. the event files carry a 60-minute delay, stricter than the relay's 15 minutes: a relay with only 15 min would take entries in minutes 15-60 that the tested set never had) and V3B16 (65). MX16, V3C18d15, V2_pnf_7_1 match the 15-minute rule (earliest 15-16). N0122 matches 60.
Cost: not run (the 15-60 min entries do not exist in the event files; the relay's extra entries cannot be priced exactly without rebuilding the events).

## Asia delay follow-up (LEAD 0710Z+): why MX02 / N0083 / V3B16 start at 60 / 60 / 65 min
(1) Histograms (minutes after 18:00 ET, signal time, entry +1 s; 37 months of events):
- MX02 (time_m_10 bars, VWAP-band WALK native, 3 closes outside, warm-up 3 bars): 0 events before minute 60; first-entry-of-day at 60 on 258 of 908 trading days, at 70 on 65; all events: 60-65: 258, 70-75: 65, 75-90: 71, 90-120: 214, 120-180: 208, 180+: 440.
- N0083 (time_m_15 bars, V3A21 cell): 0 events before 60; first entry at 60 on 188 of 551 days, at 75 on 90; the first two buckets are the only ones under 75.
- V3B16 (vsess_30 session-volume bars, VWAP-band BREAK, trigger minbars = 20 bars since session start): 1 event in minute 65-70 in 37 months, 3 in 75-90, 16 in 90-120; median first entry of the day = minute 307. The 65 is the single earliest day, not a rule: the real rule is "20 volume bars" (clock time varies with Asia volume).
Reason: the delays are NOT an artefact of the event builders and NOT a clock rule. They are the triggers' own warm-up: sigma warm-up (bars since session start) plus, for MX02, three consecutive closes outside the band, so no signal can exist before the 4th-6th bar (19:00 on 10- and 15-minute bars: the 258 / 188 spike at exactly 19:00:01 is the first bar that can fire). N0122 (60 min) is the same idea plus its own 60-min delay (documented in build_asia_lots.py).
Events between minute 15 and 60 (65): they do not exist in the candidate sets at all (the trigger returns nothing there); the 15-minute rule can never bind for MX02 / N0083 / V3B16.
(2) Exact row with a 15-minute rule instead of 60 / 65: NOT BUILDABLE, and not needed: lowering the delay does not create events, it would need a different trigger (smaller warm-up = a different strategy; not Josh-gated, no gate run). The tested row equals the 15-minute-rule row (both are the same event file). What the relay should set: nothing for the clock rule (15 min is a no-op for these three); what it MUST match is the trigger warm-up: MX02 3-bar warm-up + 3 closes outside on 10-minute bars, N0083 15-minute bars, V3B16 minbars 20 volume bars; if the relay's first signals of the day for these books occur before 19:00 ET (MX02, N0083) or before about 65 min / far below the median 307 min (V3B16), the trigger differs from the tested one: first-entry times are the check (MX02 / N0083 no entry before 19:00:01; V3B16 not before 19:05).
