# LEAD WATCHDOG STATUS (rewritten every 5 min by code/lead_watchdog/lead_silence_wake.py, cron */5)

last run: 2026-12-18 14:45Z
- daily log: MORNING_20261218.md
- minutes since the last LEAD line: 8 (fires at > 30)
- Claude Code alive in tmux b5: True
- agents (minutes since their newest file): EX-GATE 1868, EX-LON 2675, EX-NYPM 2682, W-OPS 4939 (fires at > 30)
- load 4.8 on 32 cores = 15% busy
- last resume message typed: 2026-12-18 14:45Z
- see also: wd_levels2.py (L2/L3 dead-man restart, cron */2) and wake_watchdog.py (L1 wake line): `tail code/lead_watchdog/lead_silence_wake.log`, `crontab -l | grep -E "lead_silence|wd_levels"`.
