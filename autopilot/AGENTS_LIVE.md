# AGENTS_LIVE (written by the lead on every change; last write 04:33Z 2026-11-19)
name | owns | stage-1? | state | supervised loops / what stops with the agent
W-NYENG (a2ac20ed36cb00e42) | NY AM + NY PM ladder/engine queues, D8_SPEC_STATUS, D8_CANDIDATES (NY) | yes | resumable on demand | ny_ladder_loop.sh supervised (registry fixed 04:10Z); 15-min cron re-order; pages cron 30 min
W-ASIA (a2cf9d86c085a4f9f) | Asia engine/ladder, NEW_BOOK_BEATS_LIVE_ASIA | yes | finished 01:50Z (work complete; Asia first looks 3,197/3,197; crons asia_note/asia_beats/asia_remaining/asia_selfcheck/asia_fix keep running; cron-owned) | asia ladder loop supervised; crons asia_note.py :05/:35, reorder_pending.py, lx_cron.sh 10 min; the crons keep running without the agent
W-D8EXIT (a6473a449fa968cf4) | D8-candidate exit screen + broad exit run | yes | cron-owned (agent finished 03:2xZ; workers + d8_cycle.sh supervised, no agent turn needed) | d8_cycle.sh cron 15 min and worker pools supervised (registered 03:2xZ)
W-GRIDOPS (aafc0a5dadae3a88b) | grid ops, result stamp, nice ladder, ag_nice | yes | resumable | ag_nice_ctl.sh cron, supervise.py; loops continue without the agent
W-SHORT (a4b931c164d0337bb) | R3, calibration by family, staleness knock-on | yes | resumable (idle-by-design; job finished, acts when messaged; lead 09:27Z) | gr3 shards box 1 (<=3) may not be supervised
W-NIGHT (id not in lead list) | guard.py, health.py, wd_levels | yes | gone (replaced by W-NIGHT2 04:41Z; crons keep running) | crons guard/health/wd continue
W-LONENG | gone (replaced by W-ASIA); crons lon_cron.sh/asia_cron.sh/lx_cron.sh keep running | no | gone |
W-NIGHT2 (fork of lead) | guard.py/health.py/agents_live.py, alert G, HEALTH live-agent section | yes | finished 04:4xZ | guard/health crons (th_night); agent only edits
asia crons (W-ASIA, lead-reviewed 0620Z): asia_note.py :05/:35 (asked for by the lead), reorder_pending.py :10/:25/:40/:55 (ladder lines ahead of older lines; locked, atomic, multiset-checked; backup deletion removed by lead).
# required 30-min MORNING.md cron lines (agent_line_cron.py): W-NYENG (added 09:56Z, cron */30)
W-EXITENG (exit-recipe engine families, builder; started 09:57Z) | owns D8_EXIT_ENGINE_SUPPORT build, D8_EXIT_ENGINE_RESULTS.md | yes | running | agent lines 'W-EXITENG STATUS n'; cron status line from its state file; ex_* code is edit-only (nothing supervised)
W-LAYERS (automatic layer-set builder for D8 candidates; started 09:57Z) | owns code/th_layers, TL3_NYL layer programme for beats-live cells | yes | cron-owned (built 10:0xZ; layer_cron.py :25/:55) | layer_cron.py every 30 min writes '(auto)' lines; agent posts real lines when it works
W-NYENG update 09:57Z: cron ny_note.py :20/:50 now writes its line
W-FASTLADDER (fast-ladder identity test builder) | fl_status.py cron :20/:50 writes '(auto)' lines to MORNING.md, autopilot/FAST_LADDER.md | yes | cron-owned (agent resumable; nothing switched in any queue) | fl_status.py cron; no supervised loops
W-BEST (own-merit scorecards; started 18:08Z; id a591575ee08a10e3b) | owns code/th_best/best_books.py, BEST_BOOKS_ASIA/NYAM.md, _split/best_books_*.csv | yes | cron-owned (:07/:37) | agent lines 'W-BEST' + cron refresh lines
W-XB1 (staged + swing/line-trail exit builder; started 17:50Z; id a3a5e0b878203671b) | code/th_exiteng/xb_*.py | yes | finished 03:5xZ | agent lines 'W-XB1 STATUS n'
W-XB2 (stop-and-reverse, opposite-signal, order-flow exit builder; started 17:50Z; id ae43b5553cf4572f1) | code/th_exiteng/xb2_*.py | yes | finished 23:00Z (work complete; frozen hooks)
W-COVER (SEARCH_COVERAGE.md reporter; finished 18:26Z; id a8ef9f74b2c04b356) | autopilot/SEARCH_COVERAGE.md | no | finished
W-P2A (pass-2 generic combiner builder; started 18:50Z; id a818dd3f13812f3e3) | code/th_pass2/combiner.py, PASS2_COMBINER.md | yes | running | agent lines 'W-P2A'
W-P2B (pass-2 engine hooks builder; started 18:50Z; id adf0eb373bc00bff2) | code/th_pass2 hooks, PASS2_HOOKS.md | yes | finished 00:20Z (hooks built + frozen v1; p2_loop.sh runs the queued identity runs) | agent lines 'W-P2B'
W-P2P (pass-2 prereg/cost/plan; finished first delivery 18:55Z; id afe6fc591ea2b51c5) | PREREG_PASS2.md, PASS2_COST.md, PASS2_PLAN.md | yes | cron-owned (pass2_status.py :17 hourly) | cron lines
W-SRVC (server C Amsterdam 67.213.127.157 setup; started 18:58Z; id ac7f16d38fb025b22) | compute-pool setup | yes | finished 23:00Z (work complete; servers registered by W-GRIDOPS)
W-SRVD (server D new Dallas 72.46.85.15 setup; started 18:58Z; id a855ef1f755bfdcc0) | compute-pool setup | yes | finished 23:00Z (work complete; servers registered by W-GRIDOPS)
# update 17:15Z 2026-11-23: W-NYENG and W-SHORT: finished sub-agents, no restart needed (G ANSWER in MORNING.md). Live this session: W-GRIDOPS aafc0a5, W-COMBO2 a2f7e47, W-LAYERS2 a85dfc9, W-XSESS a63247c, W-SESSEND ae85600, W-WEIGHTS a910f4c, W-STYLES a5757a7, W-COMBINED a0f3b8b, W-LOCKINFO ae43c15, W-D8SPEC2 ad635c5, W-D8SPEC3 abaad1a, W-D8SPEC4 a89265e, W-EXITSTAT a4e185d, W-DATA afd4d6d, W-SEED ab21214, W-BRKT2 aa52fdd (finished).
# update 02:00Z 2026-11-28: W-NYENG and W-SHORT remain finished sub-agents, no restart needed (G ANSWER in MORNING.md).
# update 11:54Z 2026-12-02: W-NYENG, W-SHORT finished (no restart); W-P2A finished (combiner delivered 21:29Z), pass-2 cron-owned by W-P2P. G ANSWER in MORNING.md.
# update 14:18Z 2026-12-02: W-NYENG, W-SHORT, W-P2A finished/cron-owned (G ANSWER in MORNING.md); E-ENGINE box1 0/24 known, see MORNING.
# update 19:06Z 2026-12-02: W-NYENG, W-SHORT, W-P2A finished/cron-owned (G ANSWER in MORNING.md); E-ENGINE box1 0-1/24 known.
# update 21:30Z 2026-12-02: W-NYENG, W-SHORT, W-P2A finished/cron-owned (G ANSWER in MORNING.md).
# update 03:06Z 2026-12-03: W-NYENG, W-SHORT, W-P2A finished/cron-owned (G ANSWER in MORNING.md).
# update 06:18Z 2026-12-03: W-NYENG, W-SHORT finished (G ANSWER in MORNING.md).
# update 08:42Z 2026-12-03: W-P2A finished/cron-owned (G ANSWER in MORNING.md); E-ENGINE box1 0-1/24 known.
# update 11:06Z 2026-12-03: W-P2A finished/cron-owned (G ANSWER in MORNING.md).
# update 15:06Z 2026-12-03: W-NYENG, W-SHORT, W-P2A finished/cron-owned (G ANSWER in MORNING.md).
# update 17:20Z 2026-12-03: W-P2A finished/cron-owned (G ANSWER in MORNING.md).
# update 20:42Z 2026-12-03: W-NYENG, W-SHORT, W-P2A finished/cron-owned (G ANSWER in MORNING.md).
# update 23:39Z 2026-12-03: EX-LON LNJ18 pack corrections posted
# update 00:42Z 2026-12-04: W-NYENG, W-SHORT, W-P2A finished/cron-owned (G ANSWER in MORNING.md)
# update 07:06Z 2026-12-04: W-P2A finished/cron-owned (G ANSWER in MORNING.md)
# update 11:54Z 2026-12-04: W-NYENG, W-SHORT finished/cron-owned (G ANSWER in MORNING.md)
# update 19:54Z 2026-12-04: W-P2A finished/cron-owned (G ANSWER in MORNING.md).
# update 23:06Z 2026-12-04: W-P2A finished/cron-owned (G ANSWER in MORNING.md).
# update 03:06Z 2026-12-05: W-P2A finished/cron-owned (G ANSWER in MORNING.md).
# update 14:08Z 2026-12-05: W-P2A finished/cron-owned (G ANSWER in MORNING.md).
# update 16:42Z 2026-12-05: W-P2A finished/cron-owned (G ANSWER in MORNING.md).
# update 04:10Z 2026-12-06: W-NYENG and W-SHORT remain finished sub-agents, no restart needed (G ANSWER in MORNING.md).
# update 04:42Z 2026-12-06: W-NYENG, W-SHORT and W-P2A finished/cron-owned (G ANSWER in MORNING.md).
# update 10:18Z 2026-12-06: W-NYENG and W-SHORT finished/cron-owned (G ANSWER in MORNING.md).
# update 14:57Z 2026-12-06: W-P2A finished/cron-owned (G ANSWER in MORNING.md).
# update 18:24Z 2026-12-06: W-P2A, W-NYENG, W-SHORT finished/cron-owned (G ANSWER in MORNING.md).
# update 19:54Z 2026-12-06: W-NYENG and W-SHORT finished/cron-owned (G ANSWER in MORNING.md).
# update 23:17Z 2026-12-06: W-NYENG and W-SHORT finished/cron-owned (G ANSWER in MORNING.md).
# update 00:42Z 2026-12-07: W-NYENG, W-SHORT and W-P2A finished/cron-owned (G ANSWER in MORNING.md).
# update 05:30Z 2026-12-07: W-P2A finished/cron-owned (G ANSWER in MORNING.md).
# update 07:06Z 2026-12-07: W-NYENG and W-SHORT finished/cron-owned (G ANSWER in MORNING.md).
# update 07:54Z 2026-12-07: W-NYENG and W-SHORT finished/cron-owned (G ANSWER in MORNING.md).
# update 11:06Z 2026-12-07: W-P2A finished/cron-owned (G ANSWER in MORNING.md).
# update 12:42Z 2026-12-07: W-NYENG, W-SHORT and W-P2A finished/cron-owned (G ANSWER in MORNING.md).
# update 13:30Z 2026-12-07: W-NYENG and W-SHORT finished/cron-owned (G ANSWER in MORNING.md).
# update 14:18Z 2026-12-07: W-NYENG and W-SHORT finished/cron-owned (G ANSWER in MORNING.md).
# update 19:31Z 2026-12-07: W-NYENG, W-SHORT and W-P2A finished/cron-owned (G ANSWER in MORNING.md).
# update 00:42Z 2026-12-08: W-NYENG and W-SHORT finished/cron-owned (G ANSWER in MORNING.md).
02:21Z EX-FIT (agent adc2e47d6968cfce4) finished order 02:10Z; London part B continues.
10:18Z W-NYENG: G ANSWER posted; finished sub-agent, cron-owned, no restart needed.
10:18Z W-SHORT: G ANSWER posted; finished sub-agent, cron-owned, no restart needed.
13:16Z EX-LON ac0f3b9a2a584666a and EX-FIT adc2e47d6968cfce4 resumed on order 13:15Z.
14:18Z W-P2A: G ANSWER posted; finished sub-agent, cron-owned, no restart needed.
17:30Z W-NYENG: G ANSWER posted; finished sub-agent, cron-owned, no restart needed.
17:30Z W-SHORT: G ANSWER posted; finished sub-agent, cron-owned, no restart needed.
19:40Z W-P2A: G ANSWER posted; finished sub-agent, cron-owned, no restart needed.
19:40Z W-NYENG: G ANSWER posted; finished sub-agent, cron-owned, no restart needed.
19:40Z W-SHORT: G ANSWER posted; finished sub-agent, cron-owned, no restart needed.
20:42Z W-P2A: G ANSWER posted; finished sub-agent, cron-owned, no restart needed.
23:06Z W-NYENG: G ANSWER posted; finished sub-agent, cron-owned, no restart needed.
23:06Z W-SHORT: G ANSWER posted; finished sub-agent, cron-owned, no restart needed.
02:18Z W-P2A: G ANSWER posted; finished sub-agent, cron-owned, no restart needed.
07:54Z W-P2A: G ANSWER posted; finished sub-agent, cron-owned, no restart needed.
14:13Z W-NYENG: G ANSWER posted; finished sub-agent, cron-owned, no restart needed.
14:13Z W-SHORT: G ANSWER posted; finished sub-agent, cron-owned, no restart needed.
14:13Z W-P2A: G ANSWER posted; finished sub-agent, cron-owned, no restart needed.
18:34Z W-NYENG: G ANSWER posted; finished sub-agent, cron-owned, no restart needed.
18:34Z W-SHORT: G ANSWER posted; finished sub-agent, cron-owned, no restart needed.
18:34Z W-P2A: G ANSWER posted; finished sub-agent, cron-owned, no restart needed.
19:10Z W-P2A: G ANSWER posted; finished sub-agent, cron-owned, no restart needed.
- 01:30Z G ANSWER W-NYENG / W-SHORT / W-P2A: finished sub-agents, cron-owned; no restart needed (lead answered the watchdog pastes).
- 02:18Z G ANSWER W-NYENG / W-SHORT: finished sub-agents, cron-owned; no restart needed (lead answered the watchdog paste).
- 05:30Z G ANSWER W-P2A: finished sub-agent, cron-owned; no restart needed (lead answered the watchdog paste).
- 06:18Z G ANSWER W-P2A: finished sub-agent, cron-owned; no restart needed (lead answered the watchdog paste).
- 08:42Z G ANSWER W-NYENG / W-SHORT: finished sub-agents, cron-owned; no restart needed (lead answered the watchdog paste).
- 13:16Z G ANSWER W-NYENG / W-SHORT / W-P2A: finished sub-agents, cron-owned; no restart needed.
- 13:48Z G ANSWER W-NYENG / W-SHORT / W-P2A: finished sub-agents, cron-owned; no restart needed.
- 03:06Z G ANSWER W-NYENG / W-SHORT / W-P2A: finished sub-agents, cron-owned; no restart needed (answered watchdog paste).
14:18Z 11 Dec: W-NYENG, W-SHORT, W-P2A answered again in MORNING.md (finished sub-agents, cron-owned; no restart needed).
20:42Z 11 Dec: W-NYENG, W-SHORT, W-P2A answered again in MORNING.md (finished sub-agents, cron-owned; no restart needed).
01:30Z 12 Dec: W-NYENG, W-SHORT, W-P2A answered again in MORNING.md (finished sub-agents, cron-owned; no restart needed).
03:06Z 12 Dec: W-NYENG, W-SHORT, W-P2A answered again in MORNING.md (finished sub-agents, cron-owned; no restart needed).
03:54Z 12 Dec: W-NYENG, W-SHORT, W-P2A answered again in MORNING.md (finished sub-agents, cron-owned; no restart needed).
- 11:54Z G ANSWER W-NYENG: finished sub-agent, cron-owned; no restart needed (answered from MORNING.md)
- 11:54Z G ANSWER W-SHORT: finished sub-agent, cron-owned; no restart needed (answered from MORNING.md)
- 11:54Z G ANSWER W-P2A: finished sub-agent, cron-owned; no restart needed (answered from MORNING.md)
W-NYENG: finished sub-agent, cron-owned; no restart needed (13:30Z 12 Dec).
W-SHORT: finished sub-agent, cron-owned; no restart needed (13:30Z 12 Dec).
W-P2A: finished sub-agent, cron-owned; no restart needed (13:30Z 12 Dec).
W-NYENG: finished sub-agent, cron-owned; no restart needed (15:06Z 12 Dec).
W-SHORT: finished sub-agent, cron-owned; no restart needed (15:06Z 12 Dec).
W-P2A: finished sub-agent, cron-owned; no restart needed (15:06Z 12 Dec).
W-NYENG: finished sub-agent, cron-owned; no restart needed (18:18Z 12 Dec).
W-SHORT: finished sub-agent, cron-owned; no restart needed (18:18Z 12 Dec).
W-P2A: finished sub-agent, cron-owned; no restart needed (18:18Z 12 Dec).
19:06Z G ANSWER W-NYENG / W-SHORT / W-P2A: finished sub-agents, cron-owned; no restart needed (answered 2026-12-12)
19:54Z G ANSWER W-NYENG / W-SHORT / W-P2A: finished sub-agents, cron-owned; no restart needed
21:50Z G ANSWER W-NYENG / W-SHORT / W-P2A: finished sub-agents, cron-owned; no restart needed
23:54Z G ANSWER W-NYENG / W-SHORT / W-P2A: finished sub-agents, cron-owned; no restart needed
01:30Z G ANSWER W-NYENG / W-SHORT / W-P2A: finished sub-agents, cron-owned; no restart needed
- 05:30Z LEAD: W-NYENG = finished sub-agent, cron-owned; no restart needed (WATCHDOG paste answered).
- 05:30Z LEAD: W-SHORT = finished sub-agent, cron-owned; no restart needed (WATCHDOG paste answered).
- 05:30Z LEAD: W-P2A = finished sub-agent, cron-owned; no restart needed (WATCHDOG paste answered).
- 06:18Z LEAD: W-NYENG = finished sub-agent, cron-owned; no restart needed (WATCHDOG paste answered).
- 06:18Z LEAD: W-SHORT = finished sub-agent, cron-owned; no restart needed (WATCHDOG paste answered).
- 06:18Z LEAD: W-P2A = finished sub-agent, cron-owned; no restart needed (WATCHDOG paste answered).
- 17:30Z LEAD: W-NYENG = finished sub-agent, cron-owned; no restart needed (WATCHDOG paste answered).
- 17:30Z LEAD: W-SHORT = finished sub-agent, cron-owned; no restart needed (WATCHDOG paste answered).
- 17:30Z LEAD: W-P2A = finished sub-agent, cron-owned; no restart needed (WATCHDOG paste answered).
- 20:42Z W-NYENG / W-SHORT / W-P2A: finished sub-agents, cron-owned; no restart needed (WATCHDOG answer logged in MORNING_20261213.md).
- 22:18Z W-NYENG / W-SHORT / W-P2A: finished sub-agents, cron-owned; no restart needed (WATCHDOG answer logged in MORNING_20261213.md).
- 23:06Z W-NYENG / W-SHORT / W-P2A: finished sub-agents, cron-owned; no restart needed (WATCHDOG answer logged in MORNING_20261213.md).
- 03:54Z W-NYENG / W-SHORT / W-P2A: finished sub-agents, cron-owned; no restart needed (WATCHDOG answer logged in MORNING_20261214.md).
