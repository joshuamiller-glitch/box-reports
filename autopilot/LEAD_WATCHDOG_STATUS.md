# LEAD WATCHDOG STATUS (rewritten every 5 min by code/lead_watchdog/lead_silence_wake.py, cron */5)

last run: 2026-12-23 12:55Z
- daily log: MORNING_20261223.md
- minutes since the last LEAD line: 30 (fires at > 30)
- Claude Code alive in tmux b5: True
- agents (minutes since their newest file): EX-GATE 8958, EX-LON 9765, EX-NYPM 9772, W-OPS 12029 (fires at > 30)
- load 6.9 on 32 cores = 22% busy
- last resume message typed: 2026-12-23 12:40Z
- see also: wd_levels2.py (L2/L3 dead-man restart, cron */2) and wake_watchdog.py (L1 wake line): `tail code/lead_watchdog/lead_silence_wake.log`, `crontab -l | grep -E "lead_silence|wd_levels"`.
