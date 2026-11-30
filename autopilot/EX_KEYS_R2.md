# EX_KEYS_R2: the London joint-key search on the TRUE v47 base, all four sessions (orders 1212Z item 3, 1240Z)

Research only. Exact engine, p484 fees, additive daily legs. Supersedes EX_KEYS.md.

**BASE ROW IDS (every all-day number on this page is on this base; windows from 2023-10-01):** NY AM `TL3_DX_NY_SBK4_K1T30` | Asia `TL3_DX_AS_LATE_off` | NY PM `TL3_DX_NP_SBK2_F2` | London `TL3_DX_LO_EXJ_V47` (TB0 + CRUDE CU=1.0 as `flat` 90 pt + BOND NFT=10/20; identical to my `TL3_DX_LO_EXK47_BASE`, max abs daily difference $0) | sleeve v47 with the 3,000 day cap: `TL3_DX_NY_IRSVIRZN96150_swm5_5_05c300_A` (NY09 6/150 swing300 market +1 s) + `TL3_DX_NY_EXSNY06D_tgt5_A` (NY06-D 5/150) + `TL3_DX_AS_IRX_Z06_A` + `TL3_DX_NP_IRZ_NP_6_150_A` + `TL3_DX_AS_EXSF006_stp150_A` (F006 25/150); Y03 / F005 / AS06 OFF. Base all-day (income / max DD / worst week / weekly DD): ALL $4,705,364 / -$99,266 / -$67,695 / -$67,695; EARLIER 2023-10..2025-09 $2,260,178 / -$84,849 / -$51,282 / -$75,346; LATER $2,445,186 / -$99,266 / -$67,695 / -$67,695; L6M $1,738,397 / -$51,205 / -$26,664 / -$26,664; L3M $539,573 / -$51,205 / -$26,664 / -$26,664; 2026 $2,031,044 / -$99,266 / -$67,695 / -$67,695. Fold A (2023-10..2025-03) $1,743,362 / -$84,849 / -$46,774 / -$55,975; fold B (2025-04..2026-10) $2,962,002 / -$99,266 / -$67,695 / -$67,695. L6M and L3M match EX_JOINT's v47 row to the dollar ($1,738,397 / $539,573); max DD and worst week match for ALL (EX_JOINT's ALL starts 2023-09, mine 2023-10, so income differs).

## ITEM 1: which sessions and books make the five worst all-day weeks (v47 base, trades per book)
| week | all-day | by session | books |
|---|---|---|---|
| 2026-02-02..08 | -$67,695 | Asia -$33,461, London -$20,508, NY AM -$10,079, NY PM -$2,950, sleeve F006 -$2,079 | NY-NODE -$27.7k (41 trades), AS-NR7 -$14.8k, LO-CRUDE -$14.8k, AS-PNF -$12.7k, AS-RSI -$6.0k, LO-BOND -$4.9k; exits: stops -$48.6k, early cuts -$19.7k, screens -$18.1k; days Wed -$36.3k, Thu -$34.5k, Fri -$29.9k |
| 2025-05-12..18 | -$51,282 | London -$32,917, NY PM -$21,239, Asia -$7,920 | LO-CRUDE -$47.7k (11 trades), NP-BOND -$13.5k, NP-DOW -$7.7k, AS-NR7 -$11.0k |
| 2025-10-27..11-02 | -$48,292 | NY PM -$30,562, NY AM -$16,726, Asia -$12,481, London +$9.0k | NP-BOND -$23.8k (2 trades), NY-FIB -$21.5k, AS-NR7 -$10.8k, NP-DOW -$8.2k |
| 2024-09-16..22 | -$46,774 | NY AM -$22,314, London -$8,282, Asia -$7,950, NY PM -$5,546, F006 -$4,064 | NY-FIB -$22.8k, NY-VA -$11.1k, LO-BOND -$10.8k, LO-CRUDE -$9.1k |
| 2026-01-05..11 | -$37,895 | NY AM -$48,437 (Asia +$14.7k) | NY-NODE -$27.4k, NY-FIB -$21.1k, NY-VA -$12.6k |
Read: NY AM books (NODE, FIB, VA) are in 4 of the 5 weeks, Asia in 4, London CRUDE in 2, NY PM BOND in 2; the worst week (-$67.7k) is Asia + London + NY NODE together, not London alone (London alone worst week -$33.5k). The sleeve is positive in all five except F006 (-$2.1k / -$4.1k). Full detail (trade counts, exits, days): code/exk47/exk_anat_out.txt; plateau tables: code/exk47/exk_plateau_out.txt.

