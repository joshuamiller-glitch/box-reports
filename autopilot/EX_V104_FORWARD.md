# EX_V104_FORWARD - forward check Nov 5 - Dec 2 2026 on the verified extended store (UPDATE 3, 2026-12-04)

Source: EX-GATE's extended-store run of my R450 FWD4 sets (copies TL3_FW2_R450_{AS,LO,NY,NP}_TG, result tree /mnt/l2/l2vast/_th_tp/fwd1202/, months 202611 + 202612; NO selection on these days: every rule and parameter was fixed before 11-05). For AS, LO and NY the trades up to 11-14 equal my earlier Nov 5-13 rows (53 / 38 / 50 trades). Reader code/ex_fit/r461_fwdread2.py. Trading day = exit date + 6 h; weeks Monday..Sunday. Labels (EX-GATE): Asia EXACT but without V2_pnf_7_1; London EXACT except LNA03 (approximate) and LNH07 (near-exact), LNB04 on the corrected-scale file; NY AM EXACT (NY-FIB corrected); NY PM PARTIAL (NPA02 and NPA10 only; NP-BOND and NP-DOW have no forward events). 11-26 is a half-day, 11-27 short, 12-02 ends 12:00 ET. So this is NOT the full v102c book: missing V2_pnf_7_1 (Asia), NP-BOND, NP-DOW. Weekly numbers, no p-values, 4 weeks.

| set | 2026-11-02/2026-11-08 | 2026-11-09/2026-11-15 | 2026-11-16/2026-11-22 | 2026-11-23/2026-11-29 | 2026-11-30/2026-12-06 | total | DD | worst day |
|---|---|---|---|---|---|---|---|---|
| base (R450, AS+LO+NY+NP) | +15.7k | +54.6k | -2.0k | +15.0k | -18.1k | +65.1k | 19.0k | -16.7k |
|   session AS             | -1.4k | +4.0k | -0.2k | +22.4k | -7.1k | +17.8k | 15.1k | -14.5k |
|   session LO             | -1.9k | +2.0k | -2.6k | +9.5k | -8.4k | -1.5k | 12.0k | -6.3k |
|   session NY             | +1.4k | +49.4k | +2.2k | -15.0k | +0.6k | +38.6k | 24.5k | -8.1k |
|   session NP             | +17.5k | -0.8k | -1.4k | -1.9k | -3.2k | +10.2k | 9.8k | -3.8k |

Worst days: 12-01 total -16.7k (Asia -14.5k, London -6.3k, NY PM 0); 11-20 -11.5k (NY AM -6.1k, Asia -6.4k); 11-27 NY AM -8.1k. Forward weeks 11-16..12-02 only: total -7.5k (EX-GATE: Asia +13.9k, London -2.0k, NY AM -12.9k, NY PM -6.6k).

## What the forward weeks say (4 weeks, rules fixed in advance)
- The tested book's weekly P&L over Nov 5 - Dec 2: +15.7k / +54.6k / -2.0k / +15.0k / -18.1k (the first week is two days). The 3 weeks after 11-16 total -5.1k: the tested book stalled, no week lost more than 18.1k (a tested worst week is -19.2k), the forward DD 19.0k sits below the tested 27.8k.
- NY AM lost -12.9k over 11-16..12-02 (week of 11-23: -15.0k, mostly the 11-27 -8.1k day and 11-20 -6.1k), after +50.8k in the first 7 days: the NY AM edge was not visible in the last three weeks, while Asia was +13.9k and carried the book. Variant rows (chop off, sizer 0.40, NY-FIB 1, NMA04 off, triple, London halt off, NPA10 / NPA02 off) are running at EX-GATE; the variant paragraph below is filled when they land.

