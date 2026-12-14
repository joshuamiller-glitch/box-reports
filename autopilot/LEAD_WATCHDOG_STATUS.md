# LEAD WATCHDOG STATUS (rewritten every 5 min by code/lead_watchdog/lead_silence_wake.py, cron */5)

last run: 2026-12-14 17:15Z
- daily log: MORNING_20261214.md
- minutes since the last LEAD line: 4 (fires at > 30)
- Claude Code alive in tmux b5: True
- agents (minutes since their newest file): EX-GATE 37, EX-LON 0, EX-NYPM 18, W-OPS 3 (fires at > 30)
- load 46.3 on 32 cores = 100% busy
- last resume message typed: 2026-12-14 17:10Z
- see also: wd_levels2.py (L2/L3 dead-man restart, cron */2) and wake_watchdog.py (L1 wake line): `tail code/lead_watchdog/lead_silence_wake.log`, `crontab -l | grep -E "lead_silence|wd_levels"`.
