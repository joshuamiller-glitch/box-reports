# LEAD WATCHDOG STATUS (rewritten every 5 min by code/lead_watchdog/lead_silence_wake.py, cron */5)

last run: 2026-12-28 10:35Z
- daily log: MORNING_20261228.md
- minutes since the last LEAD line: 685 (fires at > 30)
- Claude Code alive in tmux b5: True
- agents (minutes since their newest file): EX-GATE 16018, EX-LON 2348, EX-NYPM 16832, W-OPS 19089 (fires at > 30)
- load 3.4 on 32 cores = 11% busy
- last resume message typed: 2026-12-28 10:20Z
- see also: wd_levels2.py (L2/L3 dead-man restart, cron */2) and wake_watchdog.py (L1 wake line): `tail code/lead_watchdog/lead_silence_wake.log`, `crontab -l | grep -E "lead_silence|wd_levels"`.
