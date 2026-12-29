# LEAD WATCHDOG STATUS (rewritten every 5 min by code/lead_watchdog/lead_silence_wake.py, cron */5)

last run: 2026-12-29 16:10Z
- daily log: MORNING_20261229.md
- minutes since the last LEAD line: 9999 (fires at > 30)
- Claude Code alive in tmux b5: True
- agents (minutes since their newest file): EX-GATE 17793, EX-LON 4123, EX-NYPM 18607, W-OPS 20864 (fires at > 30)
- load 16.9 on 32 cores = 53% busy
- last resume message typed: 2026-12-29 16:00Z
- see also: wd_levels2.py (L2/L3 dead-man restart, cron */2) and wake_watchdog.py (L1 wake line): `tail code/lead_watchdog/lead_silence_wake.log`, `crontab -l | grep -E "lead_silence|wd_levels"`.
