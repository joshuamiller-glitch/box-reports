# EX_V103_MANIFEST (EX-FIT, 4 Dec 2026): exactly what the tested v102 row contains, layer by layer, and how to check a live build against it

Source: the four exact set JSONs of v102 in /mnt/l2/l2vast/_th_sz/ijk/exact/sets/ (read programmatically, not retyped), the event files they point to, the research hook code/ex_fit/sess_stop.py, and the relay orders in autopilot/DIRECTIVE_20261203_* / DIRECTIVE_20261204_*. v102 = Asia R182 + London SN1_LO + NY AM R300 (chop (a) cap 3) + NY PM R263 (NP97F + NPA10), exact, TG (size-neutral fills + size-neutral targets), whole book = the SUM of four independent session runs (no state is shared between sessions; sessions never overlap in time). Whole-book row: +4,357k / DD 24.4k / ww -15.9k / wd -23.6k (2023-09-01..2026-10-31, Nov 2025 absent). Every cap below is lots-scaled (value = per-lot constant x lots in force).

## ASIA: set TL3_EXF_R182_AS_B16_EXG_TG

| tag | book | lots (event file) | events | manager (rr = target / stop) | profit / loss keys | event file | source pack |
|---|---|---|---|---|---|---|---|
| MF1 | MX02 | 2 | 1256 | ls_mgr rr 0.6667 | cut at 30 min if open R <= -0.50 | _major_f/ev/ASL_F2_MF1.parquet | KO_PACK_24.md |
| MF2 | MX16 | 6 | 1537 | ls_mgr rr 4 | give-back [arm 50% of target, keep 85%]; cut at 15 min if open R <= -0.50 | _major_f/ev/ASL_F2_MF2.parquet | KO_PACK_25.md |
| MF3 | N0122 | 2 | 503 | ls_mgr rr 2 | trail [arm 50% of target, 1.0 x stop]; cut at 15 min if open R <= -0.50 | _major_f/ev/ASL_F2_MF3.parquet | see KO / BOOK_SPECS pages (no pack found by name) |
| MF4 | N0083 | 8 | 824 | ls_mgr rr 0.6667 | none (plain bracket) | _layers/ev_lots/HF_V3A21_x8.parquet | see KO / BOOK_SPECS pages (no pack found by name) |
| MF10 | V2_pnf_7_1 | 3 | 234 | ls_mgr rr 1 | give-back [arm 50% of target, keep 75%]; cut at 15 min if open R <= -0.50 | _major_f/ev/ASA_R116_116_AS_A4_TG_V2_pnf_7_1_x3_G50_75C15_50.parquet | KO_PACK_V2_pnf_7_1.md |
| MF11 | V3B16 | 3 | 600 | ls_mgr rr 1 | give-back [arm 90% of target, keep 70%]; cut at 15 min if open R <= -0.50 | _major_f/ev/ASA_R116_116_AS_A4_TG_V3B16_x3_plain.parquet | KO_PACK_V3B16x3.md |
| MF12 | V3C18d15 | 4 | 956 | ls_mgr rr 8 | give-back [arm 50% of target, keep 67%] | _major_f/ev/ASA_R116_116_AS_A4_TG_V3C18d15_x4_G50_67.parquet | KO_PACK_V3C18d15x4.md |

- Total lots in force: 28. Stream day caps (loss / profit, dollars): none (3e12 = off). Order of per-entry checks in the engine hooks: ntz_check -> (chop hook, NY AM only) -> ER sizer; fills / targets size-neutral (hooks dx_sizeneutral, dx_sizeneutral_tgt, no parameters).
- Stack caps on tags MF1,MF2,MF3,MF4,MF10,MF11,MF12: loss 28000, profit 0 (formula: 1,000 x total lots (28 lots = 28,000), on the booked day P&L of the seven books).
- ER sizer (sizer_hooks): thr 0.4, lo 0.5, tags *: an entry is sized max(1, floor(lots x lo + 0.5)) when the efficiency-ratio state is below thr (half-up, min 1 lot).
- dl_hooks: {"consec": {"N": 3, "pause": 0}} on tags MF1,MF2,MF3,MF4,MF10,MF11,MF12.
- Engine settings of the algo block: lin {"stackcut_share": null, "bl": [null, 0.5, null], "ntz_share": 1.0}; manager throttle maxchg_per_min 6; re-entry rule (mxre) {"mode": "one_new_extreme", "start": "18:00", "sesskey": true}.
- Inherited engine config (all four sets identical): base S1B-COMB with its 7 built-in D7 books swapped for EMPTY event files (swb_inject2 mode swap: only the streams above trade), top-level sizer thr 0 (off; the sizer_hooks hook is the live sizer), jnrule / works / mtab config files of the JN05 machinery, and cde code 8 "same_side_lots_cap cap6_trunc sess_london" (session mask 2 = London only; P0 = 6 lots; never binds on the London set, 14 lots total).

## LONDON: set TL3_EXS_SN1_LO_TG

| tag | book | lots (event file) | events | manager (rr = target / stop) | profit / loss keys | event file | source pack |
|---|---|---|---|---|---|---|---|
| MF5 | LNC08 | 2 | 562 | ls_mgr rr 1 | give-back [arm 60% of target, keep 67%] | _layers/ev_lots/HF_LNC08_x2.parquet | KO_PACK_62.md |
| MF7 | LNB09 | 2 | 1018 | ls_mgr rr 0.6667 | give-back [arm 90% of target, keep 85%] | _layers/ev_lots/HF_LNB09_x2.parquet | KO_PACK_67.md |
| MF9 | LNB07 | 3 | 1317 | ls_mgr rr 2 | none (plain bracket) | _layers/ev_lots/HF_LNB07_x3.parquet | KO_PACK_66.md |
| MF11 | LNA03 | 4 | 893 | ls_mgr rr 1 | none (plain bracket) | _layers/ev_lots/HF_LNA03_x4.parquet | KO_PACK_51.md |
| MF13 | LNB04 | 2 | 696 | ls_mgr rr 0.5 | none (plain bracket) | _layers/ev_lots/HF_LNB04_x2.parquet | KO_PACK_60.md |
| MF14 | LNH07 | 1 | 1155 | ls_mgr rr 1 | none (plain bracket) | _major_f/ev/HF_LNH07.parquet | KO_PACK_71.md |

