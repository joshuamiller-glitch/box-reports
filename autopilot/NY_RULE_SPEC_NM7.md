# NY RULE SPEC NM7 ('Rule A') + CONFIRMATIONS FOR NM1 (EX-NYPM, 12 Dec 2026). Answers W-OPS's questions. Full text of both rules in NY_MORNING_RULE_SPEC_skeleton.md (this page is the answer sheet). Path tape = NOT exact; exact fields stay [ROWS].

## (1) NM1 items 1-3, 5, 8: CONFIRMED with corrections
- Item 1 (set): CONFIRMED for NY AM = NY-NODE (Le4fede95), NY-OFI (Lf0346d55), NY-FIB (L43f0cbfb), NY-BOLL (L4407508c), NY-EMA (L39287638), konmc01 (KO_NMC01), konma04 (KO_NMA04), KO-NK2 (KO_NK2); NY PM = NP-DELTA, NP-DOW, NP-BOND, KO-NPA04. My path harness uses exactly these 12; whether EX-GATE's NM rows use the same 12 (his 22-book real book holds them) is for him to confirm.
- Item 2 (session / counters): CONFIRMED with the boundary as ENTRIES: NY AM = entries 09:30:00-11:59:59 ET, NY PM = entries 12:00:00-15:59:59 ET (the live file's NY_AM / NY_PM labels: first AM entry 09:30, last AM 11:59, first PM 12:00, last PM 15:56). Two counters, each reset at its session open; counted for the session of ENTRY.
- Item 3 (full stop): path uses loss >= 0.9 R on the trade's DOLLARS per lot (usd <= -0.9 x R x lots x 20), partial counted once at the end; the relay's PRICE form (last exit price vs FIRST entry price) is the same for trades with no partial; they differ only for a trade that sold half higher and then stopped (price form counts it, my average-dollar form may not). It changes few counts (the partial exits at T/2 then stops at -0.9R of the remainder: dollars of the whole trade are positive, the price form counts it). Use the relay's price form; I do not know what EX-GATE's NM rows define: ASK HIM (his RULES_AC rows used the exact trade's exit price: say so in the NM rows).
- Item 5 (order): CONFIRMED: NODE window and 5-a-session cap first (relay question 23), then the NM block, then plan -> cap -> clip -> sizers.
- Item 8 (restart): CONFIRMED (rebuild from closed trades of the set by exit order, else zero and log restart = yes). Note for NM7 the state file must also keep the SIDE and EXIT SECOND of each counted stop of the last 30 minutes.

## (2) NM7 ('Rule A') definition
1. SET: NY AM books only (as above). Rule A does NOT apply to NY PM (not tested).
2. SESSION: NY AM (09:30-11:59 ET), counter / last-stops list resets at 09:30 ET.
3. FULL STOP: as NM1.
4. THE RULE: a signal of the NY AM set is NOT TAKEN if any counted full stop of the set in this session has EXITED within the last 1,800 seconds before the signal second AND has the SAME side as the signal. Opposite-side signals are taken as normal. No count threshold: the first stop arms it. Open trades untouched.
5. ORDER: after the NODE window / cap, before plan lots and the cap (a blocked signal has no lots). If NM1 and NM7 are both built a signal is taken only if neither blocks it.
6. PRICE: path (tape) window ON: worst day / DD vs ladder +9.0k / +22.4k (12M), +16.3k / +29.8k (13 weeks), +24.4k / +46.5k (six weeks); 151 entries skipped over 12 months (3.1%), 21 acting days in 13 weeks, income up (13W +125.7k -> +179.9k); above the random-skip band (12 seeds) in 12M and 13W; window OFF: inside the random band. [ROWS] for the exact.
7. LOG LINE: ts_utc | book | side | session (NYAM) | n_fullstops_so_far | last_stop_side | minutes_since_last_stop | same_side_within_30 | would_skip | lots_planned | lots_traded; result on the exit line.
8. EDGE CASES: as NM1 plus: a stop's side is the side of the stopped trade (long stop blocks longs); stops of the same second: all recorded; a stop after 12:00 ET cannot arm PM.
9. NOT-WORKING LINES: a same-side entry taken within 30 minutes of a counted stop; an opposite-side entry blocked; the 30 minutes measured from the stop's ENTRY instead of its EXIT; the rule active in PM / Asia / London.
EXPECTED EVENTS: path, window ON: it acts on 21 days of 63 in the last 13 weeks, about 1.6 days a week, about 11 entries skipped in the last 13 weeks (3.1% of entries): a verdict needs several weeks.