## ITEM 2: FAMILY-LEVEL RESULT FIRST (same design as London: gate = all-day income >= 95% of base in fold A; pick = shallowest all-day max DD in A; read B; "improves" = better than base by more than $500 in fold B)
Cells = stage-1 rows (13 per book: scr, scr2, spd, stk, t45, t90, cut singles + 6 same-book pairs; reference row = base) + stage-2 cross-book rows (fold-A top per book, at most 3 keys). Row sets TL3_DX_{NY,NP,AS,LO}_EXK47*, EXK47B*, EXK47C* (NY PM names carry an N). About 10,000 exact (set, month) rows, all DONE; 37 months (2023-09..2026-10) each.
| session | cells | gate-pass A | improve B max DD | improve B worst week | improve B weekly DD | WORSEN B max DD | WORSEN B worst week | median B change DD / ww / wdd |
|---|---|---|---|---|---|---|---|---|
| NY AM | 80 | 54 | 1.9% | 7.4% | 0.0% | 61.1% | 55.6% | -$7,320 / -$2,942 / -$10,207 |
| NY PM | 54 | 35 | 17.1% | 2.9% | 2.9% | 28.6% | 62.9% | $0 / -$2,621 / -$2,621 |
| Asia | 84 | 60 | **68.3%** | **80.0%** | 80.0% | 20.0% | 13.3% | +$1,293 / +$2,428 / +$2,428 |
| London | 69 | 65 | 32.3% | 30.8% | 30.8% | 24.6% | 43.1% | $0 / -$25 / -$25 |
**Verdict: NY AM and NY PM keys do not help (NY AM: most cells deepen fold B). Asia is the only family with a family-level gain on the true base (about 2/3 of gate-passing cells shave fold-B max DD, 4/5 the worst week), London is split and the London gain is carried by the CRUDE scratch (below).** Caution: the gate is on fold A only; many Asia gate-passers cost income in B (the pick below -7.7% in B).

### Fold-A picks, read in fold B (strings as the build would take them; scr = SCRR=0.4/0.1, scr2 = SCRR=0.25/0.05, stk = STK=30/0.25, t45/t90 = TSP=45/90, cut = CUT=15/0.5, spd = SPD=60/0.25 has NO key in the relay parser: any row with SPD is not shippable)
| session | pick | A all-day | B all-day | base B $2,962,002 / -$99,266 / -$67,695 / -$67,695 | rank in B DD / ww |
|---|---|---|---|---|---|
| NY AM | `NY-VA SCRR=0.4/0.1` + `NY-OFI CUT=15/0.5` (on top of the v47 keys of those books) | $1,748,194 / -$70,820 / -$53,314 / -$53,314 | $2,781,756 / -$107,625 / -$78,302 / -$80,888 | fails (DD -$8.4k, ww -$10.6k) | 33 / 33 of 38 |
| NY PM | `NP-BOND SPD=60/0.25` + `NP-DOW TSP=90;SCRR=0.25/0.05` | $1,667,428 / -$77,066 / -$46,884 / -$50,210 | $2,681,697 / -$103,832 / -$92,772 / -$92,772 | fails (ww -$25.1k) | 32 / 32 of 32 |
| Asia | `AS-RSI STK=30/0.25` + `AS-PNF SCRR=0.4/0.1` | $1,748,253 / -$79,780 / -$53,287 / -$54,247 | $2,734,829 / -$98,328 / -$61,927 / -$61,927 | DD +$0.9k, ww +$5.8k, income -7.7% | 23 / **1** of 37 |
| London | `LO-CRUDE SPD=60/0.25` + `LO-BOND TSP=45;STK=30/0.25` (SPD: not shippable) | $1,677,181 / -$73,051 / -$54,492 / -$54,492 | $2,813,301 / -$96,070 / -$62,231 / -$62,231 | DD +$3.2k, ww +$5.5k, income -5.0% | 12 / 12 of 63 |

### Plateau (one parameter at a time; neighbours of each pick, exact) and shifted null (104 weekly shifts of the key effect, all-day)
- **Asia pick: plateau in the worst week** (all 8 neighbours have a B worst week between -$57.2k and -$65.2k vs -$67.7k; 6 of 8 keep a shallower B max DD; A max DD shallower in 7 of 8): STK 20/0.25 -$63.9k, 40/0.25 -$64.6k, 30/0.20 -$61.9k, 30/0.30 -$58.8k (B DD -$95.2k); SCRR 0.3/0.1 -$65.2k, 0.5/0.1 -$57.2k (B DD -$93.6k, B income $2,793,506), 0.4/0.05 -$60.8k, 0.4/0.15 -$62.7k. Shifted null: real gain +$938 max DD / +$5,768 worst week / +$5,768 weekly DD; shifts reach it 16.3% / 6.7% / 1.0% of the time (null max +$12.1k / +$11.3k / +$7.6k). Income cost: ALL -$222k (-4.7%), L6M -$136k, L3M -$47k.
- London pick: 9 of 10 neighbours keep a shallower B max DD, worst week better than base in 9 of 10 (SPD 60/0.3 -$78.4k is the exception); null shares 7.7% / 7.7% / 2.9%. Not shippable (SPD).
- NY AM pick: 0 of 8 neighbours keep a shallower B max DD. NY PM pick: 1 of 10. Null: NY AM gain negative (-$8.4k DD), NY PM negative (-$25.1k ww).

