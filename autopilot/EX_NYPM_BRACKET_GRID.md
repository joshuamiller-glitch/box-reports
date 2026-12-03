# EX_NYPM_BRACKET_GRID: full bracket grid (72 brackets: families e 32 + d 24 + c 16, hf_stack.exits) for the NY PM picks NPA06, NPD10, NPA04, NPC02, NPA02 (order 3 Dec 06:20Z; research only)

Tape estimator (ko_eval chain: base signal -> filter mask -> walk_batch -> block_acc), NY PM session (12:00-16:00 ET), 1 lot, fee in, no L2, IN-SAMPLE over the five periods P0..P4 (2024-05-13..2026-11-13), managed exits = the bracket itself (target / stop in points, time exit T, cooldown cd). NOT the exact engine. Rank 1 = best among the 72 brackets; chosen = the bracket the exact rows were built with (the gate cell).

| cell | row / base / filters | chosen bracket | trades | net $ | max DD $ | net / DD | periods positive of 5 | rank by net (of 72) | rank by net / DD (of 72) | best by net / DD | its net / DD / pos | best by net | its net / DD |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| NPA06 | vol_500 / tape_div_conf_fade_92534 / B_adx_di | e_t120_s30_T60_cd5 | 3002 | 40273 | 46176 | 0.87 | 4 | 9 | 9 | e_t120_s60_T60_cd5 | 52770 / 28660 = 1.84 / 5 | e_t60_s60_T0_cd5 | 65401 / 35994 |
| NPD10 | tm180 / confluence_user_u3a_85324 / vr100_1.2+dlt | e_t60_s120_T60_cd5 | 895 | 101100 | 8568 | 11.80 | 5 | 5 | 6 | e_t120_s60_T60_cd5 | 119493 / 7267 = 16.44 / 5 | e_t120_s60_T60_cd5 | 119493 / 7267 |
| NPA04 | tm180 / confluence_user_u3a_85324 / dlt+B_hma_turn | d_x25_T35_cd1 | 1255 | 38057 | 9577 | 3.97 | 5 | 35 | 28 | d_x20_T20_cd1 | 38048 / 4125 = 9.22 / 5 | e_t120_s60_T60_cd5 | 111242 / 16290 |
| NPC02 | time_m_5 / trend_adx_di_di_cross_64598 / vr800_1.3+dlt | e_t40_s60_T60_cd5 | 778 | 63536 | 9117 | 6.97 | 5 | 5 | 3 | e_t20_s60_T0_cd5 | 67862 / 8501 = 7.98 / 5 | e_t40_s120_T0_cd5 | 71061 / 14122 |
| NPA02 | time_m_10 / bands_avwap0930_fade_0930_native_86192 / dlt | d_x25_T35_cd1 | 1322 | 36836 | 7284 | 5.06 | 5 | 20 | 5 | e_t20_s30_T0_cd5 | 39793 / 6270 = 6.35 / 5 | e_t40_s120_T0_cd5 | 102638 / 18282 |

## Reading
- Ranks of the chosen bracket (net / net per DD, of 72): NPD10 5 / 6, NPC02 5 / 3, NPA02 20 / 5, NPA06 9 / 9, NPA04 35 / 28. So NPD10, NPC02 and NPA02 sit in the top 6 by net / DD (NPA02 only 20th by net); NPA06 is mid; NPA04's chosen bracket (d_x25_T35) is poor: 35th by net and 28th by net / DD, and e_t120_s60_T60_cd5 earns +111k tape vs +38k at DD 16.3k vs 9.6k (net / DD 6.83 vs 3.97): NPA04 must be re-tested exactly on a better bracket before it is a pick.
- The best-by-net / DD bracket differs from the chosen one in every cell (NPD10 e_t120_s60_T60 16.44 vs 11.80; NPC02 e_t20_s60_T0 7.98 vs 6.97; NPA02 e_t20_s30_T0 6.35 vs 5.06; NPA04 d_x20_T20 9.22 vs 3.97; NPA06 e_t120_s60_T60 1.84 vs 0.87): the exact rows use the chosen bracket, so every pick still has a better-looking neighbour in the tape grid; the exact engine must confirm (next step: exact rows on the best-by-net / DD bracket of each cell).
- NPA06 is weak: the chosen bracket loses in P0 (the most recent period, about -24k tape) with net / DD 0.87; even its best bracket is 1.84 and 5 of 5 periods positive only for e_t120_s60_T60. Do not call NPA06 a pick until a different bracket passes exactly.
- All 72 brackets per cell with period nets are in session_proc/NYPM_BRACKET_GRID_<cell>.csv.

## Exit keys (G keep / arm, time exit, cut key)
Time exit (T0 / T60) is part of the e / d families above. The G keep / arm give-back keys and the cut-at key cannot be tested on the tape estimator; they need exact runs (code/nypm/build_keys_nypm.py, keys_read_nypm.py, the procedure of EX_NYPM_KEYS.md: reference = inert manager; CUTAT; G keep / arm on the profit side; SZW3 / DLC / STK). NOT DONE YET for these five cells: next step, queued after the add rows land.