# HEALTH (written by cron every 5 min, not by the lead)

UTC now: 2026-11-30T08:15:00Z | CORES reading: 2026-11-30 08:10Z | guard sample: 2026-11-30T08:10:01Z
Lead: last LEAD NOTE 9 min ago | last transcript activity 0 min ago | last watchdog line: 2026-11-30 08:08Z WATCHDOG L1 fired: B/E/F/G
github relay last pull OK at 2026-11-30T08:14Z

| machine | busy % | threads | load | workers | grid results / 30 min | error stubs / 30 min | engine set-months / 30 min (host-local, do not add up) | grid todo (own rows) | grid queue hours | data disk free GB | root disk free GB (fill GB/h, hours left) |
|---|---|---|---|---|---|---|---|---|---|---|---|
| box1 | 99 | 32 | 63.91 | 10 | ? | ? | ? | n/a | n/a | ? | ? |
| server2 | 76 | 64 | 54.46 | 0 | 410 | 170 | 0 | 23217 | 28.3 h | 25768 | 405.8 (0.006 GB/h, n/a h) |
| serverA | 42 | 128 | 62.77 | 105 (grid) + 102 (engine) | 153 | 0 | 0 | 53954 | 176.3 h | 5602 | 829.2 (0.004 GB/h, n/a h) |
| serverB | 50 | 128 | 65.88 | 105 (grid) + 10 (engine) | 140 | 0 | 0 | 51277 | 183.1 h | 5451 | 411.1 (0.004 GB/h, n/a h) |
| serverC | 79 | 128 | 111.19 | 1 (grid) + 0 (engine) | 0 | 0 | 0 | 0 | n/a | 27049 | 357.8 (0.629 GB/h, 569.1 h) |
| serverD | 77 | 64 | 64.28 | 1 (grid) + 0 (engine) | 0 | 0 | 0 | 0 | n/a | 27670 | 408.5 (0.234 GB/h, 1742.9 h) |

questions for Josh: 51 open
Rule A (no machine < 90% of its real threads while work exists anywhere): BELOW 90%%: server2 76%, serverA 42%, serverB 50%, serverC 79%, serverD 77%


Engine slots (running engine JOBS / cap; a job = a tp_launch.py wrapper and its child; caps from the cap files; every 5 min): box1 14/24 (58%) (115 min old); server2 0/44 (0%); serverA 0/102 (0%); serverB 0/102 (0%); serverC 0/140 (0%); serverD 0/150 (0%)
Box 1 = hub (pulls, dispatch, builders, grid pool, side jobs): engine cap 24 by lead order 2350Z (p90 of running engine jobs was 30, median 20); E-ENGINE and slot_heal use this cap (slot_heal does not watch box 1)
Stale-result detector (ex_pullback_scan, every 30 min): 481 results older than their lease launch, 0 of them with code/data edited after the old result (stale_vs_code); the pullers now reject a DONE older than the launch and park results whose code signature changed
Feeders (age min / max min): W-BEST rank Asia 17/90; W-BEST rank NY AM 17/90; ny_mix3 ranked stream -2/5; ny_refill 100/20 STALE; ex_aln_feed (all-new-base exit feed, W-EXITENG) 3/30; pass2_status 53/90
Fast share (running engine jobs whose set kind is in FAST_KINDS.txt, as of 2026-11-30T08:10Z): box1 13/13 (100%); Dallas 0/0 (0%); Frankfurt 0/102 (0%); Singapore 0/6 (0%); C Amsterdam 0/0 (0%); D Dallas-2 0/0 (0%); fleet 11%; exact-path kinds: TL3_DX_NY_SBK4_K0T 37, TL3_DX_AS_SBK6_lateN 35, TL3_DX_NY_SBK4_K1TN 30, TL3_DX_NY_EXSNY09S_seref_A 2, TL3_DX_NY_EXSNY09S_se_A 2. Identity sets (_IDN) excluded from the share; kinds still waiting for their fast identity: 0 slots (none)

Calibration pools (W-SHORT gr3, stage-1 judge work; records done/left per host, every 5-10 min): server2: 3 gr3 procs, 1304 XC records, B-C tasks 18/18 done (0 left); serverA: 3 gr3 procs, 1494 XC records, B-C tasks 1/1 done (0 left); serverB: 3 gr3 procs, 1413 XC records, B-C tasks 1/1 done (0 left); serverC: 3 gr3 procs, 0 XC records, B-C tasks 0/0 done (0 left); serverD: 3 gr3 procs, 0 XC records, B-C tasks 0/0 done (0 left)

