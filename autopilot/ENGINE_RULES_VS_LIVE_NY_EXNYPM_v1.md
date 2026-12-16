# ENGINE_RULES_VS_LIVE_NY_EXNYPM_v1: every layer and key of the NY AM / NY PM exact-engine sets (TL3_V157K_{NY,NP}_K15_N) and whether live has it (EX-NYPM, 16 Dec 2026; research only)

Read from /mnt/l2/l2vast/_th_sz/ijk/exact/sets/TL3_V157K_NY_K15_N.json and TL3_V157K_NP_K15_N.json (the cells that match 47 of 68 NY AM live entries). 'Live counterpart' = from the relay's 0630Z answers C1 (max-open and limits), B1 (lots chain), C6 (entry time) and H1 (what the trade list shows); 'yes' only where those answers say so, 'no' where C1 says the rule does not exist, 'unknown' otherwise. The relay confirms line by line.

## A. Per-book manager keys (value per book)
| key | NY AM values | NY PM values | meaning in the engine | live counterpart |
|---|---|---|---|---|
| one position per book / slot busy (try_entry) | all books | all books | a new signal of a book is dropped while the book has a position | YES (C1: one position per book; signals dropped, not queued) |
| ir.dcap = 1 | NY-FIB, NY-NODE, NY-OFI, NY-BOLL, NY-EMA | NP-BOND, NP-DELTA | 'REENTRY blocked: daily cap of # full stops' (blocked 189 FIB, 72 NODE, 37 NP-DELTA in Nov-Dec) | NO (C1 lists no such cap; removing it matches 3 more NY AM and 2 more NP-DELTA live entries) |
| mxre one_new_extreme (start 18:00, sesskey) | konmc01, konma04 | none | one re-entry per session after a ratchet exit, only at a new session extreme | NO (C1: no re-entry restriction); no effect in NY |
| gb [arm x target, keep x peak] | FIB 0.30 / 0.75; konmc01 0.80 / 0.30; konma04 0.70 / 0.85; NODE 0.70 / 0.67; OFI 0.70 / 0.75 | NP-BOND 0.67 / 0.75; NP-DOW 0.70 / 0.67 | give-back exit: leave when the open result falls below keep x peak after the peak passed arm x target | unknown (relay exit answers H4 LATER); the walked bases reproduce the engine R (corr 0.90) with it |
| tr [arm, p] | KO-NK2 0.5 / 0.5 | none | trailing exit | unknown |
| tstop (minutes) | NY-FIB 120, NY-NODE 90 | none | time stop | unknown |
| ptake [0.5, 0.5, null] | all books | all books | half the lots sold at half the target | YES (H1: partial sales at the half target are in the live trades) |
| lockbe | all: stop to -0.5 R at 1/3 of target, to entry at 2/3; NODE, OFI add stop to +0.5 T at 1.0; konma04 etc. as listed in the set | BOND: -0.5 R, then +1/6 T at 1/2, +0.5 T at 1.0; DOW and DELTA: -0.5 R, 0 at 2/3, +0.5 T at 1.0 (DOW); KO-NPA04 0 R at 1/3 | stop locks | unknown |
| uwclock / rcut / noprog | konmc01 32 / (0.5, 1/6, 16) / (48, 1/6); konma04 10 / (.., 5) / (15, ..); KO-NK2 22 / 11 / 33; OFI, BOLL, EMA 40 / 20 / 60; none for FIB, NODE | BOND 82 / 41 / 123; DOW 37 / 18.5 / 55.5; KO-NPA04 14.8 / 7.4 / 22.2; DELTA 40 / 20 / 60 | time-based range cuts (unfinished-progress cuts) | unknown |
| stall [0.95, 0.95, 30] | NY-BOLL, NY-EMA | none | stall exit | unknown |
| maxchg_per_min 6 | all | all | order-change limit | unknown |
| rr (target in R) | FIB 1.0, konmc01 0.5, konma04 0.667, KO-NK2 0.333, NODE 0.333, OFI 1.0, BOLL / EMA 0.5 | BOND 1.0, DOW 0.5, KO-NPA04 1.0, DELTA 1.0 | target distance | unknown (NODE, OFI have no target in the event stream) |
| stream fill: 'through', hair 0.5, wait 10, cap [366,545 / 109,964] (NY), [336,000 / 100,800] (NP) | all | all | fill model and per-stream dollar caps | fill: yes in spirit (C6: market order, fill 110-230 ms after the signal print; engine fills signal + 1 s); caps unknown |

