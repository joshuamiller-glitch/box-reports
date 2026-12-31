# LEAD WATCHDOG STATUS (rewritten every 5 min by code/lead_watchdog/lead_silence_wake.py, cron */5)

last run: 2026-12-31 04:25Z
- daily log: MORNING_20261231.md
- minutes since the last LEAD line: 9999 (fires at > 30)
- Claude Code alive in tmux b5: True
- agents (minutes since their newest file): EX-GATE 19968, EX-LON 2082, EX-NYPM 20782, W-OPS 23039 (fires at > 30)
- load 30.5 on 32 cores = 95% busy
- last resume message typed: 2026-12-31 04:20Z
- see also: wd_levels2.py (L2/L3 dead-man restart, cron */2) and wake_watchdog.py (L1 wake line): `tail code/lead_watchdog/lead_silence_wake.log`, `crontab -l | grep -E "lead_silence|wd_levels"`.
