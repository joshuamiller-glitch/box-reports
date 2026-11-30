> **SUPERSEDED (30 Nov 2026 ~13:30Z) by autopilot/EX_KEYS_R2.md.** This page used the Sunday-final London row, the V40C family bases and the sleeve with Y03 ON; its all-day verdicts (including "nothing outside London moves the worst week") are VOID. Kept for the record.

# EX-KEYS: the London joint key search, same design, on NY AM, NY PM and Asia (order 1022Z item 2)

Written by EX-KEYS (research only; nothing on live). Exact engine, p484 fees, additive daily legs, causal. Verdict basis = ALL-DAY joint: London as built + IR sleeve as coded (Y03 in) + the session under test with the other two sessions as built; NY AM base = `NY-FIB G=75/30;KT=1;TSP=120` (set TL3_DX_NY_EXJ_FIBK1T30) with the other NY AM keys as built. As-built all-day check: $5,117,010 / -$111,345 / -$66,055 / -$89,465 (income / max DD / worst week / weekly DD; same as EX_JOINT).

## ANSWER (family level first)

1. **The London result does NOT transfer.** London: 91.9% of gate-passing cells lowered fold-B max DD, 98.5% fold-B worst week. Here (gate = all-day income >= 95% of as built in fold A 2023-04..2025-03; read fold B 2025-04..2026-10; "improves" = better than as built by more than $500):

| session | cells (rows) | gate-pass in A | improve fold-B max DD | improve fold-B worst week | improve fold-B weekly DD | WORSEN fold-B max DD | WORSEN fold-B worst week | median fold-B change (max DD / worst wk / weekly DD) |
|---|---|---|---|---|---|---|---|---|
| NY AM | 96 | 50 | 16.0% | 28.0% | 8.0% | 40.0% | 66.0% | -$0 / -$5,255 / -$3,193 |
| NY PM | 46 | 32 | 62.5% | 0.0% | 78.1% | 6.3% | 78.1% | +$2,705 / -$4,471 / +$6,348 |
| Asia | 70 | 55 | 56.4% | 18.2% | 47.3% | 36.4% | 61.8% | +$2,168 / -$1,520 / +$220 |

Read: NY AM keys mostly hurt (more cells deepen than improve fold B). NY PM and Asia: a majority shave a little max DD in fold B (a $2-3k median), but almost none lower the worst week and most deepen it. The fold-B (and all-day) worst week -$66,055 is the London week of Jan 2026, which no key outside London can touch; the other sessions' own worst weeks are in the session lines below. **Verdict: no session-wide key family helps the way the London CRUDE family does.**