- Total lots in force: 14. Stream day caps (loss / profit, dollars): none (3e12 = off). Order of per-entry checks in the engine hooks: ntz_check -> (chop hook, NY AM only) -> ER sizer; fills / targets size-neutral (hooks dx_sizeneutral, dx_sizeneutral_tgt, no parameters).
- Stack caps on tags MF5,MF7,MF9,MF11,MF13,MF14: loss 21600, profit 0 (formula: 21,600 x lots / 14 (14 lots)).
- ER sizer (sizer_hooks): thr 0.4, lo 0.5, tags *: an entry is sized max(1, floor(lots x lo + 0.5)) when the efficiency-ratio state is below thr (half-up, min 1 lot).
- dl_hooks: {"consec": {"N": 3, "pause": 0}} on tags MF5,MF7,MF9,MF11,MF13,MF14.
- Zone rule (lay_hooks): {"MF2": {"dist": 50.0, "act": "Half"}} (tag MF2 is not a stream of the London set: inert).
- ec_hooks EarlyCut rules: [{"book": "MF1", "kind": "flat", "p": {"d": 90.0}}, {"book": "MF3", "kind": "nft", "p": {"X": 10.0, "N": 20}}] (rules on tags absent from this set are inert).
- ev_profit: {"takes": {"MF1": [0.95, 30]}, "locks": {"MF1": [[0.5, 20.0]]}, "tgt": {}} (tag MF1 is not a stream of this set: inert).
- Engine settings of the algo block: lin {"stackcut_share": null, "bl": [null, 0.5, null], "ntz_share": 1.0}; manager throttle maxchg_per_min 6; re-entry rule (mxre) {"mode": "one_new_extreme", "start": "18:00", "sesskey": true}.
- Inherited engine config (all four sets identical): base S1B-COMB with its 7 built-in D7 books swapped for EMPTY event files (swb_inject2 mode swap: only the streams above trade), top-level sizer thr 0 (off; the sizer_hooks hook is the live sizer), jnrule / works / mtab config files of the JN05 machinery, and cde code 8 "same_side_lots_cap cap6_trunc sess_london" (session mask 2 = London only; P0 = 24 lots; never binds on the London set, 14 lots total).

## NY AM: set TL3_EXF_R300_NY_chop_max3_TG

| tag | book | lots (event file) | events | manager (rr = target / stop) | profit / loss keys | event file | source pack |
|---|---|---|---|---|---|---|---|
| MF1 | NY-FIB | 2 | 25009 | ir_mgr rr 1 | give-back [arm 30% of target, keep 75%]; IR key {"tstop": [120]} | _layers/ev_r2/FIB_lots2.parquet | BOOK_SPECS_REPLACEMENT.md (NY-FIB section) |
| MF6 | NMC01 | 4 | 676 | ls_mgr rr 0.5 | give-back [arm 80% of target, keep 30%] | _layers/ev_lots/HF_NMC01_x4.parquet | KO_PACK_76.md |
| MF7 | NMA04 | 1 | 1540 | ls_mgr rr 0.6667 | give-back [arm 70% of target, keep 85%] | _major_f/ev/HF_NMA04.parquet | KO_PACK_72.md |
| MF8 | NMA06 | 5 | 649 | ls_mgr rr 0.6667 | none (plain bracket) | _layers/ev_lots/HF_NMA06_x5.parquet | KO_PACK_73.md |
| MF11 | NMD03 | 16 | 524 | ls_mgr rr 2.667 | none (plain bracket) | _layers/ev_lots/HF_NMD03_x16.parquet | KO_PACK_79.md |

- Total lots in force: 28. Stream day caps (loss / profit, dollars): MF1 [91636, 27491]; MF6 [91636, 27491]; MF7 [91636, 27491]; MF8 [91636, 27491]; MF11 [91636, 27491]. Order of per-entry checks in the engine hooks: ntz_check -> (chop hook, NY AM only) -> ER sizer; fills / targets size-neutral (hooks dx_sizeneutral, dx_sizeneutral_tgt, no parameters).
- Stack caps on tags MF1,MF6,MF7,MF8,MF11: loss 36655, profit 0 (formula: 36,655 for 28 lots = 1,309.1 x lots).
- ER sizer (sizer_hooks): thr 0.3, lo 0.5, tags *: an entry is sized max(1, floor(lots x lo + 0.5)) when the efficiency-ratio state is below thr (half-up, min 1 lot).
- sess_stop (chop (a)): {"lots_tags": ["MF1", "MF6", "MF7", "MF8", "MF11"], "count_tags": ["MF1", "MF6", "MF7", "MF8", "MF11"], "mode": "opp", "n": 1, "lo": 0.5, "max_halved": 3}: halve every NY AM entry whose side is opposite to >= 1 counted full stop(s) of this trading day, size max(1, floor(lots x 0.5 + 0.5)), at most 3 halved entries per session (4th and later entries full size; a 1-lot entry is never counted as halved).
- c_gov (governor): {"gov_book": ["MF1", "MF6", "MF7", "MF8", "MF11"], "gov": [{"when": {"sess": [0, 1, 3, 4], "loss_same_ge": 2, "noevid": 1}, "act": "skip"}]}.
- Engine settings of the algo block: lin {"stackcut_share": null, "bl": [2.0, 0.67, -12.0], "ntz_share": 1.0, "ntz": "off"}; manager throttle maxchg_per_min 6; re-entry rule (mxre) null.
- Inherited engine config (all four sets identical): base S1B-COMB with its 7 built-in D7 books swapped for EMPTY event files (swb_inject2 mode swap: only the streams above trade), top-level sizer thr 0 (off; the sizer_hooks hook is the live sizer), jnrule / works / mtab config files of the JN05 machinery, and cde code 8 "same_side_lots_cap cap6_trunc sess_london" (session mask 2 = London only; P0 = 24 lots; never binds on the London set, 14 lots total).

## NY PM: set TL3_EXF_R263_NP97F_NPA10_TG

