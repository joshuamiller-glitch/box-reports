# LEAD WATCHDOG STATUS (rewritten every 5 min by code/lead_watchdog/lead_silence_wake.py, cron */5)

last run: 2026-12-19 05:45Z
- daily log: MORNING_20261219.md
- minutes since the last LEAD line: 13 (fires at > 30)
- Claude Code alive in tmux b5: True
- agents (minutes since their newest file): EX-GATE 2768, EX-LON 3575, EX-NYPM 3582, W-OPS 5839 (fires at > 30)
- load 3.0 on 32 cores = 9% busy
- last resume message typed: 2026-12-19 05:30Z
- see also: wd_levels2.py (L2/L3 dead-man restart, cron */2) and wake_watchdog.py (L1 wake line): `tail code/lead_watchdog/lead_silence_wake.log`, `crontab -l | grep -E "lead_silence|wd_levels"`.
