# ENTRY_SIZING_COMMITTEE_DESIGN_v1: EX-LON SECTION (Asia / London; 14 Dec 2026; research only; for W-OPS to assemble; order 2000Z, V2b). Scored ONCE at the entry decision, strictly before the order: every input below uses data with timestamp < E (E = the entry second, the START of the entry second), nothing from the fill print or after. Causal caveat: the existing entry-time half-size model (start-at-half) has exact rows of +37.6k in 2026 at MEDIUM but on rolling / held-out 8 weeks it is small and sign-unstable (+16.1k held out, income -26.9k rolling with the sidecar inputs only); the committee form is a search over the same weak signal.

## 1. WHAT CARRIES OVER FROM THE ASIA / LONDON START-AT-HALF MODEL (bundle_exlon_msize_v6, folders ASIA_start_half / LONDON_start_half)
- Target (label): the trade goes to a full stop (last exit by the stop order at >= 0.9 x the original stop) WITHOUT ever reaching 0.25 stop in favour (best open result < 0.25 R over the whole life). Action on a flagged entry = HALF SIZE (round half up, min 1; a 1-lot entry unchanged) applied AFTER the cap and the clip, BEFORE the ER half and the pair half.
- Inputs (14): S1 er20, S2 range2R, S3 sess_min, S4 stops_so_far, S5 book, S6 flow30, S7 flow60, S8 flow300, S9 volrate (+ T_over_R, R, side, hr, tosess_end). Missing S1 / S2 (6-8 % of Asia entries: missing bars): NaN allowed (LightGBM native; logistic / forest read NaN as 0 as trained).
- Members: lgbm (trees), logit (linear), et (forest, leaf values pre-divided by the number of trees); each turned into a RANK (empirical cdf of its training scores, a monotone table); the ensemble = mean of the ranks. Dial bands: LOW = top 5 % of ranks (threshold 0.95), MEDIUM top 10 % (0.90), HIGH top 20 % (0.80). Thresholds from out-of-fold scores of the shipped fit (ALL_EQ fit over the months of the v7 labels; rolling monthly fits behind the exact rows).
- Carried into the committee as is: label, the 14 inputs, the three members and the rank calibration, the three dials. New: more members (look-alike, hazard-style, sequence-free), S of M above each member's own line (no K: scored once), per-member scoring time table (section 3), full / half / skip option menu (section 4).

## 2. INPUT RECIPES (all strictly before E; E = the entry second start; B(x, a, b) = the prints with timestamp in [a, b))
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

## 3. MEMBERS AND SCORING TIME (pure python one core, ms per entry; limit 120 ms in Asia; one score per entry decision)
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

## 4. VOTE, MENU, RANK
- Menu: FULL (default), HALF, SKIP (no entry). Labels (EX-GATE): value of half and of skip against the base entry; trade-level target as above.
- Scores: each member emits p_half and p_skip (two binary heads: 'half would have been better than full by > $X' and 'skipping would have been better than full by > $X'), calibrated out of fold.
- Vote: a member votes for the option with the larger calibrated score / own line margin among options above their lines, else FULL. Option taken when >= S of M members vote for it (S = ceil(0.6 M)), no K (scored once); conflict: SKIP and HALF both reach S: the more protective (SKIP) wins; the base cap and the clip are applied after the option as today.
- Lines: per option per member from the out-of-fold score at the dial share: HALF top 5 / 10 / 20 % of entries (as the start-at-half dials), SKIP a smaller share (EX-GATE sets: the share of entries whose skip would have saved > $1,000).
- Training rows: one row per ENTRY (about 3,300 per year per session class: Asia 3,341 entries in the v6 evidence, London about 1,500), 5 out-of-fold month blocks, recency half-life 6 months: small data, so every member is quick (minutes); the cost is labels (EX-GATE) and the exact rows.
