# NY LOCK GRID + HC120 CELL REQUEST TO EX-GATE (EX-NYPM, 12 Dec 2026). Path grid result in autopilot/EXNYPM_lockgrid_path.txt (arm 5 x keep 6 = 30 cells per book, 32 weeks, observed legs, whole trade, new item 'lockbe' added to the engine's locks; gate: price above the floor at the arm second). Keep = floor in fractions of the stop above entry; arm = fraction of T. Path dollars are 2-4x the exact set: use signs. The level is NOT stable by book (LOO choice loses on NODE, OFI, konma04), so the cells below are a short list per book, not a point.

## A. LOCK-KEY CELLS (run each as an extra lockbe item on top of the live keys; exact engine; compare with the BE0 cell)
| book | cells (arm, keep) in priority order | path total, best cell (recent12 / random20) | notes |
|---|---|---|---|
| NY-NODE | (0.33, +0.10), (0.33, 0.00), (0.40, +0.10), BE0 (0.50, 0.00) | +74.2k (+64.3k / +9.9k); BE0 +40.3k | LOO choice -64k: level unstable, recent-weeks heavy; perfect-tighten target 0.09 R matches keep +0.10 |
| NY-OFI | (0.40, +0.25), (0.50, +0.25), (0.40, -0.25), BE0 | +46.5k (+42.5k / +4.0k); BE0 +32.9k | LOO -31k; perfect tighten 0.33 R matches keep +0.25; exact BE25 already named by EX-GATE |
| NY-BOLL | (0.33, 0.00), (0.33, +0.10), (0.40, 0.00), BE0 | +37.5k (+26.2k / +11.3k); BE0 +21.3k | LOO +27.3k (9 of 18 weeks): the most stable; 85 trades |
| NP-DOW | (0.25, 0.00), (0.40, 0.00), (0.40, +0.10), BE0 | +81.3k (+0.7k / +80.7k): random weeks; BE0 +30.0k | regime: recent weeks do not carry the arm 0.25 gain; EX-GATE has BE10 for DOW |
| NP-DELTA | (0.25, 0.00), (0.40, +0.25), (0.33, 0.00) | +104.3k (-7.1k / +111.4k): random weeks only; BE0 -2.2k | do NOT run BE0 on DELTA; the early arm is a random-weeks lead only; perfect tighten 0.27 R matches keep +0.25 |
| NY-EMA | (0.25, 0.00), (0.33, +0.10) | +24.2k (+23.8k / +0.4k); BE0 -8.7k | BE0 negative, early arm positive in recent weeks only |
| konmc01 | (0.40, +0.10), (0.25, +0.10), (0.40, 0.00) | +34.6k (+16.5k / +18.1k); BE0 -14.2k | same sign in both sets; 102 trades; do NOT run BE0 |
| konma04 | (0.25, -0.25), (0.40, -0.25) | +8.3k (+4.8k / +3.5k); BE0 -4.6k | small; LOO -21k |
| KO-NK2 | (0.33, -0.25) | +7.7k (+1.7k / +6.0k); BE0 -6.0k | small; 8 of 32 weeks |
Capped lots: path dollars above are at the label lots; the ratio capped / uncapped lots per book: NODE 0.46, OFI 0.96, BOLL 0.91, DOW 0.64, DELTA 0.82, EMA 1.00, konmc01 0.62, konma04 1.00, KO-NK2 1.00: BE0 path gain at the live caps: NODE +18.7k, OFI +31.5k, BOLL +19.3k, DOW +19.3k (the exact BE0 cells already include the caps).

## B. HC120 CELLS (cut half at 120 s when best so far < 0.10 stop and down >= 0.25 stop; same sign in recent 12 and random 20 weeks): NY-OFI (+12.9k / +14.2k), NP-DELTA (+18.6k / +23.4k), NP-DOW (+6.3k / +24.4k), konmc01 (+2.8k / +12.2k), NY-BOLL (+3.5k / +1.0k). Do NOT run on NY-NODE (negative in both: -45.2k / -24.5k), NY-FIB is running with EX-GATE (sign flips +6.5k / -7.0k), NP-BOND (flips). Use 120 s, not 60 s (DELTA and EMA flip at 60 s).
