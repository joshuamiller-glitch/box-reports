# LEAD WATCHDOG STATUS (rewritten every 5 min by code/lead_watchdog/lead_silence_wake.py, cron */5)

last run: 2026-12-23 18:00Z
- daily log: MORNING_20261223.md
- minutes since the last LEAD line: 25 (fires at > 30)
- Claude Code alive in tmux b5: True
- agents (minutes since their newest file): EX-GATE 9263, EX-LON 10070, EX-NYPM 10077, W-OPS 12334 (fires at > 30)
- load 5.4 on 32 cores = 17% busy
- last resume message typed: 2026-12-23 17:55Z
- see also: wd_levels2.py (L2/L3 dead-man restart, cron */2) and wake_watchdog.py (L1 wake line): `tail code/lead_watchdog/lead_silence_wake.log`, `crontab -l | grep -E "lead_silence|wd_levels"`.
