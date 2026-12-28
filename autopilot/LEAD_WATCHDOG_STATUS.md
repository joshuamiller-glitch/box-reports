# LEAD WATCHDOG STATUS (rewritten every 5 min by code/lead_watchdog/lead_silence_wake.py, cron */5)

last run: 2026-12-28 07:00Z
- daily log: MORNING_20261228.md
- minutes since the last LEAD line: 470 (fires at > 30)
- Claude Code alive in tmux b5: True
- agents (minutes since their newest file): EX-GATE 15803, EX-LON 2133, EX-NYPM 16617, W-OPS 18874 (fires at > 30)
- load 8.6 on 32 cores = 27% busy
- last resume message typed: 2026-12-28 06:50Z
- see also: wd_levels2.py (L2/L3 dead-man restart, cron */2) and wake_watchdog.py (L1 wake line): `tail code/lead_watchdog/lead_silence_wake.log`, `crontab -l | grep -E "lead_silence|wd_levels"`.
