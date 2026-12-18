# LEAD WATCHDOG STATUS (rewritten every 5 min by code/lead_watchdog/lead_silence_wake.py, cron */5)

last run: 2026-12-18 07:15Z
- daily log: MORNING_20261218.md
- minutes since the last LEAD line: 6 (fires at > 30)
- Claude Code alive in tmux b5: True
- agents (minutes since their newest file): EX-GATE 1418, EX-LON 2225, EX-NYPM 2232, W-OPS 4489 (fires at > 30)
- load 27.6 on 32 cores = 86% busy
- last resume message typed: 2026-12-18 07:05Z
- see also: wd_levels2.py (L2/L3 dead-man restart, cron */2) and wake_watchdog.py (L1 wake line): `tail code/lead_watchdog/lead_silence_wake.log`, `crontab -l | grep -E "lead_silence|wd_levels"`.