2. **The fold-A pick (shallowest all-day max DD in A, gate in A) fails fold B in all three sessions** (strings typed as the build would take them; scr = SCRR=0.4/0.1, scr2 = SCRR=0.25/0.05, spd = SPD=60/0.25 (NO "SPD" key in the relay's parser: needs adding), stk = STK=30/0.25, cut = CUT=15/0.5 (grammar assumed, not seen), tstop = TSP=n):

| session | pick (fold A) | fold A all-day | fold B all-day | as built B | rank in B (max DD / worst wk) |
|---|---|---|---|---|---|
| NY AM | `NY-FIB CUT=15/0.5` + `NY-VALUE CUT=15/0.5` + `NY-NODE SCRR=0.4/0.1` | $2,095,595 / -$78,551 / -$52,945 / -$64,050 | $2,676,137 / **-$165,009** / -$83,148 / -$135,135 | $2,974,121 / -$111,345 / -$66,055 / -$89,465 | 55 / 45 of 54 |
| NY PM | `NP-ZN SPD=60/0.25` + `NP-YM SCRR=0.25/0.05` | $2,076,378 / -$82,725 / -$53,309 / -$71,698 | $2,688,677 / -$107,532 / -$74,849 / -$76,687 (income -9.6%) | same | 8 / 21 of 22 |
| Asia | `AS-RSI SPD=60/0.25;STK=30/0.25` + `AS-VWAPBRK SPD=60/0.25` | $2,112,380 / -$84,521 / -$61,987 / -$78,302 | $2,526,368 / -$120,118 / -$73,559 / -$94,706 (income -15%) | same | 26 / 25 of 27 |

3. **Plateau of each pick (one parameter at a time, 8 / 12 / 12 neighbours, exact):** all 32 neighbours keep the fold-A gain over as built (A max DD shallower), and **in fold B: NY PM 8 of 8 neighbours keep a shallower max DD than as built (-$105k..-$111k vs -$111,345) but their worst week is deeper (-$65.6k..-$76.8k vs -$66.1k) and income is -$260-300k; NY AM 0 of 12 (-$117k..-$184k); Asia 0 of 12 (-$119.8k..-$123.8k).** NY PM is the only one with a plateau in max DD, and it is paid for in income (all-day ALL -$350k, -6.9%) and a deeper worst week, so it is not a fix.

4. **Shifted null** (key effect circularly shifted +-1..52 weeks, 104 shifts; gain = pick minus as built, all-day):
 - NY AM pick: real gain -$53,664 max DD / -$17,092 worst week: negative, null max +$8,108 / +$2,770: nothing to test.
 - NY PM pick: real +$3,814 max DD / -$8,794 worst week / +$12,778 weekly DD; null max +$9,009 / +$5,075 / +$8,937: 5.8% of shifts reach the max DD gain, 50% the worst-week gain (a loss), 0% the weekly DD gain (12.8k > max 8.9k). The weekly DD gain is aligned with the real weeks; the max DD gain is not distinguishable from chance.
 - Asia pick: real -$8,773 / -$7,504 / -$5,241 (all losses); null max +$13.9k / +$2.8k / +$10.7k.

## FIVE WINDOWS (all-day, income / max DD / worst week / weekly DD; as built vs pick)

| window | as built | NY AM pick | NY PM pick | Asia pick |
|---|---|---|---|---|
| ALL 2023-04..2026-10 | $5,117,010 / -$111,345 / -$66,055 / -$89,465 | $4,771,731 / -$165,009 / -$83,148 / -$135,135 | $4,765,055 / -$107,532 / -$74,849 / -$76,687 | $4,638,749 / -$120,118 / -$73,559 / -$94,706 |
| EARLIER 2023-04..2025-09 | $2,773,093 / -$95,510 / -$66,055 / -$84,724 | $2,742,096 / -$84,192 / -$64,368 / -$78,816 | $2,623,803 / -$107,532 / -$71,079 / -$100,057 | $2,630,653 / -$89,506 / -$73,559 / -$84,499 |
| LATER 2025-10..2026-10 | $2,343,917 / -$111,345 / -$64,478 / -$89,465 | $2,029,635 / -$165,009 / -$83,148 / -$135,135 | $2,141,252 / -$105,448 / -$74,849 / -$76,687 | $2,008,096 / -$120,118 / -$72,111 / -$94,706 |
| L6M 2026-05..10 | $1,761,081 / -$53,657 / -$25,311 / -$25,311 | $1,635,443 / -$49,753 / -$27,923 / -$27,923 | $1,655,167 / -$55,322 / -$28,481 / -$28,481 | $1,535,016 / -$58,399 / -$29,192 / -$29,192 |
| L3M 2026-08..10 | $625,419 / -$53,657 / -$5,114 / -$5,114 | $580,537 / -$35,941 / -$4,248 / -$4,248 | $519,616 / -$55,322 / -$7,891 / -$7,891 | $562,495 / -$58,399 / -$28,283 / -$28,283 |

Session alone, ALL: NY AM $2,403,379 / -$123,444 / -$70,496 / -$115,836 -> pick $2,058,100 / -$223,256 / -$83,119 / -$194,446; NY PM $854,472 / -$59,225 / -$32,738 / -$46,644 -> $502,517 / -$72,022 / -$31,925 / -$70,532; Asia $1,066,353 / -$51,104 / -$36,512 / -$48,623 -> $588,091 / -$83,529 / -$37,862 / -$75,018. L6M / L3M session lines of the picks: NY PM L6M $89,956 / -$19,848 (built $195,869 / -$51,740) is shallower but earns half; Asia L3M $15,902 vs built $78,826.

## DOES ANY ROW LOWER THE ALL-DAY WORST WEEK WITHOUT DEEPENING LAST 3 / LAST 6 MONTHS? (gate: all-day ALL income >= 95% of as built; all rows of all three sessions scanned)

- **Yes, only one family, NY AM NODE scratch: `NY-NODE SCRR=0.4/0.1`** (alone, set TL3_DX_NY_EXK_MF4_scr; 13 NY AM rows share it, the shallowest worst weeks are all MF4 scr + something). All-day:
 - ALL $5,013,683 / -$111,059 / -$63,889 / -$92,698 (as built $5,117,010 / -$111,345 / -$66,055 / -$89,465): income -$103k (-2.0%), max DD +$0.3k, **worst week +$2.2k**, weekly DD -$3.2k (worse).
 - EARLIER $2,822,210 / -$90,987 / -$61,019 / -$78,816 (better on all four than built $2,773,093 / -$95,510 / -$66,055 / -$84,724); LATER $2,191,473 / -$111,059 / -$63,889 / -$92,698 (built $2,343,917 / -$111,345 / -$64,478 / -$89,465).
 - **L6M $1,649,947 / -$41,434 / -$19,580 / -$19,580 (built $1,761,081 / -$53,657 / -$25,311 / -$25,311): shallower on max DD (+$12.2k) and worst week (+$5.7k); L3M $606,719 / -$35,505 / -$5,753 / -$5,753 (built $625,419 / -$53,657 / -$5,114 / -$5,114): max DD +$18.2k shallower, worst week $0.6k deeper (the only deepening, $639).** Income cost L6M -$111k, L3M -$19k.
 - Fold A / fold B: A $2,162,252 / -$90,987 / -$58,496 / -$73,523 vs $2,142,889 / -$95,510 / -$63,286 / -$78,729 (better on every column); B $2,851,431 / -$111,059 / -$63,889 / -$92,698 vs $2,974,121 / -$111,345 / -$66,055 / -$89,465 (worst week +$2.2k, income -4.1%).
 - Session NY AM alone, ALL: $2,300,051 / -$123,058 / -$67,485 / -$112,556 vs $2,403,379 / -$123,444 / -$70,496 / -$115,836 (worst week +$3.0k).
 - Shifted null: real gain +$286 max DD / +$2,166 worst week / -$3,233 weekly DD; shifts reach the worst-week gain 4.8% of the time (null max +$2,770, mean -$5,352), the max DD gain 18%: the worst-week gain is aligned with the real weeks (p ~ 0.05, one test among 52 sets, so weak), the DD effect is not distinguishable from chance.
 - Plateau (SCRR threshold / give-up one at a time; all-day ALL / L6M / L3M): `SCRR=0.3/0.1` $4,821,115 / -$128,222 / -$68,139 (worse; L3M worst week $0); `SCRR=0.5/0.1` $5,075,345 / -$116,590 / -$63,309, L6M $1,676,756 / -$46,228 / -$9,297, L3M -$46,228 / -$844 (income -0.8%, worst week +$2.7k, max DD $5.2k deeper than built over ALL but shallower L6M/L3M); `SCRR=0.4/0.05` $5,001,392 / -$109,113 / -$68,561 (worst week worse by $2.5k); `SCRR=0.4/0.15` $4,979,314 / -$113,434 / -$63,191. So the worst-week effect holds at 0.4/0.1, 0.5/0.1, 0.4/0.15 (+$2.2k..+$2.9k) and fails at 0.3/0.1 and 0.4/0.05: **a narrow plateau, a small effect ($2-3k on a -$66k week, because the week is London's)**.
- Asia `AS-NR7 SCRR=0.4/0.1` lowers the worst week by $2.2k and ALL max DD by $12k, but deepens L6M / L3M max DD (-$67,392 vs -$53,657) and costs 4.8% income: fails the test. NY PM: `NP-ZN TSP=90` +$0.1k only (noise).
- **Nothing outside London moves the all-day worst week by more than $2.2k (all-day ALL), because the Jan 2026 London week (-$66k) is the worst week in all-day sums; the NY AM worst week (-$70,496 as a session) is lowered to -$67,485 (+$3.0k) by the NODE scratch.**

## DESIGN AND NUMBERS (so the search can be repeated)

- Keys: NQ-only `scr, scr2, spd, stk, tstop, cut`; menu per book: 7 singles (scr, scr2, spd, stk, t45, t90, cut) + 6 same-book pairs (spd+stk, stk+scr2, stk+scr, spd+scr2, t45+stk, t90+scr2) = 13 per book; stage 1 = 52 NY AM / 26 NY PM / 39 Asia rows (singles on NY PM and Asia reused from the existing BLD sets, pairs new, NY AM all new on the FIBK1T30 base). Stage 2 = cross-book rows from the top per-book fold-A rows, at most 3 keys per row (NY AM 44, NY PM 20, Asia 31). Cells total 96 / 46 / 70 (including the as-built reference row). Rows run: 3,444 stage 1 + 3,990 stage 2 + 1,512 plateau (pick neighbours 1,344 + NODE scr neighbours 168) = 8,946 exact (set, month) rows, all DONE. The London design had 1,440 cells because it crossed 45 rows with post-hoc floor and run rules; the floor hook is EX-JOINT item 3, not repeated here, so my families are 46-96 cells each (fewer cells: the share is a fraction of a smaller family; a 5-point difference is a few cells).
- The picks are made on fold A like the London pick; stage 2 was built from fold-A rankings only (no fold-B information used), the neighbours were built from the fold-A pick.
- Month coverage: all 42 months 2023-04..2026-10 for every set (Asia sets as built before 2023-10).
- Books interact in the joint set (a key on MF4 NODE moves MF5 OFI and MF1 FIB trades, e.g. FIB book $1,082,372 -> $1,059,499 when NODE scr is added on the V40C base): single-book sets cannot be added; every cell is a full joint run.
- Code: code/exk/ (exk_rows.py stage 1, exk_rows2.py stage 2, exk_rows3.py plateau, exk_final.py family / pick / null / windows, exk_plateau.py, exk_wl.py; exk_lib.py). Sets TL3_DX_{NY,NP,AS}_EXK_*, _EXK2_*, _EXK3*; disk writes about 1 GB; /mnt/l2 31 GB free throughout.

## WHAT THE RELAY SHOULD TAKE
- NY AM / NY PM / Asia: no key row beats the build on all-day drawdown across the folds; leave the three sessions' keys as built (NY AM `NY-FIB G=75/30;KT=1;TSP=120` etc.).
- If one change is wanted, the only row that passes "lower the all-day worst week without deepening last 3 / 6 months" is `NY-NODE SCRR=0.4/0.1` (cost: about -2% income; +$2.2k all-day worst week, +$18k L3M max DD, +$12k L6M max DD): evidence is weak (null p 0.05, narrow plateau). It needs the CUT / SPD key grammar only for the other rows, not for this one (SCRR exists).
