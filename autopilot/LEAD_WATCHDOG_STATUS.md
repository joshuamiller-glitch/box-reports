# LEAD WATCHDOG STATUS (rewritten every 5 min by code/lead_watchdog/lead_silence_wake.py, cron */5)

last run: 2026-12-19 15:00Z
- daily log: MORNING_20261219.md
- minutes since the last LEAD line: 10 (fires at > 30)
- Claude Code alive in tmux b5: True
- agents (minutes since their newest file): EX-GATE 3323, EX-LON 4130, EX-NYPM 4137, W-OPS 6394 (fires at > 30)
- load 3.4 on 32 cores = 11% busy
- last resume message typed: 2026-12-19 14:50Z
- see also: wd_levels2.py (L2/L3 dead-man restart, cron */2) and wake_watchdog.py (L1 wake line): `tail code/lead_watchdog/lead_silence_wake.log`, `crontab -l | grep -E "lead_silence|wd_levels"`.
