# LEAD WATCHDOG STATUS (rewritten every 5 min by code/lead_watchdog/lead_silence_wake.py, cron */5)

last run: 2026-12-21 21:55Z
- daily log: MORNING_20261221.md
- minutes since the last LEAD line: 4 (fires at > 30)
- Claude Code alive in tmux b5: True
- agents (minutes since their newest file): EX-GATE 6618, EX-LON 7425, EX-NYPM 7432, W-OPS 9689 (fires at > 30)
- load 14.5 on 32 cores = 45% busy
- last resume message typed: 2026-12-21 21:50Z
- see also: wd_levels2.py (L2/L3 dead-man restart, cron */2) and wake_watchdog.py (L1 wake line): `tail code/lead_watchdog/lead_silence_wake.log`, `crontab -l | grep -E "lead_silence|wd_levels"`.
