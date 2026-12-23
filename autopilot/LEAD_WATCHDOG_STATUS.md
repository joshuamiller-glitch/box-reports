# LEAD WATCHDOG STATUS (rewritten every 5 min by code/lead_watchdog/lead_silence_wake.py, cron */5)

last run: 2026-12-23 11:45Z
- daily log: MORNING_20261223.md
- minutes since the last LEAD line: 15 (fires at > 30)
- Claude Code alive in tmux b5: True
- agents (minutes since their newest file): EX-GATE 8888, EX-LON 9695, EX-NYPM 9702, W-OPS 11959 (fires at > 30)
- load 7.0 on 32 cores = 22% busy
- last resume message typed: 2026-12-23 11:30Z
- see also: wd_levels2.py (L2/L3 dead-man restart, cron */2) and wake_watchdog.py (L1 wake line): `tail code/lead_watchdog/lead_silence_wake.log`, `crontab -l | grep -E "lead_silence|wd_levels"`.
