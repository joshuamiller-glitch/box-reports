# LEAD WATCHDOG STATUS (rewritten every 5 min by code/lead_watchdog/lead_silence_wake.py, cron */5)

last run: 2026-12-28 15:55Z
- daily log: MORNING_20261228.md
- minutes since the last LEAD line: 1005 (fires at > 30)
- Claude Code alive in tmux b5: True
- agents (minutes since their newest file): EX-GATE 16338, EX-LON 2668, EX-NYPM 17152, W-OPS 19409 (fires at > 30)
- load 18.0 on 32 cores = 56% busy
- last resume message typed: 2026-12-28 15:50Z
- see also: wd_levels2.py (L2/L3 dead-man restart, cron */2) and wake_watchdog.py (L1 wake line): `tail code/lead_watchdog/lead_silence_wake.log`, `crontab -l | grep -E "lead_silence|wd_levels"`.