### Five windows, all-day, base vs pick (+ 2026 in the base row above)
| window | base | NY AM pick | NY PM pick | Asia pick | London pick (SPD) |
|---|---|---|---|---|---|
| ALL | $4,705,364 / -$99,266 / -$67,695 / -$67,695 | $4,529,951 / -$107,625 / -$78,302 / -$80,888 | $4,349,125 / -$103,832 / -$92,772 / -$92,772 | $4,483,082 / -$98,328 / -$61,927 / -$61,927 | $4,490,483 / -$96,070 / -$62,231 / -$62,231 |
| EARLIER | $2,260,178 / -$84,849 / -$51,282 / -$75,346 | $2,145,713 / -$107,625 / -$56,451 / -$106,587 | $2,108,795 / -$103,832 / -$56,305 / -$99,938 | $2,245,431 / -$79,780 / -$56,106 / -$72,823 | $2,103,790 / -$96,070 / -$54,492 / -$89,067 |
| LATER | $2,445,186 / -$99,266 / -$67,695 / -$67,695 | $2,384,238 / -$106,986 / -$78,302 / -$78,302 | $2,240,330 / -$102,209 / -$92,772 / -$92,772 | $2,237,650 / -$98,328 / -$61,927 / -$61,927 | $2,386,693 / -$88,077 / -$62,231 / -$62,231 |
| L6M | $1,738,397 / -$51,205 / -$26,664 / -$26,664 | $1,758,252 / -$66,699 / -$51,137 / -$51,137 | $1,635,568 / -$53,730 / -$29,606 / -$29,606 | $1,602,651 / -$47,675 / -$22,021 / -$22,021 | $1,667,854 / -$46,206 / -$21,344 / -$21,344 |
| L3M | $539,573 / -$51,205 / -$26,664 / -$26,664 | $541,266 / -$37,770 / -$17,748 / -$17,748 | $438,684 / -$53,730 / -$29,189 / -$29,189 | $492,750 / -$47,675 / -$20,956 / -$20,956 | $499,988 / -$46,206 / -$19,056 / -$19,056 |

### Does any row lower the all-day worst week without deepening L3M / L6M max DD (gate: ALL income >= 95% of base)?
- **Asia: yes, 30 rows; the pick `AS-RSI STK=30/0.25` + `AS-PNF SCRR=0.4/0.1`** (ALL worst week -$61,927 vs -$67,695, L6M DD -$47,675 vs -$51,205, L3M -$47,675 vs -$51,205, L6M worst week -$22,021 vs -$26,664). Single-book alternative: `AS-PNF SCRR=0.4/0.1` alone (A $1,758,802 / -$80,390 / -$57,143; B $2,779,224 / -$101,103 / -$64,702 / -$64,702: worst week +$3.0k, DD $1.8k deeper). Also `AS-NR7 CUT=15/0.5` + `AS-PNF SCRR=0.4/0.1` (ALL $4,502,473 / -$100,093 / -$63,692; L6M DD -$49,360, L3M -$49,360: ok).
- London: `LO-CRUDE SCRR=0.25/0.05` (ALL $4,637,154 / -$94,189 / -$58,282 / -$58,620; L6M -$48,835 / -$21,659; L3M -$48,835 / -$21,659: ok). TSP=90 + SCRR 0.25/0.05 on CRUDE also ok (ALL $4,672,844 / -$91,875 / -$58,282). SPD-containing rows are listed in the data but not shippable.
- NY AM: only `NY-FIB SCRR=0.4/0.1` (worst week -$59,440) and it DEEPENS L6M/L3M (-$59,733): fails. NY PM: only `NP-BOND TSP=90;SCRR=0.25/0.05` (worst week -$62,297), deepens L6M/L3M (-$56,263): fails.

