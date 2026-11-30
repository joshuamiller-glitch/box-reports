# AUD_EX_SLEEVE: audit of autopilot/EX_SLEEVE.md (rebuilt in round 5, 432 lines) against the exact trade files (agent AUD, 30 Nov 2026)

## Verdict

The retyped page is **faithful: every headline table I re-scored from the exact-engine trade files reproduces to the dollar.** Two cells in the FINAL SLEEVE SPEC table were wrong (mixed windows) and one range was off; all three are fixed in the page (copy before the edit: autopilot/EX_SLEEVE.md.bak). The backup in the agent's scratch area is byte-identical to the current page (made after the rewrite), so it is not an independent original; the check was therefore done against the files and the MORNING.md ledger.

## How it was checked

- Each set's trades were read from the exact result files (the per-month trade parquets of the EX / IRS sets) and re-scored with the page's own definitions (net = engine net after fee; Sunday weeks of daily sums; day cap replay; EARLIER to 2025-09, LATER from 2025-10): 1,011 set x cap rows catalogued. The all-day joints were rebuilt from the EX_JOINT machinery (p484 fees, regular set + legs). The sleeve joints were rebuilt as sums of alone runs (engine fee), as the page says.
- Ledger: all 30 EX-SLEEVE LEAD NOTE / LEAD TO JOSH lines of 08:44Z-11:02Z (rounds 1-6) were compared with the page by number; the differences are formatting only ($62.8k on the ledger is 62,809 on the page, etc.) except where listed below.

## Headline numbers: verified against files

| item | page | files |
|---|---|---|
| F006 25/150 (stop 150, target 25, day cap) | +131.8k / DD -10.8k / worst week -7.2k, worst trade -$6.0k, E 64.3k | VERIFIED: 131,820 / -10,848 / -7,219, worst trade -6,037, 9 Stop exits, E 64,296. Without cap 123,921 (11 stops). **L is 67,523 (page said 59.6k, which is the no-cap L: FIXED).** |
| F006 25/120 as coded | +91.0k / -14.4k / -8.1k (cap); 87.4k, 23 stops without cap | VERIFIED (set IRX_Z05: 91,027 / -14,376 / -8,137; 87,382, 23 stops, worst trade -4,822) |
| F006 stop width table 120 / 150 / 200 / 250 / 300 | $87.4k / 123.9k / 107.5k / 116.1k / 135.9k; stops 23 / 11 / 9 / 5 / 0 | VERIFIED (87,382 / 123,921 / 107,463 / 116,098 / 135,937) |
| NY09 swing300 7/150 | +80.7k / -7.0k / -4.1k; L3M +9.3k, L6M +16.7k, 2026 +33.1k | VERIFIED (80,678 / -6,993 / -4,139; windows identical); 8/150 90.4k / -7.9k / -5.6k VERIFIED |
| NY09 6/150 market and stop-entry | market +74.5k / -7.3k / -4.3k (no cap), 73.8k / -7.5k / -4.3k (cap); SE 0.5: 77.2k / -8.9k / -5.8k | VERIFIED (74,467 / -7,296 / -4,277; 73,754 / -7,533 / -4,277; 77,185 / -8,883 / -5,827). **The E / L cells of the market row (45.0k / 32.1k) belonged to the stop-entry cell; market is E 45.5k / L 29.0k: FIXED.** |
| NY06-D 4/150 and 5/150 | 38.5k / -3.8k / -3.4k and 48.7k / -3.9k / -3.3k | VERIFIED (38,541 / -3,766 / -3,427; 48,660 / -3,901 / -3,347; E / L 27.8k / 10.8k) |
| AS02 6/150, NP01 6/150 | 38.7k / -5.5k / -5.3k; 31.6k / -2.8k / -2.8k | VERIFIED (38,745 / -5,542 / -5,254; 31,576 / -2,827); stop-entry would give $0.8k / $7.0k VERIFIED |
| Recents-first table (L3M, L6M, 2026, ALL for 13 rows incl. the three sleeve joints) | as printed | VERIFIED row by row (every cell) |
| Sleeve joint (six books, cap, engine fee) | as coded +327.5k / -9.7k / -7.6k / worst day -8.5k; F006 25/150 +368.2k / -6.4k / -5.9k; + NY09 7/150 + NY06-D 5/150 +385.3k / -6.6k / -5.7k; E / L splits | VERIFIED (327,450 / -9,666 / -7,581 / -8,529; 368,243 / -6,428 / -5,938; 385,287 / -6,592 / -5,658; E 220,437 L 107,013) |
| All-day regular + sleeve (EX_JOINT basis p484) | as coded 5,053,727 / -111,345 / -66,055 / -89,465; F006 25/150 5,094,498; with 7/150 + 5/150 5,111,600 / -111,225 / -65,735 / -89,305; E / L / L6M / L3M | VERIFIED exactly in all five windows; regular alone 4,745,617 / -112,255 / -72,317 / -94,227 VERIFIED |
| Mixed lots 6/6/4/2/4/2 (C2), 4/4/4/2/4/2 (B), C 6/6/6/2/4/2, all-4, B with F006 at 2 | C2 5,373,360 / -109,682 / -68,806 / -85,366; B 5,268,627 / -110,293 / -67,256 / -86,197; C 5,445,878 / -117,806 / ... | VERIFIED exactly (all five windows). Day cap scaled with lots as stated. C2's F006 4-lot leg is the 25/120 basis EXSF006 l4 set; F006 25/150 was NOT re-run at mixed lots (the page says so). |
| Y03 threshold-error table (N727 ... N772) | alone: 25.2k / -23.4k / -11.9k ... 41.0k, 35.9k; joint ALL / max DD / worst week / weekly DD / L3M ww | VERIFIED: all six alone rows (net, DD, worst week, E, L) and all six joint rows incl. L3M worst week equal the files; N750 +54,989 / -8,149 / -5,350 and joint 5,051,824 / -111,345 / -66,055 / -89,465 equal |
| Stop-entry slip table (R1: swing300, fixed 150, Z10 4/150, Z10 + ATR x4.5; slip 0 / 0.5 / 1.0 / 1.5 / 2.0; wait 30 / 60 / 90 s) | 83,208 / 77,185 / 69,844 / 62,809 / 56,886 swing; 78,983 / 73,000 / 64,604 / 56,284 / 47,991 fixed; E / L and DD | VERIFIED cell by cell (net, E, L, DD) incl. wait windows. Only the trade-count range was off (page 575-604, files 567-604: FIXED) |
| Lots tables (per-lot net) | NY09 37.2k / 37.2k / 37.2k / 36.5k at 2 / 4 / 6 / 10; AS02 19.4k / 14.7k / 14.4k; F006 43.7k / 42.1k / 40.1k / 38.0k; Y03 27.5k / 26.5k / 26.0k / 25.0k; NP01 11.5k at 10 | VERIFIED |
| F005 plateau (vol_N x Supertrend multiplier) | 35-cell table | VERIFIED for the x3.0 / 3.5 / 4.5 / 5.0 columns (28 cells, exact); the x4.0 column (the F005 base cells) not located in the catalogued sets: UNCHECKED |
| F006 matched random-entry null (R6-1) | real $139.9k, null mean -$30.9k, sd $34.4k, best $67.5k, 0 of 1,000 | VERIFIED against code/ex_sleeve/r6_null_150.log (tape; real 139,877, DD -11,135, ww -8,879; null mean -30,880, sd 34,409, max 67,526, 0.000 share). The tape real ($139.9k) is not the engine $131.8k: both labelled. |

