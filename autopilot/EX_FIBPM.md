# EX_FIBPM: can NY-FIB run in NY PM too? (EX-FIBPM, 1 Dec 2026; research only, nothing live touched, nothing bought)

Josh 1 Dec: "what about London? can we just run NY FIB in NY PM too?" Order autopilot/DIRECTIVE_20261201_1948Z.md.

## 1. ANSWER (plain)
**No. NY-FIB is a morning book. It does not carry into NY PM.** Exact engine, NY-FIB alone at real 6 lots with its live keys (G=75/30;KT=1;TSP=120, sizer, c_gov, stack cap as built), p484, 42 months 2023-04..2026-10 (Nov 2025 zeroed), IN-SAMPLE (nothing was fitted: one trigger, two line sets, no parameter search):
* **(c) AM only (the live book):** ALL +$1,112.8k, 5 of 5 periods positive, max DD -$109.4k, worst week -$48.7k, L6M +$307.3k, L3M +$22.0k.
* **(a) PM only, same overnight lines:** ALL **-$432.4k**, max DD **-$704.0k**, worst week -$86.9k; negative in 4 of 5 periods and in L3M (-$62.5k) and L6M (-$123.4k).
* **(d) PM on lines from the MORNING range (form 2):** ALL -$113.4k, max DD -$273.3k, worst week -$94.4k; periods +6.7k / +63.6k / +16.7k / -182.4k / +39.1k (4 of 5 positive, P3 -$182k), L3M -$0.1k, L6M -$1.0k: flat in the last half year, negative overall. **Form 2 is the better PM form** (better in ALL, DD, L3M, L6M, P0, P1, P2, Q Jan-Mar25; form 1 is better only in P4, Q Aug-Oct23 and the worst week -$86.9k vs -$94.4k; P3 is a tie at about -$182k to -$186k), but it is still not a book.
* **(b) AM + PM as one continuous book:** ALL +$955.3k vs AM alone +$1,112.8k (-$157.5k), max DD -$216.6k vs -$109.4k (doubles), L6M +$185.0k vs +$307.3k, L3M -$29.0k vs +$22.0k, P2 -$144.7k. Extending the window makes the book worse in every window that matters.
* **Joint on the live day (v47 rows as built, regular + v47 IR sleeve, from 2023-09, income / max DD / worst week):** as built $4,790.2k / -$99.3k / -$67.7k. FIB-PM (overnight lines) ADDED beside NP-DOW + NP-BOND: $4,345.8k / -$144.6k / -$82.9k (additive) or $4,281.4k / -$112.5k / -$83.1k (in the NP stack). With the morning lines: $4,696.9k / -$134.0k / -$87.3k (additive), $4,569.5k / -$116.4k / -$75.3k (in the NP stack). Replacing NP-DOW or NP-BOND is worse still (income -$0.5M to -$0.9M, max DD -$110k to -$156k). Income down, drawdown up, worst week deeper in every variant.
* **Give-back is not the PM problem.** The ratchet works in the PM as in the AM: with the live ratchet almost no trade that reaches 50% / 75% of the 120-pt target closes at a loss (0 trades in AM and PM); without the ratchet (BARE rows) the PM gives back as much as the AM (about 60 pt of MFE per trade, 46-47% of PM trades reach 60 pt, then 112-114 of them close at a loss). The PM loses because the entries have no edge in the afternoon: full stops are 11-13% of trades in both sessions (AM 12.7%, PM 11.0% / 10.6%), but the trailed winners are fewer (56-57% of PM trades reach the 36-pt arm vs 67% in the AM, average MFE 33-34 pt vs 36 pt), 13% of PM trades end on the 120-minute time stop (AM 3%) at -$2.4k each, and realised average is -1.5 / -0.1 pt per trade vs +3.6 pt in the AM.
* **Perturbation gate (order 1938Z definition, exact engine, 10 perturbations): the best PM form (form 2) passes 0 of 11 cells (base + 10 perturbations); the live AM book as control passes 10 of 11.** No build keys are posted because it does not carry.

## 2. What NY-FIB is, exactly (found in the existing pages and code)
* Ladder cell L43f0cbfb (`D8_NYAM_SPEC_L43f0cbfb.md`): bars pnf_14 (point-and-figure, 3-box reversal), module trig_levels_fibr_on, variant false_break, M 3 / k 0.5 (plain, u = 5 pt), both sides, 18 lines = Fibonacci retracements 23.6 / 38.2 / 50 / 61.8 / 65 / 78.6 and extensions 127.2 / 161.8 / 200 of the OVERNIGHT range (18:00 ET to 09:29 ET, lines only from 09:30 ET and only if R >= 8 pt); a failed break of a line is faded. Bracket S8U = stop = target = clip(8 x median bar range, 10, 120) pt = 120 / 120 in the live period; 6 lots; entry = signal bar known time + 2 s; session end exit; cap_exit N = 120 s.
* Live keys (EX_JOINT.md ORDER 0847Z, EX_KEYS_R2.md; the v47 row `TL3_DX_NY_SBK4_K1T30`, stream MF1): **`NY-FIB G=75/30;KT=1;TSP=120`** = give-back ratchet arms at 30% of the 120-pt target (36 pt), stop keeps 75% of the peak; KT=1 = the 120-pt target is KEPT (the order text says "no target": the v47 row keeps it; the older build removed it); hard time stop 120 min. Sizer thr 0.3 / lo 0.5, c_gov (skip after 2 same-side losses), stack cap as in the NY set.
* My rebuild of the AM events from the stored pnf_14 bars and the stored lines reproduces the live events file 25,009 of 25,009 (ts, side, exit_ts; stop / target equal except 6 old rows on 3 dates, the known bar-store rebuild). The FIB-alone AM exact set reproduces the live MF1 trades inside the full NY AM set in 27 of 37 months to the dollar; in the other 10 months the stack-wide loss cap of the full NY set (shared with VALUE / NODE / OFI) removes some FIB trades (FIB alone +$1,054.0k vs MF1 inside the set +$1,098.2k over the same 37 months, 3,537 vs 3,496 trades).
* Forms tested (event files /mnt/l2/l2vast/_fibpm/, sets `TL3_DX_FPM_*`, code code/ex_fibpm/):
  * (c) AM = live events file as is (exit 12:00 ET).
  * (a) PM = same 18 overnight lines, same trigger, same bracket, signal bars of the NY PM session (12:00-16:00 ET), exit 16:00 ET, 15,781 events.
  * (b) AM+PM = the AM events with the noon flatten removed (exit 16:00 ET) plus the PM events, one position at a time, 40,790 events.
  * (d) form 2 = same trigger and bracket, the 18 lines built from the morning range 09:30-12:00 ET (stored lines S_NYAM__H/L, known from 12:00 ET, same fib formula, R >= 8 pt), signal bars of the NY PM session, 17,380 events.