## 1240Z ITEM A: CRUDE SCRR on the true base (London alone and all-day; other sessions at v47; base ids above). Sets TL3_DX_LO_EXJ_V47scr25/30/35/40 (SCRR a/0.05, from EX_JOINT), same additive composition
| row | ALL | L6M | L3M | 2026 | fold A | fold B |
|---|---|---|---|---|---|---|
| V47 (no scratch) | $4,705,364 / -$99,266 / -$67,695 / -$67,695 | $1,738,397 / -$51,205 / -$26,664 | $539,573 / -$51,205 / -$26,664 | $2,031,044 / -$99,266 / -$67,695 | $1,743,362 / -$84,849 / -$46,774 | $2,962,002 / -$99,266 / -$67,695 |
| **SCRR 0.30/0.05** | $4,743,381 / -$91,344 / -$58,107 / -$58,107 | $1,755,435 / -$48,835 / -$18,154 | $572,087 / -$48,835 / -$18,154 | $2,081,059 / -$88,010 / -$58,107 | $1,754,323 / -$91,344 / -$37,617 | $2,989,059 / -$88,010 / -$58,107 |
| SCRR 0.25/0.05 | $4,637,154 / -$94,189 / -$58,282 / -$58,620 | $1,729,510 / -$48,835 / -$21,659 | $550,460 / -$48,835 / -$21,659 | $2,032,488 / -$88,185 / -$58,282 | $1,699,419 / -$94,189 / -$37,617 | $2,937,735 / -$88,185 / -$58,282 |
| SCRR 0.35/0.05 | $4,731,220 / -$88,670 / -$58,773 / -$58,773 | $1,737,505 / -$48,835 / -$13,419 | $565,564 / -$48,835 / -$13,419 | $2,058,422 / -$86,420 / -$58,773 | $1,758,000 / -$88,670 / -$37,617 | $2,973,220 / -$86,420 / -$58,773 |
| SCRR 0.40/0.05 | $4,721,017 / -$88,670 / -$58,070 / -$58,070 | $1,715,514 / -$50,685 / -$13,419 | $538,103 / -$50,685 / -$13,419 | $2,031,843 / -$85,716 / -$58,070 | $1,788,916 / -$88,670 / -$37,617 | $2,932,100 / -$85,716 / -$58,070 |
London alone L3M: none $80,221 / -$33,808; 0.30/0.05 $112,735 / -$34,977; ALL none $265,151 / -$119,264 / -$33,456; 0.30/0.05 $303,168 / -$102,233 / -$40,351. Split-sample: the London family's fold-A pick (shallowest all-day max DD in A, 65 gate-passers) is the SPD row above, not a scratch row; among SHIPPABLE rows the SCRR 0.25-0.40/0.05 rows are the best on the worst week in both folds (A worst week -$37.6k vs -$46.8k; B -$58.1k..-$58.8k vs -$67.7k) and 0.30/0.05 improves income (+$38k ALL). Plateau: SCRR 0.25..0.40 with c = 0.05 all give B max DD +$11.5k..+$13.5k and worst week +$9.0k..+$9.6k (EX_JOINT adds c = 0.00 / 0.10 / 0.15 and a = 0.20 / 0.50: weaker or neutral). Shifted null on the all-day (104 shifts): 0.30/0.05 real gain +$7,922 max DD / +$9,588 worst week; shifts reach it 4.8% / 9.6%; 0.35/0.05 real +$10.6k / +$8.9k, 1.0% / 6.7%; 0.40/0.05 +$10.6k / +$9.6k, 1.0% / 2.9% (weekly DD 0.0%). **The scratch survives the shifted null for max DD and weekly DD (1-5%), the worst week at 3-10%; fold B improves; SCRR 0.30/0.05 is on a plateau of 0.25-0.40.**

