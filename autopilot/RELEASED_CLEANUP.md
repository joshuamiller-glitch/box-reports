# RELEASED SERVER CLEANUP (server2, serverA, serverB, serverD released by the owner)
Agent cleanup, all under outputs/code. Backups: <file>.bak_released_1206 (same dir); crontab backup lead_watchdog/crontab.bak_released_1206. Nothing deleted. Kept: box 1 and serverC.

## Cron lines commented with '#RELEASED 1206: ' (8)
lead_watchdog/s2_cap_follow.py; th_grid/s2_sync_feat.sh; lead_watchdog/gtop_pull.sh; lead_watchdog/daymask_cycle.sh; th_short/gmove_guard.sh; th_gridops/autobalance_ctl.sh; th_gridops/gridops_status.py (hourly and --morning, 2 lines). All other cron lines unchanged (112 lines before and after).

## Files edited (34, host list or probe removed, behaviour for box 1 / serverC kept)
cron-run: lead_watchdog/cores_meter.py (server2 probe, A/B probes, server2 AUTO-FILL dispatcher restart removed), lead_watchdog/status_now.py, lead_watchdog/lease_sweep.py (leases of released hosts treated stale at once, moved not deleted, no ssh), lead_watchdog/fk_sync.py, lead_watchdog/slot_heal.py (HOSTS now serverC only), lead_watchdog/wake_watchdog.py, th_night/supervise.py, th_night/guard.py, th_night/health.py, th_night/registry.json (server2/serverA/serverB/serverD sections and START_DISPATCH A/B/D removed; s2_dispatch, s2_pull, results_sync_loop, s2_sync_grid, ghourly_loop set enabled=false), th_night/extra_servers.json (serverD removed, serverC kept), th_plan/plan_refresh.py, th_gridops/mem_guard.py, th_gridops/ag_nice_ctl.sh, th_gridops/gridops_status.py (HOSTS emptied), th_asia/asia_beats.py, th_fastladder/fl_share.py, fl_status.py, fl_recheck.py, fl_addkind.py, th_d8exit/d8_cycle.sh, th_d8exit/d8_page.py, th_short/pull_short.sh, th_short/wshort_status.sh, th_short/gboth.py, gcalb.py, gr3bh.py (no hosts: nothing issued), th_layers/push_layers.py.
keepalive loops (started by gridops_keepalive.sh, serverC only now): lead_watchdog/d8_keepup.sh, d8_watch.sh, p2_fast_loop.sh, p2_prepush_loop.sh.
dispatchers disabled by an early exit line: th_s2/s2_dispatch.py, th_s2/s2_pull.py.

## Still mention the released hosts (not edited)
Running loops (do not edit a running bash script; lead to stop them): th_s3/results_sync_loop.sh, th_grid/s2_sync_grid.sh, th_grid/ghourly_loop.sh. Called only by those loops: th_s3/results_sync.sh, th_s3/ctl_sync.sh.
Cron-commented or unscheduled: lead_watchdog/s2_grid_watch.py (cron PAUSED), lead_watchdog/pool_fill_watch*.sh, lead_watchdog/gr3_pool_watch.py, th_exityield/ey_cycle.sh, ey_page.py, ey_pairs.py, th_gridops/filler_ctl.sh, autobalance_remote.py, cap_steps*.py, measure_*.py, park_batch.py, park_result.py, pause_test_a.py, force_after_test.py, p1_budget.py, th_s2/s2_ramp*.py, s2_state.py, s2_sync.sh, s2_codesync.sh, th_s3/bootstrap.sh, th_short/refresh_short.sh, th_arch/cold_copy.py, th_arch/driver.sh, th_data/internals_sync.sh, th_rb_s1/rb1_driver.py, th_fastladder/watch_b.py, exnr7/go.sh, exnr7/pull.sh, irx/IRX_relay_ev.sh, irx/IRX_relay_file.sh.
Harmless (local sockets / local lease dirs only): th_proof/mux_watch.py (tears down dead ssh masters via local sockets), th_exiteng/ex_stale_check.py (reads local lease dirs).
Wording only (comments, labels): th_short/gladder.py, gfamily.py, gstale.py, th_proof/night_report.py, d8_seed/seed_asia.py, th_layers/layer_cron.py, th_pass2/p2_joint.py.

## Could still reach a released host if run by hand or restarted
The running loops above; th_gridops/gridops_status.py (two direct server2 ssh lines, cron is commented); th_short/refresh_short.sh; the unscheduled scripts listed above. Stale ssh ControlMaster sockets /tmp/mux_* for the released hosts are cleaned by mux_watch.py (local sockets only).
