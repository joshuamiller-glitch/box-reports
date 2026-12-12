# NY / NP LEADS: OUT-OF-SAMPLE DISCIPLINE TABLE (EX-NYPM, 12 Dec 2026; each lead split FIRST 16 vs LAST 16 weeks (by date; the 32 weeks are 12 recent + 20 random, weeks sorted: first half = the earlier 16) and RECENT 12 vs RANDOM 20; PATH dollars at live lots unless marked EXACT; a lead with a sign flip between halves OR between the sets is labelled NOT A LEAD)

| lead | 32 weeks | first 16 | last 16 | recent 12 | random 20 | verdict |
|---|---|---|---|---|---|---|
| **WL05 EXACT per book (EXGATE_BE_weekly_v1, BE0)** | | | | | | |
| WL05 exact NY-NODE | +31985 | +10330 | +21655 | +23140 | +8845 | same sign |
| WL05 exact NY-OFI | +27420 | +15230 | +12190 | +8920 | +18500 | same sign |
| WL05 exact NY-BOLL | +12510 | -735 | +13245 | +10945 | +1565 | SIGN FLIP |
| WL05 exact NP-DOW | +11301 | -724 | +12025 | +10455 | +846 | SIGN FLIP |
| WL05 exact NP-DELTA | +6560 | +7130 | -570 | +3950 | +2610 | SIGN FLIP |
| **WL05 path by sizer state** | | | | | | |
| WL05 path, all 5 ON books, HIGH-size trades | +70105 | +53415 | +16690 | +25285 | +44820 | same sign |
| WL05 path, all 5 ON books, LOW-size trades | +52125 | -6875 | +59000 | +56955 | -4830 | SIGN FLIP |
| WL05 path NY-NODE HIGH | +18750 | +18720 | +30 | +4620 | +14130 | same sign |
| WL05 path NY-NODE LOW | +21515 | +970 | +20545 | +28250 | -6735 | SIGN FLIP |
| WL05 path NP-DOW HIGH | +32805 | +19395 | +13410 | +6390 | +26415 | same sign |
| WL05 path NP-DOW LOW | -2830 | -12795 | +9965 | +12295 | -15125 | SIGN FLIP |
| WL05 path NP-DELTA HIGH | -6970 | +4590 | -11560 | -535 | -6435 | SIGN FLIP |
| WL05 path NP-DELTA LOW | +4755 | -5800 | +10555 | +5945 | -1190 | SIGN FLIP |
| **NP-DELTA sizer threshold (path; DELTA income change)** | | | | | | |
| HIGH only if ER >= 0.45 | +15660 | +5535 | +10125 | -6165 | +21825 | SIGN FLIP |
| HIGH only if ER >= 0.50 | +1552 | -19958 | +21510 | -20745 | +22298 | SIGN FLIP |
| 18 -> 12 lots | -5745 | -7425 | +1680 | -21135 | +15390 | SIGN FLIP |
| **CUT-HALF 30 s on HIGH-size entries (path; EX-NYPM pre-half cells)** | | | | | | |
| cut30_q NP-DOW | +7088 | +6225 | +862 | +862 | +6225 | same sign |
| cut30_q NP-DELTA | +1580 | +1580 | +0 | +0 | +1580 | SIGN FLIP |
| cut30_q NY-NODE | -8948 | -982 | -7965 | -5715 | -3232 | same sign |
| cut30_q DOW + DELTA | +8668 | +7805 | +862 | +862 | +7805 | same sign |
| cut30_t NP-DOW | +5745 | +2745 | +3000 | +3000 | +2745 | same sign |
| cut30_t NP-DELTA | +0 | +0 | +0 | +0 | +0 | same sign |
| cut30_t NY-NODE | -2752 | -255 | -2498 | -3578 | +825 | SIGN FLIP |
| cut30_t DOW + DELTA | +5745 | +2745 | +3000 | +3000 | +2745 | same sign |
| step60 (step-in, all HIGH) | -86386 | -26358 | -60028 | -58980 | -27406 | same sign |
| step120 (step-in, all HIGH) | -96746 | -36214 | -60533 | -61815 | -34932 | same sign |

