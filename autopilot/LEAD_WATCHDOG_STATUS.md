# LEAD WATCHDOG STATUS (rewritten every 5 min by code/lead_watchdog/lead_silence_wake.py, cron */5)

last run: 2026-12-16 19:55Z
- daily log: MORNING_20261216.md
- minutes since the last LEAD line: 10 (fires at > 30)
- Claude Code alive in tmux b5: True
- agents (minutes since their newest file): EX-GATE 50, EX-LON 105, EX-NYPM 112, W-OPS 2369 (fires at > 30)
- load 3.0 on 32 cores = 9% busy
- last resume message typed: 2026-12-16 19:45Z
- see also: wd_levels2.py (L2/L3 dead-man restart, cron */2) and wake_watchdog.py (L1 wake line): `tail code/lead_watchdog/lead_silence_wake.log`, `crontab -l | grep -E "lead_silence|wd_levels"`.
