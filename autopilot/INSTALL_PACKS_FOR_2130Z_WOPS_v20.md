# INSTALL_PACKS_FOR_2130Z_WOPS_v20 = THE RELAY'S SHIP LIST (W-OPS, 15 Dec 2026, order 0155Z; research only; history of every earlier pack is in INSTALL_PACKS_FOR_2130Z_WOPS_v18.md and before)
Rules of this list: a pack is listed as SHIP only when wops_odds_layout_check.py or wops_ladder_layout_check.py PASSES it; ONE row per pack with the voters per question; the only sanity statistic is firings per 100 trades in the test sequences (no dollars, no R); the ONLY gate is the five-condition voter rule (the live record is the test); "stop-side only" means the keep question has fewer skilled voters than S and does not act.

## (a) STOP-SIDE PACKS (the sanity line has arrived and flags NP v3b: see the row): stop-side packs
| pack | package | tar.gz sha256 | what it is | voters per question | counters | firings per 100 trades in the test sequences (30 trades per dial; the windows were chosen around the committee's fires, see the note) | verification |
|---|---|---|---|---|---|---|---|
| NP_manage_odds_v3b (NY PM) [SANITY LINE ARRIVED (EX-NYPM, NY_ODDS_V3_BEHAVIOUR_EXNYPM_v1.md, out-of-fold odds carried to wall seconds, K = 5, 2,608 trades): the stop side acts on EVERY trade at second 5 (the first second a K run can complete): first stop order per trade stop_entry 29.4, tighten_2 42.5, tighten_1 28.0 per 100 trades = 100 per 100. This is the 'acts on nearly every trade' signature the sanity line exists to catch: a state-driven opening posture, members add little over the state. DO NOT READ 'SHIP NOW' AS CLEARED: the lead decides] | autopilot/BUNDLE_B64_bundle_every_second_NP_manage_odds_v3b_part01..03.md (3 parts, header on every part) | b07c74bb66ae8dd0dbde46c5bcc440779d62f3c2fc9dbcada94aeee778db3d66 | STOP-SIDE ONLY: the committee does not act on keep (one keep voter, S = 3); it moves the stop to entry / tighten_2 / tighten_1 | keep: state (1, below S: disabled). stop: state, linear, stack (S 3 of 3) | wall seconds (training_grid wall_second_expanded), K 5 | per 100 TRADES: stop_entry 29.4, tighten_2 42.5, tighten_1 28.0 (all at second 5, median open R +0.04 / 0.00 / -0.03); opposite-risk (EX-NYPM): of trades with a stop_entry order 91.9% later returned to entry and 54.7% would otherwise have reached the half level; (windows view, not a rate: stop_entry 90, tighten_1 10, tighten_2 10 per 100 windows) | PASS: 1,000 vectors 0 mismatching cells; 42,516 sequence rows 0 mismatches; state_replay 99 = fired rows |
Note on the sanity column: the test windows are built around the committee's fires, so 90 stop_entry firings per 100 windows is NOT a rate per trade. It does not catch a broken pack by itself. The author should supply the per-100-trades figure from the out-of-fold replay of ALL trades (EX-NYPM asked).

## (a) NEXT: stop-side packs not yet through the check
Asia (EX-LON, bundle_every_second_AS_manage_odds_s1), London (EX-LON, ..._LO_manage_odds_s1): building (not on disk at 02:15Z); each will carry the same SANITY LINE PENDING rule; NY AM stop-side form: not offered (NY AM keep acts).

## (b) NEXT: ladder packs (PAY, PROTECT_ALT, TIGHTEN, LET_IT_RUN veto, stops)
None has passed on the revised ladder yet. The form is fixed: design page r21 section 5.11 and the sample bundle_every_second_SAMPLE_manage_ladder_v13 (throwaway; never install). The Asia ladder v2 (EX-LON, older PROTECT definition, OUT in the layout) PASSES the layout check; it is DOCUMENTATION ONLY, not for the relay.

## (c) updates when the book / cross-market members pass the five-condition rule: none yet.

## NOT FOR THE RELAY (kept as record)
| pack | status |
|---|---|
| NY_manage_odds_v3b (NY AM; sanity per 100 TRADES (EX-NYPM): any reduction 100, CLOSE 96 / 98 / 99 at LOW / MEDIUM / HIGH, first close at median second 3: the broken-pack signature; package autopilot/BUNDLE_B64_bundle_every_second_NY_manage_odds_v3b_part01..02.md, tar.gz sha256 800bb94905e87a574416147c5572e71e169fb277d7462a619da3234b1fca3994) | the FORMULA CANDIDATE (keep acts; 5 voters, S = 3): verified PASS but NOT on the ship list. Firings per 100 trades in its test windows (30 trades per dial; windows around fires): close 93 / 93 / 100 at LOW / MEDIUM / HIGH, keep_1_3 13 / 10 / 7, keep_2_3 10 / 7 / 7, stop_entry 13 / 13 / 10, tighten_2 17 / 10 / 7: closes dominate, which is what the candidate does on these windows |
| NP_manage_odds_v3, NY_manage_odds_v3 | superseded by v3b (same models) |
| NP_manage_odds_v1, v2; NP_manage_odds_v1_direct | not shippable (v2: sequences with gaps; _direct: breaks the minimum-voters rule) |
| Asia manage pack1 v1..v4, the 1c baselines, NP v0b / v1c, NY v0b | D1b form: first-fire rates under-stated (decision-row counters); superseded; do not install |
| SAMPLE_manage_* (v0 to v5 formula / odds, ladder v6 to v13) | throwaway file-shape samples for the relay; never install |
