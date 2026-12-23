# LEAD WATCHDOG STATUS (rewritten every 5 min by code/lead_watchdog/lead_silence_wake.py, cron */5)

last run: 2026-12-23 21:40Z
- daily log: MORNING_20261223.md
- minutes since the last LEAD line: 40 (fires at > 30)
- Claude Code alive in tmux b5: True
- agents (minutes since their newest file): EX-GATE 9483, EX-LON 10290, EX-NYPM 10297, W-OPS 12554 (fires at > 30)
- load 5.5 on 32 cores = 17% busy
- last resume message typed: 2026-12-23 21:35Z
- see also: wd_levels2.py (L2/L3 dead-man restart, cron */2) and wake_watchdog.py (L1 wake line): `tail code/lead_watchdog/lead_silence_wake.log`, `crontab -l | grep -E "lead_silence|wd_levels"`.