## UPDATE 4 (LEAD order): the forward weeks in context (code/ex_fit/r462_context.py)
Note on the totals: EX-GATE counts entries from 11-16 (-7,475 net, DD 19,452); my context numbers count trades by EXIT trading day from 11-16 (the 11-13 Friday Asia carry-over exits and the weekend Asia entries move about 2.3k): -5,187, DD 19.0k, worst day -16.7k (12-01). Both are the same book (Asia without V2_pnf_7_1, London, NY AM, NY PM NPA02 + NPA10 only).
### (1) Where does the 13-day forward value sit among the in-sample 13-day windows of the SAME 19 books (1,297 overlapping windows, 2023-09..2026-10, v102c sets)
| series | forward 13-day net | percentile of windows | window median / p5 | forward 13-day DD | percentile | DD median / p95 |
|---|---|---|---|---|---|---|
| partial set (19 books) | -5.2k | 4.2 | +31.9k / -3.1k | 19.0k | 84.3 | 10.0k / 23.6k |
| Asia (6 books) | +15.2k | 62.5 | +9.8k / -9.8k | 15.1k | 91.9 | 6.6k / 17.2k |
| London (6) | -1.6k | 23.3 | +3.3k / -11.4k | 8.6k | 67.3 | 6.1k / 15.8k |
| NY AM (5) | -12.2k | 3.4 | +14.1k / -10.6k | 24.5k | 98.5 | 8.5k / 20.2k |
| NY PM (NPA02 + NPA10) | -6.5k | 2.3 | +1.2k / -4.8k | 7.1k | 95.8 | 2.1k / 6.4k |
Non-overlapping 13-day blocks (100 in-sample): the forward net would rank 4th worst of 100 (6 of 100 blocks lost money in-sample; the worst in-sample 13-day window was -33.9k, 2024-01-29). The forward DD (19.0k) is at the 84th percentile of 13-day DD (in-sample 13-day DD median 10.0k, p95 23.6k, max 33.9k).
### (2) Book by book, forward net 11-16..12-02 vs in-sample mean per day x 13 (and its percentile among the book's own 13-day windows)
| book | forward | expected | diff | pctile | | book | forward | expected | diff | pctile |
|---|---|---|---|---|---|---|---|---|---|---|
| MX02 | -11.9k (33) | +1.4k | -13.3k | 0.0 | | LNC08 | -1.4k | +1.0k | -2.4k | 17.8 |
| MX16 | +26.6k (37) | +3.9k | +22.7k | 99.4 | | LNB09 | -0.2k | +1.0k | -1.2k | 28.8 |
| N0122 | +14.9k (12) | +0.9k | +13.9k | 100 | | LNB07 | +2.3k | +1.0k | +1.2k | 66.7 |
| N0083 | -11.4k (17) | +3.1k | -14.4k | 2.2 | | LNA03 | +2.5k | +1.1k | +1.4k | 71.8 |
| V3B16 | -7.4k (9) | +1.3k | -8.7k | 0.8 | | LNB04 | +0.3k | +0.7k | -0.4k | 51.6 |
| V3C18 | +4.4k (19) | +1.7k | +2.7k | 78.6 | | LNH07 | -5.0k (24) | +0.4k | -5.4k | 2.5 |
| NY-FIB | +1.3k (47) | +3.2k | -1.9k | 50.0 | | NPA02 | -5.2k (11) | +0.9k | -6.1k | 2.4 |
| NMC01 | -2.3k | +3.4k | -5.6k | 18.0 | | NPA10 | -1.3k | +0.7k | -2.0k | 17.3 |
| NMA04 | +3.5k | +0.5k | +3.0k | 86.9 | | | | | | |
| NMA06 | -3.4k | +3.1k | -6.5k | 15.0 | | | | | | |
| NMD03 | -11.3k (3 trades) | +5.7k | -17.0k | 2.6 | | | | | | |
Below expectation (bottom 3 percentiles of the book's windows): MX02, N0083, V3B16, LNH07, NMD03, NPA02; above: MX16 (99th), N0122 (100th), NMA04. NMD03 is three trades (a 16-lot book): -11.3k = two thirds of the NY AM loss. The Asia net (+15.2k) is the sum of -31k (MX02, N0083, V3B16) and +41k (MX16, N0122).
### (3) 12-01 anatomy (trading day 12-01 = Asia session of 11-30 18:00 ET through NY PM of 12-01; total -16.7k)
- Asia -14.5k: after the 19:00 N0083 long stop (-2.3k) and MX16 shorts (11-30 19:24 -1.8k, 20:36 -3.6k) the 12-01 01:24 shorts V3B16 (3 lots), MX16 (6 lots) and MX02 (2 lots) were all stopped within 8 to 33 minutes as price rose from 27,054 to 27,115 (+60 points) - V3B16 -3.7k, MX16 -3.6k, MX02 -2.4k (-9.7k in 33 minutes, one reversal); the evening was a two-way range (27,050-27,300) where MX16 shorts lost three times and the 11-30 21:50 long won +3.3k.
- London -6.3k: LNB04 long at 07:11 (27,364, 2 lots) reversed to a stop at 27,244 (-4.8k, 1 hour); LNA03 short 2 lots -3.4k (UWTime exit), LNC08 short -2.4k; the early long LNB07 (+2.4k) and LNB04 1-lot (+1.2k) partly offset.
- NY AM +4.1k (NY-FIB +3.7k over 7 trades of 17 events; NMA04 +0.4k), NY PM +0.03k: the NY books did not lose that day.
- Market: a 380-point NQ range on 12-01 (about 27,050 to 27,430) with the reversal up through the 01:24 shorts and a failed breakout at 07:11; roughly a down-and-up whipsaw across Asia and London, not a trend day against one side.
- Rules: the lots traded are below the stream lots on every Asia / London book (MX16 3 of 6 on three trades and 6 of 6 on two, MX02 1 / 1 / 2 of 2, N0083 4 of 8, V3C18 2 of 4, LNA03 2 of 4): the ER sizer halved most entries; chop (a) acts on NY AM only (NY-FIB 17 events, 7 trades: governor / stack caps skipped 10 events; no NY AM loss that day); N0122 had 2 events and 1 trade; no halt (consec 3) or day cap fired in Asia / London on 12-01 (all events traded except N0122). So the sizer was on, the halts did not engage.
### (4) Forward variants
Landed in the tree so far: London halt off (identical to halt on: the halt never acted in the forward days either). The other variants (chop off, sizer 0.40, NY-FIB 1, NMA04 off, triple, NPA10 / NPA02 off) are still running at EX-GATE (/mnt/l2/l2vast/_th_tp/fwd1202/TL3_FW2_R451_*); r461_fwdread2.py prints their weekly table when they land. Not yet run: NPA04 plain, V3B16 key forms, BOND skip (no forward events for BOND / DOW).
### (5) Verdict, plainly: a LOW-TAIL WARNING, not outside the observed range, and not evidence the book is broken
- The 13-day net (-5.2k / -7.5k by entry) is in the worst 4% of in-sample 13-day windows of the same books (about 4 of 100 non-overlapping blocks), but in-sample windows reached -33.9k: 13 forward days of a book that made +31.9k per median window can look like this about one block in 25 by chance. It is below the in-sample p5 (-3.1k), which an out-of-sample result of a selected book should be (selection bias lowers forward results relative to in-sample).
- The DD is not extreme (84th percentile of in-sample 13-day DD, 19.0k against p95 23.6k).
- What would be a warning: concentration: NMD03 (-11.3k on 3 trades, one trade type) and Asia MX02 / N0083 / V3B16 (-31k) lost far more than their in-sample means, while MX16 / N0122 (+41k) carried the Asia net: the book has become dependent on two Asia books for the forward weeks, and NY AM (which earned +50.8k in the first 7 forward days) lost -12.2k over 13 days (3.4th percentile of NY AM windows). The three forward weeks are inside the range but the NY AM and NY PM books are both in their bottom 4% windows at the same time: yellow flag for NY, not for the whole book.

## UPDATE 5: forward variants (EX-GATE ran all of them on the extended store; entries from 11-16, net after fees; table /mnt/l2/l2vast/_fwd1116/fwd_variants_FW2.csv)
Forward-only (11-16..12-02) NY AM, base R450_NY: 88 trades, -12,863, forward DD 24,893:
| variant | net | vs base | forward DD |
|---|---|---|---|
| chop (a) off | -9,957 | +2,906 | 22,782 |
| sizer 0.40 | -11,332 | +1,531 | 17,017 |
| NY-FIB lots 1 | -11,010 | +1,853 | 20,065 |
| NMA04 off | -16,291 | -3,428 | 27,380 |
| NY-FIB 1 + NMA04 off | -14,439 | -1,576 | 22,913 |
| triple (66 trades) | -15,288 | -2,425 | 23,763 |
| NY-FIB 1 + sizer 0.35 (R440 N97) | -11,852 | +1,011 | 17,696 |
Triple ladders (NY AM) x2 / x3 / x5: -36,338 / -54,056 / -90,394, forward DD 53.8k / 80.0k / 133.7k.
Asia (base +13,934, forward DD 15,374; V3B16 variants): lots 1 +18,292 (DD 14,110); lots 2 +17,062; G70/90 + cut15 +18,884; G50/75 + cut15 +17,004; as-built G90/70 and plain +13,674; lots 2 + G50/75 + cut15 +18,597; lots 2 plain +16,932.
NY PM (partial, base -6,596): no NPA02 -1,359 (+5.2k); no NPA10 -5,236 (+1.4k); NPA04 x2 add (13 forward events, 29 trades) -7,969 (-1.4k, forward DD +1.4k). London halt off: identical to base (the halt never fired).

Weekly table, whole window Nov 5 - Dec 2 (my reader, exit-day basis; weeks Mon..Sun; week of 11-02 = 11-05 / 11-06 only):
| set | 2026-11-02/2026-11-08 | 2026-11-09/2026-11-15 | 2026-11-16/2026-11-22 | 2026-11-23/2026-11-29 | 2026-11-30/2026-12-06 | total | DD | worst day |
|---|---|---|---|---|---|---|---|---|
| base (R450, AS+LO+NY+NP) | +15.7k | +54.6k | -2.0k | +15.0k | -18.1k | +65.1k | 19.0k | -16.7k |
|   session AS             | -1.4k | +4.0k | -0.2k | +22.4k | -7.1k | +17.8k | 15.1k | -14.5k |
|   session LO             | -1.9k | +2.0k | -2.6k | +9.5k | -8.4k | -1.5k | 12.0k | -6.3k |
|   session NY             | +1.4k | +49.4k | +2.2k | -15.0k | +0.6k | +38.6k | 24.5k | -8.1k |
|   session NP             | +17.5k | -0.8k | -1.4k | -1.9k | -3.2k | +10.2k | 9.8k | -3.8k |
| NY chop off              | +16.0k | +56.4k | -1.2k | +16.3k | -17.3k | +70.2k | 19.0k | -16.7k |
| NY sizer 0.40            | +15.7k | +40.2k | -4.0k | +18.9k | -18.7k | +52.1k | 19.6k | -17.2k |
| NY-FIB lots 1            | +14.8k | +48.1k | -5.2k | +20.5k | -18.7k | +59.6k | 19.6k | -17.2k |
| NMA04 off                | +15.1k | +51.4k | -5.0k | +14.7k | -18.5k | +57.8k | 19.4k | -17.1k |
| NY-FIB 1 + NMA04 off     | +14.3k | +44.9k | -8.2k | +20.3k | -19.0k | +52.3k | 20.0k | -17.6k |
| NY triple                | +14.3k | +46.8k | -8.7k | +20.0k | -19.0k | +53.4k | 20.0k | -17.6k |
| NY-FIB corr (R437)       | +15.7k | +54.6k | -2.0k | +15.0k | -18.1k | +65.1k | 19.0k | -16.7k |
| London halt off          | +15.7k | +54.6k | -2.0k | +15.0k | -18.1k | +65.1k | 19.0k | -16.7k |
| NPA10 off                | +14.9k | +55.6k | -3.2k | +16.1k | -16.8k | +66.7k | 17.1k | -16.7k |
| NPA02 off                | +14.6k | +49.6k | +0.6k | +15.6k | -16.2k | +64.2k | 17.2k | -16.7k |

## What the forward weeks say about each rule (4 weeks, 11-05..12-02 and 11-16..12-02 alone; weekly numbers, no p-values; the forward weeks are too short and the book is partial)
- Chop (a) cap 3: CONTRADICTED. Off is better in the forward 13 days (+2.9k, DD -2.1k) and in Nov 5-13 (+2.2k): both windows say the chop cost income and added DD in this period (chop = one episode on 11-11 and 11-27).
- NY AM sizer 0.30 vs 0.40: MIXED. In Nov 5-13 0.40 lost 14.3k (supports 0.30); in 11-16..12-02 0.40 is +1.5k with DD 17.0k vs 24.9k (supports 0.40 on DD). Over the whole window 0.30 leads by 13k net but 0.40 has the lower forward DD.
- NY-FIB lots 1: forward weeks 11-16..12-02 SUPPORT it (+1.9k, DD -4.8k), Nov 5-13 contradicted it (-4.6k): the whole window is -5.5k net; the DD benefit appears only in the second window.
- NMA04 off: CONTRADICTED (-3.4k, DD +2.5k; NMA04 earned +3.5k forward). NY-FIB 1 + NMA04 off: contradicted (-1.6k). The triple: CONTRADICTED (-2.4k, DD -1.1k; Nov 5-13 -9k): the extra NMD03 lots add to the 3-trade -11.3k NMD03 loss.
- NY PM: NPA02 and NPA10 both lost forward (NPA02 -5.2k, 2.4th percentile of its windows; NPA10 -1.3k): removing NPA02 would have improved the partial book by +5.2k; NPA04 x2 plain lost another 1.4k (the validated component of the best-of-24 row is contradicted by 13 trades: 29 trades -8.0k vs -6.6k).
- V3B16: forward SUPPORTS reducing it (lots 1 +4.4k, lots 2 +3.1k) and the key change G50/75 + cut15 (+3.1k, DD -1.0k to -1.3k vs base; lots 2 + key +4.7k): consistent with the in-sample reading, driven again by one or two loss days (12-01 -3.7k).
- London halt: never fires (identical to off): no information.
- BOND skip, BOND / DOW dial: not testable (no forward events).
Summary: of the cut candidates (triple, NMA04 off, NY-FIB 1 + NMA04 off) the forward weeks contradict all three; NY-FIB 1 alone and sizer 0.40 help DD only in the second window; V3B16 reduction / key helps; chop (a) is contradicted twice. Nothing here is a validation; these are 13 more trading days on a partial book.

## CORRECTION AND CONVENTIONS (2026-12-04, late)
Cause of the -12,244 (mine) vs -12,863 (EX-GATE) NY AM forward base: FEE TREATMENT, not dates and not a boundary trade. The same 88 trades enter on or after 11-16 under every date rule (entry or exit date, ET calendar or UTC): gross -12,045. The engine column net_fee charges $1.18 per lot (round trip as the engine models it), -12,244; EX-GATE and my in-sample series (fitlib FEE = 4.84) charge $4.84 per lot (round trip incl. routing, the standard of FEES.md): 169 lots x $3.66 = 619. My earlier forward tables (updates 3, 4 and 5 above, the Nov 5-13 table and the percentile context) used the engine net_fee ($1.18) against in-sample series at $4.84: they OVERSTATED the forward result by about $3.66 per lot (about 2.2k over 13 days). Everything below is the corrected convention: net = gross - $4.84 x lots, trading day = EXIT date + 6 h for daily / weekly tables, entry date for the "from 11-16" totals (the two give the same trades). Reader code/ex_fit/r457_fwdread.py / r461_fwdread2.py / r462_context.py now use $4.84.
Corrected 13-day forward (11-16..12-02, 19 books): net -7.5k (= EX-GATE -7,475), DD 19.5k, worst day -16.9k (12-01); 3.6th percentile of the in-sample 13-day windows of the same books (in-sample at $4.84), DD at the 84th percentile (p95 23.6k). By session: Asia +13.9k (59.5th percentile), London -1.9k (21.8th), NY AM -12.9k (3.0th), NY PM -6.6k (2.3rd). Whole window 11-05..12-02 (weekly, exit-day): 
| set | 2026-11-02/2026-11-08 | 2026-11-09/2026-11-15 | 2026-11-16/2026-11-22 | 2026-11-23/2026-11-29 | 2026-11-30/2026-12-06 | total | DD | worst day |
|---|---|---|---|---|---|---|---|---|
| base (R450, AS+LO+NY+NP) | +15.3k | +53.6k | -3.1k | +14.2k | -18.6k | +61.4k | 19.5k | -16.9k |
|   session AS             | -1.5k | +3.6k | -0.7k | +22.0k | -7.3k | +16.1k | 15.4k | -14.6k |
|   session LO             | -2.0k | +1.8k | -2.8k | +9.4k | -8.6k | -2.1k | 12.1k | -6.3k |
|   session NY             | +1.4k | +49.0k | +1.8k | -15.2k | +0.5k | +37.5k | 24.9k | -8.2k |
|   session NP             | +17.4k | -0.9k | -1.5k | -1.9k | -3.2k | +9.9k | 9.9k | -3.8k |
| NY chop off              | +15.7k | +55.4k | -2.3k | +15.6k | -17.8k | +66.5k | 19.5k | -16.9k |
| NY sizer 0.40            | +15.3k | +39.3k | -5.0k | +18.2k | -19.2k | +48.7k | 20.0k | -17.5k |
(rows below the first nine of the table are the variants; their ranking against the base is unchanged by the fee, all shift by the same $3.66 per lot of traded size; the corrected full table is regenerated by r461_fwdread2.py.)
