# LEAD WATCHDOG STATUS (rewritten every 5 min by code/lead_watchdog/lead_silence_wake.py, cron */5)

last run: 2026-12-26 08:20Z
- daily log: MORNING_20261226.md
- minutes since the last LEAD line: 20 (fires at > 30)
- Claude Code alive in tmux b5: True
- agents (minutes since their newest file): EX-GATE 13003, EX-LON 13810, EX-NYPM 13817, W-OPS 16074 (fires at > 30)
- load 110.9 on 32 cores = 100% busy
- last resume message typed: 2026-12-26 08:20Z
- see also: wd_levels2.py (L2/L3 dead-man restart, cron */2) and wake_watchdog.py (L1 wake line): `tail code/lead_watchdog/lead_silence_wake.log`, `crontab -l | grep -E "lead_silence|wd_levels"`.