## Per-trade spot checks

- **F006 20/150 trade count:** 497 filled trades from 42 monthly files, 0 duplicate entries, 0 overlaps, gross = lots x side x (exit - entry) x $20 on every trade, net = gross - $2.36, 343 targets averaging 19.99 pt, 144 bell exits, 8 stops, 2 roll-flat; with the day cap 491. (25/150: 487 filled in its own set, 481 with cap.) The page's alone / sleeve / all-day numbers for 20/150 ($114.2k / -7.2k / -7.2k with cap) equal the file (114,156 / -7,219 / -7,219).
- **NY09 swing300 worst week:** market set: week ending 2025-06-08, 5 trades, +243 +238 -5,232 (Stop) +238 +238 = **-$4,277** (page -4.3k); stop-entry set: week ending 2024-04-21, 3 trades, +238 +238 -6,302 (Stop) = **-$5,827** (page -5.8k). Both recomputed from the raw trades without the scoring helper.

## Not traceable / not re-scored (listed, small)

- R1 and later rounds: sections not re-scored in this pass: R2 item-5 cuts table, R3-3 hybrid stop-entry table, R3-1 / R3-2 / R4-2 F006 ATR plateau (the ATR sets IRSVXZ05_am3_* exist in the registry; the ledger and the page agree with each other), R5-2 weekly floors, R5-3 worst-week list, R6-3 bracket neighbours other than the rows above, date-shift null (12 draws) numbers. Page and ledger agree on all of them; no file check.
- The F005 x4.0 column and the "Z03 / Y03 k1.2" rows were not re-scored (Y03 k1.2 N750 alone 39,789 / -11,928 / -6,277, E 23.5k / L 16.3k VERIFIED from the file; the k1.2 N800 / N850 and joint rows UNCHECKED).
- Fee convention (not a mismatch, a caution): the six-book sleeve numbers use the engine fee ($2.36 per 2-lot trade); the all-day numbers use $4.84 per lot (p484). The same books score about $19k lower in the sleeve joint under p484 ($308.1k instead of $327.5k as coded). Both are labelled on the page; do not mix them.
- Clock labels: round headings say ~08:45Z ... ~14:30Z, the file was last written at 11:02Z; the ledger lines carry the same later stamps. Cosmetic, left as is.

## Fixes made to autopilot/EX_SLEEVE.md (copy before edit: EX_SLEEVE.md.bak)

1. FINAL SLEEVE SPEC table, F006 row: LATER net 59.6k -> 67.5k (with the cap; 59.6k is the no-cap value; E + L now equals ALL 131.8k).
2. FINAL SLEEVE SPEC table, NY09 row: E / L 45.0k / 32.1k were the stop-entry cell; now market 45.5k / 29.0k with the stop-entry values in brackets.
3. R1: "Trades 575-604" -> 567-604.
4. One audit note added under the title.
