# ENTRY_SIZING_COMMITTEE_DESIGN_v1 (V2b; relay order 2000Z, Josh 19:44Z and 19:45Z "YES"; research only; skeleton by W-OPS, 14 Dec 2026)

STATUS: SKELETON. Sections owned by others say OPEN. Priority: V2 design and packs first, then the giveback packs, then this page. Nothing here is a result; no income number appears on this page (order 1955Z).

## 0. What is asked
One committee per session, scored ONCE at the entry decision, before the order. Output: full size or half size (default); skip is an OPTION listed for Josh (default OUT). It replaces the efficiency-ratio sizer and the choppy-market sizer as fixed rules: their readings become inputs. The risk cap stays a fixed rule applied FIRST (the committee can only reduce: never above the cap). The Asia start-at-half model is the first member family: carry what worked.

## 1. LABEL (owner: EX-GATE) OPEN
Hindsight value of half size against full size for that entry, under the management it will run with: first with the present fixed management (the engine as the scale), then re-fit once V2's manager is live for that session. State exact engine rows versus tape proxies. If skip is in: value of skipping versus full.

## 2. INPUTS (owners: EX-LON for Asia / London, EX-NYPM for NY) OPEN
Written from quantities known STRICTLY BEFORE the entry second (the latest print used is at or before the second preceding the entry; say so per input). Candidates named by the relay: efficiency ratio, range of the last bars in stops, session minute, stops so far today, flow before the entry over 30 / 60 / 300 s, volume rate, the book, the side, the desk state. Each input: exact arithmetic, hold rule on missing data, the strategy's source of it at the decision moment (the strategy has these in memory, or it does not: say which), and 17-digit parity.

## 3. MEMBERS AND TIME (owners as above) OPEN
4 to 7 members of different kinds. For each: scoring time in milliseconds per entry (pure Python, one core, as the manifest `latency_ms_per_score_pure_python_one_core` states for V1 packs) and the sidecar's total budget: 120 ms limit for the whole committee. Rule: a member that cannot answer inside its share of the 120 ms is not a member (no 2,000-point look-alike if it cannot answer in time; a smaller store or a cheaper kind is allowed). The sum of member times plus the stack plus the vote must fit with margin; the page carries the measured table.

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
