# E4 as simulated: mechanism by mechanism (analyst 1; research only; replay; WEAK; SHADOW; audited: no)

NAMES. E4 = bare brackets plus three scratch or cut mechanisms, including the R-form scratch on LO-BOND. E4-minus = the same without the LO-BOND R-scratch. Both are replay constructs on the 21 reconstructed chain books, points and contracts only.

BASIS OF EVERY NUMBER. First-print replay, entries at the first print at or after the signal second, bracket = the v226 table, one position per book, fee 0.25 per contract per round turn added outside, cost stack M v2. Decisions on second D act at the first print of D+1 minus the flat market slip (0.75 points Asia and London, 0.5 NY); a stop level change decided at D is in force from D+2.

A. THE THREE SCRATCH OR CUT MECHANISMS (ON)
1. Points scratch, AS-RSI only: when the position has gone 45 points against entry, then comes back to within 5 points of entry, close at market. Exits in the full window at 50 percent allocation: 24.
2. R-form scratch, LO-BOND only (London): when the position has gone 0.4 R against (R = the stop distance, 120 points, so 48 points), then comes back to within 0.1 R (12 points) of entry, close at market. Exits in the full window at 50 percent allocation: 264 of 1,032 trades (26 percent). OFF in E4-minus. The relay's key list did not name it; it is active in production and not layer-gated.
3. Timed cut (CUT), one check at one set minute after the fill: if the open loss is at least the stated R at that minute, close at market. Numbers: AS-PNF minute 15, 0.75 R; NP-BOND minute 15, 0.75 R; KO-FIB minute 15, 0.5 R; KO-FADE minute 15, 0.5 R; KO-V3B16 minute 15, 0.5 R. KO-NMU10 and NY-RSI and NP-MACD are not among my 21 books and are not simulated.
All three are tested once a second on the previous second's last print and close at the first print of the next second minus the market slip.

B. EVERYTHING ELSE OF THE MANAGER (OFF in E4 and in E4-minus)
- One-third risk cut (stop to minus half of R after best excursion reaches one third of the target; to entry for KO-FIB and KO-NPA04): OFF.
- Winner lock (arm at 0.667 of target, keep 0; NY-OFI and NY-NODE 0.5/0; NP-BOND and KO-FIB 0.5/0.167): OFF.
- Near-target lock (NY PM, 0.95 T to stop at 0.8 T): OFF.
- Asia protection distance (target pulled in to 60 points for Asia books with a target above 60, except KO-FADE): OFF.
- Automatic partial (first sale of floor of half the lots at half the target): OFF. No partial of any kind.
- The manager's time rules (under water two paces, never worked, no progress): OFF.
- The checklist (v156 rebuild): OFF.
- Every other per-book key: LK, TK, G, TR, TSP, STK, PS, HC, the early cut (EarlyCut for NP-DOW, NP-DELTA, NP-BOND) and the KT flags: all OFF. NRS and XS are not simulated in any of my styles.
- Fast cut and failure exit, Asia two-minute check, extreme-flow partial, momentum fade, structural trail, model committees and start-half: NOT SIMULATED in any of my styles (E4 has none of them by construction; production may have some of them live, which E4 would then lack or keep unchanged depending on the build).
- Brackets: the v226 stop and target remain, with resting target orders on all books except the six books that run without one in production (NY-OFI, NP-DOW, NP-BOND, NY-NODE, AS-PNF, LO-BOND), as in production.