## B. Cross-book, session and account layers (set-level)
| layer | NY AM | NY PM | meaning | live counterpart |
|---|---|---|---|---|
| lay_hooks stack_caps | tags MF1, MF6, MF7, MF8, MF11, MF40, MF14, MF60; profit 0, loss 162,329 | tags MF2, MF3, MF30, MF31, MF33; profit 80,640, loss 0 | account stack cap across books | NO as a cross-book block (C1: no position blocks another book); a session loss budget exists (C1, trigger LATER). Not tested in NY; in Asia EX-LON found no effect |
| BookLock (lin.bl [2.0, 0.67, -12.0] NY, [3.0, 0.33, -12.0] NP) | on | on | book lock after losses | unknown (C1 lists no book lock) |
| StackCut (lin.stackcut_share None) | off | off | cut on stack stop | no (off) |
| ntz (lin.ntz) | off, share 1.0 | share 1.0 | no-trade zone | no (off) |
| lay_hooks zone | none | MF2 dist 10 'Half', MF3 dist 30 'Half' | action near a level | unknown |
| dl_hooks dl_joint | none | book X = 3 close (pause 0); stack Y = 6000 new | daily loss rules (book / stack) | related to the live session loss budget (C1, trigger LATER): unknown values |
| sess_stop (ex_fit) | lots tags MF1, MF6, MF7, MF8, MF11, mode opp, n 1, lo 0.5, max halved 3 | none | halve lots after stops | unknown (the live cluster rule is Asia only) |
| c_gov | gov_book MF1, MF6, MF7, MF8, MF11, MF14: skip when loss_same >= 2 (no evidence) | none | skip a signal after 2 same-side losses in the session | unknown ('NY AM guard' in C1, trigger LATER) |
| sizer_hooks (ER sizer) | thr 0.30, lo 0.5, all tags | thr 0.40, lo 0.5 | efficiency ratio below thr halves the lots | YES in kind (B1: choppy-market sizer, ER below 0.40 cuts size); NY AM threshold differs (0.30 vs 0.40); lots only: ignored for R work |
| sizer {thr 0, lo 1, hi 1} | neutral | neutral | no size change | n/a |
| cde (same_side_lots_cap, cap6_trunc) | P 24 lots | P 6 lots | same-side lots cap | unknown (B1 per-entry risk cap in dollars is a different rule) |
| jnrule | _fwd1207/work/jnr_cfg_ev5.json | same | JN join rule file | unknown |
| works | _th_works/j/cfg/JN05W2J.json | same | works config | unknown |
| mtab | tab_JREG.parquet | same | regime table | unknown |
| ec_hooks | rules empty | MF2 flat d 96, MF3 flat d 80 | exit-code rules | unknown |
| wnt_hooks shave | none | MF2: 4 | lots shave | unknown (B1 chain has no shave) |
| swb_inject2 (A7, H7, K7, M7, O7, P7, U7 with empty events) | no events | no events | swing-book injection (disabled) | n/a |
| ev_panel, ev_profit, dx_sizeneutral | empty / neutral | same | engine plumbing | n/a |
| SKIP signal 'disabled' / 'timeBlocked' | log lines for X3, X4, X5, P7, M7, K7, A7, U7 (books not in this session) | same | non-NY books and clock blocks of the combined set | n/a |

## C. What this says for the engine copy
- Confirmed against live: one position per book; half sale at half the target; ER sizer in kind (lots only); fill at signal + 1 s.
- Not in live (relay C1): the daily cap of full stops (dcap) and the mxre re-entry rule. Removing dcap closes part of the gap (NY_ENGINE_REENTRY v2); mxre has no effect in NY.
- Unknown and worth a line-by-line answer from the relay, because each can drop or add entries: stack_caps / BookLock (cross-book), c_gov (skip after 2 same-side losses), sess_stop, dl_joint (NY PM), cde, the exit keys gb / tr / tstop / lockbe / uwclock / rcut / noprog (they change exits, hence the slot).
