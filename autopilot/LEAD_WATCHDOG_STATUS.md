# LEAD WATCHDOG STATUS (rewritten every 5 min by code/lead_watchdog/lead_silence_wake.py, cron */5)

last run: 2026-12-23 19:30Z
- daily log: MORNING_20261223.md
- minutes since the last LEAD line: 25 (fires at > 30)
- Claude Code alive in tmux b5: True
- agents (minutes since their newest file): EX-GATE 9353, EX-LON 10160, EX-NYPM 10167, W-OPS 12424 (fires at > 30)
- load 2.9 on 32 cores = 9% busy
- last resume message typed: 2026-12-23 19:25Z
- see also: wd_levels2.py (L2/L3 dead-man restart, cron */2) and wake_watchdog.py (L1 wake line): `tail code/lead_watchdog/lead_silence_wake.log`, `crontab -l | grep -E "lead_silence|wd_levels"`.
