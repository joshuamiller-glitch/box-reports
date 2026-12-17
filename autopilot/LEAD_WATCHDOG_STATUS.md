# LEAD WATCHDOG STATUS (rewritten every 5 min by code/lead_watchdog/lead_silence_wake.py, cron */5)

last run: 2026-12-17 12:25Z
- daily log: MORNING_20261217.md
- minutes since the last LEAD line: 35 (fires at > 30)
- Claude Code alive in tmux b5: True
- agents (minutes since their newest file): EX-GATE 288, EX-LON 1095, EX-NYPM 1102, W-OPS 3359 (fires at > 30)
- load 2.6 on 32 cores = 8% busy
- last resume message typed: 2026-12-17 12:10Z
- see also: wd_levels2.py (L2/L3 dead-man restart, cron */2) and wake_watchdog.py (L1 wake line): `tail code/lead_watchdog/lead_silence_wake.log`, `crontab -l | grep -E "lead_silence|wd_levels"`.