* Engine: exact (dx_algo with ir_mgr, mf_multi lot-correct path), real 6 lots; p484 = gross - $4.84 x lots; day = ET exit + 7 h; weeks Mon-Sun from 2023-04-03; P0 2026-05-13..10-31 (P0 stops at the cap 2026-10-31), P1 2025-11-13..2026-05-12, P2 2025-05-13..11-12, P3 2024-11-13..2025-05-12, P4 2024-05-13..11-12; L3M 2026-08-01..10-31, L6M 2026-05-01..10-31; Q Aug-Oct23 and Q Jan-Mar25 = the two worst quarters of EX_LINEUP; max DD = closed-day cumulative drawdown; weekly DD on Monday blocks. 168 rows + 168 bare rows + 222 NP-stack rows + 840 gate rows, all DONE.

## 3. TABLES
### T1 AS BUILT (live keys G=75/30;KT=1;TSP=120, sizer, c_gov, stack cap as built), real 6 lots, p484
| form | months | L3M | L6M | P0 | P1 | P2 | P3 | P4 | Q Aug-Oct23 | Q Jan-Mar25 | ALL | max DD | worst week | weekly DD | trades/session | win |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| AM  (live NY-FIB, reference) | 42 | $22.0k | $307.3k | $282.9k | $211.3k | $137.7k | $305.6k | $118.8k | $126.3k | $174.8k | $1,112.8k | -$109.4k | -$48.7k | -$96.2k | 4.22 | 72% |
| PM  overnight lines (form 1) | 42 | -$62.5k | -$123.4k | -$123.8k | -$35.0k | -$236.7k | -$186.4k | $52.7k | $35.3k | -$123.8k | -$432.4k | -$704.0k | -$86.9k | -$675.0k | 3.20 | 63% |
| PM  morning-range lines (form 2) | 42 | -$0.1k | -$1.0k | $6.7k | $63.6k | $16.7k | -$182.4k | $39.1k | -$86.6k | -$67.0k | -$113.4k | -$273.3k | -$94.4k | -$263.7k | 3.32 | 65% |
| AM+PM continuous (overnight lines) | 42 | -$29.0k | $185.0k | $142.6k | $212.6k | -$144.7k | $281.8k | $277.2k | $139.4k | $172.0k | $955.3k | -$216.6k | -$85.9k | -$193.1k | 6.87 | 70% |

### T1b BARE (bracket 120/120 only, no ratchet / TSP / c_gov / sizer / stack cap), real 6 lots, p484
| form | months | L3M | L6M | P0 | P1 | P2 | P3 | P4 | Q Aug-Oct23 | Q Jan-Mar25 | ALL | max DD | worst week | weekly DD | trades/session | win |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| AM  (live NY-FIB, reference) | 42 | $258.6k | $685.2k | $626.6k | $392.0k | $244.7k | $46.4k | $189.8k | $179.4k | $60.7k | $1,614.8k | -$158.1k | -$81.4k | -$152.8k | 1.79 | 54% |
| PM  overnight lines (form 1) | 42 | $62.6k | $153.6k | $163.5k | -$146.8k | -$53.3k | -$163.7k | -$77.9k | -$84.3k | $56.6k | -$261.9k | -$646.0k | -$99.0k | -$626.3k | 1.42 | 49% |
| PM  morning-range lines (form 2) | 42 | $53.5k | $99.1k | $78.2k | $191.3k | $20.7k | -$60.6k | -$20.9k | -$137.6k | -$46.3k | $95.3k | -$352.6k | -$81.6k | -$327.3k | 1.48 | 50% |
| AM+PM continuous (overnight lines) | 42 | $220.9k | $645.2k | $555.4k | $347.3k | $163.0k | -$172.0k | $251.4k | $111.4k | -$100.2k | $1,468.5k | -$331.4k | -$82.9k | -$323.7k | 2.37 | 52% |

### T1c PER LOT (net / lots, 1-lot equivalent, as built)
| form | L3M | L6M | P0 | P1 | P2 | P3 | P4 | ALL |
|---|---|---|---|---|---|---|---|---|
| AM  (live NY-FIB, reference) | $10,221 | $60,814 | $54,149 | $51,827 | $28,694 | $62,020 | $28,559 | $256,548 |
| PM  overnight lines (form 1) | -$13,811 | -$28,415 | -$27,041 | -$10,483 | -$40,789 | -$43,177 | $5,148 | -$100,591 |
| PM  morning-range lines (form 2) | -$1,846 | $558 | $1,882 | $16,433 | $8,365 | -$40,012 | $14,070 | -$21,860 |
| AM+PM continuous (overnight lines) | -$1,938 | $36,302 | $25,026 | $56,129 | -$26,258 | $58,980 | $60,914 | $226,170 |


