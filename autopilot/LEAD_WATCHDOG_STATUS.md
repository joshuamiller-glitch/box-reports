# LEAD WATCHDOG STATUS (rewritten every 5 min by code/lead_watchdog/lead_silence_wake.py, cron */5)

last run: 2026-12-26 18:15Z
- daily log: MORNING_20261226.md
- minutes since the last LEAD line: 4 (fires at > 30)
- Claude Code alive in tmux b5: True
- agents (minutes since their newest file): EX-GATE 13598, EX-LON 46, EX-NYPM 14412, W-OPS 16669 (fires at > 30)
- load 22.0 on 32 cores = 69% busy
- last resume message typed: 2026-12-26 18:10Z
- see also: wd_levels2.py (L2/L3 dead-man restart, cron */2) and wake_watchdog.py (L1 wake line): `tail code/lead_watchdog/lead_silence_wake.log`, `crontab -l | grep -E "lead_silence|wd_levels"`.
