# EX_V102_NPA04 (EX-NYPM, 4 Dec 2026, order 0320Z): NPA04 x2 rows, knock-out reconciliation, base dependence

## 1. The set as run (TL3_EXN_NP100_ADD_NPA04x2_TG, read from the JSON and the event file; tape/exact engine)
- NPA04 stream MF33: 1,252 entries, 2 lots, stop 25 / target 25 points (rr 1.0), exit_ts = entry + 35 minutes (cell d_x25_T35_cd1), plain ls_mgr rr 1.0, no gb / tr / cut key. Stream day cap [28,000, 8,400] (= 14,000 / 4,200 per lot x 2).
- NY PM layers with NPA04 added (tags MF2 MF3 MF30 MF31 MF33): lay_hooks stack_caps profit = 20,160 (= 11,200 x 18 / 10, 18 lots = MF2 + MF3 + MF30 x4 + MF31 x2 ... as the set sums them) loss 0; dl_hooks book X = 3 close (per book) and stack Y = 6,000 per lot, mode new; sizer thr 0.4 lo 0.5; MF30 NPA02 x4 cap [56,000, 16,800], MF31 NPA10 x2 [28,000, 8,400], MF2 / MF3 [84,000, 25,200].
- The alternative 20 / 20 + 20-minute exit is NOT the passing row.

## 2. Knock-out reconciliation (rule applied: Josh's text: net > 0 in H0, H1, H2 and H1, H2 >= 60% of H0; H0 = newest 6-month, counted back from 2026-10-30)
- My earlier 'knock-out PASS' used a period split of my own (the P0..P4 of the gates run) that does not reproduce the H0..H4 below; it is VOID. With the rule above and H0 = 2026-05-01..2026-10-30, EX-GATE's result reproduces: NPA04 x2 FAILS (H2 = 43% of H0; EX-GATE 39% on its slightly different edge dates). Every KO PASS / no in my 4 Dec gates table (EX_V100_NYPM.md) is replaced by the table below.
- Half-years ($k, exact daily series, Nov 2025 zeroed): H0 2026-05-01..10-30, H1 2025-10-31..2026-04-30, H2 2025-05-01..10-30, H3 2024-10-31..2025-04-30, H4 2024-05-01..10-30.

Delta of each row vs the v102 / v100 NY PM set (identical to 0.1k on v100 and v102: the chop cap sits in NY AM and does not touch the NY PM delta):

| row | H0 / H1 / H2 / H3 / H4 ($k) | H1, H2 vs H0 | knock-out |
|---|---|---|---|
| A NPA04 x2 | +12.7 / +17.1 / +5.5 / +13.1 / +4.4 | H1 135% H2 43% | FAIL |
| A pair ext15tr50+cut15r38 | +13.3 / +17.6 / +8.2 / +8.7 / +4.1 | H1 132% H2 61% | PASS |
| C NPC04 x1 | +16.5 / +5.9 / +0.2 / -22.1 / +5.4 | H1 36% H2 1% | FAIL |
| A+C | +27.9 / +15.5 / +6.6 / -9.9 / +6.5 | H1 56% H2 24% | FAIL |
| A+D | +29.0 / +35.9 / +37.0 / +32.9 / +11.2 | H1 124% H2 127% | PASS |
| C+D | +43.8 / +34.0 / +30.2 / -1.6 / +9.1 | H1 78% H2 69% | PASS |
| A+C+D | +55.9 / +40.3 / +41.9 / +17.9 / +11.4 | H1 72% H2 75% | PASS |

Own streams inside the NPA04 x2 set (x lots, with layers): MF33 NPA04 x2 +12.7 / +4.9 / +7.4 / +13.1 / +4.4 (39% / 58%: fails); MF31 NPA10 x2 +15.1 / +6.4 / +10.0 / +18.0 / +16.3 (42% / 66%: fails on H1); MF30 NPA02 x4 +7.4 / +23.7 / +24.6 / +18.5 / +7.5 (H0 smallest: 322% / 333%, passes); MF2 BOND +77.4 / +29.7 / +42.4 (38% / 55%); MF3 DOW +66.7 / +36.5 / +13.1 (55% / 20%). So the NY PM family itself shows the same recency pattern (best in the newest half): NPA04 is not worse than NPA10 on this rule.

