# LEAD WATCHDOG STATUS (rewritten every 5 min by code/lead_watchdog/lead_silence_wake.py, cron */5)

last run: 2026-12-27 23:35Z
- daily log: MORNING_20261227.md
- minutes since the last LEAD line: 25 (fires at > 30)
- Claude Code alive in tmux b5: True
- agents (minutes since their newest file): EX-GATE 15358, EX-LON 1688, EX-NYPM 16172, W-OPS 18429 (fires at > 30)
- load 14.3 on 32 cores = 45% busy
- last resume message typed: 2026-12-27 23:20Z
- see also: wd_levels2.py (L2/L3 dead-man restart, cron */2) and wake_watchdog.py (L1 wake line): `tail code/lead_watchdog/lead_silence_wake.log`, `crontab -l | grep -E "lead_silence|wd_levels"`.
