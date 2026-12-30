# LEAD WATCHDOG STATUS (rewritten every 5 min by code/lead_watchdog/lead_silence_wake.py, cron */5)

last run: 2026-12-30 14:10Z
- daily log: MORNING_20261230.md
- minutes since the last LEAD line: 9999 (fires at > 30)
- Claude Code alive in tmux b5: True
- agents (minutes since their newest file): EX-GATE 19113, EX-LON 1227, EX-NYPM 19927, W-OPS 22184 (fires at > 30)
- load 2.9 on 32 cores = 9% busy
- last resume message typed: 2026-12-30 14:05Z
- see also: wd_levels2.py (L2/L3 dead-man restart, cron */2) and wake_watchdog.py (L1 wake line): `tail code/lead_watchdog/lead_silence_wake.log`, `crontab -l | grep -E "lead_silence|wd_levels"`.
