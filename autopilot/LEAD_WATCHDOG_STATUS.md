# LEAD WATCHDOG STATUS (rewritten every 5 min by code/lead_watchdog/lead_silence_wake.py, cron */5)

last run: 2026-12-22 11:25Z
- daily log: MORNING_20261222.md
- minutes since the last LEAD line: 21 (fires at > 30)
- Claude Code alive in tmux b5: True
- agents (minutes since their newest file): EX-GATE 7428, EX-LON 8235, EX-NYPM 8242, W-OPS 10499 (fires at > 30)
- load 2.7 on 32 cores = 8% busy
- last resume message typed: 2026-12-22 11:10Z
- see also: wd_levels2.py (L2/L3 dead-man restart, cron */2) and wake_watchdog.py (L1 wake line): `tail code/lead_watchdog/lead_silence_wake.log`, `crontab -l | grep -E "lead_silence|wd_levels"`.
