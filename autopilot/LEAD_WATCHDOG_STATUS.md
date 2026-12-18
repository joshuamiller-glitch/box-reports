# LEAD WATCHDOG STATUS (rewritten every 5 min by code/lead_watchdog/lead_silence_wake.py, cron */5)

last run: 2026-12-18 05:00Z
- daily log: MORNING_20261218.md
- minutes since the last LEAD line: 1 (fires at > 30)
- Claude Code alive in tmux b5: True
- agents (minutes since their newest file): EX-GATE 1283, EX-LON 2090, EX-NYPM 2097, W-OPS 4354 (fires at > 30)
- load 28.9 on 32 cores = 90% busy
- last resume message typed: 2026-12-18 05:00Z
- see also: wd_levels2.py (L2/L3 dead-man restart, cron */2) and wake_watchdog.py (L1 wake line): `tail code/lead_watchdog/lead_silence_wake.log`, `crontab -l | grep -E "lead_silence|wd_levels"`.
