# LEAD WATCHDOG STATUS (rewritten every 5 min by code/lead_watchdog/lead_silence_wake.py, cron */5)

last run: 2026-12-22 15:05Z
- daily log: MORNING_20261222.md
- minutes since the last LEAD line: 5 (fires at > 30)
- Claude Code alive in tmux b5: True
- agents (minutes since their newest file): EX-GATE 7648, EX-LON 8455, EX-NYPM 8462, W-OPS 10719 (fires at > 30)
- load 25.8 on 32 cores = 81% busy
- last resume message typed: 2026-12-22 15:00Z
- see also: wd_levels2.py (L2/L3 dead-man restart, cron */2) and wake_watchdog.py (L1 wake line): `tail code/lead_watchdog/lead_silence_wake.log`, `crontab -l | grep -E "lead_silence|wd_levels"`.
