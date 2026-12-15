# INSTALL_PACKS_FOR_2130Z_WOPS_v24 = THE RELAY'S SHIP LIST (W-OPS, 15 Dec 2026, order 0155Z; research only; history of every earlier pack is in INSTALL_PACKS_FOR_2130Z_WOPS_v18.md and before)
Rules of this list: a pack is listed as SHIP only when wops_odds_layout_check.py or wops_ladder_layout_check.py PASSES it; ONE row per pack with the voters per question; the only sanity statistic is firings per 100 trades in the test sequences (no dollars, no R); the ONLY gate is the five-condition voter rule (the live record is the test); "stop-side only" means the keep question has fewer skilled voters than S and does not act.

## (a) SHIP NOW: NOTHING. THE SHIP LIST IS EMPTY until a pack passes the sanity line (firings per 100 TRADES, out-of-fold replay of ALL trades, not windows; any action ordered on more than 60 of 100 trades at a dial = 'sanity line failed'; threshold adjustable by the relay).
| pack | status | why |
|---|---|---|
| NP_manage_odds_v3b (NY PM; package autopilot/BUNDLE_B64_bundle_every_second_NP_manage_odds_v3b_part01..03.md, tar.gz sha256 b07c74bb66ae8dd0dbde46c5bcc440779d62f3c2fc9dbcada94aeee778db3d66) | **HOLD (WITHDRAWN from ship now): sanity line failed: stop order on 100 of 100 trades at second 5 (state-driven opening posture)** | EX-NYPM (NY_ODDS_V3_BEHAVIOUR_EXNYPM_v1.md, 2,608 trades, wall-second counters, K 5): stop_entry 29.4, tighten_2 42.5, tighten_1 28.0 per 100 trades at second 5; of the stop_entry orders 91.9% later returned to entry and 54.7% would otherwise have reached the half level. Under design r22 the state member does not vote on the stop level: with linear and stack only (2 < S = 3) the NY PM stop side is DISABLED ('no member beats the state on the stop side'); the verifier now fails this pack on that rule. The package stays as record only; do not install. |
| NY_manage_odds_v3b (NY AM; package autopilot/BUNDLE_B64_bundle_every_second_NY_manage_odds_v3b_part01..02.md, tar.gz sha256 800bb94905e87a574416147c5572e71e169fb277d7462a619da3234b1fca3994) | HOLD, formula candidate (keep acts), not on any ship list | EX-NYPM per 100 trades: any reduction 100, CLOSE 96 / 98 / 99 at LOW / MEDIUM / HIGH, first close at median second 3; stop side 2 / 65 / 33 on 100 of 100 trades at second 5 |

## (a) PASSED THE LAYOUT CHECK, SANITY LINE MISSING (not on the ship list until the author states firings per 100 TRADES from the out-of-fold replay of all trades and it passes the threshold)
| pack | package | tar.gz sha256 | what it is | voters per question | verification |
|---|---|---|---|---|---|
| NY_manage_odds_v3t (NY AM stop-side, state excluded) | autopilot/BUNDLE_B64_bundle_every_second_NY_manage_odds_v3t_part01..NN.md (header on every part) | 9220f5c795c4a84d4862a567207a6c57cca22cd0b4aa3cef6f0c8425dba0eafe | STOP-SIDE ONLY: keep DELIBERATELY DISABLED by the author (formula-mode keep is the broken candidate) although 4 voters pass the rule (warning allowed); the stop side acts | keep: none counted (disabled by decision). stop: path, flow, linear, stack (4 non-state, S 3; voters_exclude_state keep and stop true) | PASS: 1,000 vectors 0 mismatching cells; 35,118 sequence rows 0 mismatches; state_replay 156 = fired rows; row set clean. NO sanity_line in the manifest: HOLD for the per-100-trades figure |
| NP_manage_odds_v3t (NY PM, disabled form) | not packaged | | NO ACTION ENABLED: keep and stop both off (only linear and stack pass on the stop side, 2 < S = 3): honest record that NY PM has no stop-side voters yet | stop: linear, stack (2 < 3) | PASS (no action enabled): 1,000 vectors 0 mismatching cells; 0 orders; not shippable |

## INSTALL ROW REQUIREMENTS (r23): every row lists the ENABLED DIALS and the sanity numbers per dial and rung (firings per 100 TRADES, out-of-fold replay of all trades); a dial whose figure is above 60 is DISABLED in the manifest (reason 'sanity line failed: ...') and offered disabled; the passing dials are the offer. Example offered by the lead: London ladder PAY 23 / 26 / 29 and PROTECT 0.4 / 36 / 65 per 100 trades at LOW / MEDIUM / HIGH: LOW and MEDIUM enabled, HIGH disabled (any figure above 60).

## (b) FIRST REAL V2 PACKS (order 0310Z): profit-taking rungs PAY and PROTECT_ALT at persistence 60 wall seconds, LET_IT_RUN veto, no OUT / TIGHTEN, stops not touched. Verification order: London, Asia, NY PM, NY AM. Row form (one row per pack): voters per question (state counts as one voter for PAY / PROTECT / veto); per rung and strictness dial (LOW >= 0.80, MEDIUM >= 0.85, HIGH >= 0.90 right share): enabled, right share, Target trades touched per 100, fires per 100 trades; enabled dials; sanity numbers per dial and rung; sha of the interval table. NO PACK HAS ARRIVED YET (EX-LON London cells running at 03:10Z).

## (a) NEXT: stop-side packs not yet through the check (each needs the layout check AND a stated sanity line that passes AND, under r22, at least S non-state voters on the stop side)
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
