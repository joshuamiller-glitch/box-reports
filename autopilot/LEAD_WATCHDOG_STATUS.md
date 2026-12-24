# LEAD WATCHDOG STATUS (rewritten every 5 min by code/lead_watchdog/lead_silence_wake.py, cron */5)

last run: 2026-12-24 22:10Z
- daily log: MORNING_20261224.md
- minutes since the last LEAD line: 11 (fires at > 30)
- Claude Code alive in tmux b5: True
- agents (minutes since their newest file): EX-GATE 10953, EX-LON 11760, EX-NYPM 11767, W-OPS 14024 (fires at > 30)
- load 26.0 on 32 cores = 81% busy
- last resume message typed: 2026-12-24 22:10Z
- see also: wd_levels2.py (L2/L3 dead-man restart, cron */2) and wake_watchdog.py (L1 wake line): `tail code/lead_watchdog/lead_silence_wake.log`, `crontab -l | grep -E "lead_silence|wd_levels"`.
