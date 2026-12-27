# LEAD WATCHDOG STATUS (rewritten every 5 min by code/lead_watchdog/lead_silence_wake.py, cron */5)

last run: 2026-12-27 03:05Z
- daily log: MORNING_20261227.md
- minutes since the last LEAD line: 40 (fires at > 30)
- Claude Code alive in tmux b5: True
- agents (minutes since their newest file): EX-GATE 14128, EX-LON 458, EX-NYPM 14942, W-OPS 17199 (fires at > 30)
- load 4.2 on 32 cores = 13% busy
- last resume message typed: 2026-12-27 02:50Z
- see also: wd_levels2.py (L2/L3 dead-man restart, cron */2) and wake_watchdog.py (L1 wake line): `tail code/lead_watchdog/lead_silence_wake.log`, `crontab -l | grep -E "lead_silence|wd_levels"`.
