# Engine rules vs live: every layer in the Asia and London K15 sets and the manager (EX-LON v1; research only)

Read from sets/TL3_V157K_{AS,LO}_K15_N.json (the cell copies in /mnt/l2/l2vast/_work_exlon/engrun/sets/ are identical), the hook code (th_layers, th_sunday, th_ls, th_dynexit), the engine log of the cells, and the relay answers C1 / B1 / C6 (0630Z). "Live counterpart" says what the relay answers settle: YES, NO or UNKNOWN (not covered by C1 / B1 / C6; the relay confirms line by line).

| layer / key | Asia (K15) | London (K15) | live counterpart? | note |
|---|---|---|---|---|
| One position per book (a signal is dropped while the book has a position or working order) | on (engine rule) | on | YES (relay C1) |  |
| Entry fill second | signal second + 1 s; stream keys fill "through", hair 0.5, wait 10 | same | YES (C6: fill second, 110 to 230 ms after the signal print) | engine entry = live fill second + 0 to 1 s |
| ER (choppy-market) sizer: sizer_hooks thr 0.4, lo 0.5, tags all books | active: lots x 0.5 when ER < 0.4 (log: "ER SIZER (new book): ER 0.252 < 0.40 lots 16 -> 8") | active | YES, partly (B1: ER < 0.40 cuts size, seen 18 to 6 and 16 to 8; the engine only halves, so 18 to 6 is not reproduced) |  |
| State sizer (set key sizer thr 0 lo 1 hi 1) | inert | inert | n/a |  |
| Same-side lots cap (cde code 8: cap 6 lots, truncate; smask 2 = London session only) | P = 6, not applied to Asia | P = 24 applies to London | NO in C1 (no cross-book rule); UNKNOWN for same-book same-side lots | XB0 (cross-book layers off) did not change the London trades |
| Per-book day cap pair (mf_multi stream cap) | [1.2e13, 1.2e13] on every stream = off | off | NO (C1 lists none) |  |
| BookLock (per-book give-back lock: day P&L peaked >= 2 R and fell to <= 0.5 of the peak; weekly floor -12 R; engine core, lin bl = [null, 0.5, null]) | on in the engine | on | UNKNOWN | switching it off (XB0) changed no entry |
| StackCut (when a book is stopped, other same-side open books are cut by half or closed; lin stackcut_share null = engine default) | on (Asia entries) | on | UNKNOWN for the new books (the old A7 stack cut is live: W-PM) | XB0 changed no entry |
| Account stack caps (lay_hooks stack_caps: sum of day P&L of the listed books, loss 112,000 USD) | tags MF1, MF2, MF3, MF4, MF10, MF11, MF12; loss 112000; profit off | tags MF5, MF7, MF9, MF11, MF13, MF14, MF30; loss 98,742.857 | NO (C1: session loss budget exists but its trigger is LATER) | removed in XB0: no entry changed |
| Consecutive-stop halt (dl_hooks consec N 3, pause 0: per book, halt for the rest of the session after 3 consecutive full-stop losses of that book) | tags MF1, MF2, MF3, MF4, MF10, MF11, MF12 (KO-FIB, KO-FADE, KO-V3B16 in the Asia streams; not B1 to B4) | tags MF5, MF7 (kolnb09), MF9 ... | NOT THE SAME as the live Asia cluster rule (C1: three full stops in the Asia session, any book: size halved with a 60-minute pause); in the engine the halt is per book and rest of session; log line "DAILY LOSS HALT (consecutive full stops): 3" at 01:11 on 11-25 for KO-FIB | live cluster rule: LATER (trigger) |
| Asia cluster rule (3 full stops in the session: half size, 60-min pause) | absent | absent | YES live (C1) | engine has no counterpart |
| Session loss budget | absent | absent | YES live (C1; trigger LATER) |  |
| Trend switch (no long while the 3-min trail is down, no short while it is up; exempt and slow-trail lists) | absent | absent | YES live from v171 (23:00Z 15 Dec; level-type books from v169) | all engine cells are older than v169; the matched window (11-23 to 12-09) predates it |
| Re-entry rule mxre one_new_extreme (after a ratchet exit one re-entry per session, only at a new session extreme; start 18:00, sesskey) | on in all 7 Asia streams (MF2, MF3, MF11, B1, B2, B3, B4) | on in all 3 London streams (MF7, B1, B2) | NO (the five live AS-PNF re-entries of 11-25 contradict it; relay C2 / H4 LATER) | removing it: AS-PNF 19 of 19, Asia 45 of 159 |
| Per-book daily full-stop cap dcap (ir.dcap) | NOT SET in any Asia stream | dcap = 1 on B1 (LO-CRUDE) and B2 (LO-BOND) | UNKNOWN | London with dcap removed: 28 trades, 23 of 73 matched, identical (no day with two full stops in the window) |
| Manager ir_mgr_live157_m parameters per book (rr, tr, cutat, gb, ir) | see the table below | see the table below | UNKNOWN per book (relay H4 AS-PNF exit LATER) | live labels: Take, Stop, Target, Cut, GiveBack |
| Old D7 books swapped off (swb_inject2 A7, H7, K7, M7, O7, P7, U7 on listed sessions, empty event file) | off for the session indices listed in the set (A7 [0], H7 [0, 3], K7 [0, 1, 3, 4], M7 [1, 3], O7 [3], P7 [0, 1, 3], U7 [0, 1]) | same | n/a (research set) |  |
| jn joint-rule file (jnr_cfg_ev5.json: day lot multipliers, 0.5 per day up to 2026-11-05, monthly thresholds, ATR file) | on (works JN05W2J: lot, sigq, reg true; igate rule P7 only) | on | UNKNOWN; the live trend switch is a different rule | day multipliers end 11-05; the window 11-23 to 12-09 uses the default |
| ec_hooks rules, ev_profit takes / locks / tgt | [] / {} / {} (empty) | ec rules on MF1 and MF3 (not London streams), ev_profit MF1 | n/a | inert for the London streams MF7, B1, B2 |
| Lay zone (lay_hooks zone: MF2 dist 50 Half) | absent | MF2 only (not a London stream) | n/a | inert |
| Lots chain: engine uses the event lots, then the ER halving; live: base lots from the panel, per-entry dollar risk cap, clip rule on the two-bar range, start-half committee, ER sizer, Asia cluster halving | event lots x ER | same | NO match in lots (live lots are 0.4 of the engine in Asia; B1) | R-based results unaffected; USD / drawdown in lots not comparable |