### T2 GIVE-BACK (all months, real lots; target distance = event stop = target, 120 pt in the live period; ratchet distance = arm 0.3 x 120 = 36 pt)
| form | avg give-back pt (MFE - realised) | avg give-back $ per trade | avg MFE pt | avg realised pt | reached >=50% of target (60 pt) | then loss n / $ | reached >=75% (90 pt) share | loss n / $ | reached ratchet arm (36 pt) share | loss n / $ |
|---|---|---|---|---|---|---|---|---|---|---|
| AM  (live NY-FIB, reference) as built | 32.7 | $2,646 | 36.3 | 3.6 | 8% | 0 / $0 | 1% | 0 / $0 | 67% | 1 / -$1,620 |
| PM  overnight lines (form 1) as built | 34.4 | $2,898 | 32.9 | -1.5 | 7% | 0 / $0 | 1% | 0 / $0 | 56% | 1 / -$4,000 |
| PM  morning-range lines (form 2) as built | 33.8 | $2,780 | 33.7 | -0.1 | 7% | 0 / $0 | 2% | 0 / $0 | 57% | 1 / -$4,000 |
| AM+PM continuous (overnight lines) as built | 34.0 | $2,819 | 36.1 | 2.0 | 8% | 0 / $0 | 1% | 0 / $0 | 66% | 3 / -$6,519 |
| AM  (live NY-FIB, reference) bare | 60.5 | $7,264 | 69.0 | 8.5 | 55% | 168 / -$1,602,089 | 41% | 61 / -$581,621 | 71% | 357 / -$3,255,412 |
| PM  overnight lines (form 1) bare | 61.7 | $7,401 | 60.2 | -1.4 | 47% | 112 / -$982,067 | 31% | 42 / -$390,600 | 64% | 249 / -$2,108,016 |
| PM  morning-range lines (form 2) bare | 59.6 | $7,156 | 60.5 | 0.8 | 46% | 114 / -$932,676 | 32% | 43 / -$320,284 | 64% | 254 / -$1,975,516 |
| AM+PM continuous (overnight lines) bare | 68.0 | $8,159 | 73.9 | 5.9 | 60% | 283 / -$3,003,288 | 47% | 119 / -$1,218,136 | 74% | 516 / -$5,456,925 |

