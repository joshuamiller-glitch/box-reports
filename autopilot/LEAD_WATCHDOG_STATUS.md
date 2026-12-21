# LEAD WATCHDOG STATUS (rewritten every 5 min by code/lead_watchdog/lead_silence_wake.py, cron */5)

last run: 2026-12-21 19:05Z
- daily log: MORNING_20261221.md
- minutes since the last LEAD line: 8 (fires at > 30)
- Claude Code alive in tmux b5: True
- agents (minutes since their newest file): EX-GATE 6448, EX-LON 7255, EX-NYPM 7262, W-OPS 9519 (fires at > 30)
- load 9.3 on 32 cores = 29% busy
- last resume message typed: 2026-12-21 18:50Z
- see also: wd_levels2.py (L2/L3 dead-man restart, cron */2) and wake_watchdog.py (L1 wake line): `tail code/lead_watchdog/lead_silence_wake.log`, `crontab -l | grep -E "lead_silence|wd_levels"`.