| tag | book | lots (event file) | events | manager (rr = target / stop) | profit / loss keys | event file | source pack |
|---|---|---|---|---|---|---|---|
| MF2 | NP-BOND | 2/4 | 1263 | ir_mgr rr 1 | give-back [arm 50% of target, keep 75%]; IR key {"cutat": [15, 0.75]} | _major_f/ev/R220_TL3_EXF_R220_NP_DOW75_BONDskip_TG_MF2.parquet | see KO / BOOK_SPECS pages (no pack found by name) |
| MF3 | NP-DOW | 3/6 | 1554 | ir_mgr rr 0.5 | give-back [arm 70% of target, keep 67%]; IR key {"xs": {"k": 2.0}} | _major_f/ev/R220_TL3_EXF_R220_NP_DOW75_BONDskip_TG_MF3.parquet | see KO / BOOK_SPECS pages (no pack found by name) |
| MF30 | NPA02 | 4 | 1322 | ls_mgr rr 1.5 | trail [arm 50% of target, 1.0 x stop]; cut at 15 min if open R <= -0.75 | _major_f/ev/R182_NPA02_t15.parquet | KO_PACK_NPA02x4.md |
| MF31 | NPA10 | 2 | 614 | ls_mgr rr 0.5 | none (plain bracket) | _major_f/ev/ADD_R170_NPA10_x2.parquet | KO_PACK_NPA10x2.md |

