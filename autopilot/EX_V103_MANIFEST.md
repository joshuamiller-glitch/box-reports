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
