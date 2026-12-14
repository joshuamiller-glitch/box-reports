# ENTRY_SIZING_COMMITTEE_DESIGN_v1_r4 (EX-GATE label section 1 merged; EX-LON 2b and EX-NYPM 2c merged; open: the strategy's own ER sizer definition, bar length and period, V2b; relay order 2000Z, Josh 19:44Z and 19:45Z "YES"; research only; skeleton by W-OPS, 14 Dec 2026)

STATUS: SKELETON. Sections owned by others say OPEN. Priority: V2 design and packs first, then the giveback packs, then this page. Nothing here is a result; no income number appears on this page (order 1955Z).

## 0. What is asked
One committee per session, scored ONCE at the entry decision, before the order. Output: full size or half size (default); skip is an OPTION listed for Josh (default OUT). It replaces the efficiency-ratio sizer and the choppy-market sizer as fixed rules: their readings become inputs. The risk cap stays a fixed rule applied FIRST (the committee can only reduce: never above the cap). The Asia start-at-half model is the first member family: carry what worked.

## 1. LABEL (owner: EX-GATE; text of ENTRY_SIZING_SECTION1_LABEL_EXGATE_v1.md verbatim, headings lowered)
W-OPS note: the exact label needs matched all-half replays (58 runs for Asia and NY PM); EX-GATE has not started them and waits for the lead, because order 1955Z limits evaluation-only work. Until they exist the label is the proxy (K15 base net x (1 - h/L), first order only).

Research only. Lower priority than the V2 sections; written from what the engine does and from the exact Asia start-half work already done. Items marked TO TEST were not run (the 1955Z order stops evaluation runs; label generation is allowed).

#### 1. How the engine represents size
- Per entry the engine carries an integer lot count. It is built by a chain: the sizer's lot table of the book (the K15 cells carry sizer {thr 0.0, lo 1.0, hi 1.0}: the ER sizer's multiplier when its score is below / above thr, here 1.0 both = neutral in the K15 base), then the choppy-market sizer (the manager log mlog.parquet carries per signal book7, mLOT, mSIGQ, mREG, lots_in, lots_out: lots in and out of that sizer), the event-file halving of the pair (the 'pair half' of Asia, applied through the swb_inject2 hook's events file), then the entry-gate hooks (open-risk ceiling orisk with size-down / skip modes, stack caps lay_hooks, dl_hooks, night halt nhalt). The result is the entry's lots L_full (what the base replay trades).
- Can the overlay force full or half per entry? YES: it was done exactly for Asia: the start-half flag file (MSIZE_FLAGS_ASIA_5_EXLON_v2.csv, 118 entries of 2026) makes each flagged entry go in at half lots, and the add flags (fp3e) put the second half in later (EXGATE_START_HALF_ADD_ASIA_K15_v1.txt: exact engine, fee 4.84 per entry lot on the add). Rounding rule used there: half = the engine's int(lots x 0.5) with a one-lot trade staying one lot (TO TEST: odd lots; I read 3 lots -> 1 on the start flag file; the rounding must be fixed in the package, I will verify with one replay month).
- Forcing ALL entries to half or full is config only: sizer lo = hi = 0.5 (TO TEST: the lot rounding of the sizer for odd counts) or the same start-flag file with every entry. SKIP = lots 0: the entry-gate hooks already implement 'skip' (open-risk skip mode: the entry is not taken), so skip is an existing path.

#### 2. The label: value of full against half per entry, under the present fixed management
For entry i of a session, with L = the entry's lots after the risk cap applied FIRST (the cap is a gate in front of the committee: the committee chooses between L and its half only inside the cap; if the cap already sized the entry down the committee's full = the capped lots), and half lots h = max(1, int(L x 0.5)) (one-lot entries have no half: the label is full vs skip only):
 - dollars: value_i = net_full(i) - net_half(i), where net is the entry's net after fees (4.84 per lot per round trip, entry lots incl. adds). Positive = full was better (the entry won), negative = half would have been better.
 - in R: value_R_i = value_i / (20 x risk0_pts x L) where risk0_pts is the entry's original stop distance (the 'risk0' column of the overlay state dump): the trade's result in R times (1 - h/L) to first order.
 - skip (if the committee has skip): value_skip_i = net_skip - net_full = -net_full(i) (an entry skipped earns 0; the label of skip against full is minus the full result, against half minus the half result), plus the entry-set effect, which is NOT in the label (see 4).
 - the committee's per-entry 3-way label: argmax over {full = 0 reference, half, skip} of (net_full - net_choice) with the cost sign convention: choose the size with the largest net; a dial then sets the line.