Engine queue (shared by box 1, server 2, A, B): 479889 lines pending; fleet rate 0 set-months/h (method: DONE files in the box-1 result tree in the last 30 min x 2; box 1 holds the results pulled back from Dallas, A and B; the per-host columns above are host-local and must not be summed) => n/a of queue left
Alerts from the guard (E = host producing nothing / unreachable, F = disk < 100 GB, G = stage-1 agent gone or silent): E:box1:unreachable (TimeoutExpired(['bash', '-c', 'G=/mnt/l2/l2vast/_grid/res; R=/mnt/l2/l2vast/_th_), E:server2:E-ENGINE host server2 slots 0/44, E:serverA:E-ENGINE host serverA slots 0/102, E:serverB:E-ENGINE host serverB slots 0/102, E:serverC:E-ENGINE host serverC slots 0/140, E:serverD:E-ENGINE host serverD slots 0/150, F:feeders:ny_refill file refill_state.json is 100 min old (max 20 min): its cron may have failed silently, F:exit queue:17 all-new-base exit lines (TL3_ALN_*_EX*) undone but no ALN EX lease changed for 194 min, E:SLOT_HEAL:08:08Z W-GRIDOPS SELF-HEAL: server2 engine slots 39 of 44 (or dispatcher log silent) for >=10 min with runnable lines: killing dispatcher pid(s) 1549028, supervisor restarts it (once per 30 min per ho

Rule of thumb: every machine needs >= 12 h of queued work with no decision (grid queue hours per machine above; engine queue hours above).

## Live agents (from autopilot/AGENTS_LIVE.md + last MORNING.md line per agent; guard alert G = stage-1 owner gone or silent > 60 min)
| agent | owns | stage-1 | state | last MORNING.md lines (cron vs agent) | supervised loops (registry) | what stops with the agent |
|---|---|---|---|---|---|---|
| W-NYENG | NY AM + NY PM ladder/engine queues, D8_SPEC_STATUS, D8_CANDIDATES (NY) | yes | resumable on demand | cron line 15 min ago, no agent line found | 1 of 167 entries | ny_ladder_loop.sh supervised (registry fixed 04:10Z); 15-min cron re-order; pages cron 30 min |
| W-ASIA | Asia engine/ladder, NEW_BOOK_BEATS_LIVE_ASIA | yes | finished 01:50Z (work complete; Asia fir | cron line 9 min ago, no agent line found | 1 of 167 entries | asia ladder loop supervised; crons asia_note.py :05/:35, reorder_pending.py, lx_cron.sh 10 min; the crons keep |
| W-D8EXIT | D8-candidate exit screen + broad exit run | yes | cron-owned (agent finished 03:2xZ; worke | no cron line, no agent line found [cron-owned: exempt] | 122 of 167 entries | d8_cycle.sh cron 15 min and worker pools supervised (registered 03:2xZ) |
| W-GRIDOPS | grid ops, result stamp, nice ladder, ag_nice | yes | resumable | cron line 10 min ago, agent line 7 min ago (08:08Z) | 22 of 167 entries | ag_nice_ctl.sh cron, supervise.py; loops continue without the agent |
| W-SHORT | R3, calibration by family, staleness knock-on | yes | resumable (idle-by-design; job finished, | cron line 15 min ago, no agent line found | 0 of 167 entries | gr3 shards box 1 (<=3) may not be supervised |
| W-NIGHT | guard.py, health.py, wd_levels | yes | gone (replaced by W-NIGHT2 04:41Z; crons | no cron line, no agent line found | 0 of 167 entries | crons guard/health/wd continue |
| W-LONENG | gone (replaced by W-ASIA); crons lon_cron.sh/asia_cron.sh/lx_cron.sh k | no | gone | no cron line, no agent line found | 0 of 167 entries |  |
| W-NIGHT2 | guard.py/health.py/agents_live.py, alert G, HEALTH live-agent section | yes | finished 04:4xZ | no cron line, no agent line found | 0 of 167 entries | guard/health crons (th_night); agent only edits |
| W-EXITENG | owns D8_EXIT_ENGINE_SUPPORT build, D8_EXIT_ENGINE_RESULTS.md | yes | running | cron line 30 min ago, agent line 7 min ago (08:08Z) | 0 of 167 entries | agent lines 'W-EXITENG STATUS n'; cron status line from its state file; ex_* code is edit-only (nothing superv |
| W-LAYERS | owns code/th_layers, TL3_NYL layer programme for beats-live cells | yes | cron-owned (built 10:0xZ; layer_cron.py  | no cron line, no agent line found [cron-owned: exempt] | 0 of 167 entries | layer_cron.py every 30 min writes '(auto)' lines; agent posts real lines when it works |
| W-FASTLADDER | fl_status.py cron :20/:50 writes '(auto)' lines to MORNING.md, autopil | yes | cron-owned (agent resumable; nothing swi | cron line 25 min ago, no agent line found [cron-owned: exempt] | 0 of 167 entries | fl_status.py cron; no supervised loops |
| W-BEST | owns code/th_best/best_books.py, BEST_BOOKS_ASIA/NYAM.md, _split/best_ | yes | cron-owned (:07/:37) | no cron line, agent line 23 min ago (07:52Z) [cron-owned: exempt] | 0 of 167 entries | agent lines 'W-BEST' + cron refresh lines |
| W-XB1 | code/th_exiteng/xb_*.py | yes | finished 03:5xZ | no cron line, no agent line found | 0 of 167 entries | agent lines 'W-XB1 STATUS n' |
| W-P2A | code/th_pass2/combiner.py, PASS2_COMBINER.md | yes | running | no cron line, agent line 16 min ago (07:59Z) | 0 of 167 entries | agent lines 'W-P2A' |
| W-P2B | code/th_pass2 hooks, PASS2_HOOKS.md | yes | finished 00:20Z (hooks built + frozen v1 | no cron line, no agent line found | 0 of 167 entries | agent lines 'W-P2B' |
| W-P2P | PREREG_PASS2.md, PASS2_COST.md, PASS2_PLAN.md | yes | cron-owned (pass2_status.py :17 hourly) | cron line 58 min ago, no agent line found [cron-owned: exempt] | 0 of 167 entries | cron lines |
Alert G now: agent W-NYENG has no line in the log; agent W-SHORT has no line in the log
G: agent W-NYENG has no line in the log UNANSWERED since 20:20Z
G: agent W-SHORT has no line in the log UNANSWERED since 12:00Z
