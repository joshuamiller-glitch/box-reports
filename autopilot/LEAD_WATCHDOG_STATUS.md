# LEAD WATCHDOG STATUS (rewritten every 5 min by code/lead_watchdog/lead_silence_wake.py, cron */5)

last run: 2026-12-21 19:20Z
- daily log: MORNING_20261221.md
- minutes since the last LEAD line: 23 (fires at > 30)
- Claude Code alive in tmux b5: True
- agents (minutes since their newest file): EX-GATE 6463, EX-LON 7270, EX-NYPM 7277, W-OPS 9534 (fires at > 30)
- load 8.3 on 32 cores = 26% busy
- last resume message typed: 2026-12-21 19:10Z
- see also: wd_levels2.py (L2/L3 dead-man restart, cron */2) and wake_watchdog.py (L1 wake line): `tail code/lead_watchdog/lead_silence_wake.log`, `crontab -l | grep -E "lead_silence|wd_levels"`.
