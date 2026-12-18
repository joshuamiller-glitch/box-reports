# LEAD WATCHDOG STATUS (rewritten every 5 min by code/lead_watchdog/lead_silence_wake.py, cron */5)

last run: 2026-12-18 13:00Z
- daily log: MORNING_20261218.md
- minutes since the last LEAD line: 5 (fires at > 30)
- Claude Code alive in tmux b5: True
- agents (minutes since their newest file): EX-GATE 1763, EX-LON 2570, EX-NYPM 2577, W-OPS 4834 (fires at > 30)
- load 13.9 on 32 cores = 44% busy
- last resume message typed: 2026-12-18 12:55Z
- see also: wd_levels2.py (L2/L3 dead-man restart, cron */2) and wake_watchdog.py (L1 wake line): `tail code/lead_watchdog/lead_silence_wake.log`, `crontab -l | grep -E "lead_silence|wd_levels"`.
