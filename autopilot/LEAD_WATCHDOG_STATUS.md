# LEAD WATCHDOG STATUS (rewritten every 5 min by code/lead_watchdog/lead_silence_wake.py, cron */5)

last run: 2026-12-28 21:55Z
- daily log: MORNING_20261228.md
- minutes since the last LEAD line: 1365 (fires at > 30)
- Claude Code alive in tmux b5: True
- agents (minutes since their newest file): EX-GATE 16698, EX-LON 3028, EX-NYPM 17512, W-OPS 19769 (fires at > 30)
- load 9.9 on 32 cores = 31% busy
- last resume message typed: 2026-12-28 21:50Z
- see also: wd_levels2.py (L2/L3 dead-man restart, cron */2) and wake_watchdog.py (L1 wake line): `tail code/lead_watchdog/lead_silence_wake.log`, `crontab -l | grep -E "lead_silence|wd_levels"`.