## HC120 NY EXACT (EXGATE_HC120_NY_rows_v1.csv): windows only (history, 13 weeks, 6 weeks; no weekly rows), $ income change vs the same cell
| book | history (Jul 2024 - Dec 2026) | 13 weeks | 6 weeks | older = history - 13 weeks | 13 weeks - 6 weeks | verdict |
|---|---|---|---|---|---|---|
| NY-OFI | -19165 | +7960 | +0 | -27125 | +7960 | SIGN FLIP |
| NP-DELTA | +28360 | +550 | -745 | +27810 | +1295 | SIGN FLIP |
| NP-DOW | -3010 | -6025 | +0 | +3015 | -6025 | SIGN FLIP |
| konmc01 | -3135 | +1410 | +2945 | -4545 | -1535 | SIGN FLIP |
| NY-BOLL | +765 | +3315 | +0 | -2550 | +3315 | SIGN FLIP |

HC120 EXACT 32 WEEKS (the 32-week cell, EXGATE rows): OFI +18.3k, DELTA +8.6k, konmc01 +5.4k, BOLL +4.3k, DOW +1.6k; the 32-week cell is a different window from history.
## VERDICTS (EX-NYPM)
- WL05 EXACT: NY-NODE and NY-OFI keep the same sign in both halves and in both sets (NODE +10.3k / +21.7k, recent +23.1k / random +8.8k; OFI +15.2k / +12.2k, recent +8.9k / random +18.5k): STABLE LEADS (exact). NY-BOLL (first half -0.7k, last +13.2k), NP-DOW (-0.7k / +12.0k) and NP-DELTA (+7.1k / -0.6k) FLIP between halves: the 'ON' calls for BOLL, DOW and DELTA are NOT LEADS on their own halves (BOLL and DOW positive only in the later half and the recent weeks; DELTA only in the first half).
- WL05 BY SIZER STATE (path): the HIGH-size share of the gain is same-signed in halves and sets for the five books pooled (HIGH +53.4k / +16.7k, recent +25.3k / random +44.8k) but the LOW-size trades FLIP (first half -6.9k, last half +59.0k; recent +57.0k, random -4.8k): 'WL05 gain concentrated in HIGH-size trades' is NOT A LEAD (the split by state changes sign by half and set; NODE HIGH is +18.7k in the first half and +0.03k in the second); NP-DOW HIGH same sign (+19.4k / +13.4k; recent +6.4k / random +26.4k) is the only same-sign state cell besides NODE HIGH.
- NP-DELTA SIZER THRESHOLD (HIGH only if ER >= 0.45 / >= 0.50 / 18 -> 12): SIGN FLIPS in halves and sets for all three (0.45: +5.5k / +10.1k but recent -6.2k vs random +21.8k; 0.50: -20.0k / +21.5k; 18 -> 12: -7.4k / +1.7k, recent -21.1k vs random +15.4k): NOT A LEAD.
- CUT-HALF 30 s quarter on DOW + DELTA (path, HIGH-size entries): same sign in halves and sets (+7.8k first half, +0.9k last half; recent +0.9k, random +7.8k): small and concentrated in the first half / random weeks (the DELTA part is only in the first half; 'NODE' is negative in both halves): a WEAK lead at best (+8.7k path over 32 weeks, +0.9k in the recent 12 weeks): not a build item. The 30 s third on DOW only: same sign (+2.7k / +3.0k).
- STEP-IN: same sign (negative) in both halves and sets (-26.4k / -60.0k; recent -59.0k, random -27.4k): consistently REJECTED.
- HC120 NY EXACT (windows only: older = history minus 13 weeks, 13 weeks, 6 weeks): all five books change sign between windows (OFI older -27.1k vs 13 weeks +8.0k; DELTA older +27.8k vs 13 weeks +0.6k and 6 weeks -0.7k; DOW older +3.0k vs 13 weeks -6.0k; konmc01 older -4.5k vs 13 weeks +1.4k; BOLL older -2.6k vs 13 weeks +3.3k): NOT A LEAD.