- Total lots in force: 16. Stream day caps (loss / profit, dollars): MF2 [84000, 25200]; MF3 [84000, 25200]; MF30 [56000, 16800]; MF31 [28000, 8400]. Order of per-entry checks in the engine hooks: ntz_check -> (chop hook, NY AM only) -> ER sizer; fills / targets size-neutral (hooks dx_sizeneutral, dx_sizeneutral_tgt, no parameters).
- Stack caps on tags MF2,MF3,MF30,MF31: loss 0, profit 17920 (formula: profit stop 17,920 = 11,200 x 16 / 10 = 1,120 x lots (16 lots: BOND 4, DOW 6, NPA02 4, NPA10 2)).
- ER sizer (sizer_hooks): thr 0.4, lo 0.5, tags *: an entry is sized max(1, floor(lots x lo + 0.5)) when the efficiency-ratio state is below thr (half-up, min 1 lot).
- dl_hooks: {"book": {"X": 3, "mode": "close", "pause": 0}} on tags MF2,MF3,MF30,MF31.
- dl_hooks: {"stack": {"Y": 6000, "mode": "new", "pause": 0}} on tags MF2,MF3,MF30,MF31.
- Zone rule (lay_hooks): {"MF2": {"dist": 10.0, "act": "Half"}, "MF3": {"dist": 30.0, "act": "Half"}}.
- wnt_hooks: {"shave": {"MF2": 4}}.
- ec_hooks EarlyCut rules: [{"book": "MF2", "kind": "flat", "p": {"d": 96.0}}, {"book": "MF3", "kind": "flat", "p": {"d": 80.0}}]: ACTIVE on NP-BOND (MF2, d 96) and NP-DOW (MF3, d 80); kind / parameters as in the engine (EarlyCut family; the relay's orders do not mention these two rules: check that the live NY PM layer has them).
- Engine settings of the algo block: lin {"stackcut_share": null, "bl": [3.0, 0.33, -12.0], "ntz_share": 1.0}; manager throttle maxchg_per_min 6; re-entry rule (mxre) null.
- Inherited engine config (all four sets identical): base S1B-COMB with its 7 built-in D7 books swapped for EMPTY event files (swb_inject2 mode swap: only the streams above trade), top-level sizer thr 0 (off; the sizer_hooks hook is the live sizer), jnrule / works / mtab config files of the JN05 machinery, and cde code 8 "same_side_lots_cap cap6_trunc sess_london" (session mask 2 = London only; P0 = 6 lots; never binds on the London set, 14 lots total).

## Asia open delay and event-file facts
- The Asia 15-minute open delay (no entry 18:00-18:15 ET) is BAKED INTO the event files (V3C18d15 verified: its event file has 956 events vs 1,012 without the delay; the other Asia books per their packs, not re-verified here), not a runtime rule. The re-entry rule mxre one_new_extreme from 18:00 (sesskey) applies to every Asia / London / NY AM stream except NY-FIB; NY PM streams have none.
- NP-DOW event file R220_..._DOW75_..._MF3 carries the prior-day-range state: lots 3 when the prior-day range ratio <= 0.75 (6 otherwise); NP-BOND file R220_..._BONDskip_..._MF2 carries lots 4 / 2 (the late half-size pattern via wnt_hooks shave MF2 = 4) and NO entries from 15:00 ET (the BOND skip: revert candidate, see below).
- Time exits and target distances are in the event files (stop_pts, tgt_pts, exit_ts); managers use rr = target / stop to set the profit target from the stop.

## What differs if the relay differs: layers already tested off one at a time (exact, whole book)
| layer | result | source |
|---|---|---|
| NP-BOND 15:00 skip OFF | DD 24.4k unchanged, ww -15.5k, wd -24.0k, income +6k, luck 26/30 (held-out 6/10): revert is neutral to slightly better | EX-GATE leave-one-out (EX_V102_BASEDEP.md addendum), EX_V103_DECISION.md row b |
| NP-DOW 0.75 dial OFF | DD 25.5k (+1.1k), luck 30, held-out 9/10: keep | same |
| NPA02 x4 OFF | DD +0.5k, ww -1.3k, income -104k | same |
| NPA10 x2 OFF | DD +0.2k, ww +0.4k, income -54k (exact delta knock-out passes) | same / EX_V103_DECISION.md |
| V3B16 / V2_pnf_7_1 OFF | DD +1.0k each (both off 25.4k), income -132k / -112k; V3C18d15 OFF DD +0.0k, ww -2.6k, income -171k | same |
| chop (a) cap 3 OFF (uncapped chop / no chop) | cap 3 lowers DD on every base by 0.4-1.6k (luck 25-30); no chop: v98 26.0k -> 24.7k with it | EX-GATE EX_V102_BASEDEP.md, EX_V100_CHOP.md |
| sizer 0.4/0.5, halt N = 3, stack caps (the layers) | the layer ablations on the v90 base (stack caps, sizer, halts, zones) are in EX_V90_LAYERS.md and EX_V90_DD.md; they were not re-run one at a time on v102 | EX_V90_LAYERS.md |
| NPA04 pair ON / NPA02 lots 2 | EX_V103_DECISION.md rows c-f | EX-NYPM |

## Differences between the relay's coded facts and the tested row (checked against autopilot/DIRECTIVE_20261203_* and 20261204_*)
| # | relay coded (source) | tested v102 row | difference / action |
|---|---|---|---|
| 1 | NPA10 x2 with keys: give-back keep 70% armed at 70% of target, target kept, cut at 15 min if open R <= -0.38, 60-minute exit (DIRECTIVE_20261204_0205Z) | NPA10 (MF31, ADD_R170_NPA10_x2) in the v102 row is a PLAIN bracket: ls_mgr rr 0.5, no give-back, no cut (stream cap [28,000, 8,400]) | DIFFERENT. The keyed NPA10 is EX-NYPM's K10J row (TL3_EXN_K10J_gA70K70_cut15r38) not in the v102 row; the live build should either run plain NPA10 (as tested) or the K10J row must be verified against the exact series. The plain row is the one in the v102 whole-book numbers |
| 2 | Chop (a): books = every ON NY AM book; full stop = exit named Stop with net < 0; counted per trading day (reset 18:00 ET); a new entry opposite to >= 1 counted full stop sized max(1, floor(lots x 0.5 + 0.5)) before the sizer; no recovery; count rebuilt from the trade log after a restart (0205Z); v102 adds the cap 3 (0320Z) | hook sess_stop opp n 1 lo 0.5 max_halved 3; reset by ET date; counted at exit; NO recovery; the research hook keeps the count in process memory (not rebuilt after a restart) | consistent except: (a) the hook counts the halving of an entry even if a later check (day halt, NTZ skip, stack cap) then blocks it, so a blocked entry still uses one of the 3 halving slots; (b) lots halved before the ER sizer: the sizer's own reduction is not counted; (c) the relay rebuilds the count from the trade log (only halvings of entries that actually filled): a small difference (answered in the 0320Z note) |
| 3 | Sizer: one threshold and one halt N for the Asia and London new-book stacks (DIRECTIVE_20261203_2352Z, v97) | Asia thr 0.4 / lo 0.5 / consec halt N 3; London thr 0.4 / lo 0.5 / consec N 3; NY AM thr 0.3 / lo 0.5 (NOT 0.4); NY PM thr 0.4 / lo 0.5 + book X 3 close + stack Y 6,000 | the NY AM sizer threshold is 0.3 in the tested set: check that the live NY AM layer uses 0.3, not 0.4 |
| 4 | NY AM governor / halt: not described in the orders (the relay's "halt after 3 full stops in a row") | NY AM has NO consec halt; it has c_gov: skip when >= 2 same-side losses in the day (sess codes 0,1,3,4, noevid 1) on the five NY AM tags | check the live NY AM halt is the governor above, not the 3-in-a-row halt of Asia / London |
| 5 | NPA02 trail evaluated on every print (DIRECTIVE_20261203_2352Z item 2) | managers throttle stop modifications to 6 per minute (maxchg_per_min 6) | answer owed: the tested row is the 6 per minute throttle; a per-print trail can differ by a few ticks on fast days: code the throttle or verify |
| 6 | NPA10: coded inside the NY PM layers, sizer 0.4, session profit stop 17,920 at 16 lots, 60-minute exit after the fill, no one-full-stop-a-day cap (DIRECTIVE_20261204_0130Z) | NY PM profit stop 17,920 = 11,200 x 16 / 10; book X = 3 (mode close) and stack Y = 6,000 per lot (mode new) apply to MF2 MF3 MF30 MF31 (NPA10 included) | consistent; the relay's question (0130Z item 2) is answered: yes, X = 3 / Y = 6,000 apply to NPA10 exactly as to NPA02 |
| 7 | NPA04 x2 key pair, v103 coded OFF: target 37.5 / stop 25, trail 1.0 R armed at 50% of target, cut 15 min R 0.38, 35-min exit (0435Z) | EX-NYPM TL3_EXN_KA4J_ext15tr50_cut15r38 (target x1.5, trail [0.5, 1.0], cut 15 min R 0.38), stream cap [28,000, 8,400], NY PM profit stop 20,160 = 11,200 x 18 / 10 with the pair ON | consistent; with the pair ON the NY PM stack profit stop must be 20,160 (18 lots), not 17,920 |
| 8 | LNJ18 x1 (v99 ON, v100+ OFF) | not in v102 | consistent while OFF |
| 9 | NP-BOND 15:00 skip and NP-DOW 0.75 range dial coded (v98) | both baked into the NY PM event files (R220 DOW75 BONDskip) | consistent; the BOND skip is the revert candidate (decision 2) |
| 10 | EarlyCut rules in the NY PM set: NP-BOND kind flat d 96, NP-DOW kind flat d 80 | not described in the relay orders | CHECK: the tested NY PM row has these two active EarlyCut rules |
| 11 | Asia 15-min open delay | baked into the event files; no runtime rule | confirm the live Asia builder skips signal bars closing 18:00-18:15 ET |

## How the relay checks a live build against the tested row (T-REPLICA style; shadow only)
Run for one week of live (or a replay of the same week through the live code) and compare with the exact row on the SAME dates (the exact sets can be re-run on any week; the research hook and the sets are deterministic). Per trading day and per book (22 books):
| quantity | how | tolerance (proposed, from the T-REPLICA experience: 92 of 92 cuts within 2 s) | what a miss means |
|---|---|---|---|
| first-trade time of the day, per book | live entry timestamp vs exact entry_ns (signal time + 1 s) | within 2 s on >= 95% of entries, within 10 s on 100% | bar construction / signal source differs |
| number of trades per day per book | count of filled entries | equal on every day, or the difference explained by a listed rule (halt, governor, delay window) | a layer is missing or different |
| lots per trade | lots after sizer / halves / zone / chop hook | equal on >= 98% of trades; any difference listed by rule | sizer thr, halving or event-file lots differ |
| exit name and time per trade | Target / Stop / UWTime / EarlyCut / cut / BookLock / DayHalt | name equal on >= 95%, time within 5 s for Target / Stop | manager keys or the throttle differ |
| daily P&L per book | sum of net (fees in) | within the sum of per-trade fill differences: |live - exact| <= 2 ticks x lots per trade on average and within $50 + 0.5% of |exact| per book-day | fills / slippage differ more than the size-neutral model |
| whole-day P&L and the weekly sum | the four sessions summed | within 3% of the exact weekly P&L, or the per-trade explanation above | any deviation larger than that is read book by book |
| the chop hook state | per NY AM session: counted full stops, halved entries, lots before / after (the first three halvings only) | exact match | hook semantics differ (items 2 above) |
| NY PM state | profit stop level (17,920 at 16 lots), book X / stack Y events, NP-DOW lots 3 vs 6 by the prior-day-range ratio (log the ratio) | exact match | state definition differs (EX_V98_QA.md) |

Suggested log fields per trade: book, tag, side, signal ts, entry ts / price, lots (before sizer, after), exit ts / price / name, net after fees, session booked P&L at 02:00 / 08:30 / 12:00 / 16:00, prior-day range ratio, chop halve flag, layer that blocked (if skipped). A deviation inside the tolerances for a full week is the pass; the first day outside them names the layer to check.

## Limits of this manifest
- The source packs listed are the KO / BOOK_SPECS pages found by book name; the Asia F2 books MX02 / N0122 / N0083, NP-BOND and NP-DOW are described by their event files only (no KO pack found by name). - "ER sizer state below thr" is described as the engine uses it (efficiency-ratio state); its exact formula is in the research engine (sizer_hooks) and in EX_V98_QA.md for the range state, not re-derived here. - Fills / targets "size-neutral" are the engine hooks dx_sizeneutral / dx_sizeneutral_tgt; their semantics are as named in the earlier EX pages, not re-derived. - The tested row stands for 2023-09..2026-10 months present in the sets; Nov 2025 is absent.

---
# ADDENDUM (4 Dec 2026): each difference run as an EXACT row (whole book, v102 tested = +4,357k / DD 24.42k / ww -15.91k / wd -23.64k)
Rows TL3_EXF_R411_* (14 sets, 518 rows; code code/ex_fit/r411_sets.py, r412_read.py) and the existing EX-NYPM sets; each row replaces ONE session set of v102 by the variant (the other three sessions unchanged), exact, all 37 months. Classification: HARMLESS = DD change < 0.2k and income change < 0.3%; MATTERS = otherwise; UNKNOWN = cannot be tested exactly (reason given).
| # | difference (relay version vs tested row) | exact row of the RELAY version: income / DD / ww / wd vs tested | class |
|---|---|---|---|
| 3 | NY AM ER sizer threshold 0.4 (relay: one threshold for every session) vs 0.3 tested | -178k (95.9%) / 26.5k (+2.1k) / -17.2k (-1.3k) / -23.6k (0.0) ; held-out 1/4, luck 28, WF 31/19/0 | **MATTERS (the largest)**: if the live NY AM layer runs 0.4 instead of 0.3, DD is 2.1k higher and income 4.1% lower |
| 10 | NY PM EarlyCut rules (NP-BOND flat d 96, NP-DOW flat d 80) present in the tested row; OFF if the live build lacks them | -24k (99.44%) / 24.4k (0.0) / -15.9k (0.0) / -23.6k (0.0) | MATTERS slightly (income 0.56%): the two rules earn about +24k over 3.1 years; no DD effect |
| 4 | NY AM halt: governor (skip after 2 same-side losses) tested; relay may run the 3-in-a-row halt: (a) governor kept + consec N 3; (b) governor OFF, no halt; (c) governor OFF + consec N 3 | (a) +0k / 24.4k / -15.9k / -23.6k; (b) -0k (100.00%) / 24.4k / same; (c) +0k / 24.4k / same: identical to the dollar | HARMLESS: the governor and the halt never act inside the tested months (the NY AM stack and chop (a) act first) |
| 1 | NPA10 with the K10J keys (give-back keep 70% armed at 70%, cut 15 min R 0.38) vs plain | -3k (99.93%) / 24.4k / -15.9k / -23.6k (luck 17, WF 33/27/23 vs tested) | HARMLESS (the keyed NPA10 is equal to the plain one in the whole book to within 3k) |
| 5 | manager stop-change throttle 6 per minute (tested) vs per-print / 600 per minute (relay) on all four sessions | Asia / London / NY AM / NY PM: +0k, DD 24.4k, ww / wd unchanged: identical series | HARMLESS in the tested months (the throttle never binds); it can still differ live on tick-by-tick trails |
| 7 | NY PM profit stop with the NPA04 pair ON: 20,160 (18 lots) tested vs the 16-lot value 17,920 left unchanged | identical rows: +53k (101.22%) / 23.7k (-0.75k) / -15.3k / -22.1k in both | HARMLESS (the profit stop never binds in the tested months); the value that belongs: 17,920 = 11,200 x 16 / 10 for v102 as built (NPA04 OFF: BOND 4 + DOW 6 + NPA02 4 + NPA10 2 = 16 lots) and 20,160 = 11,200 x 18 / 10 for v103 with NPA04 x2 ON |
| 2a | chop (a): a blocked entry still uses one of the 3 halving slots (tested hook) vs count only entries that pass the later checks | +0k / 24.4k / -15.9k / -23.6k: identical series | HARMLESS in the tested months (no blocked entry ever used a slot) |
| 2b | chop (a): relay counts the entries halved by the sizer too / differs by one in the cap: bounds cap 2 and cap 4 | cap 2: +17k (100.40%) / 24.4k / -17.7k (-1.7k) ; cap 4: -10k (99.77%) / 24.4k / -15.9k (0.0) | cap 4: HARMLESS; cap 2 MATTERS for ww (-1.7k): if the live count is stricter than the tested one (an extra slot used) the worst week worsens; the exact 'sizer reductions counted' semantics is bracketed by caps 2-4, not run itself |
| 2c | chop (a): the relay rebuilds the count from the trade log after a restart (only filled halvings) | not testable in the research hook (state held in memory, no restart in a replay) | UNKNOWN: a restart rebuild can only lower the count (a restart inside a session loses at most the already-used slots): at most the cap-4 behaviour (harmless) |
| 11 | Asia 15-minute open delay | baked into the event files; no runtime rule | UNKNOWN as a live rule: the exact row has no delay parameter; a live build that does not skip signals closing 18:00-18:15 ET would add the 56 events per 1,012 of V3C18d15-type books (extra Asia trades inside the first 15 minutes that the tested row does not take); not run |
| 9 | BOND skip / DOW 0.75 dial baked into the NP event files | consistent | n/a |
| 8 | LNJ18 OFF in v100+ | consistent | n/a |
| 6 | ER sizer formula, TG size-neutral fills / targets | not re-derived; the same hooks as the tested row if the live code equals the engine | UNKNOWN (cannot be tested without the live code: compare lots per trade and entry prices in the weekly check) |
## Ranking by impact (the live build equals the tested row only if these hold)
1. NY AM sizer threshold 0.3 (DD +2.1k, income -4.1% if 0.4).
2. NY PM EarlyCut rules on NP-BOND / NP-DOW present (income -0.56% if absent).
3. chop (a) count not stricter than the tested one (cap 2 would cost ww 1.7k); the tested cap is 3.
Everything else tested is HARMLESS in the exact rows: NY AM governor vs halt, NPA10 keyed vs plain, throttle, NY PM profit stop 17,920 vs 20,160, count-on-pass. UNKNOWN: Asia delay as a live rule, the ER sizer formula, the TG hooks, the restart rebuild.

---
# ADDENDUM 2 (4 Dec 2026): the combined 'v102 as the relay built it' row, and the sizer-threshold / halt-N sensitivity per session (exact, one session set changed at a time)
Rows TL3_EXF_R413_* (26 sets, 962 rows) + R411 + EX-NYPM K10J; code code/ex_fit/r413_sets.py, r414_read.py. 'Plateau shape' is a label (neighbours), not a gate; nested = pick the lowest-DD value at income >= 97% of the tested value on 3 training blocks, judged on the other 2 (10 splits); first-half fit = the same pick on 2023-09..2025-04-29, read on the second half. Tested v102: +4,357k / DD 24.4k (first half 24.4k, second half 23.6k) / ww -15.9k / wd -23.6k.
## 1. Combined row: the relay's coded values together (interaction rows)
| row | income vs v102 | DD (first / second half) | ww | wd | held-out score / DD | luck | WF |
|---|---|---|---|---|---|---|---|
| tested v102 | 0 | 24.4k (24.4 / 23.6) | -15.9k | -23.6k | - | - | - |
| NY AM thr 0.4 only | -178k (95.91%) | 26.5k (24.0 / 26.5) | -17.2k (-1.3k) | -23.6k | 1/10, 4/10 | 28 | 31/19/0 |
| NY AM thr 0.4 + NPA10 K10J keys (EarlyCut as tested) | -181k (95.84%) | 26.5k (24.0 / 26.5) | -17.2k (-1.3k) | -23.6k | 0/10, 4/10 | 30 | 31/15/8 |
| NY AM thr 0.4 + K10J + EarlyCut ABSENT | -205k (95.29%) | **33.0k (24.0 / 33.0)** | -18.2k (-2.3k) | -23.6k | 1/10, 6/10 | 11 | 30/15/8 |
(K10J with EarlyCut absent alone: -27k, DD 25.3k, second half 25.3k; plain NPA10 with EarlyCut absent alone: -24k, DD 24.4k.) The effects are NOT additive: NY AM 0.4 costs +2.1k, K10J without the NY PM EarlyCut +0.9k, together +8.6k (33.0k): the live build can only be trusted if the NY AM sizer is 0.3 AND the NY PM EarlyCut rules are present when NPA10 is keyed. A relay build with NY AM 0.4 and everything else as tested is DD 26.5k, income 95.9%.
## 2. Sizer threshold per session (value: DD / income vs the tested value; the tested value is in bold)
| session | thr | income | DD (first / second half) | ww | wd | held-out | luck | WF |
|---|---|---|---|---|---|---|---|---|
| NY AM | 0.20 | +138k (103.2%) | 29.0k (26.2 / 29.0) | -22.3k | -23.6k | 3/10, 1/10 | 18 | 30/12/8 |
| NY AM | 0.25 | +69k (101.6%) | 29.8k (26.2 / 29.8) | -18.5k | -23.6k | 3/10, 1/10 | 0 | 33/4/8 |
| NY AM | **0.30** | tested | **24.4k (24.4 / 23.6)** | -15.9k | -23.6k | - | - | - |
| NY AM | 0.35 | -137k (96.9%) | 24.0k (-0.4k) | -16.6k | -23.6k | 1/10, 9/10 | 30 | 24/8/0 |
| NY AM | 0.40 | -178k (95.9%) | 26.5k (+2.1k) | -17.2k | -23.6k | 1/10, 4/10 | 28 | 31/19/0 |
| NY AM | 0.50 | -319k (92.7%) | 26.5k (+2.1k) | -17.2k | -23.6k | 0/10, 6/10 | 30 | 18/15/8 |
| NY AM | off | +447k (110.3%) | 38.4k (+13.9k) | -22.8k | -31.9k | 0/10, 0/10 | 6 | 13/19/15 |
| Asia | 0.3 | +82k (101.9%) | 28.3k (+3.9k) | -16.3k | -24.0k | 0/10, 0/10 | 3 | 19/19/15 |
| Asia | **0.4** | tested | **24.4k** | -15.9k | -23.6k | - | - | - |
| Asia | 0.5 | -99k (97.7%) | 24.4k (+0.0k) | -16.3k | -24.4k | 3/10, 4/10 | 30 | 49/65/92 |
| Asia | off | +697k (116.0%) | 33.4k (+9.0k) | -22.8k | -26.6k | 0/10, 0/10 | 12 | 21/12/8 |
| London | 0.3 | +80k (101.8%) | 27.0k (+2.6k) | -17.6k | -23.6k | 6/10, 6/10 | 0 | 54/58/69 |
| London | **0.4** | tested | **24.4k** | -15.9k | -23.6k | - | - | - |
| London | 0.5 | -48k (98.9%) | 24.0k (-0.4k) | -16.7k | -23.6k | 4/10, 8/10 | 30 | 37/54/54 |
| London | off | +344k (107.9%) | 28.4k (+4.0k) | -22.4k | -25.3k | 7/10, 2/10 | 7 | 42/35/38 |
| NY PM | 0.3 | +56k (101.3%) | 28.4k (+4.0k) | -17.5k | -28.4k | 1/10, 1/10 | 18 | 30/46/62 |
| NY PM | **0.4** | tested | **24.4k** | -15.9k | -23.6k | - | - | - |
| NY PM | 0.5 | -87k (98.0%) | 24.5k (+0.1k) | -18.8k | -20.2k | 2/10, 4/10 | 30 | 51/62/54 |
| NY PM | off | +465k (110.7%) | 37.0k (+12.6k) | -24.4k | -28.4k | 2/10, 0/10 | 9 | 34/27/23 |
Plateau shapes (label): the sizer is a cliff on the LOW side in every session (thr 0.3 / 0.25 / 0.2 raises DD by 2.6-5.4k; no sizer raises DD by 4-14k with +8-16% income) and a plateau on the HIGH side for Asia (0.4 to 0.5: DD flat, income -2.3%), London (0.4 to 0.5: DD -0.4k, income -1.1%) and NY PM (0.4 to 0.5: DD flat, wd +3.4k, ww -2.9k). NY AM is the sharpest: 0.30 and 0.35 are the low-DD pocket (24.4k / 24.0k), 0.25 jumps to 29.8k, 0.40-0.50 sit 2.1k above: a narrow optimum on the NY AM, so a build one notch off (0.4) loses 2.1k DD and 4.1% income. Nested picks: NY AM 0.30 in 7 of 10 splits, 0.35 in 3 (mean test DD ratio 1.000); Asia 0.4 in 7, 0.5 in 3; London 0.3 / 0.5 alternate (test DD ratio 1.055: unstable, tested 0.4 is not selected by the data); NY PM 0.4 in 7, 0.5 in 3. First-half fit: NY AM picks 0.35 (second half DD 23.6k = tested, income 95.9%), Asia 0.5 (second half 24.4k vs 23.6k), London 0.5 (23.6k = tested), NY PM 0.4. So 0.30 is a fitted corner on the NY AM (nested chooses it, but the first-half fit prefers 0.35 and the neighbour 0.25 is a cliff); for the other sessions the tested value is on a plateau.
## 3. Halt N per session (consecutive-full-stop halt; NY PM book X; NY AM governor)
| session | value | income | DD (first / second half) | ww | wd | held-out | luck | WF |
|---|---|---|---|---|---|---|---|---|
| Asia consec N | 2 | -67k (98.5%) | 27.5k (+3.1k) | -17.4k | -23.6k | 2/10, 2/10 | 14 | 40/23/8 |
| Asia | **3** | tested | **24.4k** | -15.9k | -23.6k | - | - | - |
| Asia | 4 | +18k (100.4%) | 23.6k (-0.8k) | -15.9k | -23.6k | 7/10, 10/10 | 30 | 39/23/15 |
| Asia | off | +18k (100.4%) | 23.6k (-0.8k) | -15.9k | -23.6k | 7/10, 10/10 | 30 | 40/27/23 |
| London consec N | 2 | -21k (99.5%) | 26.6k (+2.1k) | -15.9k | -22.4k | 1/10, 6/10 | 13 | 33/27/0 |
| London | **3** | tested | **24.4k** | -15.9k | -23.6k | - | - | - |
| London | 4 | -8k (99.8%) | 24.4k (0.0) | -15.9k | -24.1k | 2/10, 6/10 | 7 | 18/27/23 |
| London | off | -12k (99.7%) | 27.2k (+2.8k) | -15.9k | -24.1k | 2/10, 3/10 | 4 | 19/27/23 |
| NY PM book X (close) | 2 / **3** / 4 / off | identical rows | 24.4k | -15.9k | -23.6k | - | - | - |
| NY AM governor | after 1 same-side loss | -38k (99.1%) | 24.4k | -15.9k | -23.6k | 1/10, 6/10 | 22 | 42/35/38 |
| NY AM governor | **after 2** / after 3 / off | identical rows (income within -1k) | 24.4k | -15.9k | -23.6k | - | - | - |
Plateau shapes: Asia N = 3 is NOT the best: N = 4 and 'off' lower DD by 0.8k at +0.4% income (luck 30, held-out 10/10 on DD) while N = 2 raises DD by 3.1k: the halt never helps beyond N = 4 on Asia (a free 0.8k exists in the tested layer); nested picks 3 (4 splits) / 4 (5) / 2 (1), first-half fit picks N = 2 (second half DD 27.5k: wrong). London N = 3 is the best (2 and off raise DD by 2.1-2.8k; 4 is flat): a plateau at 3-4 with a cliff below. NY PM book X and the NY AM governor are inert in the tested months (rows identical for every value): they protect only if a day beyond the sample needs them; their value cannot be read from history.
## 4. What the relay must hold fixed (ranked)
1. NY AM sizer threshold 0.30 (0.35 equally low-DD at -3.1% income; 0.40 / 0.50 cost 2.1k DD).
2. NY PM EarlyCut rules present when NPA10 is keyed (without them K10J costs +0.9k DD and the NY 0.4 interaction reaches 33.0k).
3. Sizer thresholds Asia / London / NY PM: 0.4 (0.5 is on a plateau; 0.3 and 'off' cost 2.6-14k DD).
4. London consec halt N = 3-4 (not 2, not off); Asia halt N 3-4 or off (N = 2 costs 3.1k).

---
# ADDENDUM 3 (4 Dec 2026): forward discipline on the Asia halt N 4 / off lead (DD 23.6k, -0.8k): it is ONE DAY
Rows: TL3_EXF_R413_AS_halt{2,4,off}_TG, TL3_EXF_R413_LO_halt{2,4,off}_TG (exact); code code/ex_fit/r415_halt.py. Tested v102 = Asia halt N 3 and London halt N 3: DD 24.4k (first half 24.4k, second half 23.6k).
## 1. Asia: forward fit, windows, bootstrap, placebo
| test | result |
|---|---|
| DD by half (N 2 / 3 / 4 / off) | first half 22.6 / 24.4 / 22.6 / 22.6k; second half 27.5 / 23.6 / 23.6 / 23.6k: the whole 0.8k gain is in the FIRST half; the second half is identical (23.6k) |
| first-half fit judged on the second half | fit on 2023-09..2025-04-29 picks N 4 (lowest DD 22.6k, ties N 2 / off broken by income); second half: DD 23.6k vs N 3 23.6k (no gain), income 99.72% of N 3 (a cost) |
| reverse (fit on the second half, judge on the first) | second half is a four-way tie at income >= 97% for N 3 / 4 / off (23.6k; N 2 27.5k): picks N 3 (the tested value); the first half then reads N 3 = 24.4k |
| nested over the 10 splits | picks N 3 in 4, N 4 in 5, N 2 in 1; mean test DD ratio vs N 3 = 1.022 (addendum 2 section 3): the selection does not carry |
| deep windows excluded (Jan 2025 17-21, 2025-05-30) | DD identical for N 3 / 4 / off = 22.57k: the gain vanishes outside the Jan 2025 window |
| week-block bootstrap (2,000 paired resamples), P(DD lower with N 4 than N 3) | 26% at 12 and 24 months, median DD ratio 1.000: not distinguishable |
| placebo (shuffle the three halt deltas within half-year blocks, best DD gain of N 2 / 4 / off at income >= 97%) | real +0.78k; placebo median 0.00k, p95 0.00k, p99 0.78k; p = 0.035 (a 3-cell grid: small selection penalty; but see the one-day explanation: the shuffled deltas almost never land a 16.7k day on the deepest trough) |
## 2. Why: the days where N 4 differs from N 3 (Asia)
The N 3 halt blocked 39 entries on 34 days (all would have been taken with N 4; no entry exists only with N 3): their net is +17.8k (the halt costs 17.8k of income over the sample, +0.4% of the whole book), 32 of the 39 are MX16 (net +16.6k), 6 V3C18d15 (+2.5k), 1 N0122 (-1.2k). ONE day carries the DD: 2025-01-21 (the last day of the Jan 2025 trough): the halt blocked two MX16 entries (a 6-lot short that hit the target for +14.4k and a 3-lot long that stopped for -2.3k, net +16.7k): the 24.4k episode is cut to the next-deepest 23.6k because the halted day's recovery trade is taken. Other largest differences: 2026-01-29 +7.2k, 2024-08-05 +3.9k, 2025-04-04 +3.8k, 2025-02-27 / 2026-07-03 +3.0k; the biggest days where the halt SAVED money: 2026-10-20 -3.5k (MX16), 2026-07-14 / 2026-02-04 / 2026-06-12 / 2026-07-28 / 2026-07-30 -1.8k each (MX16). So the halt at N 3 is a protective rule that happened to block the recovery of the deepest trough; its own benefit is the many small MX16 stop-runs it cuts (the -1.8k days), and with N off / 4 the book earns +0.4% more with the same DD everywhere else.
Verdict: NOT a lead. The 0.8k is a single recovery day (2025-01-21, +16.7k) in the first half; the forward fit gains nothing (second-half DD equal, income -0.3%); the windows-excluded DD is identical; the bootstrap says 26%. Keep N 3 (tested). The placebo p of 0.035 reflects only that a random shuffle rarely moves 16.7k into the right day.
## 3. London halt N 3 vs 2 / 4 / off: plateau or cliff
| N | first / second half DD | DD (whole) | income | windows excluded DD |
|---|---|---|---|---|
| 2 | 24.4 / 26.6k | 26.6k (+2.1k) | 99.5% | 26.56k |
| **3 (tested)** | 24.4 / 23.6k | 24.4k | 100% | 22.57k |
| 4 | 24.4 / 24.1k | 24.4k (0.0) | 99.8% | 22.57k |
| off | 24.4 / 27.2k | 27.2k (+2.8k) | 99.7% | 27.23k |
First-half fit picks N 3 (second half DD 23.6k = tested), reverse picks N 3: both directions land on the tested value. N 3 blocked 66 entries on 29 days (LNB07 55: net -1.3k; LNB09 11: net -7.2k) for a net SAVING of 8.5k; the largest single day is 2025-04-07 (19 entries blocked, net -5.4k: the tariff-crash morning), then 2026-09-08 (-3.5k); days where the halt cost money: 2026-03-09 +2.5k, 2025-06-12 / 2025-05-07 / 2025-12-11 +2.4k each. N = 4 is a plateau neighbour (DD flat, wd 0.5k worse), N = 2 and off are cliffs (+2.1k / +2.8k, the 2025-04-07 day: with the halt off London loses 13.2k more that day). VERDICT: London N 3 is a robust plateau on the high side (3-4) with a cliff on both low and off; keep 3.

## ADDENDUM 4 (EX-FIT, 2026-12-04): NY-FIB events on the corrected stats table (stats_day_fix2) vs the stored old-convention events
Source: EX-GATE files /mnt/l2/l2vast/_fwd1116/ev/FIB_lots2_corr.parquet (full history, lots 2, ex_fibpm builder on pnf_14 rebuilt on stats_day_fix2) vs the stored FIB_lots2.parquet; the two agree on every event before 2025-11 and 2026-06..10; they differ 2025-11..2026-05 (stored-only 394-661 events per month, corrected-only 316-656) and 2026-11. EX-GATE's per-book check: NY-FIB is the ONLY v102 book built on the old stats convention (the other 13 books checked match under the corrected table; their forward events are the same either way). Exact rows: TL3_EXF_R437_NY_FIBcorr_TG replaces the NY AM session of v102 (all 38 months, 2023-09..2026-11 incl. partial Nov), everything else unchanged.
| row | income | DD | ww | wd | DD first / second half |
|---|---|---|---|---|---|
| v102 tested (stored NY-FIB) | +4,357k | 24.4k | -15.9k | -23.6k | 24.4 / 23.6 |
| v102 + corrected NY-FIB | +4,308k (98.9%) | 27.8k (+3.4k) | -19.2k (-3.3k) | -23.6k | 24.4 / 27.8 |
Delta by half-year: 0 before 2025-07; -25.5k in 2025-H2, -23.3k in 2026-H1, 0 in 2026-H2: the whole difference sits in 2025-11..2026-05, where the two event sets differ. Held-out / shift-luck vs the tested row fail (held-out 5 of 10, luck 17 of 30 for the corrected variant).
VERDICT: MATTERS. The live NY-FIB runs on the corrected scale, so the live NY AM stack is about 3.4k DD worse (second-half DD 27.8k) and 1.1% less income than the tested v102 row; the tested row's NY-FIB events carry a stored-table advantage in 2025-11..2026-05 that does not survive the corrected table. The relay should compare against the corrected row (+4,308k / 27.8k / -19.2k) for NY-FIB, not the tested one. Not a rule change: research only. Code code/ex_fit/r437_fib.py, r438_fibread.py.