### T3 JOINT on the live day, v47 rows as built (NY SBK4_K1T30 + Asia LATE_off + NP SBK2_F2 + London EXJ_V47), exact engine, additive legs, p484, from 2023-09, IN-SAMPLE
| row (income / max DD / worst week) | ALL 2023-09..10 | P0 | P1 | P2 | P3 | P4 | L6M | L3M |
|---|---|---|---|---|---|---|---|---|
| AS BUILT v47 regular (4 sessions) | $4,491.6k / -$100.7k / -$67.0k | $1,614.8k / -$52.4k / -$28.0k | $492.3k / -$100.7k / -$67.0k | $450.2k / -$79.1k / -$55.1k | $722.1k / -$85.3k / -$38.4k | $565.3k / -$84.4k / -$44.1k | $1,684.7k / -$52.4k / -$28.0k | $518.2k / -$52.4k / -$27.9k |
|   + FIB-PM overnight lines ADDED beside NP-DOW + NP-BOND (additive, FIB alone leg) [regular (4 sessions)] | $4,047.2k / -$149.3k / -$82.2k | $1,491.0k / -$70.6k / -$37.3k | $457.2k / -$113.4k / -$82.2k | $213.4k / -$111.0k / -$77.0k | $535.7k / -$111.7k / -$64.1k | $618.0k / -$140.4k / -$53.1k | $1,561.2k / -$70.6k / -$37.3k | $455.7k / -$70.6k / -$37.3k |
|   FIB-PM overnight lines REPLACES NP-DOW (additive) [regular (4 sessions)] | $3,633.3k / -$160.7k / -$82.1k | $1,430.0k / -$67.8k / -$39.6k | $411.7k / -$109.4k / -$82.1k | $178.1k / -$111.5k / -$69.3k | $491.7k / -$106.0k / -$70.4k | $510.3k / -$145.3k / -$47.3k | $1,489.1k / -$67.8k / -$39.6k | $428.4k / -$67.8k / -$34.3k |
|   FIB-PM overnight lines REPLACES NP-BOND (additive) [regular (4 sessions)] | $3,614.2k / -$134.0k / -$79.4k | $1,370.8k / -$93.1k / -$56.7k | $410.6k / -$109.4k / -$79.4k | $201.8k / -$100.9k / -$63.5k | $452.1k / -$101.0k / -$62.0k | $569.2k / -$133.2k / -$53.0k | $1,435.6k / -$93.1k / -$56.7k | $337.0k / -$93.1k / -$56.7k |
|   + FIB-PM morning lines ADDED beside NP-DOW + NP-BOND (additive, FIB alone leg) [regular (4 sessions)] | $4,398.2k / -$135.5k / -$86.6k | $1,621.5k / -$65.4k / -$32.6k | $555.8k / -$135.5k / -$86.6k | $466.9k / -$73.4k / -$72.1k | $539.7k / -$93.8k / -$50.2k | $604.4k / -$82.9k / -$32.7k | $1,683.7k / -$65.4k / -$32.6k | $518.1k / -$65.4k / -$32.6k |
|   FIB-PM morning lines REPLACES NP-DOW (additive) [regular (4 sessions)] | $3,984.3k / -$131.5k / -$86.5k | $1,560.6k / -$64.8k / -$28.9k | $510.3k / -$131.5k / -$86.5k | $431.6k / -$88.0k / -$64.4k | $495.8k / -$94.6k / -$46.4k | $496.7k / -$84.6k / -$40.0k | $1,611.6k / -$64.8k / -$28.9k | $490.7k / -$64.8k / -$28.9k |
|   FIB-PM morning lines REPLACES NP-BOND (additive) [regular (4 sessions)] | $3,965.3k / -$131.4k / -$83.7k | $1,501.4k / -$71.3k / -$41.0k | $509.2k / -$131.4k / -$83.7k | $455.3k / -$76.4k / -$58.6k | $456.1k / -$98.0k / -$55.1k | $555.6k / -$96.9k / -$33.8k | $1,558.1k / -$71.3k / -$41.0k | $399.4k / -$71.3k / -$41.0k |
|   NY AM FIB continued into PM (AM+PM minus AM, additive) [regular (4 sessions)] | $4,332.2k / -$140.0k / -$88.3k | $1,474.5k / -$74.0k / -$39.4k | $493.6k / -$110.1k / -$78.4k | $167.8k / -$136.4k / -$82.7k | $698.2k / -$80.0k / -$52.9k | $723.6k / -$121.5k / -$57.0k | $1,562.4k / -$74.0k / -$39.4k | $467.1k / -$74.0k / -$39.4k |
|   IN-NP-STACK set (as built NP layers + FIB-PM): ADD [regular (4 sessions)] | $3,982.8k / -$121.3k / -$82.4k | $1,491.7k / -$68.0k / -$25.0k | $451.7k / -$113.6k / -$82.4k | $271.1k / -$87.1k / -$71.4k | $448.4k / -$108.7k / -$51.4k | $579.0k / -$116.6k / -$39.9k | $1,562.0k / -$68.0k / -$25.0k | $465.4k / -$68.0k / -$24.6k |
|   IN-NP-STACK set (as built NP layers + FIB-PM): REPLACES NP-DOW [regular (4 sessions)] | $3,589.9k / -$136.5k / -$80.3k | $1,447.4k / -$67.4k / -$28.0k | $455.8k / -$107.6k / -$80.3k | $226.6k / -$104.0k / -$63.7k | $385.5k / -$114.3k / -$62.6k | $501.0k / -$119.3k / -$35.8k | $1,517.7k / -$67.4k / -$28.0k | $448.6k / -$67.4k / -$21.0k |
|   IN-NP-STACK set (as built NP layers + FIB-PM): REPLACES NP-BOND [regular (4 sessions)] | $3,621.9k / -$114.5k / -$80.8k | $1,386.1k / -$82.7k / -$47.1k | $430.6k / -$110.8k / -$80.8k | $244.1k / -$101.3k / -$57.9k | $450.3k / -$98.0k / -$58.6k | $525.4k / -$114.5k / -$39.9k | $1,449.1k / -$82.7k / -$47.1k | $351.7k / -$82.7k / -$47.1k |
|   IN-NP-STACK set (as built NP layers + FIB-PM): ADD morning [regular (4 sessions)] | $4,270.8k / -$117.8k / -$74.6k | $1,569.7k / -$64.1k / -$27.9k | $614.6k / -$117.8k / -$74.6k | $400.6k / -$86.7k / -$67.4k | $531.1k / -$88.7k / -$55.7k | $564.7k / -$87.2k / -$43.1k | $1,631.8k / -$64.1k / -$27.9k | $482.6k / -$64.1k / -$27.9k |
|   IN-NP-STACK set (as built NP layers + FIB-PM): REPLACES DOW morning [regular (4 sessions)] | $3,809.6k / -$116.9k / -$78.8k | $1,492.3k / -$63.4k / -$32.8k | $530.8k / -$116.9k / -$78.8k | $414.1k / -$105.0k / -$59.7k | $495.9k / -$84.4k / -$62.1k | $446.3k / -$92.4k / -$48.3k | $1,562.0k / -$63.4k / -$32.8k | $443.6k / -$63.4k / -$24.3k |
|   IN-NP-STACK set (as built NP layers + FIB-PM): REPLACES BOND morning [regular (4 sessions)] | $3,912.1k / -$127.6k / -$83.6k | $1,485.7k / -$69.9k / -$36.3k | $537.6k / -$127.6k / -$83.6k | $421.8k / -$96.0k / -$53.9k | $500.9k / -$86.0k / -$55.2k | $519.0k / -$100.1k / -$39.7k | $1,545.6k / -$69.9k / -$36.3k | $384.5k / -$69.9k / -$36.3k |
| AS BUILT v47 regular + v47 IR sleeve | $4,790.2k / -$99.3k / -$67.7k | $1,666.6k / -$51.2k / -$26.7k | $559.9k / -$99.3k / -$67.7k | $495.5k / -$75.8k / -$52.0k | $756.5k / -$84.8k / -$36.5k | $608.7k / -$82.5k / -$46.8k | $1,738.4k / -$51.2k / -$26.7k | $539.6k / -$51.2k / -$26.7k |
|   + FIB-PM overnight lines ADDED beside NP-DOW + NP-BOND (additive, FIB alone leg) [regular + v47 IR sleeve] | $4,345.8k / -$144.6k / -$82.9k | $1,542.7k / -$69.6k / -$36.1k | $524.9k / -$112.0k / -$82.9k | $258.8k / -$108.1k / -$74.0k | $570.1k / -$109.9k / -$62.1k | $661.5k / -$136.3k / -$55.5k | $1,615.0k / -$69.6k / -$36.1k | $477.1k / -$69.6k / -$36.1k |
|   FIB-PM overnight lines REPLACES NP-DOW (additive) [regular + v47 IR sleeve] | $3,931.9k / -$156.0k / -$82.8k | $1,481.8k / -$69.0k / -$38.0k | $479.3k / -$108.0k / -$82.8k | $223.5k / -$108.6k / -$66.3k | $526.2k / -$105.1k / -$68.4k | $553.8k / -$141.1k / -$50.0k | $1,542.8k / -$69.0k / -$38.0k | $449.7k / -$69.0k / -$32.5k |
|   FIB-PM overnight lines REPLACES NP-BOND (additive) [regular + v47 IR sleeve] | $3,912.9k / -$129.9k / -$80.0k | $1,422.6k / -$90.8k / -$54.9k | $478.2k / -$107.9k / -$80.0k | $247.1k / -$99.9k / -$60.5k | $486.5k / -$99.2k / -$60.0k | $612.7k / -$129.1k / -$55.5k | $1,489.3k / -$90.8k / -$54.9k | $358.4k / -$90.8k / -$54.9k |
|   + FIB-PM morning lines ADDED beside NP-DOW + NP-BOND (additive, FIB alone leg) [regular + v47 IR sleeve] | $4,696.9k / -$134.0k / -$87.3k | $1,673.3k / -$66.6k / -$31.4k | $623.5k / -$134.0k / -$87.3k | $512.3k / -$70.1k / -$69.1k | $574.2k / -$91.2k / -$50.5k | $647.8k / -$82.6k / -$34.4k | $1,737.4k / -$66.6k / -$31.4k | $539.5k / -$66.6k / -$31.4k |
|   FIB-PM morning lines REPLACES NP-DOW (additive) [regular + v47 IR sleeve] | $4,282.9k / -$130.0k / -$87.2k | $1,612.4k / -$66.0k / -$27.7k | $577.9k / -$130.0k / -$87.2k | $477.0k / -$84.7k / -$61.4k | $530.2k / -$91.2k / -$46.8k | $540.1k / -$85.0k / -$41.7k | $1,665.3k / -$66.0k / -$27.7k | $512.1k / -$66.0k / -$27.7k |
|   FIB-PM morning lines REPLACES NP-BOND (additive) [regular + v47 IR sleeve] | $4,263.9k / -$130.0k / -$84.4k | $1,553.2k / -$72.5k / -$39.8k | $576.8k / -$130.0k / -$84.4k | $500.6k / -$73.0k / -$55.6k | $490.6k / -$93.1k / -$55.5k | $599.0k / -$92.1k / -$35.5k | $1,611.8k / -$72.5k / -$39.8k | $420.7k / -$72.5k / -$39.8k |
|   NY AM FIB continued into PM (AM+PM minus AM, additive) [regular + v47 IR sleeve] | $4,630.8k / -$134.6k / -$84.2k | $1,526.3k / -$74.1k / -$38.2k | $561.2k / -$108.7k / -$77.5k | $213.1k / -$132.8k / -$79.6k | $732.7k / -$78.2k / -$50.9k | $767.1k / -$117.2k / -$59.7k | $1,616.1k / -$74.1k / -$38.2k | $488.5k / -$74.1k / -$38.2k |
|   IN-NP-STACK set (as built NP layers + FIB-PM): ADD [regular + v47 IR sleeve] | $4,281.4k / -$112.5k / -$83.1k | $1,543.4k / -$69.2k / -$23.4k | $519.4k / -$112.2k / -$83.1k | $316.4k / -$83.5k / -$68.4k | $482.8k / -$106.9k / -$49.5k | $622.5k / -$112.5k / -$42.6k | $1,615.7k / -$69.2k / -$23.4k | $486.8k / -$69.2k / -$23.4k |
|   IN-NP-STACK set (as built NP layers + FIB-PM): REPLACES NP-DOW [regular + v47 IR sleeve] | $3,888.5k / -$127.0k / -$81.0k | $1,499.2k / -$68.5k / -$26.5k | $523.5k / -$106.1k / -$81.0k | $272.0k / -$100.3k / -$60.7k | $420.0k / -$104.4k / -$60.7k | $544.4k / -$115.2k / -$36.2k | $1,571.4k / -$68.5k / -$26.5k | $470.0k / -$68.5k / -$19.7k |
|   IN-NP-STACK set (as built NP layers + FIB-PM): REPLACES NP-BOND [regular + v47 IR sleeve] | $3,920.5k / -$110.3k / -$81.5k | $1,437.8k / -$80.4k / -$45.2k | $498.2k / -$109.3k / -$81.5k | $289.5k / -$97.6k / -$54.9k | $484.7k / -$96.2k / -$58.9k | $568.9k / -$110.3k / -$42.6k | $1,502.8k / -$80.4k / -$45.2k | $373.1k / -$80.4k / -$45.2k |
|   IN-NP-STACK set (as built NP layers + FIB-PM): ADD morning [regular + v47 IR sleeve] | $4,569.5k / -$116.4k / -$75.3k | $1,621.5k / -$65.3k / -$26.7k | $682.2k / -$116.4k / -$75.3k | $445.9k / -$82.4k / -$64.4k | $565.6k / -$87.4k / -$53.7k | $608.2k / -$88.4k / -$44.8k | $1,685.5k / -$65.3k / -$26.7k | $503.9k / -$65.3k / -$26.7k |
|   IN-NP-STACK set (as built NP layers + FIB-PM): REPLACES DOW morning [regular + v47 IR sleeve] | $4,108.2k / -$115.4k / -$79.5k | $1,544.1k / -$64.6k / -$31.2k | $598.5k / -$115.4k / -$79.5k | $459.5k / -$101.7k / -$56.6k | $530.3k / -$84.0k / -$60.2k | $489.7k / -$93.3k / -$50.0k | $1,615.8k / -$64.6k / -$31.2k | $464.9k / -$64.6k / -$23.1k |
|   IN-NP-STACK set (as built NP layers + FIB-PM): REPLACES BOND morning [regular + v47 IR sleeve] | $4,210.8k / -$126.1k / -$84.3k | $1,537.5k / -$71.1k / -$35.1k | $605.2k / -$126.1k / -$84.3k | $467.1k / -$92.7k / -$50.9k | $535.4k / -$84.9k / -$55.6k | $562.4k / -$94.3k / -$41.3k | $1,599.3k / -$71.1k / -$35.1k | $405.8k / -$71.1k / -$35.1k |

