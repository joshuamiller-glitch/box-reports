# LEAD WATCHDOG STATUS (rewritten every 5 min by code/lead_watchdog/lead_silence_wake.py, cron */5)

last run: 2026-12-16 04:05Z
- daily log: MORNING_20261216.md
- minutes since the last LEAD line: 6 (fires at > 30)
- Claude Code alive in tmux b5: True
- agents (minutes since their newest file): EX-GATE 22, EX-LON 36, EX-NYPM 24, W-OPS 1419 (fires at > 30)
- load 38.6 on 32 cores = 100% busy
- last resume message typed: 2026-12-16 03:50Z
- see also: wd_levels2.py (L2/L3 dead-man restart, cron */2) and wake_watchdog.py (L1 wake line): `tail code/lead_watchdog/lead_silence_wake.log`, `crontab -l | grep -E "lead_silence|wd_levels"`.
