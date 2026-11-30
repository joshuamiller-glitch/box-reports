# IRX_SHADOW_REGISTER (IRX_, opened 30 Nov 2026 07:3xZ; paper only; order 0712Z item 5)

## ANSWER FIRST
- **Registered books (frozen today, before any data after 13 Nov exists on the research box):** NP_IRX_Y301 and NP_IRX_Y502, both NY PM (12:00-16:00 ET), 2 lots paper, entry at signal second + 1 s, hold to the 16:00 bell; no parameter, row, bracket or session may change during the shadow. Spec hash of the independent implementation file code/irx/IRX_indep.py: 3ee73e4c60ffbd3f (sha256 prefix).
  - **Y301:** row dib_40000 (D8 run-merged six-segment dollar-imbalance bars), trigger levels_swsr60 break_native {k 0.5, n 3} (60-minute fractal swing S/R lines SW60_H/L/HB/LB/EQH/EQL/EQH3/EQL3; 3 closes beyond line + 0.5 x native unit), FADE (trade against the break), target 10 pt, stop 150 pt.
  - **Y502:** row dib_15000, trigger trend_ichimoku tk_cross_native {len 12, width 0.5} (tenkan 9 bars / kijun 26 bars at 83 s per bar reference, hysteresis 0.5 x sd of close changes over 10 bars), WITH, target 12 pt, stop 120 pt.
  - Both are LEAD only (AUD_TOP10: nothing cleared); this register is the clean forward test.
- **Week 1 (30 Nov - 4 Dec): NOT REPORTABLE from this box.** The research store has bar rows and NQ prints only to 13 Nov (daily stats to 13 Nov, bars_c to 13 Nov, tick-tape store to October); no NQ prints for 16 Nov onward are readable here. To report I need ONE of: (a) the live box's signal/fill log for the two books' rules, or (b) refreshed D8 rows (bars_c dib_15000, dib_40000, the 1-minute store behind the SW60 lines) plus NQ prints/tape for the dates, or (c) the relay's live-shadow recorder output. Relay: tell me which and where; I will then fill the ledger below weekly.

## Pre-registered expectations from the 42-month history (causal exact engine, 2 lots; weekly = Mon-Fri trading week)
| book | trades per week (median) | positive weeks | weekly net p5 / p25 / median / p75 / p95 | worst week | weekly DD (cumulative) | stops per 100 trades |
|---|---|---|---|---|---|---|
| Y301 | 9 | 72% | -$3.3k / -$0.3k / +$1.4k / +$2.8k / +$5.1k | -$7.9k | $9.0k | 1.65 |
| Y502 | 10 | 64% | -$4.4k / -$1.4k / +$1.2k / +$3.5k / +$6.2k | -$9.6k | $15.2k | 3.25 |
Since 2025-07 (later period, p5 / median / p95 weekly net): Y301 -$3.2k / +$1.8k / +$5.3k, Y502 -$6.2k / +$1.6k / +$6.5k. Reading rule fixed now: a 4-week paper net below -$2k on Y301 or below -$4k on Y502, or 8 weeks below zero, is recorded as FAIL; a 12-week net above half the history median is recorded as CONSISTENT (it does not clear the book).

## Ledger (filled weekly; paper trades 2 lots, signal second + 1 s, fee $2.36 per 2-lot trade)
| week (Mon) | Y301 trades | Y301 net | Y502 trades | Y502 net | note |
|---|---|---|---|---|---|
| 30 Nov | not available to the research box | | | | data after 13 Nov not readable here |
