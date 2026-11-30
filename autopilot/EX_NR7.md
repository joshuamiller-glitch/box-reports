# EX_NR7 (agent EX-NR7, order 1643Z item 1, 30 Nov 2026): AS-NR7 repair, every layer at once, exact engine

BASE ROW for every number: `TL3_DX_AS_LATE_off` (true v47 Asia row, whole row incl. AS-RSI MF2 and AS-PNF MF3 as built; only MF1 = AS-NR7 changed in each set). Cells = income / max DD (daily) / worst week / weekly DD, p484 basis ($4.84 per lot), day = ET exit + 7 h, 42 months 2023-04..2026-10 (Nov 2025 absent). Windows: L3M 2026-08..10, L6M 2026-05..10, EARLY 2023-04..2025-09 (the prior years), LATE 2025-10..2026-10. In-sample unless marked. Bare row: L3M $82,420 / -$31,290 / -$14,177 / -$28,844; L6M $443,443 / -$31,290 / -$14,177 / -$28,844; EARLY $398,788 / -$51,117 / -$36,512 / -$47,691; LATE $671,465 / -$40,812 / -$33,461 / -$33,524; all $1,070,253 / -$51,117 / -$36,512 / -$47,691; 4,157 trades (NR7 1,983).
Code `code/exnr7/` (nr.py builders, layers.py, joint.py, repl.py, store.py / an.py / wf.py scoring). Sets `TL3_DX_AS_NR_*` in the exact sets dir. Exact rows ran on server C and server D (nice 12, one engine process per set-month) and on the shared dispatcher; box 1 only built sets and scored. About 7,200 exact set-months.

## ANSWER FIRST
1. **Best AS-NR7 setting (drawdown-first after the prior-years filter): keep the book as built and add the Heikin-Ashi AGREE filter with run 4, width 0.40 x ATR(14), on its own bar row (time_m_4): set `TL3_DX_AS_NR_J_hN4W40_e0_x0_r240_z0` (= EX-LIVE `TL3_DX_AS_XL_HW_A_MF1_N4_W40`).** vs bare: L3M $107,511 / -$25,692 / -$11,441 / -$16,765; L6M $449,471 / -$31,564 / -$11,441 / -$16,765; 2026 $679,983 / -$33,259 / -$27,243 / -$27,243 (bare $596,551 / -$40,812 / -$33,461); EARLY $466,571 / -$50,049 / -$35,157 (bare $398,788 / -$51,117 / -$36,512); LATE $742,746 / -$33,259 / -$27,243 (bare $671,465 / -$40,812 / -$33,461); all $1,209,317 / -$50,049 / -$35,157 / -$41,658 (+13% income, DD -$1.1k, 3,789 trades). It is better than bare in both halves and in L3M / L6M / 2026. Honest limits: the L6M max DD is only equal to bare (-$31,564 vs -$31,290); the gain is income plus a shallower L3M / 2026 / worst week; 2023 alone was worse (Apr-Dec 2023 $24k vs $47k). The width / run plateau (24 Heikin cells) is a selection family, so this is a pick from a family, not a fresh test.
   - Same-count random skip of NR7 trades (trade-level surrogate on the bare NR7 trades, 3,000 draws, same 1,611 NR7 trades kept, RSI / PNF fixed): income all p = 0.00 (random mean $994,756 vs $1,209,317); L6M income p = 0.06; L3M income p = 0.08; max DD all p = 0.18, L6M DD p = 0.38 = the drawdown gain is NOT distinguishable from random skipping; the income gain is.