### T3b NP SESSION alone (income / max DD / worst week), from 2023-09
| row (income / max DD / worst week) | ALL 2023-09..10 | P0 | P1 | P2 | P3 | P4 | L6M | L3M |
|---|---|---|---|---|---|---|---|---|
| NP as built (DOW + BOND) | $846.9k / -$54.6k / -$31.2k | $181.1k / -$51.7k / -$13.7k | $92.2k / -$54.5k / -$16.0k | $47.0k / -$54.6k / -$31.2k | $127.6k / -$24.4k / -$16.9k | $156.5k / -$38.5k / -$15.8k | $197.8k / -$51.7k / -$13.7k | $146.1k / -$11.0k / -$3.2k |
|   NP-DOW alone | $413.9k / -$23.1k / -$20.1k | $61.0k / -$16.0k / -$12.3k | $45.6k / -$20.4k / -$10.2k | $35.3k / -$19.4k / -$14.5k | $43.9k / -$23.1k / -$20.1k | $107.7k / -$18.9k / -$8.1k | $72.1k / -$16.0k / -$12.3k | $27.4k / -$13.4k / -$4.9k |
|   NP-BOND alone | $433.0k / -$65.5k / -$25.8k | $120.1k / -$65.5k / -$25.8k | $46.6k / -$46.3k / -$13.2k | $11.7k / -$35.6k / -$23.8k | $83.6k / -$30.8k / -$11.4k | $48.8k / -$33.3k / -$12.9k | $125.6k / -$65.5k / -$25.8k | $118.8k / -$8.0k / -$5.0k |
|   in-stack set NPADD | $338.1k / -$412.0k / -$82.5k | $57.9k / -$133.0k / -$39.9k | $51.7k / -$97.6k / -$47.9k | -$132.1k / -$142.4k / -$45.8k | -$146.2k / -$218.0k / -$82.5k | $170.2k / -$82.7k / -$32.3k | $75.1k / -$133.0k / -$39.9k | $93.3k / -$48.3k / -$28.5k |
|   in-stack set NPRDOW | -$54.8k / -$531.5k / -$87.6k | $13.7k / -$141.6k / -$42.6k | $55.8k / -$73.4k / -$27.6k | -$176.6k / -$174.2k / -$63.7k | -$209.0k / -$258.6k / -$87.6k | $92.2k / -$82.2k / -$29.5k | $30.8k / -$154.2k / -$42.6k | $76.5k / -$45.4k / -$30.2k |
|   in-stack set NPRBOND | -$22.8k / -$453.5k / -$86.3k | -$47.7k / -$128.9k / -$46.9k | $30.5k / -$58.0k / -$42.1k | -$159.1k / -$158.5k / -$42.6k | -$144.3k / -$193.8k / -$86.3k | $116.7k / -$68.2k / -$20.9k | -$37.8k / -$131.2k / -$44.5k | -$20.4k / -$60.1k / -$44.5k |
|   in-stack set NPADDMR | $626.1k / -$182.7k / -$61.5k | $136.0k / -$102.0k / -$42.6k | $214.5k / -$56.8k / -$28.6k | -$2.7k / -$94.4k / -$50.5k | -$63.4k / -$145.2k / -$61.5k | $156.0k / -$108.6k / -$39.9k | $144.8k / -$102.0k / -$42.6k | $110.5k / -$41.5k / -$39.5k |
|   in-stack set NPRDOWMR | $164.9k / -$194.4k / -$55.5k | $58.6k / -$109.4k / -$55.5k | $130.7k / -$62.7k / -$25.7k | $10.9k / -$57.4k / -$25.8k | -$98.6k / -$153.8k / -$38.6k | $37.5k / -$101.0k / -$34.1k | $75.1k / -$109.4k / -$55.5k | $71.5k / -$56.1k / -$55.5k |
|   in-stack set NPRBONDMR | $267.4k / -$162.6k / -$61.8k | $52.0k / -$81.9k / -$48.7k | $137.5k / -$47.9k / -$30.6k | $18.6k / -$49.2k / -$20.1k | -$93.6k / -$159.8k / -$61.8k | $110.2k / -$74.1k / -$31.5k | $58.6k / -$81.9k / -$48.7k | $12.4k / -$55.8k / -$48.7k |
|   FIB-PM alone (as built) | -$444.4k / -$704.0k / -$86.9k | -$123.8k / -$133.8k / -$51.5k | -$35.0k / -$74.0k / -$52.9k | -$236.7k / -$234.4k / -$86.9k | -$186.4k / -$222.3k / -$63.7k | $52.7k / -$115.4k / -$23.0k | -$123.4k / -$165.4k / -$51.5k | -$62.5k / -$103.1k / -$51.5k |
|   FIB-PMMR alone (as built) | -$93.4k / -$273.3k / -$94.4k | $6.7k / -$68.7k / -$52.0k | $63.6k / -$81.6k / -$33.5k | $16.7k / -$56.8k / -$19.8k | -$182.4k / -$207.2k / -$94.4k | $39.1k / -$89.6k / -$45.1k | -$1.0k / -$76.3k / -$52.0k | -$0.1k / -$65.7k / -$52.0k |

