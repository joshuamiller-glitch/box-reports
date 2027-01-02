# LEAD WATCHDOG STATUS (rewritten every 5 min by code/lead_watchdog/lead_silence_wake.py, cron */5)

last run: 2027-01-02 02:55Z
- daily log: MORNING_20270102.md
- minutes since the last LEAD line: 9999 (fires at > 30)
- Claude Code alive in tmux b5: True
- agents (minutes since their newest file): EX-GATE 22758, EX-LON 4872, EX-NYPM 23572, W-OPS 25829 (fires at > 30)
- load 34.5 on 32 cores = 100% busy
- last resume message typed: 2027-01-02 02:40Z
- see also: wd_levels2.py (L2/L3 dead-man restart, cron */2) and wake_watchdog.py (L1 wake line): `tail code/lead_watchdog/lead_silence_wake.log`, `crontab -l | grep -E "lead_silence|wd_levels"`.
