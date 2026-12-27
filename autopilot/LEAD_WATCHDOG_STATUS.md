# LEAD WATCHDOG STATUS (rewritten every 5 min by code/lead_watchdog/lead_silence_wake.py, cron */5)

last run: 2026-12-27 22:10Z
- daily log: MORNING_20261227.md
- minutes since the last LEAD line: 0 (fires at > 30)
- Claude Code alive in tmux b5: True
- agents (minutes since their newest file): EX-GATE 15273, EX-LON 1603, EX-NYPM 16087, W-OPS 18344 (fires at > 30)
- load 10.0 on 32 cores = 31% busy
- last resume message typed: 2026-12-27 21:55Z
- see also: wd_levels2.py (L2/L3 dead-man restart, cron */2) and wake_watchdog.py (L1 wake line): `tail code/lead_watchdog/lead_silence_wake.log`, `crontab -l | grep -E "lead_silence|wd_levels"`.