2. **The NY-FIB early ratchet does NOT transfer to AS-NR7 (part a).** All 20 cells (keep 50/67/75/85 x arm 15/20/30/40/50% of target): L6M income $198k-$332k vs $443k (-25% to -55%), none has a shallower L6M max DD (-$31.6k to -$52.2k vs -$31.3k). Only L3M looks good for arm 30 (67/30: $95,652 / -$17,671 / -$9,812) and it is the worst cell in the prior years (EARLY $274,651 / -$115,472). **With or without the present LK / TR gives IDENTICAL results in all 20 cells** (the ratchet stop is above the +10 pt lock and the 1R trail from the first arm to the 80 pt target, so they never act). The naked bracket 40/80 without lock and trail (A_ref_O): L3M $110,606 / -$28,049, L6M $438,856 / -$39,269, EARLY $448,172 / -$62,982: the present LK / TR buys about $8k of L6M DD and $12k of EARLY DD. Reason the ratchet hurts: NR7 breakouts need room (it cuts the 80 pt winners).
3. **Prior-years filter removes every recents winner except the Heikin family and the re-entry skip.** Single layers that look good in L3M / L6M but are worse in 2023-25: ratchet 67/30 (EARLY DD -$115k), bar row tm180 (3-minute; L3M $196,137 / -$25,733, L6M $429,611 / -$28,130, but EARLY $227,049 / -$73,196, all $903,340), tm300, cutat 30 min 0.5 R (L6M $439,852 / -$26,725, EARLY DD -$57,696), stuck 20/0.1, tstop 120, partial cut, bracket 60/80 (L3M $48k, EARLY DD -$65k). Passing: re-entry skip 2 (`C_gov2`, c_gov loss_same_ge 1 -> 2; EX-GUARD's finding): L3M $118,328 / -$32,995, L6M $446,057 / -$34,761, EARLY $414,787 / -$46,272, LATE $712,634 / -$39,810, all $1,127,421 / -$46,272 / -$35,333 / -$42,734; and Heikin agree (N2, N3, N4 width 0.4, N5 width 0.35).
4. **JOINT (part b/c/d together, 75 + 8 + 8 sets exact, factorial HA x re-entry x loss exit x bar row x exits as built / no LK-TR; Josh method: EARLY income >= 90% of bare and EARLY DD no worse; L6M and L3M income >= 95%; rank L6M DD):** 14 NR7 sets are eligible; **adding layers on top of the Heikin pick does not help**: HA N4 W40 + skip 2: all $1,200,817 / -$52,227, L6M DD -$34,144; + cutat 30/0.5: all $1,144,118 / -$54,362 (EARLY DD worse); HA W25 + skip 2: all $1,188,447 / -$52,941, L6M DD -$34,290; HA N5 W35 + skip 2 + cutat: $1,109,987 / -$56,340; HA + no LK/TR: DD -$41k to -$74k worse. Skip 2 raises L3M (+$13k) but deepens L6M / L3M DD in every combination. Bar row tm180 with HA or skip 2 looks good in L6M ($468k-$505k) and is worse in the earlier years (see the table). Ratchet joint sets (67/30 with/without HA N3 and skip 2): all lose, EARLY DD -$60k to -$115k.
5. **Method validation (walk-forward on the CHOICE, monthly refit, Jul 2025-Oct 2026, 15 months; same rule on the whole pool of 216 NR7 settings):** WF $682,196 / -$47,327 / -$35,845 vs bare same months $700,952 / -$40,812 / -$33,461; better than bare in 6 of 15 months (40%; gate 58% fails); random pick from the whole grid mean income $621,842, DD -$55,588 (the WF pick beats 77% of random picks on income, 82% on DD); random pick from the eligible set mean $702,290 / -$51,757 = the rule adds nothing over random choice among eligible settings. Picks change nearly every refit (9 distinct). **The method does not validate; the Heikin pick stands on its all-month, both-halves evidence, not on the selection rule.** (EX-LIVE's independent WF on stacked entry filters says the same, 46-49%.)
6. **Best REPLACEMENT book for the NR7 slot: none beats the repaired NR7.** (i) EX-HF high-frequency / larger-target books (12 HF_V2 MAIN sets + G3090, 6 lots, their own brackets, no lock/trail) in the MF1 slot: all lose 12-47% of income; best L6M DD is -$30,964 (time_m_240 CCI cells) at L6M income $276k-$286k and EARLY DD -$49k to -$61k; best total `R_hf_pnf_7_2` all $940,013 / -$53,113. (ii) EX-LIVE stacked NR7 entry sets in the slot: `R_xl_S_MF1_full90` (all-month DD-first pick, in-sample by construction) all $1,176,327 / -$47,384 / -$28,704 with L6M $395,123 / -$29,090 (income -11%, fails the 95% gate); `R_xl_R5` all $1,247,667 / -$51,983 with L6M DD -$36,260; `R_xl_H1P` $1,220,462 / -$53,382. None has shallower DD than the HA N4 W40 pick at >= its income in the same windows (table 5).
7. **Not done / honest list.** (a) Struct stop and landscape L2 keys (imb, sup, swp, abs) not run on NR7 (EX-GUARD: AUC 0.52, rule loses $80k on NR7). (b) Non-time bar rows vol_350 / rng_20 / rng_28 ran in the screen (rng20 L6M DD -$80,820, rng28 -$46,982, vol350 pruned at L6M), no HA on them. (c) Event timestamps of regenerated rows use signal + 2 s (live file shows +2..+13 s from the next print); identity check Oct 2026: 171 vs 172 trades, $60,590 vs $60,526. (d) Lots fixed at 6 in every bracket cell, so stop 20 / 30 cells carry less $ risk (their weak results are not a sizing effect: income per trade also falls). (e) 65 screen sets that failed the L6M gate (income < 85% of bare) were run for L3M / L6M and part of the prior years only (rows saved for server time); 37 joint sets that failed the recents gate likewise. All tables below list only complete 42-month sets unless stated.

## Table 1: ratchet (a), L3M / L6M (complete in recents; W = with present LK/TR, identical to O)
| set | L3M | L6M |
|---|---|---|
| BASE LATE_off | $82,420 / -$31,290 / -$14,177 / -$28,844 | $443,443 / -$31,290 / -$14,177 / -$28,844 |
| A_50_30 | $86,378 / -$18,955 / -$9,067 / -$16,998 | $232,159 / -$31,566 / -$12,521 / -$26,934 |
| A_67_20 | $103,064 / -$26,851 / -$19,952 / -$22,102 | $266,936 / -$31,836 / -$19,952 / -$27,239 |
| A_67_50 | $123,378 / -$28,286 / -$15,499 / -$21,814 | $331,896 / -$32,762 / -$18,272 / -$21,814 |
| A_75_20 | $97,552 / -$33,812 / -$23,898 / -$29,013 | $251,074 / -$33,812 / -$23,898 / -$29,013 |
| A_50_40 | $69,571 / -$34,842 / -$17,419 / -$33,136 | $251,004 / -$34,842 / -$21,405 / -$33,136 |
| A_67_40 | $86,576 / -$26,816 / -$15,499 / -$24,064 | $249,567 / -$35,206 / -$19,832 / -$24,064 |
| A_85_20 | $90,792 / -$35,977 / -$25,188 / -$30,648 | $240,095 / -$35,977 / -$25,188 / -$30,648 |
| A_67_30 | $95,652 / -$17,671 / -$9,812 / -$11,952 | $230,805 / -$38,189 / -$11,856 / -$28,859 |
| A_75_30 | $85,265 / -$29,598 / -$20,058 / -$26,784 | $219,814 / -$38,734 / -$20,058 / -$27,829 |
| A_85_30 | $78,475 / -$31,508 / -$20,663 / -$29,369 | $197,748 / -$45,985 / -$20,663 / -$29,459 |
| A_75_50 (worst) | $96,093 / -$52,239 / -$32,413 / -$50,196 | $317,768 / -$52,239 / -$32,413 / -$50,196 |
(Remaining cells of the 20 are in the same range; full list in the run files `TL3_DX_AS_NR_A_<keep>_<arm>_<W|O>`.)

## Table 2: loss exits and re-entry (c), complete sets, 6 windows (rows ranked by L6M DD)
| set | L3M | L6M | EARLY | LATE | all |
|---|---|---|---|---|---|
| BASE | $82,420 / -$31,290 / -$14,177 | $443,443 / -$31,290 / -$14,177 | $398,788 / -$51,117 / -$36,512 | $671,465 / -$40,812 / -$33,461 | $1,070,253 / -$51,117 / -$36,512 |
| cutat 30 min 0.5 R | $87,799 / -$26,725 / -$12,225 | $439,852 / -$26,725 / -$12,225 | $381,470 / -$57,696 / -$42,396 | $656,392 / -$41,307 / -$31,806 | $1,037,862 / -$57,696 / -$42,396 |
| stuck 20 min 0.1 R | $64,386 / -$26,809 / -$12,984 | $425,244 / -$26,809 / -$12,984 | $348,563 / -$58,162 / -$40,421 | $692,609 / -$37,552 / -$27,241 | $1,041,172 / -$58,162 / -$40,421 |
| tstop 120 | $73,372 / -$27,473 / -$10,966 | $435,342 / -$27,473 / -$10,966 | $224,415 / -$63,960 / -$38,692 | $651,055 / -$44,119 / -$35,045 | $875,470 / -$63,960 / -$38,692 |
| cutat 15 min 0.5 R | $70,371 / -$28,180 / -$13,107 | $441,421 / -$28,180 / -$13,107 | $348,428 / -$60,704 / -$33,273 | $683,730 / -$37,727 / -$32,936 | $1,032,157 / -$60,704 / -$33,273 |
| partial cut 75% | $75,506 / -$28,437 / -$11,997 | $394,674 / -$28,437 / -$11,997 | $379,180 / -$48,902 / -$36,904 | $614,511 / -$43,407 / -$34,051 | $993,690 / -$48,902 / -$36,904 |
| re-entry cooldown 15 min | $104,353 / -$29,331 / -$14,177 | $432,927 / -$29,331 / -$14,177 | $375,338 / -$57,904 / -$40,069 | $654,723 / -$46,372 / -$39,021 | $1,030,061 / -$57,904 / -$40,069 |
| re-entry rule off (no one-new-extreme) | $89,889 / -$32,157 / -$11,869 | $467,300 / -$32,157 / -$11,869 | $384,028 / -$60,023 / -$35,947 | $682,191 / -$42,564 / -$37,594 | $1,066,219 / -$60,023 / -$37,594 |
| same-side-loss skip 2 (C_gov2) | $118,328 / -$32,995 / -$15,314 | $446,057 / -$34,761 / -$15,314 | $414,787 / -$46,272 / -$35,333 | $712,634 / -$39,810 / -$29,460 | $1,127,421 / -$46,272 / -$35,333 |
| skip 3 / skip off | $100,576 / -$37,794 | $410,785 / -$40,526 | $407,799 / -$56,320 | $652,799 / -$53,658 | $1,060,598 / -$56,320 |
Landscape xs (ES/RTY/YM against, 2 leaders): xs15 L6M $427,305 / -$27,897, EARLY pruned; xs10 L6M $348,182; speed cuts lose 55-65% of L6M income; scratch cuts lose 45%. Consistent with EX-GUARD (landscape exits fail on NR7).

## Table 3: bracket and bar row (d), L3M / L6M (complete in recents)
| set | L3M | L6M | EARLY | all |
|---|---|---|---|---|
| bar row tm180 (3 min, 40/80) | $196,137 / -$25,733 / -$2,976 | $429,611 / -$28,130 / -$8,505 | $227,049 / -$73,196 / -$36,068 | $903,340 / -$73,196 / -$46,520 |
| bar row tm300 (5 min) | $126,742 / -$27,014 / -$18,838 | $378,801 / -$27,014 / -$18,838 | $227,787 / -$82,369 / -$38,617 | $810,965 / -$82,369 / -$38,617 |
| bar row tm120 (2 min) | $97,801 / -$35,870 | $333,219 / -$90,671 | pruned | |
| bar row rng20 / rng28 / vol350 | $74,807 / -$80,820; $53,038 / -$45,243; vol350 pruned | $315,538 / -$80,820; $275,940 / -$46,982 | pruned | |
| stop 60 / target 80 | $48,014 / -$25,433 | $421,985 / -$34,884 | $329,512 / -$65,134 | $985,536 / -$65,134 |
| stop 60 / no target | $124,907 / -$27,964 | $377,706 / -$41,229 | $377,453 / -$92,444 | $994,012 / -$92,444 |
| stop 40 / target 120 | $72,169 / -$21,620 | $325,826 / -$31,592 | pruned | |
| stops 20 / 30, any target | L6M DD -$32k to -$60k, L6M income $116k-$269k | | pruned | |

## Table 4: Heikin-Ashi agree (b), complete, EX-LIVE rows reused (same row, bare exits)
| set | L3M | L6M | EARLY | LATE | all |
|---|---|---|---|---|---|
| HA run 4, width 0.40 (PICK) | $107,511 / -$25,692 / -$11,441 | $449,471 / -$31,564 / -$11,441 | $466,571 / -$50,049 / -$35,157 | $742,746 / -$33,259 / -$27,243 | $1,209,317 / -$50,049 / -$35,157 |
| HA run 5, width 0.35 | $117,722 / -$23,818 / -$6,156 | $459,904 / -$35,675 / -$12,681 | $445,741 / -$49,291 / -$38,006 | $747,965 / -$35,675 / -$23,474 | $1,193,706 / -$49,291 / -$38,006 |
| HA run 3, width 0.25 | $105,092 / -$28,801 / -$9,951 | $437,827 / -$30,602 / -$9,951 | $456,793 / -$51,807 / -$29,514 | $751,348 / -$30,602 / -$27,942 | $1,208,141 / -$51,807 / -$29,514 |
| HA run 3 plain | $87,890 / -$28,841 / -$13,113 | $452,813 / -$39,545 / -$13,113 | $479,514 / -$51,057 / -$32,377 | $787,983 / -$39,545 / -$23,841 | $1,267,497 / -$51,057 / -$32,377 |
| HA run 2 plain | $89,531 / -$29,898 / -$9,126 | $424,814 / -$32,772 / -$9,126 | $413,154 / -$49,561 / -$33,626 | $654,832 / -$44,341 / -$27,812 | $1,067,986 / -$49,561 / -$33,626 |
| HA run 4 plain | $85,420 / -$28,886 / -$9,391 | $429,801 / -$28,886 / -$9,391 | $393,619 / -$56,034 / -$33,807 | $754,370 / -$30,575 / -$21,487 | $1,147,990 / -$56,034 / -$33,807 |
| OPPOSE (any run 1-8) | worse in every window: run 3 all $586,034 / -$125,987; run 8 all $726,326 / -$64,554 | | | | |
Runs 1,2,3,4,5,6,8 agree/oppose all measured (HN_* rows). Plain run-3 has the highest income but a deeper L6M DD (-$39.5k).

## Table 5: replacement books in the NR7 slot (MF1), all 42 months
| set | L3M | L6M | EARLY | LATE | all |
|---|---|---|---|---|---|
| BASE | $82,420 / -$31,290 | $443,443 / -$31,290 | $398,788 / -$51,117 | $671,465 / -$40,812 | $1,070,253 / -$51,117 |
| R_xl_S_MF1_full90 (in-sample pick) | $76,392 / -$28,841 | $395,123 / -$29,090 | $473,540 / -$47,384 | $702,787 / -$32,579 | $1,176,327 / -$47,384 / -$28,704 |
| R_xl_R5 | $96,166 / -$28,841 | $456,555 / -$36,260 | $479,655 / -$51,983 | $768,012 / -$39,646 | $1,247,667 / -$51,983 |
| R_xl_KN | $126,045 / -$29,856 | $385,292 / -$30,851 | $412,553 / -$55,557 | $651,703 / -$38,528 | $1,064,255 / -$55,557 |
| R_hf_pnf_7_2 (EX-HF) | $126,493 / -$32,945 | $293,622 / -$32,945 | $379,584 / -$53,113 | $560,429 / -$33,909 | $940,013 / -$53,113 |
| R_hf_time_m_240_6 (EX-HF) | $109,306 / -$30,964 | $286,224 / -$30,964 | $276,126 / -$48,785 | $508,849 / -$30,964 | $784,975 / -$48,785 |
| R_hf_vol_2600_9 (EX-HF) | $143,648 / -$37,646 | $299,049 / -$37,646 | $333,357 / -$44,792 | $535,680 / -$49,211 | $869,037 / -$49,211 |
Other cells (J_full75, R4, H1P, M_1026, L2 states, 9 more EX-HF books) are in the same range and none passes the 95% L6M income + EARLY filter with a shallower DD.

## Selection and controls recap
- Method (fixed before reading): eligible = EARLY income >= 90% of bare AND EARLY max DD no worse than bare; L6M and L3M income >= 95% of bare; pick = shallowest L6M DD, then L3M DD, then L6M worst week. 14 of 216 NR7 settings eligible; the top one (Heikin N4 W40) is the pick above. A non-NR7 row (HA on AS-PNF) ranked first mechanically and was excluded.
- Monthly walk-forward on the rule: see item 5 (fails the 58% gate).
- Controls: same-count random skip (item 1), random pick from grid and from the eligible set (item 5). Exact random-skip rows of EX-LIVE (RND1-3) agree in direction.

## For the relay (build note, not a rule change)
The Heikin-Ashi agree filter on AS-NR7 is already specified in HA_AGREE_PACK.md (run 4, width 0.40 x ATR14 is the new setting for the plateau cell; EX-LIVE's addendum has the width definition). Nothing in this page touches live or execution servers.
