# LEAD WATCHDOG STATUS (rewritten every 5 min by code/lead_watchdog/lead_silence_wake.py, cron */5)

last run: 2026-12-19 01:35Z
- daily log: MORNING_20261219.md
- minutes since the last LEAD line: 10 (fires at > 30)
- Claude Code alive in tmux b5: True
- agents (minutes since their newest file): EX-GATE 2518, EX-LON 3325, EX-NYPM 3332, W-OPS 5589 (fires at > 30)
- load 7.3 on 32 cores = 23% busy
- last resume message typed: 2026-12-19 01:25Z
- see also: wd_levels2.py (L2/L3 dead-man restart, cron */2) and wake_watchdog.py (L1 wake line): `tail code/lead_watchdog/lead_silence_wake.log`, `crontab -l | grep -E "lead_silence|wd_levels"`.
