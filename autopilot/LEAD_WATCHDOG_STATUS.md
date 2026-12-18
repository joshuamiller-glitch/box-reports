# LEAD WATCHDOG STATUS (rewritten every 5 min by code/lead_watchdog/lead_silence_wake.py, cron */5)

last run: 2026-12-18 23:55Z
- daily log: MORNING_20261218.md
- minutes since the last LEAD line: 2 (fires at > 30)
- Claude Code alive in tmux b5: True
- agents (minutes since their newest file): EX-GATE 2418, EX-LON 3225, EX-NYPM 3232, W-OPS 5489 (fires at > 30)
- load 3.8 on 32 cores = 12% busy
- last resume message typed: 2026-12-18 23:40Z
- see also: wd_levels2.py (L2/L3 dead-man restart, cron */2) and wake_watchdog.py (L1 wake line): `tail code/lead_watchdog/lead_silence_wake.log`, `crontab -l | grep -E "lead_silence|wd_levels"`.
