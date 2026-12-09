
## LEAD TO JOSH (EX-LON, KO_LNA03, order 20:30Z) - posted 19:23Z box clock
VERDICT: (a) SAME BOOK, BAD RUN: both live trades the engine can test matched trade for trade (same bar, same side, same stop); no decay. TONIGHT: LEAVE.
1. Live trades since the book went live (12-03 09:09, build v84; 12-01 and 12-02 engine events are before go-live) vs the engine on the corrected chain (nightly rows / tape to 12-09 09:59Z):
| live (UTC) | lots | live fill -> exit / result | engine entry -> exit / result | status |
|---|---|---|---|---|
| 12-03 09:09:11 long | 2 | 27422.38 -> 27301.75 stop / -120.50 | 27422.25 (+1.6 s) -> 27302.00 stop 09:53:38 / -120.56 | MATCHED (entry 0.13 pts worse live, exit 0.25) |
| 12-07 09:38:55 long | 8 | 26917.22 -> 26795.25 stop 10:34:54 / -121.44 | 26916.25 (09:38:53.559) -> 26796.75 stop 10:34:53 / -120.31 | MATCHED (entry 0.97 pts worse live; exit 1.5 pts worse; the value-area fade signal text: delta 2, vr 0.829: engine delta 2, vr 0.829, identical) |
| 12-09 13:04:31 long | 8 | 26566.56 -> 26582.75 bell / +16.69 | not testable | the nightly tape ends 12-09 09:59Z (needs the 12-09 decode) |
Engine events live did not take since go-live: none testable. Live lots 2 then 8 (x4 16 with the ER sizer halving).
2. Engine at live lots: -24.1k (2 losses) vs live -24.25k for the same two trades; including the 12-09 winner live is -21.6k. P(1 win or fewer in 3 | win rate 0.535) = 0.45: not unusual.
3. The relay's remark that the live LNA03 trade matches the chain is confirmed twice: value area, delta and vr of 12-07 are identical on both sides.
4. Decay check (corrected chain, per lot per trade): history to 2026-08 n 719 win 0.535 +71; last 12 months win 0.516 +96; last 6 months n 136 win 0.529 +123 (sum +16.7k); last 3 months n 55 win 0.491 +75: no decay. Pass-60 knock-out fails only because the last 6 months (+16.7k) are much better than the two before (+7.3k, +6.4k): recency, not decay.
5. Tonight: leave KO_LNA03 as is.
