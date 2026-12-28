# LEAD WATCHDOG STATUS (rewritten every 5 min by code/lead_watchdog/lead_silence_wake.py, cron */5)

last run: 2026-12-28 10:10Z
- daily log: MORNING_20261228.md
- minutes since the last LEAD line: 660 (fires at > 30)
- Claude Code alive in tmux b5: True
- agents (minutes since their newest file): EX-GATE 15993, EX-LON 2323, EX-NYPM 16807, W-OPS 19064 (fires at > 30)
- load 7.5 on 32 cores = 23% busy
- last resume message typed: 2026-12-28 10:00Z
- see also: wd_levels2.py (L2/L3 dead-man restart, cron */2) and wake_watchdog.py (L1 wake line): `tail code/lead_watchdog/lead_silence_wake.log`, `crontab -l | grep -E "lead_silence|wd_levels"`.