### T4 ANATOMY, FIB as built, real lots, ALL 42 months (exit reason: n / net $ / avg $ per trade), plus averages
| form | trades | full stop (>=100 pt against) | Stop at ratchet / small (trailed or locked stop) | UWTime (under-water time exit) | TSP 120 min | target / session end / other | avg win | avg loss | loss/win | long net | short net |
|---|---|---|---|---|---|---|---|---|---|---|---|
| AM | 3859 | 492 / $-4,603,678 / $-9357 | 2593 / $6,970,529 / $2688 | 630 / $-998,079 / $-1584 | 123 / $-404,938 / $-3292 | 21 / $148,919 / $7091 | $2740 | -$6151 | 2.25 | $703,672 | $409,080 |
| PM overnight | 2931 | 321 / $-3,238,901 / $-10090 | 1636 / $4,596,542 / $2810 | 566 / $-975,590 / $-1724 | 391 / $-956,697 / $-2447 | 17 / $142,293 / $8370 | $2737 | -$5150 | 1.88 | $-254,877 | $-177,475 |
| PM morning | 3034 | 323 / $-3,149,597 / $-9751 | 1720 / $4,743,961 / $2758 | 619 / $-1,012,429 / $-1636 | 355 / $-828,849 / $-2335 | 17 / $133,496 / $7853 | $2692 | -$5062 | 1.88 | $-120,599 | $7,182 |
| AM+PM | 6284 | 810 / $-7,835,285 / $-9673 | 4161 / $11,406,296 / $2741 | 543 / $-899,923 / $-1657 | 729 / $-1,967,585 / $-2699 | 41 / $251,835 / $6142 | $2799 | -$6145 | 2.20 | $604,070 | $351,269 |