C. PORTFOLIO LAYER (all ON, recomputed on E4's own exits)
Order: allocation replaces production steps 1 and 2 (base lots, per-entry cap of 562.5 per stop distance); then steps 4 to 9 are recomputed in order: step 4 NY AM chop halving; step 5 books-agree (block when two or more positions against in London, NY AM, NY PM; size times 0.667 when none the same way and one or more against; exempt KO-FIB, KO-FADE, AS-FLOW, KO-NPA04, AS-VDB; voters kolnb07, kolnh07, kolnb04, the dormant voters and NP-MACD counted as paper positions); step 6 NP-DOW quiet-day half; step 7 late-entry half (London p75, NY PM p50 of the book's own winner hold times); step 8 chop sizer half; step 9 zone half or skip. Every half rounds half up with a minimum of 1 contract. There is no final order-size cap in the build.
Controls, all ON: Asia 15-minute opening delay; one position per book; session loss budget; stop-run pause; same-side-loss skip; entry-block minutes and entry count (EB, EC); Asia one re-entry rule; NY AM straight-to-stop guard (a stop exit with a loss of at least 75 percent of the stop distance on a trade whose best never reached a sixth of its target: the book stands down for the session, and no NY AM book enters that side for 30 minutes from the exit); per-book day controls; stack day stops (Asia loss 680; NY AM 1,440 times base lots over 22; NY PM gain 560 times base lots over 10; they halt entries AND close open trades at market); NY PM per-contract loss rule (halts entries only). Gated admission and model steps: NOT SIMULATED.
Not recomputed or not simulated: the open-trade part of per-book day controls, lock give-back, per-minute day-cap tests, partial legs of early-closed trades, model steps, twelve of the 33 books (no per-signal ledger), the micro lane.

D. THE THREE ALLOCATION RULES, whole contracts per entry, applied BEFORE the production chain (the allocation takes the place of steps 1 and 2; steps 4 to 9 then act on it)
Let V = the production contracts after steps 1 and 2 for that entry (base lots clipped by 562.5 over the stop distance); S = the book's sizing stop distance in points.
- Balanced Income, 50 percent: contracts = floor(0.5 x V + 0.5), minimum 1 (halves round up). Applied per entry.
- Balanced Growth, cap 3: contracts = minimum of V and 3. The cap sits on the allocation, before steps 4 to 9; the halvings after it can bring a 3 down to 2 or 1 and are never raised again, so no entry exceeds 3.
- Income Stability, equal risk 25 percent: risk budget = 140.625 contract-points per entry (a quarter of 562.5); contracts = floor(140.625 / S + 0.5), minimum 1. It does not depend on V.
Per-book values (median over the book's entries; S is constant per book in the ledger):
| book | sizing stop (points) | V median | equal risk 25% | 50% | cap 3 |
|---|---|---|---|---|---|
| AS-FLOW | 60 | 2 | 2 | 1 | 2 |
| AS-PNF | 45 | 6 | 3 | 3 | 3 |
| AS-RSI | 60 | 9 | 2 | 5 | 3 |
| KO-FADE | 60 | 6 | 2 | 3 | 3 |
| KO-FIB | 30 | 18 | 5 | 9 | 3 |
| KO-NK2 | 30 | 4 | 5 | 2 | 3 |
| KO-NPA04 | 15 | 22 | 9 | 11 | 3 |
| KO-V3B16 | 60 | 9 | 2 | 5 | 3 |
| LO-BOND | 120 | 4 | 1 | 2 | 3 |
| LO-CRUDE | 90 | 6 | 2 | 3 | 3 |
| NP-BOND | 65 | 4 | 2 | 2 | 3 |
| NP-DELTA | 60 | 9 | 2 | 5 | 3 |
| NP-DOW | 80 | 7 | 2 | 4 | 3 |
| NY-BOLL | 120 | 4 | 1 | 2 | 3 |
| NY-EMA | 80 | 7 | 2 | 4 | 3 |
| NY-FIB | 120 | 4 | 1 | 2 | 3 |
| NY-NODE | 90 | 6 | 2 | 3 | 3 |
| NY-OFI | 60 | 9 | 2 | 5 | 3 |
| kolnb09 | 60 | 6 | 2 | 3 | 3 |
| konma04 | 60 | 9 | 2 | 5 | 3 |
| konmc01 | 120 | 4 | 1 | 2 | 3 |

Caveat on S: the sizing stop distance in my ledger for KO-NK2 (30), KO-NPA04 (15) and NP-BOND (65) differs from the bracket stop used in the replay (120, 25 and 120 respectively, from the v226 bracket table). The equal-risk rule above uses the ledger sizing stop. If the build sizes by the bracket stop instead, equal-risk contracts for those three books are 1, 6 and 1. This needs the relay's confirmation; it is flagged, not resolved.
Mean contracts per entry over all entries in the ledger: production V 6.78; 50 percent 3.55; cap 3 2.87; equal risk 25 percent 2.28 (before steps 4 to 9).

E. MICRO LANE
E4 as simulated contains no key, size rule or control on the micro lane; it is not simulated in any of my styles and nothing in E4's text applies to it, so E4 leaves it unchanged by construction.

F. EVIDENCE GRADE
All numbers come from a replay on a research window ending 2026-10-16; E4 over bare is a drawdown edge that sits entirely on the LO-BOND R-scratch (E4-minus has none); the same key applied unfitted to other books loses. Independent reproduction: the auditor reproduced E4 and bare, and E4-minus on his rebuild; the checklist and model committees are not reproduced. Not a forecast.
