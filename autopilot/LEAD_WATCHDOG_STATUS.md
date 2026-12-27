# LEAD WATCHDOG STATUS (rewritten every 5 min by code/lead_watchdog/lead_silence_wake.py, cron */5)

last run: 2026-12-27 01:55Z
- daily log: MORNING_20261227.md
- minutes since the last LEAD line: 28 (fires at > 30)
- Claude Code alive in tmux b5: True
- agents (minutes since their newest file): EX-GATE 14058, EX-LON 388, EX-NYPM 14872, W-OPS 17129 (fires at > 30)
- load 12.0 on 32 cores = 38% busy
- last resume message typed: 2026-12-27 01:55Z
- see also: wd_levels2.py (L2/L3 dead-man restart, cron */2) and wake_watchdog.py (L1 wake line): `tail code/lead_watchdog/lead_silence_wake.log`, `crontab -l | grep -E "lead_silence|wd_levels"`.
