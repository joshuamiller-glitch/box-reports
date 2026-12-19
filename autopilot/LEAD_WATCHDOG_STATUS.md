# LEAD WATCHDOG STATUS (rewritten every 5 min by code/lead_watchdog/lead_silence_wake.py, cron */5)

last run: 2026-12-19 23:10Z
- daily log: MORNING_20261219.md
- minutes since the last LEAD line: 15 (fires at > 30)
- Claude Code alive in tmux b5: True
- agents (minutes since their newest file): EX-GATE 3813, EX-LON 4620, EX-NYPM 4627, W-OPS 6884 (fires at > 30)
- load 16.6 on 32 cores = 52% busy
- last resume message typed: 2026-12-19 22:55Z
- see also: wd_levels2.py (L2/L3 dead-man restart, cron */2) and wake_watchdog.py (L1 wake line): `tail code/lead_watchdog/lead_silence_wake.log`, `crontab -l | grep -E "lead_silence|wd_levels"`.
