# LEAD WATCHDOG STATUS (rewritten every 5 min by code/lead_watchdog/lead_silence_wake.py, cron */5)

last run: 2026-12-28 15:30Z
- daily log: MORNING_20261228.md
- minutes since the last LEAD line: 980 (fires at > 30)
- Claude Code alive in tmux b5: True
- agents (minutes since their newest file): EX-GATE 16313, EX-LON 2643, EX-NYPM 17127, W-OPS 19384 (fires at > 30)
- load 3.3 on 32 cores = 10% busy
- last resume message typed: 2026-12-28 15:20Z
- see also: wd_levels2.py (L2/L3 dead-man restart, cron */2) and wake_watchdog.py (L1 wake line): `tail code/lead_watchdog/lead_silence_wake.log`, `crontab -l | grep -E "lead_silence|wd_levels"`.
