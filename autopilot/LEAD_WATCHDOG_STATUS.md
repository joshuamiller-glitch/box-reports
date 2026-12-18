# LEAD WATCHDOG STATUS (rewritten every 5 min by code/lead_watchdog/lead_silence_wake.py, cron */5)

last run: 2026-12-18 12:45Z
- daily log: MORNING_20261218.md
- minutes since the last LEAD line: 10 (fires at > 30)
- Claude Code alive in tmux b5: True
- agents (minutes since their newest file): EX-GATE 1748, EX-LON 2555, EX-NYPM 2562, W-OPS 4819 (fires at > 30)
- load 13.8 on 32 cores = 43% busy
- last resume message typed: 2026-12-18 12:35Z
- see also: wd_levels2.py (L2/L3 dead-man restart, cron */2) and wake_watchdog.py (L1 wake line): `tail code/lead_watchdog/lead_silence_wake.log`, `crontab -l | grep -E "lead_silence|wd_levels"`.
