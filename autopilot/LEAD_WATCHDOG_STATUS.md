# LEAD WATCHDOG STATUS (rewritten every 5 min by code/lead_watchdog/lead_silence_wake.py, cron */5)

last run: 2026-12-27 18:40Z
- daily log: MORNING_20261227.md
- minutes since the last LEAD line: 30 (fires at > 30)
- Claude Code alive in tmux b5: True
- agents (minutes since their newest file): EX-GATE 15063, EX-LON 1393, EX-NYPM 15877, W-OPS 18134 (fires at > 30)
- load 24.6 on 32 cores = 77% busy
- last resume message typed: 2026-12-27 18:30Z
- see also: wd_levels2.py (L2/L3 dead-man restart, cron */2) and wake_watchdog.py (L1 wake line): `tail code/lead_watchdog/lead_silence_wake.log`, `crontab -l | grep -E "lead_silence|wd_levels"`.
