# LEAD WATCHDOG STATUS (rewritten every 5 min by code/lead_watchdog/lead_silence_wake.py, cron */5)

last run: 2026-12-30 21:05Z
- daily log: MORNING_20261230.md
- minutes since the last LEAD line: 9999 (fires at > 30)
- Claude Code alive in tmux b5: True
- agents (minutes since their newest file): EX-GATE 19528, EX-LON 1642, EX-NYPM 20342, W-OPS 22599 (fires at > 30)
- load 31.2 on 32 cores = 98% busy
- last resume message typed: 2026-12-30 21:05Z
- see also: wd_levels2.py (L2/L3 dead-man restart, cron */2) and wake_watchdog.py (L1 wake line): `tail code/lead_watchdog/lead_silence_wake.log`, `crontab -l | grep -E "lead_silence|wd_levels"`.
