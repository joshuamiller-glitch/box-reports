# HEALTH (written by cron every 5 min, not by the lead)

UTC now: 2026-12-04T19:45:01Z | CORES reading: 2026-12-04 19:40Z | guard sample: 2026-12-04T19:40:01Z
Lead: last LEAD NOTE 10 min ago | last transcript activity 4 min ago | last watchdog line: 2026-12-04 19:42Z WATCHDOG L1 fired: B/E/F/G
github relay last pull OK at 2026-12-04T19:44Z

| machine | busy % | threads | load | workers | grid results / 30 min | error stubs / 30 min | engine set-months / 30 min (host-local, do not add up) | grid todo (own rows) | grid queue hours | data disk free GB | root disk free GB (fill GB/h, hours left) |
|---|---|---|---|---|---|---|---|---|---|---|---|
| box1 | 21 | 32 | 4.24 | 0 | 0 | 0 | 964 | n/a | n/a | 25 | 35.4 (0.148 GB/h, 239.3 h) |
| server2 | 80 | 64 | 83.34 | 44 | 19 | 0 | 83 | 18001 | 473.7 h | 25669 | 405.6 (0.002 GB/h, n/a h) |
| serverA | 56 | 128 | 103.68 | 105 (grid) + 102 (engine) | 153 | 0 | 217 | 53954 | 176.3 h | 5336 | 829.0 (0.0 GB/h, n/a h) |
| serverB | 65 | 128 | 149.94 | 105 (grid) + 102 (engine) | 140 | 0 | 201 | 51277 | 183.1 h | 5201 | 410.9 (0.0 GB/h, n/a h) |
| serverC | 83 | 128 | 227.09 | 1 (grid) + 140 (engine) | 0 | 0 | 273 | 0 | n/a | 25719 | 357.1 (0.0 GB/h, n/a h) |
| serverD | 31 | 64 | 113.09 | 1 (grid) + 150 (engine) | 0 | 0 | 151 | 0 | n/a | 27058 | 408.2 (0.0 GB/h, n/a h) |

questions for Josh: 51 open
Rule A (no machine < 90% of its real threads while work exists anywhere): BELOW 90%%: box1 21%, server2 80%, serverA 56%, serverB 65%, serverC 83%, serverD 31%


Engine slots (running engine JOBS / cap; a job = a tp_launch.py wrapper and its child; caps from the cap files; every 5 min): box1 0/24 (0%); server2 44/44 (100%); serverA 102/102 (100%); serverB 102/102 (100%); serverC 140/140 (100%); serverD 150/150 (100%)
Box 1 = hub (pulls, dispatch, builders, grid pool, side jobs): engine cap 24 by lead order 2350Z (p90 of running engine jobs was 30, median 20); E-ENGINE and slot_heal use this cap (slot_heal does not watch box 1)
Stale-result detector (ex_pullback_scan, every 30 min): 481 results older than their lease launch, 0 of them with code/data edited after the old result (stale_vs_code); the pullers now reject a DONE older than the launch and park results whose code signature changed
Feeders (age min / max min): W-BEST rank Asia 2/90; W-BEST rank NY AM 2/90; ny_mix3 ranked stream 0/5; ny_refill 0/20; ex_aln_feed (all-new-base exit feed, W-EXITENG) 3/30; pass2_status 23/90
Fast share (running engine jobs whose set kind is in FAST_KINDS.txt, as of 2026-12-04T19:40Z): box1 0/0 (0%); Dallas 0/44 (0%); Frankfurt 0/102 (0%); Singapore 0/102 (0%); C Amsterdam 0/140 (0%); D Dallas-2 0/150 (0%); fleet 0%; exact-path kinds: TL3_EXG_KG8_NPA04x2_gA50K70_TG 37, TL3_EXG_KG8_NPA04x2_gA50K80_TG 37, TL3_EXF_R620_NP_NPA04x2_TG 37, TL3_EXG_KG8_NPA04x2_gA60K80_TG 37, TL3_EXG_KG8_NPA04x2_gA60K90_TG 37. Identity sets (_IDN) excluded from the share; kinds still waiting for their fast identity: 0 slots (none)

Calibration pools (W-SHORT gr3, stage-1 judge work; records done/left per host, every 5-10 min): box1: 7 gr3 procs, 0 XC records, B-C tasks 0/0 done (0 left); server2: 3 gr3 procs, 1304 XC records, B-C tasks 18/18 done (0 left); serverA: 3 gr3 procs, 1494 XC records, B-C tasks 1/1 done (0 left); serverB: 3 gr3 procs, 1413 XC records, B-C tasks 1/1 done (0 left); serverC: 3 gr3 procs, 0 XC records, B-C tasks 0/0 done (0 left); serverD: 3 gr3 procs, 0 XC records, B-C tasks 0/0 done (0 left)