## Manager parameters per book (algo[tag].manager.params; mxre on all)

| session | tag | book | rr | tr | cutat | gb | ir: uwclock / rcut / noprog / ptake / lockbe / stall | dcap |
|---|---|---|---|---|---|---|---|---|
| Asia | MF2 | KO-FIB | 4.0 | - | [15, 0.5] | [0.5, 0.85] | 59.2 / [0.5, 1/6, 29.6] / [88.8, 1/6] / [0.5, 0.5] / [1/3 at -0 R, 0.5 at +T/6] | - |
| Asia | MF3 | KO-FADE | 2.0 | [0.5, 1.0] | [15, 0.5] | - | 119.6 / [0.5, 1/6, 59.8] / [179.4, 1/6] / [0.5, 0.5] / [1/3 at -0.5 R, 2/3 at T 0] | - |
| Asia | MF11 | KO-V3B16 | 1.0 | - | [15, 0.5] | [0.5, 0.75] | 88.6 / [0.5, 1/6, 44.3] / [132.9, 1/6] / [0.5, 0.5] / [1/3 at -0.5 R, 2/3 at T 0] | - |
| Asia | B1 | AS-RSI | 1.0 | - | none | [0.5, 0.67] | 40 / [0.5, 1/6, 20] / [60, 1/6] / [0.5, 0.5] / [1/3 at -0.5 R, 2/3 at T 0]; stall [0.95, 0.95, 30] | - |
| Asia | B2 | AS-FADE | 1.0 | - | none | - | 40 / [0.5, 1/6, 20] / [60, 1/6] / [0.5, 0.5] / [1/3 at -0.5 R, 2/3 at T 0]; stall [0.95, 0.95, 30] | - |
| Asia | B3 | KO-RVWB | 1.0 | [0.5, 1.0] | [30, 0.5] | - | 40 / [0.5, 1/6, 20] / [60, 1/6] / [0.5, 0.5] / [2/3 at T 0] | - |
| Asia | B4 | AS-PNF | 1.0 | [0.5, 1.0] | [15, 0.75] | - | 40 / [0.5, 1/6, 20] / [60, 1/6] / [0.5, 0.5] / [1/3 at -0.5 R, 2/3 at T 0, 1.0 at T 0.5] | - |
| London | MF7 | kolnb09 | 0.667 | - | none | [0.9, 0.85] | 65.4 / [0.5, 1/6, 32.7] / [98.1, 1/6] / [0.5, 0.5] / [1/3 at -0.5 R, 2/3 at T 0] | - |
| London | B1 | LO-CRUDE | 0.333 | - | none | - | 40 / [0.5, 1/6, 20] / [60, 1/6] / [0.5, 0.5] / [0.5 at 20 pts, 1/3 at -0.5 R, 2/3 at T 0]; stall | 1 |
| London | B2 | LO-BOND | 0.5 | [0.5, 0.5] | none | - | 40 / [0.5, 1/6, 20] / [60, 1/6] / [0.5, 0.5] / [1/3 at -0.5 R, 2/3 at T 0, 1.0 at T 0.5] | 1 |

## What follows

- Layers with no live counterpart and an effect in the Asia cells: the re-entry rule mxre (removing it moves AS-PNF from 12 to 19 of 19), the consecutive-stop halt dl_hooks (per book, rest of session, not the live cluster rule), the lots chain.
- Layers that did nothing to the Asia or London entries when switched off: BookLock, StackCut, the stack caps, and the London dcap.
- Live rules with no engine counterpart: the Asia cluster rule, the session loss budget, the trend switch from v171, the per-entry risk cap, the two-bar range clip, the start-half committee, the 18-to-6 ER factor.
- Asia give-back decision for the relay: keep the published pack.