### T5 PERTURBATION GATE (exact engine, as built, real lots; pass = all five periods > 0, or four of five with the fifth > -10% of the base mean period net; P0..P4 as above; IN-SAMPLE)
Definition: order 1938Z (code/gate/gate.py is the Asia tape-estimator and cannot score this book, so the same definition was run in the exact engine). Perturbations: (a) bar boundary: pnf_14 box scale x0.97 and x1.03 (bars rebuilt from the MBO tape with the stored builder; factor 1.0 reproduces the stored bars) and the whole signal / bracket chain rebuilt on them; epoch +-1 s does not apply (not a time bar); (b) trigger main parameter one step either side in the grid (M 3->2; M has no 4 in the grid; k 0.5->0.0; k has no step above 0.5); (c) bracket one step either side (symmetric 120/120 -> 90/90 and 150/150; the clip 120 means the grid has no higher step, 150 is my choice); (d) ratchet one step either side (arm 0.3 -> 0.2 / 0.5 at keep 0.75; keep 0.75 -> 0.67 / 0.80 at arm 0.3).

#### PM form 2 (morning-range lines), as built
| perturbation | months | P0 | P1 | P2 | P3 | P4 | ALL | periods > 0 | pass |
|---|---|---|---|---|---|---|---|---|---|
| BASE | 42 | $6.7k | $63.6k | $16.7k | -$182.4k | $39.1k | -$113.4k | 4 | FAIL |
| pnf box x0.97 | 42 | $17.4k | $150.4k | $76.7k | -$176.8k | $14.3k | -$69.9k | 4 | FAIL |
| pnf box x1.03 | 42 | -$17.7k | $58.0k | $33.5k | -$91.7k | -$20.8k | -$59.4k | 2 | FAIL |
| trigger M 3->2 | 42 | $7.4k | $59.4k | $20.9k | -$210.8k | $57.1k | -$126.1k | 4 | FAIL |
| trigger k 0.5->0.0 | 42 | $10.3k | $39.9k | $9.8k | -$149.2k | $67.8k | -$62.7k | 4 | FAIL |
| bracket 90/90 | 42 | -$39.8k | $46.7k | $3.8k | -$79.2k | $96.3k | $7.7k | 3 | FAIL |
| bracket 150/150 | 42 | $13.5k | $106.5k | -$22.9k | -$159.4k | -$93.0k | -$306.9k | 2 | FAIL |
| ratchet arm 0.3->0.2 | 42 | $25.1k | $70.9k | $58.1k | -$83.3k | $46.9k | $24.9k | 4 | FAIL |
| ratchet arm 0.3->0.5 | 42 | $8.0k | $40.2k | -$44.5k | -$224.5k | $78.8k | -$211.9k | 3 | FAIL |
| ratchet keep 0.75->0.67 | 42 | $73.1k | $111.3k | -$28.0k | -$178.9k | -$1.3k | -$18.0k | 2 | FAIL |
| ratchet keep 0.75->0.80 | 42 | -$7.7k | $38.8k | -$48.9k | -$203.6k | $55.7k | -$237.7k | 2 | FAIL |
| **count** | | | | | | | | | **0 of 11 pass (base + 10 perturbations)** |

