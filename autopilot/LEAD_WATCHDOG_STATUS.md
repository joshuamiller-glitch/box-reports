# LEAD WATCHDOG STATUS (rewritten every 5 min by code/lead_watchdog/lead_silence_wake.py, cron */5)

last run: 2026-12-26 21:25Z
- daily log: MORNING_20261226.md
- minutes since the last LEAD line: 10 (fires at > 30)
- Claude Code alive in tmux b5: True
- agents (minutes since their newest file): EX-GATE 13788, EX-LON 118, EX-NYPM 14602, W-OPS 16859 (fires at > 30)
- load 10.0 on 32 cores = 31% busy
- last resume message typed: 2026-12-26 21:15Z
- see also: wd_levels2.py (L2/L3 dead-man restart, cron */2) and wake_watchdog.py (L1 wake line): `tail code/lead_watchdog/lead_silence_wake.log`, `crontab -l | grep -E "lead_silence|wd_levels"`.
