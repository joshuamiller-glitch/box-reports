# LEAD WATCHDOG STATUS (rewritten every 5 min by code/lead_watchdog/lead_silence_wake.py, cron */5)

last run: 2026-12-14 23:40Z
- daily log: MORNING_20261214.md
- minutes since the last LEAD line: 8 (fires at > 30)
- Claude Code alive in tmux b5: True
- agents (minutes since their newest file): EX-GATE 8, EX-LON 8, EX-NYPM 5, W-OPS 69 (fires at > 30)
- load 51.7 on 32 cores = 100% busy
- last resume message typed: 2026-12-14 23:40Z
- see also: wd_levels2.py (L2/L3 dead-man restart, cron */2) and wake_watchdog.py (L1 wake line): `tail code/lead_watchdog/lead_silence_wake.log`, `crontab -l | grep -E "lead_silence|wd_levels"`.