## 1240Z ITEM B: Asia late entry 0 / 50 / 75 (other sessions v47; base ids above; all-day)
| row | ALL | EARLIER | LATER | L6M | L3M | 2026 |
|---|---|---|---|---|---|---|
| `TL3_DX_AS_LATE_off` (late 0, v47) | $4,705,364 / -$99,266 / -$67,695 / -$67,695 | $2,260,178 / -$84,849 / -$51,282 / -$75,346 | $2,445,186 / -$99,266 / -$67,695 / -$67,695 | $1,738,397 / -$51,205 / -$26,664 / -$26,664 | $539,573 / -$51,205 / -$26,664 / -$26,664 | $2,031,044 / -$99,266 / -$67,695 / -$67,695 |
| `TL3_DX_AS_LATE_50` | $4,632,045 / -$96,542 / -$66,077 / -$66,077 | $2,230,077 / -$87,884 / -$53,923 / -$73,833 | $2,401,968 / -$96,542 / -$66,077 / -$66,077 | $1,697,931 / -$50,890 / -$32,344 / -$32,344 | $541,396 / -$50,890 / -$26,349 / -$26,349 | $1,987,950 / -$96,542 / -$66,077 / -$66,077 |
| `TL3_DX_AS_LATE_75` | $4,508,809 / -$96,778 / -$62,343 / -$62,343 | $2,196,467 / -$91,075 / -$48,554 / -$71,371 | $2,312,342 / -$96,778 / -$62,343 / -$62,343 | $1,630,219 / -$48,761 / -$28,226 / -$28,226 | $544,628 / -$48,761 / -$23,835 / -$23,835 | $1,906,225 / -$96,778 / -$62,343 / -$62,343 |
Fold A / B: late 0 A $1,743,362 / -$84,849 / -$46,774, B $2,962,002 / -$99,266 / -$67,695; late 50 A $1,709,462 / -$87,884 / -$43,422, B $2,922,583 / -$96,542 / -$66,077; late 75 A $1,687,883 / -$91,075 / -$41,738, B $2,820,926 / -$96,778 / -$62,343. Read: late 75 lowers the all-day worst week by $5.4k (ALL / 2026) and L3M by $2.8k, costs $196k income (-4.2%) and deepens the EARLIER max DD ($6.2k) and the L6M worst week ($1.6k); late 50 is nearly neutral (-1.6% income, worst week +$1.6k, L6M worst week $5.7k deeper). Same numbers as EX_JOINT's v47 table (Y03 off): the v47 key is late 0.

## ITEM 3: KEYS OF THE v47 BASE THE ENGINE CANNOT MODEL, and keys tested
- Base keys modelled in the four base rows (engine location): NY-FIB G=75/30;KT=1;TSP=120 (gb + `ir.tstop` + event file with target), NY-VA G=67/70;XS=1.5;XSV=2 (`ir.xs {k 1.5, need 2}` = 2 of the leaders must agree; XSV = vote 2 is my reading of the relay's key, AUD called it not modelled), NY-NODE G=67/70;TSP=90, NY-OFI G=75/70;STK=30/0.25; Asia NR7 / RSI (SCR via ec scratch, LK, TK, ZH=20 zone) / PNF (CUT=15/0.75, ZS=20); NP-BOND CU=0.8 (ec flat 96), SHV=4 (wnt shave), ZH=10, G=75/50, CUT=15/0.75; NP-DOW CU=1.0 (flat 80), ZH=30, G=67/70, XS=2.0; London CRUDE LK / TK (ev_profit), CU=1.0 = ec `flat` d = 90 pt (the book's median stop, my assumption; at 1.0 it sits at the stop so it is close to a no-op), IMB ZH=50 / TR=50 / XS=1.5 / XSP=30, BOND TR=50, SCRR=0.4/0.1, NFT=10/20 (ec `nft`, X 10 pt, N 20 min); late entries Asia 0 / London 75 / NY PM 50 (event files); Asia one re-entry ON (mx_algo).
- NOT modelled or only approximated: (a) day-cap and lots tables beyond the lots observed in the set files; (b) the live profit-lock timing (LK) is the ev_profit approximation; (c) XSV as above; (d) CU=1.0 on CRUDE with the stop distance assumed; (e) NY PM has no re-entry rule (only Asia has "one re-entry"; NP_R7_BUILD_ONE carried one by mistake and was dropped for SBK2_F2); (f) NY AM late entry / NY lots: as in the event files.
- Keys tested and their engine form: SCRR a/c = `scr [a, c]` (R = the book's stop; EX-JOINT's CRUDE SCR=0.3/0.05 IS this rule); STK a/c = `stuck [a, c]`; TSP n = `tstop [n]` (hard time stop, winners too); CUT a/c = `cutat [a, c]` (same code as the modelled AS-PNF CUT=15/0.75); **SPD = `spd [60, 0.25]`: exists only in the research manager, NO relay key: every row with SPD is not shippable**. Rows with `scr` on LO-BOND replace nothing (the base already has SCRR=0.4/0.1).

## Caveats
- All in-sample; the pick is fold A; stage-2 rows are built from fold-A rankings only. Asia's family-level gain is the one to examine; it is partly an income trade (-4.7% ALL).
- Gate is on fold A income only; the picks' B income is lower (Asia -7.7%, London -5.0%).
- Code: code/exk47/ (exk_rows.py, exk_rows2.py, exk_rows3.py, exk_final.py, exk_plateau.py, exk_extra.py, exk_anat.py, exk_lib.py). Sets TL3_DX_*_EXK47*, EXK47B*, EXK47C*; /mnt/l2 about 30 GB free.
