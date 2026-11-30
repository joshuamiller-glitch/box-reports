# EX_SLEEVE (agent EX-SLEEVE, 30 Nov 2026 ~08:45Z; research only): the inverted-R sleeve as the build codes it, lots, timed cuts + structure stops

**LABELS (every number).** EXACT ENGINE (replay hook mf_multi / dx_algo_ir), CAUSAL basis (event timestamp = bar-close second + 1 s, the Z / Y03 sets), 2 lots unless stated, engine fee, 42 months 2023-04..2026-10 (Nov 2025 absent), IN-SAMPLE for the choice of every cell. EARLIER 2023-04..2025-09 (E), LATER 2025-10..2026-10 (L), ALL (A). Cell format: net $ / weekly max drawdown / worst week / worst day (daily-sum, Sunday weeks). "JOINT" = the sum of the books' alone daily P&L (each book is its own exact run; no joint engine run, no cross-book rules). DAY CAP = the relay's rule replayed POST-HOC on the exact trade files (no new entry once the book's closed P&L of the trading day <= -0.5 x panel stop x lots x $20; panel stop 150 pt, 120 for F006 / Y03): closed P&L only, so this equals the engine's `dlcap` key by construction; dropped trades are not replaced. "st" = exits named Stop (not only full stops). Code: code/ex_sleeve/ (ex_build.py, ex_build5.py, ex_build_f005.py, mf_multi_ex.py in code/th_combo, EXS_mgr.py, scoring item1_all.py / item2.py / item5.py). Sets TL3_DX_<S>_EXS*_A, about 4,000 exact rows, all 42 months done.

## ANSWER FIRST
1. **The sleeve as coded (market +1 s, stop at fill, 2 lots): ALL +$325.7k, weekly DD -$10.2k, worst week -$8.4k, worst day -$11.5k (E +$220.7k / -$6.2k / -$6.2k; L +$105.0k / -$10.5k / -$8.4k).** With the day cap: +$327.5k / -$9.7k / -$7.6k / -$8.5k (L +$107.0k / -$10.1k / -$7.6k): the cap helps the worst week and day (F006 owns it: 15 of the 21 dropped trades) and costs nothing. **The weak link is F006 in LATER (18 Stop exits in 197 trades, worst week -$10.3k alone); it carries the sleeve's L worst week.**
2. **Does the live variant keep the structure-stop gain? Partly. (a) stop at the signal reference instead of the fill: irrelevant (NY09 swing -$295 of $74k; fixed stop identical to the dollar). (b) NY09 as a stop-entry 1 pt beyond the reference, dropped after 60 s: the NET gain of the swing stop over the fixed 150 stop survives but shrinks from +$12.3k to +$4.2k (E +$2.2k, L +$2.0k), and the DRAWDOWN gain is gone: under (c) both, swing300 -$8.9k DD / -$5.8k worst week against fixed 150 -$6.2k / -$5.7k.** The stop-entry itself is the big mover on the fixed stop (fixed 150: $62.2k -> $73.2k, DD -$9.8k -> -$6.2k, 50 fewer trades, 4 stops instead of 7). So in the live variant the drawdown-first pick for NY09 is the fixed 150 stop with the stop-entry, and the structure stop is worth +5% net at a worse DD; keep it only if net matters more than DD. **Fill-model caveat: the stop-entry fill is MODELLED (first print through the trigger + 0.5 pt adverse, no latency, no queue); at +1.0 pt the gain mostly goes (swing $70.6k, fixed $64.9k); at a 0-pt trigger it is a plain market order (no change).**
3. **Lots: NY09, NY06-D, F006, Y03 scale almost linearly to 10 lots (net per lot -2% to -13%; round-trip cost vs 2 lots 0.0-0.5 pt per trade). AS02 and NP01 do not: AS02 net per lot $19.4k (2 lots) -> $14.4k (4) -> $11.1k (6) -> $7.0k (10), cost 0.55 / 0.91 / 1.39 pt per trade; NP01 flat to 6 lots ($15.8k per lot) then $11.5k at 10 (1.27 pt).** Joint sleeve at 10 lots: +$1.37M, weekly DD -$61.9k, worst week -$43.6k (linear in lots: 5 x the 2-lot worst week -$8.4k = -$42.1k).
4. **Timed cuts on top of the NY09 structure stop do NOT help: cut 15 min / 75 pt costs $7.2k (74.5k -> 67.3k) with the worst week unchanged and the E DD worse; time-step cuts the net by $11-18k and doubles the Stop exits (13 -> 18-25). F006 3-min ATR x4 trims the joint DD and worst week (-$10.2k -> -$6.3k, -$8.4k -> -$5.9k) for -$13k net (-4%); x5 does it with +$10.7k net. F005 is NOT bar-size robust: vol_1100 $81.3k, neighbours vol_900 $16.5k / 1000 $9.5k / 1050 $53.1k / 1150 $7.9k / 1200 $49.7k / 1300 $13.5k; its 30 min / 50 pt cut helps only at 1100 (and 1200 by +$2.7k) and hurts at 1050 (-$17.7k), 1150 (-$25.1k), 1300.**

## 1. Item 1: the sleeve as coded, alone and joint (2 lots, causal exact; net / weekly DD / worst week / worst day; trades, Stop exits)
| book | window | no cap | with day cap | cap dropped |
|---|---|---|---|---|
| NY09 6/150 + swing structure stop cap 300 | A | +74,467 / -7,296 / -4,277 / -5,232 (637 tr, 13 st) | +73,754 / -7,533 / -4,277 / -5,232 | 3 |
| | E | +45,487 / -7,296 / -4,277 / -5,232 | +45,249 / -7,533 / -4,277 / -5,232 | |
| | L | +28,980 / -4,625 / -2,964 / -4,042 (176 tr, 2 st) | +28,504 / -5,101 / -3,440 / -4,042 | |
| NY06-D 4/150 | A | +38,541 / -3,766 / -3,427 / -3,585 (345 tr, 0 st) | same | 0 |
| | E / L | +27,764 / -3,766 / -3,427 ; +10,776 / -1,952 / -1,952 | same | |
| AS02 6/150 | A | +38,745 / -5,542 / -5,254 / -5,730 (432 tr, 1 st) | same | 0 |
| | E / L | +22,996 / -5,542 / -2,342 ; +15,749 / -5,254 / -5,254 | same | |
| NP01 6/150 | A | +31,576 / -2,827 / -2,827 / -2,827 (171 tr, 0 st) | same | 0 |
| | E / L | +22,962 / -2,827 / -2,827 ; +8,614 / -1,872 / -1,872 | same | |
| F006 25/120 | A | +87,382 / -13,482 / -10,327 / -13,319 (493 tr, 23 st) | +91,027 / -14,376 / -8,137 / -4,807 (478 tr) | 15 |
| | E | +59,271 / -7,219 / -7,219 / -4,807 (296 tr, 5 st) | same | 0 |
| | L | +28,110 / -13,482 / -10,327 / -13,319 (197 tr, 18 st) | +31,755 / -14,376 / -8,137 / -4,807 | 15 |
| Y03 10/120 | A | +54,989 / -8,149 / -5,350 / -4,822 (585 tr, 9 st) | +53,806 / -8,149 / -5,350 / -4,822 | 3 |
| | E / L | +42,193 / -6,522 / -4,430 ; +12,796 / -8,149 / -5,350 | L +11,613 | |
| **JOINT (6 books)** | **A** | **+325,700 / -10,178 / -8,413 / -11,506 (2,663 tr, 46 st)** | **+327,450 / -9,666 / -7,581 / -8,529 (2,642 tr, 43 st)** | 21 |
| | E | +220,674 / -6,161 / -6,161 / -6,190 | +220,437 / -6,161 / -6,161 / -6,190 | |
| | L | +105,026 / -10,458 / -8,413 / -11,506 | +107,013 / -10,102 / -7,581 / -8,529 | |

### 1b. Variants (NY09 changed, other five as coded; (a) and (c) also move the other five to reference-anchored stops, which changes only F006, see below)
Definitions: BASE = market order at event + 1 s, stop = FILL -/+ distance (what the engine does and what the earlier packs ran). (a) = stop at the book MID of the event second (the signal reference) -/+ distance. (b) = no market order: a resting stop-entry at the event-second mid +/- 1 pt, filled on the first print through it at print +/- 0.5 pt, cancelled after 60 s (module code/th_combo/mf_multi_ex.py; with both options off it reproduces the base trade for trade: 2 months checked, 0 differences). (c) = (a) + (b).
| NY09 variant | stop | A | E | L | trades / Stop exits (A) |
|---|---|---|---|---|---|
| BASE | swing300 | +74,467 / -7,296 / -4,277 / -5,232 | +45,487 / -7,296 / -4,277 | +28,980 / -4,625 / -2,964 | 637 / 13 |
| BASE | fixed 150 | +62,206 / -9,844 / -6,272 / -6,002 | +36,617 / -9,844 / -6,272 | +25,589 / -9,306 / -5,685 | 633 / 7 |
| (a) reference stop | swing300 | +74,172 / -7,336 / -4,387 / -5,342 | +45,167 / -7,336 / -4,387 | +29,005 / -4,600 / -2,939 | 637 / 13 |
| (a) reference stop | fixed 150 | +62,206 / -9,844 / -6,272 / -6,002 (identical) | | | 633 / 7 |
| (b) stop-entry | swing300 | +77,725 / -8,783 / -5,777 / -6,252 | +45,576 / -8,783 / -5,777 | +32,149 / -2,960 / -2,960 | 587 / 8 |
| (b) stop-entry | fixed 150 | +73,230 / -6,236 / -5,725 / -5,952 | +42,931 / -6,236 / -5,725 | +30,299 / -4,527 / -4,527 | 587 / 4 |
| (c) both | swing300 | +77,185 / -8,883 / -5,827 / -6,302 | +45,036 / -8,883 / -5,827 | +32,149 / -2,960 / -2,960 | 587 / 8 |
| (c) both | fixed 150 | +73,000 / -6,236 / -5,725 / -6,062 | +42,811 / -6,236 / -5,725 | +30,189 / -4,637 / -4,637 | 587 / 4 |
**Structure-stop gain (swing300 minus fixed 150), ALL net / DD / worst week:** BASE +12.3k / +2.5k / +2.0k; (a) +12.0k (fixed unchanged); (b) +4.5k / -2.5k / -0.1k; (c) +4.2k / -2.6k / -0.1k. EARLIER gain under (c) +2.2k, LATER +2.0k: the sign survives on both halves, the size is a third; the drawdown gain reverses. Why: the 1 pt stop-entry drops the 50 signals that never continue, which are the trades the structure stop was rescuing; what is left is a wide variable stop on trades that already moved with you.
Plateau of the structure stop under the live variant (stop-entry + reference stop, 2 lots; ALL net / DD / worst week): c300 +77,185 / -8,883 / -5,827; c200 +73,230 / -8,883 / -6,632; c150 +69,275 / -8,633 / -5,725; 5-min N3 buffer 0.5 +77,775 / -7,394 / -5,827 (LATER 1 stop); N8 +72,740 / -8,144 / -6,577; buffer 0.75 +78,305 / -7,804 / -6,057; buffer 0.25 +76,840 / -8,263 / -5,577; fixed 150 +73,000 / -6,236 / -5,725. No swing cell beats the fixed stop on DD under the live variant; N3 / buffer 0.75 are the closest.
Stop-entry sensitivity (NY09 swing300 / fixed 150; ALL net; trigger 1 pt unless stated): fill slip 0.25 pt $78.7k / $74.2k; 0.5 (used) $77.7k / $73.2k; 1.0 pt $70.6k / $64.9k; trigger 0 pt $74.6k / $61.5k (no filter, same as the market order); trigger 2 pt $63.9k / $63.3k (541 trades). The filter works around 1 pt and is sensitive to the fill price: **the stop-entry result is a MODEL result; the live fill (queue, slippage on the stop trigger) decides it.**
(a) on the other books (reference-anchored stop, market entry): NY06-D, NP01 identical; AS02 +$15; Y03 -$160; **F006 +$13.7k ($87.4k -> $101.0k): this is two trades that flip from Stop to Target (+$11.6k) because the reference stop sits a few points wider than the fill stop; read it as noise (9 other stopped trades: -$740), not as a rule.**

### 1c. Joint sleeve per variant (six books; ALL net / DD / worst week / worst day; E and L worst week)
| variant | no cap | with day cap | E worst week / L worst week (cap) |
|---|---|---|---|
| as coded (BASE) | +325,700 / -10,178 / -8,413 / -11,506 | +327,450 / -9,666 / -7,581 / -8,529 | -6,161 / -7,581 |
| (a) reference stops (all books) | +338,922 / -8,072 / -6,452 / -11,581 | +337,925 / -7,053 / -5,786 / -8,444 | -5,786 / -5,683 |
| (b) NY09 stop-entry | +328,958 / -10,248 / -8,483 / -11,506 | +331,421 / -9,416 / -7,651 / -8,529 | -6,399 / -7,651 |
| (c) both (live) | +341,935 / -7,372 / -6,452 / -11,581 | +341,651 / -7,372 / -5,796 / -8,444 | -5,796 / -5,683 |
(NY09 with the fixed 150 stop instead of swing300 gives: BASE +313.4k / -14.7k / -10.4k; (c) +337.8k / -7.0k / -6.5k; with cap (c) +337.2k / -7.0k / -6.0k. **In the live variant the sleeve with the FIXED NY09 stop has the lower DD (-$7.0k vs -$7.4k) and the same worst week.**) Most of the (a) / (c) improvement over BASE is the two F006 flips (+$11.6k); NY09's own effect is the table in 1b.

## 2. Item 2: lots (same events, exact engine book-walk fills; each book alone; ALL window)
Net per lot = ALL net / lots. Round-trip cost vs 2 lots = mean over the same entries of (gross pts per lot at 2 lots minus at N lots), $20 per pt per lot; entry slippage = mean signed entry-price difference vs the 2-lot run (pt, + = worse). Worst week / DD are the book's own.
| book | lots | net | net per lot | weekly DD | worst week | worst day | E net / L net | entry slip (pt) | round-trip cost pt (= $ per lot per trade) |
|---|---|---|---|---|---|---|---|---|---|
| NY09 6/150 swing300 | 2 | 74,467 | 37,234 | -7,296 | -4,277 | -5,232 | 45,487 / 28,980 | | |
| | 4 | 148,693 | 37,173 | -14,667 | -8,569 | -10,475 | 90,919 / 57,774 | 0.08 | 0.00 (0.1) |
| | 6 | 223,225 | 37,204 | -21,987 | -12,840 | -15,727 | 136,446 / 86,779 | 0.15 | 0.00 (0.0) |
| | 10 | 365,037 | 36,504 | -37,452 | -21,544 | -26,252 | 224,039 / 140,998 | 0.28 | 0.04 (0.8) |
| NY06-D 4/150 | 2 | 38,541 | 19,270 | -3,766 | -3,427 | -3,585 | 27,764 / 10,776 | | |
| | 4 | 75,476 | 18,869 | -7,542 | -6,864 | -7,189 | 55,143 / 20,333 | 0.07 | 0.05 (0.9) |
| | 6 | 113,559 | 18,926 | -11,329 | -10,286 | -10,769 | 83,005 / 30,554 | 0.13 | 0.04 (0.8) |
| | 10 | 188,351 | 18,835 | -18,931 | -17,235 | -18,019 | 137,658 / 50,692 | 0.25 | 0.05 (1.0) |
| AS02 6/150 | 2 | 38,745 | 19,372 | -5,542 | -5,254 | -5,730 | 22,996 / 15,749 | | |
| | 4 | 57,590 | 14,398 | -11,200 | -10,519 | -11,474 | 39,948 / 17,643 | 0.13 | 0.55 (11.0) |
| | 6 | 66,465 | 11,078 | -16,977 | -15,848 | -17,259 | 49,211 / 17,253 | 0.24 | 0.91 (18.3) |
| | 10 | 69,951 | 6,995 | -44,787 | -26,487 | -28,869 | 48,797 / 21,154 | 0.46 | 1.39 (27.7) |
| NP01 6/150 | 2 | 31,576 | 15,788 | -2,827 | -2,827 | -2,827 | 22,962 / 8,614 | | |
| | 4 | 63,258 | 15,814 | -5,660 | -5,660 | -5,660 | 46,014 / 17,244 | 0.07 | -0.01 (-0.2) |
| | 6 | 94,034 | 15,672 | -8,502 | -8,502 | -8,502 | 68,271 / 25,763 | 0.14 | 0.03 (0.7) |
| | 10 | 114,507 | 11,451 | -20,335 | -20,335 | -20,335 | 89,760 / 24,747 | 0.27 | 1.27 (25.4) |
| F006 25/120 | 2 | 87,382 | 43,691 | -13,482 | -10,327 | -13,319 | 59,271 / 28,110 | | |
| | 4 | 168,298 | 42,074 | -27,058 | -20,718 | -26,714 | 112,893 / 55,405 | 0.13 | 0.12 (2.3) |
| | 6 | 240,480 | 40,080 | -40,625 | -31,165 | -40,148 | 166,779 / 73,700 | 0.24 | 0.32 (6.4) |
| | 10 | 380,194 | 38,019 | -68,823 | -52,193 | -67,122 | 263,304 / 116,890 | 0.46 | 0.48 (9.6) |
| Y03 10/120 | 2 | 54,989 | 27,494 | -8,149 | -5,350 | -4,822 | 42,193 / 12,796 | | |
| | 4 | 106,069 | 26,517 | -16,434 | -10,739 | -9,610 | 80,581 / 25,487 | 0.14 | 0.08 (1.7) |
| | 6 | 156,148 | 26,025 | -24,973 | -16,154 | -14,457 | 119,099 / 37,049 | 0.26 | 0.13 (2.5) |
| | 10 | 249,882 | 24,988 | -42,392 | -27,099 | -24,162 | 190,696 / 59,186 | 0.49 | 0.21 (4.3) |
**JOINT (six books, same lots each; ALL net / DD / worst week / worst day):** 2 lots +325,700 / -10,178 / -8,413 / -11,506; 4 lots +619,385 / -20,602 / -16,926 / -23,072; 6 lots +893,911 / -31,542 / -25,739 / -34,683; 10 lots +1,367,923 / -61,866 / -43,574 / -57,945. EARLIER / LATER worst week at 10 lots: -$31.9k / -$43.6k. Net per 2-lot unit of the sleeve: $325.7k at 2 lots, $273.6k at 10 lots (-16%, -$52.1k); AS02 loses $24.8k of that and NP01 $8.7k, F006 $11.4k, Y03 $5.0k, NY09 $1.5k, NY06-D $0.9k. The lots events carry the same cap numbers as the 2-lot sets (day caps 72k / 84k / none are far away); the engine accepted 10 lots on every book (no lot truncation seen). **Live variant at size (NY09 stop-entry + reference stop, swing300): 4 lots +$153.8k / DD -$17.8k, 10 lots +$376.5k (net per lot $37.6k, no degradation) / DD -$44.5k / worst week -$29.2k; fixed 150: 10 lots +$354.3k / -$31.4k / -$29.9k.** Reading: size AS02 and NP01 at 2-4 lots, the other four can follow the lot count; the worst week is linear in lots.

## 5. Item 5: timed cuts and structure stops together (NY09 6/150 swing300; F005 12/150; F006 25/120; joint with the item-1 sleeve)
**NY09 swing300 + extras (alone; ALL / E / L net, weekly DD, worst week).** Cut = once, N min after the fill, if the open loss >= X POINTS (not a share of the variable stop; new manager key `cutpt`, code/ex_sleeve/EXS_mgr.py; identity with a 9,999-pt cut checked on a month). Time-step = ir_mgr `tstep` (every N min the stop moves by F% of the stop distance toward the entry).
| rule | A | E | L | Stop exits (A) |
|---|---|---|---|---|
| swing300 alone (base) | +74,467 / -7,296 / -4,277 / -5,232 | +45,487 | +28,980 / -4,625 / -2,964 | 13 |
| + cut 15 min / 75 pt | +67,292 / -8,905 / -4,277 / -5,232 | +38,312 / -8,905 | +28,980 (identical to base) | 13 |
| + cut 15 / 50 | +66,622 / -7,849 / -4,219 / -4,684 | +41,817 | +24,805 / -5,760 / -3,742 | 11 |
| + cut 15 / 100 | +70,607 / -7,849 / -4,277 / -5,232 | +41,627 | +28,980 | 13 |
| + cut 10 / 75 | +70,802 / -6,326 / -4,277 / -5,232 | +41,822 / -6,326 | +28,980 | 12 |
| + cut 30 / 75 | +60,287 / -10,409 / -6,412 / -6,882 | +37,377 | +22,910 | 12 |
| + time-step 15 min / 10% | +63,347 / -9,514 / -6,952 / -8,387 | +38,202 | +25,145 / -8,970 / -6,952 | 18 |
| + time-step 15 / 25% | +56,874 / -8,358 / -5,262 / -5,982 | +34,060 | +22,815 | 25 |
| + time-step 10 / 10% | +61,127 / -8,949 / -5,762 / -7,197 | +34,142 | +26,985 | 20 |
| + time-step 10 / 25% | +56,364 / -8,977 / -5,092 / -6,002 | +33,435 | +22,930 | 25 |
| + cut 15/75 + time-step 15/10 | +62,612 / -8,905 / -6,952 / -8,387 | +37,467 | +25,145 | 17 |
| + cut 15/75 + time-step 15/25 | +54,969 / -9,967 / -4,547 / -5,982 | +32,155 | +22,815 | 24 |
| fixed 150 (reference) | +62,206 / -9,844 / -6,272 / -6,002 | +36,617 | +25,589 | 7 |
**Verdict: nothing beats the swing stop alone.** The cut at 15 min / 75 pt never fires in LATER and in EARLIER removes recoveries (-$7.2k) without touching the worst week or the worst trade (-$5,232: the big loss comes inside 15 minutes); the 10-minute cut lowers EARLIER DD (-$6.3k vs -$7.3k) for -$3.7k net. Time-steps add stops and lose money. Under the live variant (stop-entry) these rules were not re-run.
**F006 25/120 (3-min ATR stop x k; alone; A / E / L net, DD / worst week of A).** base +87,382 / -13,482 / -10,327 (E +59,271, L +28,110) | x3 +78,480 / -12,180 / -7,056 (E +38,934, L +39,547) | x3.5 +83,198 / -14,805 / -8,971 | **x4 +74,177 / -15,935 / -9,521 (E +47,715, L +26,463)** | x4.5 +85,783 / -16,218 / -11,196 | **x5 +98,049 / -10,498 / -9,027 (E +53,723, L +44,325)**. Alone, x4 is NOT better than the base on DD (-$15.9k vs -$13.5k); only in the joint does it lower the worst week.
**F005 12/150 (Asia vol_N bars + Supertrend 10 x4.0, causal; alone; A net / DD / worst week | E net | L net):**
| bar N | bare | cut 30 min / 50 pt | cut minus bare (A) |
|---|---|---|---|
| 900 | +16,473 / -48,207 / -13,354 \| -24,916 \| +41,388 | +14,843 / -46,869 / -11,119 \| -28,443 \| +43,286 | -1.6k |
| 1000 | +9,527 / -35,042 / -15,121 \| +23,881 \| -14,354 | +9,913 / -38,914 / -12,634 \| +26,089 \| -16,175 | +0.4k |
| 1050 | +53,112 / -23,385 / -16,369 \| +25,143 \| +27,969 | +35,441 / -16,145 / -9,129 \| +19,646 \| +15,795 | -17.7k |
| **1100 (F005)** | **+81,299 / -23,182 / -10,099 \| +56,616 \| +24,683** | **+85,164 / -16,234 / -9,309 \| +54,116 \| +31,049** | +3.9k |
| 1150 | +7,902 / -49,594 / -14,327 \| +17,385 \| -9,484 | -17,173 / -60,075 / -11,459 \| +14,743 \| -31,915 | -25.1k |
| 1200 | +49,735 / -24,466 / -6,619 \| -516 \| +50,250 | +52,460 / -22,086 / -7,784 \| +5,919 \| +46,541 | +2.7k |
| 1300 | +13,450 / -26,589 / -7,482 \| +11,781 \| +1,669 | +9,718 / -33,734 / -7,532 \| +18,724 \| -9,005 | -3.7k |
The F005 level is a spike at vol_1100 (row builder = EX_Y03_volrow.py, reproduces bars_c vol_1100 trade for trade; events at 1100 reproduce the stored causal events 833 of 833). At 1100 the other cut sizes: 30/25 +84,748 / -12,254 / -5,134 (L +48,405, 0 Stop exits); 30/75 +85,551 / -20,250; 15/50 +70,656 / -29,512; 60/50 +64,920; 10/50 +66,236. Only the 30 min cuts help, and only at N=1100: **the cut is as bar-size specific as the book.**
**JOINT with the item-1 sleeve (A net / DD / worst week / worst day; with day cap in brackets for A):**
| joint | no cap | with day cap | L worst week (cap) |
|---|---|---|---|
| sleeve as coded | +325,700 / -10,178 / -8,413 / -11,506 | +327,450 / -9,666 / -7,581 / -8,529 | -7,581 |
| NY09 + cut 15/75 | +318,525 / same DD / same ww | +320,275 / same | -7,581 |
| NY09 + cut 10/75 | +322,035 / same | +323,547 / same | -7,581 |
| NY09 + time-step 15/10 | +314,580 / -14,523 / -12,758 / -11,506 | +316,330 / -14,011 / -11,926 | -11,926 |
| F006 3-min ATR x4 | +312,496 / -6,263 / -5,941 / -6,438 | +313,858 / -6,263 / -5,941 / -7,004 | -4,459 |
| F006 3-min ATR x5 | +336,368 / -6,597 / -5,811 / -10,206 | +342,672 / -5,838 / -5,811 / -8,344 | -3,728 |
| sleeve + F005 bare (7 books) | +406,999 / -18,623 / -11,712 / -13,067 | +414,955 / -9,859 / -7,290 / -9,389 | -7,290 |
| sleeve + F005 cut 30/50 | +410,865 / -14,110 / -10,922 / -10,551 | +417,068 / -8,379 / -6,693 / -6,614 | -6,423 |
| sleeve + F005 cut 30/25 | +410,449 / -9,935 / -7,181 / -10,551 | +413,432 / -7,465 / -6,693 / -6,614 | -6,423 |
| NY09 cut15/75 + F006 x4 + F005 cut 30/50 | +390,485 / -19,348 / -13,037 / -9,344 | +396,300 / -10,940 / -10,059 / -6,294 | -8,538 |
Reading: **the lever for the joint worst week is F006 (the 3-min ATR stop, x4 / x5) and the day cap, not the NY09 cuts.** F005 adds +$81-85k at 2 lots and, with the day cap, does not raise the sleeve's DD or worst week (-$8.4k / -$6.7k with the cut vs -$9.7k / -$7.6k without): but see the bar-size table, the level rests on N = 1100 only.

## Caveats and what was not done
- All picks are in-sample on 42 months; none of the cells was drawn independently. The F006 x4 / x5 choice is from a family of seven multipliers; the NY09 cut / time-step grids are small and none passed.
- Day cap is post-hoc (no replacement trades; exact for the sums of closed P&L, which is how the engine key works). Joint = sum of alone runs: stacking rules, same-side lot caps and the real account interaction between books are NOT in these joint rows (item 3 / the joint engine rows own that).
- Stop-entry (b) is a model of the fill, see 1b sensitivity; it has not been checked against a live order. The reference price = the engine's book mid at the event second (tape-based references of the swing distance are on the back-adjusted scale; only distances are used).
- Slippage per trade in item 2 is measured against the same engine at 2 lots (the engine's own book walk); it does not include queue effects on stops or latency spikes.
- Not run: item 1 with the 3 variants for AS02 / NP01 / Y03 stop-entry (only NY09 is a stop-entry in the live build); item 5 cuts under the stop-entry; the parked box-1 backlog stays parked. Item 3 (joint with the regular set), 4 (Y03 bar size) and 6-7 are other agents' items.