Engine queue (shared by box 1, server 2, A, B): 1842 lines pending; fleet rate 1928 set-months/h (method: DONE files in the box-1 result tree in the last 30 min x 2; box 1 holds the results pulled back from Dallas, A and B; the per-host columns above are host-local and must not be summed) => 1.0 h of queue left
Alerts from the guard (E = host producing nothing / unreachable, F = disk < 100 GB, G = stage-1 agent gone or silent): F:box1:/mnt/l2 25 GB free (alert level 150 GB; box 1 cold-archive decision due), F:queue:shared engine queue 0.0 h at the measured fleet rate (56 lines / 1928 set-months/h, under 6 h): refill from the ranked list (ny_refill / W-NYENG) now, F:exit queue:17 all-new-base exit lines (TL3_ALN_*_EX*) undone but no ALN EX lease changed for 6644 min, F:stale family:signature-differs grew by >10 in an hour: {'EXF': 1889, 'EXG': 5966, 'EXN': 407} (see autopilot/stale_results.csv), E:SLOT_HEAL:19:40Z W-GRIDOPS SELF-HEAL: server2 engine slots 1 of 44 (or dispatcher log silent) for >=10 min with runnable lines: killing dispatcher pid(s) 888630, supervisor restarts it (once per 30 min per host

Rule of thumb: every machine needs >= 12 h of queued work with no decision (grid queue hours per machine above; engine queue hours above).

## Live agents (from autopilot/AGENTS_LIVE.md + last MORNING.md line per agent; guard alert G = stage-1 owner gone or silent > 60 min)
| agent | owns | stage-1 | state | last MORNING.md lines (cron vs agent) | supervised loops (registry) | what stops with the agent |
|---|---|---|---|---|---|---|
| W-NYENG | NY AM + NY PM ladder/engine queues, D8_SPEC_STATUS, D8_CANDIDATES (NY) | yes | resumable on demand | cron line -5 min ago, agent line 4.7 h ago (15:06Z) | 1 of 167 entries | ny_ladder_loop.sh supervised (registry fixed 04:10Z); 15-min cron re-order; pages cron 30 min |
| W-ASIA | Asia engine/ladder, NEW_BOOK_BEATS_LIVE_ASIA | yes | finished 01:50Z (work complete; Asia fir | cron line 10 min ago, no agent line found | 1 of 167 entries | asia ladder loop supervised; crons asia_note.py :05/:35, reorder_pending.py, lx_cron.sh 10 min; the crons keep |
| W-D8EXIT | D8-candidate exit screen + broad exit run | yes | cron-owned (agent finished 03:2xZ; worke | no cron line, no agent line found [cron-owned: exempt] | 122 of 167 entries | d8_cycle.sh cron 15 min and worker pools supervised (registered 03:2xZ) |
| W-GRIDOPS | grid ops, result stamp, nice ladder, ag_nice | yes | resumable | cron line 40 min ago, agent line 5 min ago (19:40Z) | 22 of 167 entries | ag_nice_ctl.sh cron, supervise.py; loops continue without the agent |
| W-SHORT | R3, calibration by family, staleness knock-on | yes | resumable (idle-by-design; job finished, | cron line 15 min ago, agent line 4.7 h ago (15:06Z) | 0 of 167 entries | gr3 shards box 1 (<=3) may not be supervised |
| W-NIGHT | guard.py, health.py, wd_levels | yes | gone (replaced by W-NIGHT2 04:41Z; crons | no cron line, no agent line found | 0 of 167 entries | crons guard/health/wd continue |
| W-LONENG | gone (replaced by W-ASIA); crons lon_cron.sh/asia_cron.sh/lx_cron.sh k | no | gone | no cron line, no agent line found | 0 of 167 entries |  |
| W-NIGHT2 | guard.py/health.py/agents_live.py, alert G, HEALTH live-agent section | yes | finished 04:4xZ | no cron line, no agent line found | 0 of 167 entries | guard/health crons (th_night); agent only edits |
| W-EXITENG | owns D8_EXIT_ENGINE_SUPPORT build, D8_EXIT_ENGINE_RESULTS.md | yes | running | cron line 0 min ago, agent line 7 min ago (19:38Z) | 0 of 167 entries | agent lines 'W-EXITENG STATUS n'; cron status line from its state file; ex_* code is edit-only (nothing superv |
| W-LAYERS | owns code/th_layers, TL3_NYL layer programme for beats-live cells | yes | cron-owned (built 10:0xZ; layer_cron.py  | no cron line, no agent line found [cron-owned: exempt] | 0 of 167 entries | layer_cron.py every 30 min writes '(auto)' lines; agent posts real lines when it works |
| W-FASTLADDER | fl_status.py cron :20/:50 writes '(auto)' lines to MORNING.md, autopil | yes | cron-owned (agent resumable; nothing swi | cron line -5 min ago, no agent line found [cron-owned: exempt] | 0 of 167 entries | fl_status.py cron; no supervised loops |
| W-BEST | owns code/th_best/best_books.py, BEST_BOOKS_ASIA/NYAM.md, _split/best_ | yes | cron-owned (:07/:37) | no cron line, agent line 7 min ago (19:38Z) [cron-owned: exempt] | 0 of 167 entries | agent lines 'W-BEST' + cron refresh lines |
| W-XB1 | code/th_exiteng/xb_*.py | yes | finished 03:5xZ | no cron line, no agent line found | 0 of 167 entries | agent lines 'W-XB1 STATUS n' |
| W-P2A | code/th_pass2/combiner.py, PASS2_COMBINER.md | yes | running | no cron line, agent line 2.4 h ago (17:20Z) | 0 of 167 entries | agent lines 'W-P2A' |
| W-P2B | code/th_pass2 hooks, PASS2_HOOKS.md | yes | finished 00:20Z (hooks built + frozen v1 | no cron line, no agent line found | 0 of 167 entries | agent lines 'W-P2B' |
| W-P2P | PREREG_PASS2.md, PASS2_COST.md, PASS2_PLAN.md | yes | cron-owned (pass2_status.py :17 hourly) | cron line 28 min ago, agent line 2.4 h ago (17:20Z) [cron-owned: exempt] | 0 of 167 entries | cron lines |
Alert G now: agent W-NYENG has no line for 279 min; agent W-SHORT has no line for 279 min; agent W-P2A has no line for 145 min
G: agent W-NYENG has no line for 274 min UNANSWERED since 18:10Z
G: agent W-SHORT has no line for 274 min UNANSWERED since 18:10Z
G: agent W-P2A has no line for 140 min UNANSWERED since 18:20Z
