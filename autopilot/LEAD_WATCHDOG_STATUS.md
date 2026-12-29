# LEAD WATCHDOG STATUS (rewritten every 5 min by code/lead_watchdog/lead_silence_wake.py, cron */5)

last run: 2026-12-29 11:50Z
- daily log: MORNING_20261229.md
- minutes since the last LEAD line: 9999 (fires at > 30)
- Claude Code alive in tmux b5: True
- agents (minutes since their newest file): EX-GATE 17533, EX-LON 3863, EX-NYPM 18347, W-OPS 20604 (fires at > 30)
- load 2.4 on 32 cores = 7% busy
- last resume message typed: 2026-12-29 11:50Z
- see also: wd_levels2.py (L2/L3 dead-man restart, cron */2) and wake_watchdog.py (L1 wake line): `tail code/lead_watchdog/lead_silence_wake.log`, `crontab -l | grep -E "lead_silence|wd_levels"`.