## 3. Reading
- NPA04 x2 plain: KO FAIL (H2 43%). The profit + loss key pair (target x1.5 + trail armed 50% + cut-at 15 min R 0.38) PASSES at +13.3 / +17.6 / +8.2 (H2 61%, margin thin; H3 / H4 +8.7 / +4.1). That key pair is therefore the candidate to carry, not the plain row.
- NPA04 + NPC04 fails (C is negative in H3). A + D and C + D and A + C + D pass the rule but A + C + D has the 2024-02 interplay day (DD 30.9k).
- BASE DEPENDENCE (EX-GATE luck by base: v84 19-23, v93 16, v96 10, v100 30, v102 30). The half-year delta does not depend on the base (same +12.7 / +17.1 / +5.5 on v100 and v102); what moves is the whole-book luck, which passes only on bases that carry NPA10 x2 plus the NY AM chop rule: label for Josh: NPA04 x2 is a base-dependent add (interaction inside the NY PM family), the plain KO fails, only the key pair passes the KO.
- Luck / held-out of the key pair on v93 / v96 not re-run here (EX-GATE owns the luck runs); v102 + plain NPA04 x2 (EX-FIT v101): +4,407k / DD 23.9k / ww -15.0k / wd -22.6k, luck 29-30 / 30.

## HALF-YEAR TABLE, books added since v84 (EX-NYPM, order follow-up 1; own series in-set with layers, $k, exact; H0 = 2026-05-01..10-30, H1 = 2025-10-31..2026-04-30, H2 = 2025-05-01..10-30, H3 = 2024-10-31..2025-04-30, H4 = 2024-05-01..10-30). Rule tested: profit > 0 in H0, H1, H2 AND H1 >= 0.6 x H0 AND H2 >= 0.6 x H0 (ratios H1 / H0 and H2 / H0 of the series). The removal-delta columns (v102 with minus without the book) fill when the removal runs land (rows TL3_EXN_RM_*).
| book (set tag) | OWN series H0 / H1 / H2 / H3 / H4 ($k) | H1/H0, H2/H0 | own KO | v102 REMOVAL delta H0..H4 (base - base without the book) | H1/H0, H2/H0 | delta KO |
|---|---|---|---|---|---|---|
| NPA02 x4 (NP MF30) | +7.4 / +21.0 / +24.6 / +18.5 / +7.5 | 285% / 333% | PASS | removal run not made | | - |
| NPA10 x2 (NP MF31) | +15.1 / +7.1 / +10.0 / +18.0 / +16.3 | 47% / 66% | FAIL | removal run not made | | - |
| NPA04 x2 (NP MF33) | +12.7 / +4.9 / +7.4 / +13.1 / +4.4 | 39% / 58% | FAIL | +12.7 / +17.1 / +5.5 / +13.1 / +4.4 | 135% / 43% | FAIL (NPA04 added on v102 = A - NP set) |
| V3C18d15 x4 (AS MF12) | +31.4 / +56.2 / +25.6 / +6.8 / +30.6 | 179% / 82% | PASS | removal run not made | | - |
| V3B16 x3 (AS MF11) | +13.0 / +43.8 / +22.9 / +22.3 / +12.8 | 337% / 176% | PASS | removal run not made | | - |
| V2_pnf_7_1 x3 (AS MF10) | +28.4 / +37.9 / +12.3 / +24.8 / +7.1 | 133% / 43% | FAIL | removal run not made | | - |
| NP-BOND (NP MF2) | +77.4 / +21.7 / +44.3 / +33.8 / +33.3 | 28% / 57% | FAIL | removal run not made | | - |
| NP-DOW (NP MF3) | +66.7 / +34.2 / +13.1 / +48.0 / +117.6 | 51% / 20% | FAIL | removal run not made | | - |
| NMD03 x16 (NY AM MF11) | +116.0 / +138.4 / +79.9 / +59.0 / +83.5 | 119% / 69% | PASS | removal run not made | | - |
| NMA06 x5 (NY AM MF8) | +89.0 / +43.2 / +28.1 / +66.2 / +41.2 | 49% / 32% | FAIL | removal run not made | | - |
| NMC01 x4 (NY AM MF6) | +75.1 / +40.8 / +119.5 / +55.4 / +30.9 | 54% / 159% | FAIL | removal run not made | | - |
| LNA03 x4 (LO MF11) | +28.3 / +11.1 / +21.4 / +29.4 / +16.4 | 39% / 76% | FAIL | removal run not made | | - |
