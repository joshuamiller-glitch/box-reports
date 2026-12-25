# LEAD WATCHDOG STATUS (rewritten every 5 min by code/lead_watchdog/lead_silence_wake.py, cron */5)

last run: 2026-12-25 18:50Z
- daily log: MORNING_20261225.md
- minutes since the last LEAD line: 5 (fires at > 30)
- Claude Code alive in tmux b5: True
- agents (minutes since their newest file): EX-GATE 12193, EX-LON 13000, EX-NYPM 13007, W-OPS 15264 (fires at > 30)
- load 2.6 on 32 cores = 8% busy
- last resume message typed: 2026-12-25 18:45Z
- see also: wd_levels2.py (L2/L3 dead-man restart, cron */2) and wake_watchdog.py (L1 wake line): `tail code/lead_watchdog/lead_silence_wake.log`, `crontab -l | grep -E "lead_silence|wd_levels"`.