#### AM live NY-FIB (control), as built
| perturbation | months | P0 | P1 | P2 | P3 | P4 | ALL | periods > 0 | pass |
|---|---|---|---|---|---|---|---|---|---|
| BASE | 42 | $282.9k | $211.3k | $137.7k | $305.6k | $118.8k | $1,112.8k | 5 | PASS |
| pnf box x0.97 | 42 | $239.2k | $123.1k | $113.5k | $231.7k | $236.9k | $1,005.6k | 5 | PASS |
| pnf box x1.03 | 42 | $172.8k | $168.2k | $26.4k | $312.1k | $79.7k | $748.4k | 5 | PASS |
| trigger M 3->2 | 42 | $308.7k | $231.1k | $149.8k | $333.8k | $81.9k | $1,163.5k | 5 | PASS |
| trigger k 0.5->0.0 | 42 | $276.5k | $229.7k | $132.7k | $270.6k | $70.4k | $1,053.6k | 5 | PASS |
| bracket 90/90 | 42 | -$41.4k | $44.3k | $122.9k | $108.0k | $23.6k | $293.2k | 4 | FAIL |
| bracket 150/150 | 42 | $340.8k | $129.0k | $83.8k | $240.9k | $144.6k | $943.6k | 5 | PASS |
| ratchet arm 0.3->0.2 | 42 | $314.5k | $178.7k | $135.9k | $127.3k | -$19.1k | $834.9k | 4 | PASS |
| ratchet arm 0.3->0.5 | 42 | $355.7k | $309.8k | $180.5k | $156.1k | $278.6k | $1,177.7k | 5 | PASS |
| ratchet keep 0.75->0.67 | 42 | $319.4k | $179.8k | $89.9k | $195.6k | $32.2k | $906.9k | 5 | PASS |
| ratchet keep 0.75->0.80 | 42 | $269.8k | $182.0k | $141.7k | $358.2k | $130.2k | $1,161.8k | 5 | PASS |
| **count** | | | | | | | | | **10 of 11 pass (base + 10 perturbations)** |


## 4. CAVEATS (read with the tables)
* IN-SAMPLE everywhere. Nothing was fitted and no parameter was chosen on these periods; the only choices are the two line sets (overnight, morning range) and the AM+PM definition, all asked for by the order.
* PM bars = the stored NY PM session pnf_14 bars (point-and-figure state resets at 12:00 ET, as in the store, same box from the day scale). A single point-and-figure column running across noon (one chart 09:30-16:00) was NOT built; (b) is "AM events with the noon flatten removed + PM events", which is what one chart with an extended window would trade only if its bars reset at noon. Live NT8 charts for NY AM and NY PM are separate session charts, so the reset is the natural reading.
* FIB-alone sets drop the other three NY AM books (VALUE / NODE / OFI) and set the stack-cap and c_gov tags to FIB only; the NY lin book lock (bl 2.0 / 0.67 / -12) stays. In the NP in-stack sets FIB sits in the NP stack with the NP lin, NP caps and day rules (stack cap tags and dl_hooks tags include MF1, c_gov for MF1 added; the NP sizer thr 0.4 applies to all tags), and the NP-DOW (MF3) / NP-BOND (MF2) keys are untouched. The additive joint rows ignore stack interaction; the in-stack rows include it. Both are shown.
* BARE rows = FIB alone with the manager removed (no ratchet, no TSP), no c_gov, no stack cap, no sizer (always 6 lots), bracket 120 / 120 only; the NY lin book lock stays (it cannot be switched off from the set). A BARE live joint (NY AM / Asia / NP / London bare) does not exist as an exact row set, so the joint table has the AS BUILT live rows and the bare FIB rows beside them, not a bare joint. BARE FIB earns more than FIB as built in the AM (ALL +$1,614.8k vs +$1,112.8k) at a deeper drawdown (-$158.1k vs -$109.4k): the ratchet and sizer trade income for drawdown, as in the earlier NY-FIB pages; in the PM the bare book is also not a book (form 1 ALL -$261.9k, DD -$646.0k; form 2 ALL +$95.3k, DD -$352.6k, 3 of 5 periods positive).
* Target distance for the give-back shares = the event's stop = target (120 pt in the live period, 60-120 in 2023); trades "closing at a loss" = gross P&L < 0. Ratchet distance = arm 0.3 x 120 = 36 pt.
* Trades per session = trades / business days 2023-04-03..2026-10-30 (Nov 2025 excluded), whole 42 months.
* The v47 joint uses TL3_DX_NY_SBK4_K1T30, TL3_DX_AS_LATE_off (from 2023-04, joint cut at 2023-09), TL3_DX_NP_SBK2_F2, TL3_DX_LO_EXJ_V47 (NFT as live) and the v47 IR sleeve (day cap -$3,000 per book per day, post hoc) per EX_JOINT.md ROW IDS.
* The order text says "no target"; the live v47 row keeps the 120-pt target (KT=1). A no-target (KT=0) variant was not run because the ratchet-less and ratchet rows both fail in the PM.
* No data after 2026-10-31 used; no spend; nothing on the execution servers; host addresses not recorded.

## 5. Files
code/ex_fibpm/ (build_events.py, build_sets*.py, gate_events.py, gate_sets.py, pnfbuild.py, score.py, analyze.py, joint.py, anat.py, gate_score.py); event files and tables under /mnt/l2/l2vast/_fibpm/ (events PM_ON / PM_MR / AMPM / AM, gate/ev, tables1/3/4/gate .md); sets TL3_DX_FPM_{AM,PM,PMMR,AMPM}, TL3_DX_FPM_B_*, TL3_DX_FPM_{NPADD,NPRDOW,NPRBOND}[MR], TL3_DX_FPG_*; rows queued through queue_rows_safe + class -5 (rows_c0000_top: 168 + 111 + 111 rows) and class -4 (rows_c000_top: 168 bare + 840 gate rows), reorder.py dry then real, sorted-equal ok.
