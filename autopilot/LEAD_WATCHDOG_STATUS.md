# LEAD WATCHDOG STATUS (rewritten every 5 min by code/lead_watchdog/lead_silence_wake.py, cron */5)

last run: 2027-01-02 07:55Z
- daily log: MORNING_20270102.md
- minutes since the last LEAD line: 9999 (fires at > 30)
- Claude Code alive in tmux b5: True
- agents (minutes since their newest file): EX-GATE 23058, EX-LON 5172, EX-NYPM 23872, W-OPS 26129 (fires at > 30)
- load 26.1 on 32 cores = 82% busy
- last resume message typed: 2027-01-02 07:45Z
- see also: wd_levels2.py (L2/L3 dead-man restart, cron */2) and wake_watchdog.py (L1 wake line): `tail code/lead_watchdog/lead_silence_wake.log`, `crontab -l | grep -E "lead_silence|wd_levels"`.