EXACT vs PROXY:
 - TAPE / BASE PROXY (available today for every entry in the K15 base): net_half = net_full x h/L (the management is scale-free except for the lot rounding of the engine's half sale and sales, and the fee, so the proxy is exact to first order for even lots and wrong by the rounding for 1-3 lot entries). value_proxy_i = net_full_i x (1 - h/L). Today's files: the base trades.parquet of the K15 cells (Asia, London, NY AM, NY PM), 2024-07..2026-12.
 - EXACT ENGINE: the matched per-entry difference between an all-full replay (the K15 base, exists) and an all-half replay (config: sizer lo = hi = 0.5, 29 months per session, run as label generation): value_i = net_full(i) - net_half(i) by (book, entry second). It includes the true rounding of every sale (int(pos/3) etc.) and the half-size effect on the checklist, and it exposes the entry-set effect (an all-half replay changes the open-risk gate, so some entries exist in one replay and not in the other; those entries have no matched value and are listed separately, per EXGATE_ENTRYSET_SPLIT_ALL_v1.txt). I recommend this as the label: one run per session, 29 runs for Asia and 29 for NY PM is the cost of the first families. Calibration check of the proxy against the exact label on a few months is then free.
 - What is NOT a label: the whole-day / whole-night effect of sizing (worst-night drawdown, the open-risk gate's block of later entries): those are committee-level evaluation, not per-entry labels.

#### 3. The FIRST FAMILY: the existing Asia start-at-half model
EX-LON's start-half flags (MSIZE_FLAGS_ASIA_*, LOW 5%) were trained on the label 'this entry fails (stops out before the half sale / ends a loser)'; the exact rows (EXGATE_START_HALF_ADD_ASIA_K15_v1.txt) are 2026 start-half alone +10.6k over 2026 on 118 flagged entries (income vs full 1,481,990 -> 1,492,565; worst day, largest loss and full stops unchanged). In the new label it is the 'half' side of value_i: the entries the model flags should be those with value_i < 0 (half better) and its dollar value is sum of -value_i over flagged entries. Its flagged entries are 118 of about 3,570 2026 Asia entries (3%), so the committee's half share would start near 3-5% and the line is the dial.

#### 4. Notes the design must carry
- Order: ER sizer and choppy-market sizer are what the committee REPLACES; the risk cap (open-risk ceiling orisk with its size-down / skip modes, stack caps, dl_hooks, night halt) stays and is applied to L before the committee's choice (the committee cannot size up past the cap; 'full' means the capped lots).
- The all-half replay shows the entry-set effect of size on the engine's gates: in Asia the open-risk gate counts open lots x stop distance, so half-size entries leave room for later entries. Any per-entry value must therefore be read on matched entries only; the gate effect is a committee-level (portfolio) question.
- A skip option has the same matched-entry problem: a skipped entry's slot may be used by a later entry that the base did not take. The per-entry label of skip is -net_full on the matched entry; the replay-only entries of a skip replay are the entry-set effect.
- Ask to W-OPS: say go and I run the all-half exact replays for Asia and NY PM (58 runs) as the label generation for V2b, and write the matched per-entry label files (value_i dollars and R, proxy and exact side by side).


## 2. INPUTS (owners: EX-LON for Asia / London, EX-NYPM for NY) OPEN
Written from quantities known STRICTLY BEFORE the entry second (the latest print used is at or before the second preceding the entry; say so per input). Candidates named by the relay: efficiency ratio, range of the last bars in stops, session minute, stops so far today, flow before the entry over 30 / 60 / 300 s, volume rate, the book, the side, the desk state. Each input: exact arithmetic, hold rule on missing data, the strategy's source of it at the decision moment (the strategy has these in memory, or it does not: say which), and 17-digit parity.

## 3. MEMBERS AND TIME (owners as above) OPEN
4 to 7 members of different kinds. For each: scoring time in milliseconds per entry (pure Python, one core, as the manifest `latency_ms_per_score_pure_python_one_core` states for V1 packs) and the sidecar's total budget: 120 ms limit for the whole committee. Rule: a member that cannot answer inside its share of the 120 ms is not a member (no 2,000-point look-alike if it cannot answer in time; a smaller store or a cheaper kind is allowed). The sum of member times plus the stack plus the vote must fit with margin; the page carries the measured table.

## 2b. ASIA / LONDON INPUTS AND MEMBERS (EX-LON; text of ENTRY_SIZING_COMMITTEE_SECTION_EXLON_v1.md verbatim, headings lowered)

#### 1. WHAT CARRIES OVER FROM THE ASIA / LONDON START-AT-HALF MODEL (bundle_exlon_msize_v6, folders ASIA_start_half / LONDON_start_half)
- Target (label): the trade goes to a full stop (last exit by the stop order at >= 0.9 x the original stop) WITHOUT ever reaching 0.25 stop in favour (best open result < 0.25 R over the whole life). Action on a flagged entry = HALF SIZE (round half up, min 1; a 1-lot entry unchanged) applied AFTER the cap and the clip, BEFORE the ER half and the pair half.
- Inputs (14): S1 er20, S2 range2R, S3 sess_min, S4 stops_so_far, S5 book, S6 flow30, S7 flow60, S8 flow300, S9 volrate (+ T_over_R, R, side, hr, tosess_end). Missing S1 / S2 (6-8 % of Asia entries: missing bars): NaN allowed (LightGBM native; logistic / forest read NaN as 0 as trained).
- Members: lgbm (trees), logit (linear), et (forest, leaf values pre-divided by the number of trees); each turned into a RANK (empirical cdf of its training scores, a monotone table); the ensemble = mean of the ranks. Dial bands: LOW = top 5 % of ranks (threshold 0.95), MEDIUM top 10 % (0.90), HIGH top 20 % (0.80). Thresholds from out-of-fold scores of the shipped fit (ALL_EQ fit over the months of the v7 labels; rolling monthly fits behind the exact rows).
- Carried into the committee as is: label, the 14 inputs, the three members and the rank calibration, the three dials. New: more members (look-alike, hazard-style, sequence-free), S of M above each member's own line (no K: scored once), per-member scoring time table (section 3), full / half / skip option menu (section 4).

#### 2. INPUT RECIPES (all strictly before E; E = the entry second start; B(x, a, b) = the prints with timestamp in [a, b))
- S1 er20: efficiency ratio of the last 20 FIVE-MINUTE NQ closes completed at or before E (bars labelled by open; the 20 previous EXISTING bars, not clock-based, so a weekend gap does not zero it): |close_last - close_20_bars_earlier| / sum of the absolute 5-minute close changes over the 20 bars; 0 when the denominator is 0; NaN when fewer than 21 bars exist (6-8 % of Asia entries). This is the live sizer's own ER20 (the number the CHOPPY-MARKET SIZER line prints): becomes an input, the sizer reading is not a separate rule.
- S2 range2R: (highest high minus lowest low of the two completed 1-minute NQ bars before the entry minute) / R in stops (the clip's range2 divided by the stop); NaN if a bar is missing.
- S3 sess_min: minutes from the session open (Asia 18:00 ET, London 02:00 ET) to E, as a float.
- S4 stops_so_far: the number of COUNTED full stops of the same session key before E: a stop-order exit at >= 0.9 x the book's original stop against its first entry, all books of the session (closed trades only: exit time < E).
- S5 book: the book as an integer code (bookc map as the 35-input recipes; unknown book 9).
- S6 / S7 / S8 flow30 / flow60 / flow300: s x (buy contracts - sell contracts) / (buy + sell contracts) over B(NQ prints, E - w, E) for w = 30, 60, 300 s; 0 if none; the side from the exchange flag / the live quote rule (the same caveat as N6 / N7: measured to add nothing in the trade packs).
- S9 volrate: (contracts per second over B(E - 60 s, E)) / (contracts per second over B(E - 1800 s, E)); 0 if the denominator is 0; clipped at 10.
- T_over_R = target / R (book constant), R = stop in points, side = +1 / -1, hr = ET hour + minute / 60 of E (minutes only, seconds truncated: as recipes v1b), tosess_end = minutes to the session end (Asia 02:00 ET, London 08:30 ET).
- Additional inputs for the committee (from quantities known before E; I propose, EX-GATE / W-OPS to accept): desk state before the entry: open lots same side, open lots opposite, today's result so far in R (closed trades), seconds since the last stop of the session (the DS_* set of the NY design, EX-NYPM's recipes); range of the last 6 five-minute bars in stops; the pre-entry 5-minute close change in stops, signed by side; the same-session entries already taken today. All 'before E'.
- Parity set: 20 entries per session: the existing EX-LON M-SIZE parity (MODEL_TEAM_PARITY_MSIZE_EXLON_v2.csv, 477 rows = 9 inputs x 53 entries, Asia 35 / London 18; W-OPS recomputed S1, S2, S3, S6-S9 on 56 values to 1e-6 and noted S4 / S5 not recomputed) covers S1-S9; for the committee file I will emit 20 entries per session with the raw prints before E, the minute bars, the closed trades and all inputs at 17 digits, in the folder form of the other parity sets, when the committee is built.

#### 3. MEMBERS AND SCORING TIME (pure python one core, ms per entry; limit 120 ms in Asia; one score per entry decision)
| member | kind | time | note |
|---|---|---|---|
| lgbm | trees (150 x 63 leaves), isotonic rank | 0.2 | measured on the take packs (0.15-0.2 ms) |
| logit | logistic, standardised | 0.03 | |
| et | forest (extra trees), pre-divided leaves | 1-3 (to be measured; 100-300 trees) | |
| mlp | one hidden layer | 0.1 | v1 member |
| distance (Mahalanobis winner / loser) | EX-NYPM kind, no age bins at entry (one table) | 0.35 | 35 x 35 precision matrix; at 14 inputs about 0.05 ms |
| look-alike (kNN) | tanh embedding E = 16, k = 15 | 3.3 ms at 2,000 points; about 0.0016 ms per point: 20,000 points = 33 ms | the 120 ms limit allows up to about 70,000 points; keep <= 20,000 |
| hazard-style / sequence | not applicable at a single entry decision (no path before the entry): dropped | | |
Total budget with all 6 kinds: about 40 ms.

#### 4. VOTE, MENU, RANK
- Menu: FULL (default), HALF, SKIP (no entry). Labels (EX-GATE): value of half and of skip against the base entry; trade-level target as above.
- Scores: each member emits p_half and p_skip (two binary heads: 'half would have been better than full by > $X' and 'skipping would have been better than full by > $X'), calibrated out of fold.
- Vote: a member votes for the option with the larger calibrated score / own line margin among options above their lines, else FULL. Option taken when >= S of M members vote for it (S = ceil(0.6 M)), no K (scored once); conflict: SKIP and HALF both reach S: the more protective (SKIP) wins; the base cap and the clip are applied after the option as today.
- Lines: per option per member from the out-of-fold score at the dial share: HALF top 5 / 10 / 20 % of entries (as the start-at-half dials), SKIP a smaller share (EX-GATE sets: the share of entries whose skip would have saved > $1,000).
- Training rows: one row per ENTRY (about 3,300 per year per session class: Asia 3,341 entries in the v6 evidence, London about 1,500), 5 out-of-fold month blocks, recency half-life 6 months: small data, so every member is quick (minutes); the cost is labels (EX-GATE) and the exact rows.


## 2c. NY INPUTS, MEMBERS, LABEL, PARITY (EX-NYPM; text of ENTRY_SIZING_SECTIONS2_3_NY_EXNYPM_v1.md verbatim, headings lowered)
Honest note first: entry sizing is a decision about the sign and size of a trade's result BEFORE any path exists. The only information is what is known strictly before the entry second; in earlier NY work the entry-time readings (efficiency ratio, range, desk state) separated the outcomes weakly. So the first expectation for V2b is modest: it should be judged on the label arithmetic and the act rates below, not promised.
#### 1. Decision, label and menu
Scored ONCE per entry, at the entry decision second T0 (the second the strategy's entry signal fires, before the order). Output: FULL (the lots the risk cap and the lot table allow), HALF (max(1, lots // 2) lots), or SKIP (listed as an option for Josh; default menu full / half only). The risk cap stays a fixed rule applied first: the committee can only choose a size at or below the cap lots.
Label (hindsight, bare entry under the management the trade will run with; first the present fixed management, refit once V2's manager is live): per entry with base gross P&L G at the cap lots L (engine K15 / K10 tables): value of HALF against FULL = -(L - h) / L x G with h = max(1, L // 2) (positive when the trade loses money); value of SKIP against FULL = -G. Training target for the heads: y_half = (G < 0); y_skip = (G < -c) with a cost threshold c to be set by EX-GATE; hazard head: the trade reaches -1R before +half-sale level (from the tape). The engine scale is EX-GATE's (tape approximations until a pilot exists).
#### 2. NY input recipes, strictly before the entry second
Notation. T0 = the entry decision second (UTC ns, second grid). All prints used have receive time STRICTLY BEFORE T0 (the last print at or before T0 - 1 s end of second; the price is the last print at or before that second, hold on no-print seconds; no print at or after T0 enters). R = the book's stop in points; side = +1 / -1 the entry side. Missing = 0.0 plus no flag (the frozen convention).
- price_ret_w (w = 30, 60, 300 s), side-signed move before the entry in stops: side x (P(T0-1) - P(T0-1-w)) / R.
- ER_n (efficiency ratio, n = 15 and 60 one-minute bars, the standard Kaufman form): |P(T0-1) - P(T0-1-60n)| / sum over the n minute-closes of |close_i - close_{i-1}|, in [0,1]; IMPORTANT: the strategy's own ER sizer has its own bar length and period: the live side must give me its exact definition so that the input equals the sizer's reading (open point for the lead).
- range_k (k = 5, 15, 30 one-minute bars) in stops: (max of the last k bars' highs - min of their lows) / R, bars ending before T0 (the bar containing T0 excluded).
- session_min = minutes from the session start (NY AM 09:30 ET, NY PM 13:30 ET) to T0 (the same as et_min of the fill, but at T0 and not at the fill); minute_of_hour sin / cos is NOT used (the minute counts is enough).
- stops_today = the number of full stops of the strategy on the ET day before T0 (all NY books), stops_today_book (same, this book); min_since_stop = minutes since the last stop (999 if none). These are three of the six desk-state inputs of V1 (DS_stops_before, DS_min_since_stop and DS_n_before) taken at T0.
- the other desk state: DS_pnl_before (day P&L of the NY books before T0 in units of R), DS_open_same, DS_open_opp (trades open at T0 on the same / opposite side).
- flow_w (w = 30, 60, 300 s): side x (sum of signed prints in (T0-1-w, T0-1]) (signed by the aggressor side if the platform delivers it; the v0b rule of V1 drops the aggressor-side inputs, so the first version uses COUNTS and VOLUME only): vol_w = sum of sizes, cnt_w = number of prints, vol_rate_w = vol_w / w, vol_ratio = vol_30 x 10 / vol_300 (burst against the last five minutes).
- book code (bookc), R, side, lots (the cap lots) and risk_usd = lots x 20 x R.
- range inputs frozen at T0: RG_pos, RG_range_R, RG_vwap_R, RG_or_R and the three prior-day inputs (0 on a roll day), exactly as V1 but at T0.
About 35 inputs. NO state inputs of a trade (none exists yet); NO outcome of any later second.
#### 3. Members and scoring time (measured, pure python one core; the frozen-layout latencies of my V1 manifests)
| kind | ms per score | note |
|---|---|---|
| trees (one head) | 0.09 | 200 trees, depth 5 |
| linear | 0.011 | |
| Mahalanobis (winner / loser, age bins; at entry one bin) | 0.17-0.21 | |
| kNN look-alike, 2,000 stored points, k = 15 | 2.1-2.3 | |
| GRU (hidden 32, one step) | about 0.3 | not needed at a single decision |
A whole committee of 5-6 members is under 4 ms, far under the 120 ms limit, so the 2,000-point look-alike CAN answer in time (even on a machine ten times slower: 23 ms for the kNN alone). The sidecar round-trip, not the models, sets the latency; keep the committee small enough that the request carries only the ~35 inputs.
Members for NY (the same vote form, no K: one decision): trees_half (y_half head), trees_haz (the hazard head), anchor (logistic on y_half), maha, knn; S = 3 of 5 (ceil(0.6 M)); lines per dial from the target rate below; vote 'above its line' strict '>'. Carry from the Asia start-at-half model: whatever EX-LON reports worked (his model and inputs); I add the NY desk-state inputs.
Target act rate per option: HALF = the hindsight rate that G < 0 at the cap lots: about the base loss rate of the session (NY PM base gross < 0 on 23.2 percent, NY AM 15.3 percent of the floor-reaching trades; the share over ALL entries is higher and is computed with the labels); the dials LOW / MEDIUM / HIGH = 0.5 / 1.0 / 1.5 x that rate (LOW = act on half the hindsight rate). SKIP: no rate until Josh decides it is in.
#### 4. Parity set: 20 entries per NY session
For each of NY PM and NY AM: 20 entries from the engine trades (a spread over books and over the day), whole inputs from raw prints: (i) the prints from 600 s before T0 to T0 (ts_ns, px, sz, side), (ii) the day's earlier trades of the desk (the desk-state bookkeeping), (iii) the book parameters (R, side, lots), (iv) the output: the ~35 inputs at 12 significant digits, each member's score and the votes at 12 digits (17 if the gate allows), the decision per dial. Header on every part; gate count 0. Selection: at least 2 per book, 3 first-of-day entries (empty desk state), 3 entries after a stop, 2 roll-day entries, 2 entries with no print in the last 5 s (hold rule).
#### 5. Comment on the fallback (when the sidecar does not answer for N seconds)
Proposal (a) open trades fall back to a minimal fixed set (half sale and stop to entry after it): fine, with N = 5 s for an open trade (the vote needs K = 5 consecutive seconds; a 5-second silence is one decision lost, not a trade). (b) No new entries until it answers: this skips entries that the fixed entry signals want; since the models may only REDUCE risk, a more consistent fallback is to enter at HALF size after N = 30 s of silence and to resume the committee when it answers; no entry at all only if the sidecar is silent for longer (say 120 s) or the roll / data guards trip. Josh decides.


## 4. PACKAGE LAYOUT (owner: W-OPS) 
The frozen v0b folder, same file names, same hash file, header-on-every-part packaging. Differences from the whole-trade manager (WHOLE_TRADE_MANAGER_DESIGN_v1_r6.md section 5.9) and from V1:
- manifest: `action` = "size"; `bundle_kind` "entry_sizing_committee"; `actions` = ["skip","half","full"] if skip is in, else ["half","full"] (order = protective first; the sizer chooses the most protective option among the options that qualify); `members[].outputs` = the options each scores; `score_unit` stated; `features` = the session's entry inputs in a fixed order (by name where a member has input_names); `row_set`: ONE row per entry decision (no seconds grid; no first_row_second); `latency_ms_per_score_pure_python_one_core` per member and for the committee; `timeout_ms` 120 and `on_timeout` "fixed_size_or_skip" (Josh decides; default skip, see section 7); `risk_cap_first`: true.
- vote: `vote` = {"S": s, "of": M, "rank_rule": "argmax_expected_usd_and_above_own_line", "K": null, "tie_break": order of `actions`}; no K, no counters, no sequence files: one decision per entry. Dials LOW / MEDIUM / HIGH as now (target share of entries sized down = dial x target; the target comes from the label owner).
- lines.json / lines_vote.json: per dial, per option, per member (calibrated value), plus the committee line and the first-pass rate of "half" (or "skip") out of fold, strict above, float64.
- test_vectors.csv: one row per entry: `entry_id, entry_utc, session, book, side`, the inputs, per member and option `raw_`, `score_`, `above_<DIAL>`, `votes_<option>_<DIAL>`, `decision_<DIAL>` (the chosen size after the conflict rule), 1,000 random plus fixed rows. No test_sequences.csv (no consecutive rule); no train_scores_first_fire.csv; instead `train_scores_decisions.csv` (entry_id, dial, decision) so the verifier can recompute the out-of-fold rates.
- Parity package `ENTRY_SIZING_PARITY_<SESSION>_v1/`: 20 entries per session (mix of books, sides, both sizes decided, at least two near a line, at least one with a missing input), per entry the raw tape up to the entry second (prints from 600 s before the entry, minute bars as needed), the entry decision record, and `inputs_entry.csv` at 17 digits; W-OPS recomputes each input independently at 1e-9 and the verifier re-scores each member and the vote.
- W-OPS verifier additions: layout vs this section; by-name scoring; shuffle; per-option lines and rates (tolerance 0.03); latency table present and the sum under 120 ms with margin; strict above; the "inputs strictly before the entry second" test (the parity folder carries the tape cut-off; W-OPS recomputes with the tape cut at the second before the entry and requires identical inputs).

## 5. WHAT STAYS FIXED (relay 2000Z) 
Entry signals; original stop and target order on every trade; risk cap per entry (applied before the committee); session loss budget; pause after a run of full stops; fallback. The committee can only reduce size (never above the cap, never widen a stop, never re-enter).

## 6. FALLBACK (owner: W-OPS; see WHOLE_TRADE_MANAGER_DESIGN_v1_r6.md section 4b)
No answer within 120 ms: default no entry ("skipped: sidecar silent"); Josh may instead choose the fixed size of the old sizer rule for that entry. The last answer is never reused for a later entry.

## 7. QUESTIONS FOR JOSH
1. Skip in or out (default OUT).
2. On timeout: skip the entry (default) or enter at the fixed size.
3. Which sizer rules are removed once the committee runs (the efficiency-ratio and choppy sizers by name) and in what order (one at a time, from the live record).

## 8. EVIDENCE FORM (when numbers exist; none now)
Causal rows first (2026, last 8 weeks, worst day, then all months); both sizes beside every row; the size-down opposite-risk row (the winners given up by half size) beside each gain row; hindsight ceilings in a labelled block.
