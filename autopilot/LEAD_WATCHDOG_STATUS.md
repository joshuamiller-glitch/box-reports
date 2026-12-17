# LEAD WATCHDOG STATUS (rewritten every 5 min by code/lead_watchdog/lead_silence_wake.py, cron */5)

last run: 2026-12-17 22:00Z
- daily log: MORNING_20261217.md
- minutes since the last LEAD line: 15 (fires at > 30)
- Claude Code alive in tmux b5: True
- agents (minutes since their newest file): EX-GATE 863, EX-LON 1670, EX-NYPM 1677, W-OPS 3934 (fires at > 30)
- load 23.5 on 32 cores = 74% busy
- last resume message typed: 2026-12-17 21:45Z
- see also: wd_levels2.py (L2/L3 dead-man restart, cron */2) and wake_watchdog.py (L1 wake line): `tail code/lead_watchdog/lead_silence_wake.log`, `crontab -l | grep -E "lead_silence|wd_levels"`.
