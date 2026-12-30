# LEAD WATCHDOG STATUS (rewritten every 5 min by code/lead_watchdog/lead_silence_wake.py, cron */5)

last run: 2026-12-30 15:45Z
- daily log: MORNING_20261230.md
- minutes since the last LEAD line: 9999 (fires at > 30)
- Claude Code alive in tmux b5: True
- agents (minutes since their newest file): EX-GATE 19208, EX-LON 1322, EX-NYPM 20022, W-OPS 22279 (fires at > 30)
- load 5.8 on 32 cores = 18% busy
- last resume message typed: 2026-12-30 15:35Z
- see also: wd_levels2.py (L2/L3 dead-man restart, cron */2) and wake_watchdog.py (L1 wake line): `tail code/lead_watchdog/lead_silence_wake.log`, `crontab -l | grep -E "lead_silence|wd_levels"`.
