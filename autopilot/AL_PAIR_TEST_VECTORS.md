# AL PAIR TEST VECTORS AND THE REFERENCE STATE MACHINE (EX-LON, 12 Dec 2026; the relay codes against these; the same rows are in PAIR_SPEC_TEST_VECTORS.csv; spec = AL_PAIR_RULE_SPEC.md / AL_PAIR_RULE_SPEC_v2.md; times in UTC (ET shown: 18:00 ET = 23:00Z in winter); strict full stop = last exit price at least 0.9 R against the first entry price, counted ONCE at the final exit for the session of ENTRY; pause 30 min, count 3; R: KO-FIB 30, KO-RVWB 60, AS-PNF 45, AS-RSI 60, KO-FADE 60, AS-FADE 45; the two lots columns use the EX-GATE order (half, then the older sizer) and the v159 order (older sizer, then the half): they are IDENTICAL on every row because both steps are the same x0.5 with round half up (the order matters only if an older sizer is not a plain half)).

## THE REFERENCE STATE MACHINE (40 lines, Python; whole seconds; inside one second SIGNALS ARE PROCESSED BEFORE EXITS)
```
import json, math
from datetime import datetime, timezone, timedelta
from zoneinfo import ZoneInfo
ET = ZoneInfo('America/New_York')
CLUSTER = {'KO-FIB': 30, 'KO-RVWB': 60, 'AS-PNF': 45, 'AS-RSI': 60, 'KO-FADE': 60, 'AS-FADE': 45}   # book: stop R in points
def sess_key(t):                       # ET calendar day of (time - 18 h); t = UTC datetime
    return (t.astimezone(ET) - timedelta(hours=18)).date().isoformat()
def rhu(x): return max(1, math.floor(x + 0.5))
class Pair:
    def __init__(self, arm=3, pause_min=30, path=None):
        self.arm, self.pause, self.path, self.st = arm, pause_min * 60, path, {}
        if path:
            try: self.st = json.load(open(path))
            except Exception: self.st = {}
    def _s(self, k): return self.st.setdefault(k, {'count': 0, 'last_stop': None})
    def _save(self):
        if self.path: json.dump(self.st, open(self.path, 'w'))
    def exit(self, t, book, session_entry, side, first_entry, last_exit):    # t: UTC datetime of the FINAL exit
        R = CLUSTER[book]; against = side * (first_entry - last_exit)          # points against, last exit vs first entry
        s = self._s(session_entry)
        if against >= 0.9 * R:
            s['count'] += 1; s['last_stop'] = int(t.timestamp()); self._save()   # counted ONCE, at the final exit, for the entry session
        return s['count']
    def signal(self, t, book, lots_after_sizers_before_half, older_half=False):
        s = self._s(sess_key(t)); sec = int(t.timestamp())                       # whole second of the signal
        pause_on = (self.pause > 0 and s['count'] >= self.arm and s['last_stop'] is not None and s['last_stop'] <= sec < s['last_stop'] + self.pause)
        if pause_on: return {'count': s['count'], 'blocked': True, 'lots_half_first': 0, 'lots_half_last': 0}
        half = s['count'] >= self.arm
        L = lots_after_sizers_before_half                                       # lots after plan -> cap -> clip (older sizer NOT yet applied)
        a = rhu(L * 0.5) if half else L                                          # EX-GATE order: half, then the older sizer
        a = rhu(a * 0.5) if older_half else a
        b = rhu(L * 0.5) if older_half else L                                    # v159 order: older sizer, then the half
        b = rhu(b * 0.5) if half else b
        return {'count': s['count'], 'blocked': False, 'lots_half_first': a, 'lots_half_last': b}
# RULE OF TIME ORDER (whole seconds): process events by second; inside one second SIGNALS BEFORE EXITS (an exit in the same second does not count for the signal).
def run(events, **kw):
    P = Pair(**kw); out = []
    for e in sorted(events, key=lambda e: (int(e['t'].timestamp()), 0 if e['kind'] == 'signal' else 1)):
        out.append(P.signal(e['t'], e['book'], e['lots'], e.get('older', False)) if e['kind'] == 'signal' else {'count': P.exit(e['t'], e['book'], e['session_entry'], e['side'], e['first'], e['last'])})
    return out
```

## THE VECTORS (each row: events in order; the machine output = count after, blocked, lots out)
| vector | step | event | UTC | ET | book | side | entry session | first entry | last exit | lots before half | older sizer half | count after | blocked | lots out (half then older) | lots out (older then half) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| **V1** | | two strict stops only: a signal 5 min later is NOT halved and NOT blocked | | | | | | | | | | | | | |
| V1 | 1 | exit | 2026-12-14 01:10:00 | 20:10:00 | KO-FIB | 1 | 2026-12-13 | 30000.0 | 29970.0 |  |  | 1 |  |  |  |
| V1 | 2 | exit | 2026-12-14 01:20:00 | 20:20:00 | KO-RVWB | 1 | 2026-12-13 | 30000.0 | 29940.0 |  |  | 2 |  |  |  |
| V1 | 3 | signal | 2026-12-14 01:25:00 | 20:25:00 | AS-RSI |  |  |  |  | 8 | 0 | 2 | 0 | 8 | 8 |
| **V2** | | three strict stops (last exit 01:30:00Z): signals 29:59 / 30:00 / 30:01 after the 3rd stop: 02:00:00 is the pause end: blocked while stop_exit <= signal < stop_exit + 1800 | | | | | | | | | | | | | |
| V2 | 1 | exit | 2026-12-14 01:10:00 | 20:10:00 | KO-FIB | 1 | 2026-12-13 | 30000.0 | 29970.0 |  |  | 1 |  |  |  |
| V2 | 2 | exit | 2026-12-14 01:20:00 | 20:20:00 | KO-RVWB | 1 | 2026-12-13 | 30000.0 | 29940.0 |  |  | 2 |  |  |  |
| V2 | 3 | exit | 2026-12-14 01:30:00 | 20:30:00 | AS-PNF | 1 | 2026-12-13 | 30000.0 | 29955.0 |  |  | 3 |  |  |  |
| V2 | 4 | signal | 2026-12-14 01:59:59 | 20:59:59 | KO-FIB |  |  |  |  | 16 | 0 | 3 | 1 | 0 | 0 |
| V2 | 5 | signal | 2026-12-14 02:00:00 | 21:00:00 | KO-FIB |  |  |  |  | 16 | 0 | 3 | 0 | 8 | 8 |
| V2 | 6 | signal | 2026-12-14 02:00:01 | 21:00:01 | KO-FIB |  |  |  |  | 16 | 0 | 3 | 0 | 8 | 8 |
| **V3** | | the 3rd stop and a signal in the SAME second (01:30:00Z): the stop does NOT count for that signal (count 2 at the signal: taken, no half) | | | | | | | | | | | | | |
| V3 | 1 | exit | 2026-12-14 01:10:00 | 20:10:00 | KO-FIB | 1 | 2026-12-13 | 30000.0 | 29970.0 |  |  | 1 |  |  |  |
| V3 | 2 | exit | 2026-12-14 01:20:00 | 20:20:00 | KO-RVWB | 1 | 2026-12-13 | 30000.0 | 29940.0 |  |  | 2 |  |  |  |
| V3 | 3 | signal | 2026-12-14 01:30:00 | 20:30:00 | AS-RSI |  |  |  |  | 8 | 0 | 2 | 0 | 8 | 8 |
| V3 | 4 | exit | 2026-12-14 01:30:00 | 20:30:00 | AS-PNF | 1 | 2026-12-13 | 30000.0 | 29955.0 |  |  | 3 |  |  |  |
| **V4** | | a 4th strict stop INSIDE the pause restarts the clock: 3rd stop 01:30:00Z, 4th 01:45:00Z: a signal at 02:14:00Z (29 min after the 4th) is BLOCKED, one at 02:15:00Z is taken at half | | | | | | | | | | | | | |
| V4 | 1 | exit | 2026-12-14 01:10:00 | 20:10:00 | KO-FIB | 1 | 2026-12-13 | 30000.0 | 29970.0 |  |  | 1 |  |  |  |
| V4 | 2 | exit | 2026-12-14 01:20:00 | 20:20:00 | KO-RVWB | 1 | 2026-12-13 | 30000.0 | 29940.0 |  |  | 2 |  |  |  |
| V4 | 3 | exit | 2026-12-14 01:30:00 | 20:30:00 | AS-PNF | 1 | 2026-12-13 | 30000.0 | 29955.0 |  |  | 3 |  |  |  |
| V4 | 4 | exit | 2026-12-14 01:45:00 | 20:45:00 | AS-RSI | 1 | 2026-12-13 | 30000.0 | 29940.0 |  |  | 4 |  |  |  |
| V4 | 5 | signal | 2026-12-14 02:14:00 | 21:14:00 | KO-FADE |  |  |  |  | 3 | 0 | 4 | 1 | 0 | 0 |
| V4 | 6 | signal | 2026-12-14 02:15:00 | 21:15:00 | KO-FADE |  |  |  |  | 3 | 0 | 4 | 0 | 2 | 2 |
| **V5** | | a Cut at -0.75 R (KO-RVWB R 60: 45 points against) does NOT count: two strict stops + a Cut = count 2 | | | | | | | | | | | | | |
| V5 | 1 | exit | 2026-12-14 01:10:00 | 20:10:00 | KO-FIB | 1 | 2026-12-13 | 30000.0 | 29970.0 |  |  | 1 |  |  |  |
| V5 | 2 | exit | 2026-12-14 01:20:00 | 20:20:00 | KO-FIB | 1 | 2026-12-13 | 30000.0 | 29970.0 |  |  | 2 |  |  |  |
| V5 | 3 | exit | 2026-12-14 01:25:00 | 20:25:00 | KO-RVWB | 1 | 2026-12-13 | 30000.0 | 29955.0 |  |  | 2 |  |  |  |
| V5 | 4 | signal | 2026-12-14 01:40:00 | 20:40:00 | AS-PNF |  |  |  |  | 11 | 0 | 2 | 0 | 11 | 11 |
| **V6** | | a trade that sold half earlier and then stopped at exactly -0.9 R (54 points against, R 60) counts ONCE at the final exit; one at -0.89 R (53.4) does not | | | | | | | | | | | | | |
| V6 | 1 | exit | 2026-12-14 01:10:00 | 20:10:00 | KO-RVWB | 1 | 2026-12-13 | 30000.0 | 29946.0 |  |  | 1 |  |  |  |
| V6 | 2 | exit | 2026-12-14 01:20:00 | 20:20:00 | KO-RVWB | 1 | 2026-12-13 | 30000.0 | 29946.6 |  |  | 1 |  |  |  |
| V6 | 3 | exit | 2026-12-14 01:30:00 | 20:30:00 | AS-RSI | 1 | 2026-12-13 | 30000.0 | 29946.0 |  |  | 2 |  |  |  |
| V6 | 4 | exit | 2026-12-14 01:35:00 | 20:35:00 | AS-PNF | 1 | 2026-12-13 | 30000.0 | 29955.0 |  |  | 3 |  |  |  |
| V6 | 5 | signal | 2026-12-14 01:36:00 | 20:36:00 | KO-FIB |  |  |  |  | 16 | 0 | 3 | 1 | 0 | 0 |
| **V7** | | session roll: a trade ENTERED in the old session (key 2026-12-13) stops at 23:05Z on 14 Dec (18:05 ET = the NEW session): it counts for the OLD key only; the new session (key 2026-12-14) stays at 0 | | | | | | | | | | | | | |
| V7 | 1 | exit | 2026-12-14 23:05:00 | 18:05:00 | KO-FIB | 1 | 2026-12-13 | 30000.0 | 29970.0 |  |  | 1 |  |  |  |
| V7 | 2 | signal | 2026-12-14 23:10:00 | 18:10:00 | KO-FIB |  |  |  |  | 16 | 0 | 0 | 0 | 16 | 16 |
| **V8** | | half rounding (3 stops, signals after the pause): 1 lot -> 1 (round half up of 0.5 = 1, min 1); 3 -> 2; 5 -> 3; 16 -> 8; 11 -> 6 | | | | | | | | | | | | | |
| V8 | 1 | exit | 2026-12-14 01:10:00 | 20:10:00 | KO-FIB | 1 | 2026-12-13 | 30000.0 | 29970.0 |  |  | 1 |  |  |  |
| V8 | 2 | exit | 2026-12-14 01:20:00 | 20:20:00 | KO-RVWB | 1 | 2026-12-13 | 30000.0 | 29940.0 |  |  | 2 |  |  |  |
| V8 | 3 | exit | 2026-12-14 01:30:00 | 20:30:00 | AS-PNF | 1 | 2026-12-13 | 30000.0 | 29955.0 |  |  | 3 |  |  |  |
| V8 | 4 | signal | 2026-12-14 02:30:00 | 21:30:00 | KO-FIB |  |  |  |  | 1 | 0 | 3 | 0 | 1 | 1 |
| V8 | 5 | signal | 2026-12-14 02:30:00 | 21:30:00 | KO-FIB |  |  |  |  | 3 | 0 | 3 | 0 | 2 | 2 |
| V8 | 6 | signal | 2026-12-14 02:30:00 | 21:30:00 | KO-FIB |  |  |  |  | 5 | 0 | 3 | 0 | 3 | 3 |
| V8 | 7 | signal | 2026-12-14 02:30:00 | 21:30:00 | KO-FIB |  |  |  |  | 16 | 0 | 3 | 0 | 8 | 8 |
| V8 | 8 | signal | 2026-12-14 02:30:00 | 21:30:00 | KO-FIB |  |  |  |  | 11 | 0 | 3 | 0 | 6 | 6 |
| **V9** | | order variants with an older sizer that also halves (choppy-market half): both orders give the SAME lots (the same rounding twice) | | | | | | | | | | | | | |
| V9 | 1 | exit | 2026-12-14 01:10:00 | 20:10:00 | KO-FIB | 1 | 2026-12-13 | 30000.0 | 29970.0 |  |  | 1 |  |  |  |
| V9 | 2 | exit | 2026-12-14 01:20:00 | 20:20:00 | KO-RVWB | 1 | 2026-12-13 | 30000.0 | 29940.0 |  |  | 2 |  |  |  |
| V9 | 3 | exit | 2026-12-14 01:30:00 | 20:30:00 | AS-PNF | 1 | 2026-12-13 | 30000.0 | 29955.0 |  |  | 3 |  |  |  |
| V9 | 4 | signal | 2026-12-14 02:30:00 | 21:30:00 | KO-FIB |  |  |  |  | 1 | 1 | 3 | 0 | 1 | 1 |
| V9 | 5 | signal | 2026-12-14 02:30:00 | 21:30:00 | KO-FIB |  |  |  |  | 3 | 1 | 3 | 0 | 1 | 1 |
| V9 | 6 | signal | 2026-12-14 02:30:00 | 21:30:00 | KO-FIB |  |  |  |  | 5 | 1 | 3 | 0 | 2 | 2 |
| V9 | 7 | signal | 2026-12-14 02:30:00 | 21:30:00 | KO-FIB |  |  |  |  | 9 | 1 | 3 | 0 | 3 | 3 |
| V9 | 8 | signal | 2026-12-14 02:30:00 | 21:30:00 | KO-FIB |  |  |  |  | 16 | 1 | 3 | 0 | 4 | 4 |
| V9 | 9 | signal | 2026-12-14 02:30:00 | 21:30:00 | KO-FIB |  |  |  |  | 11 | 1 | 3 | 0 | 3 | 3 |
| **V10** | | the half applies to every later entry after the pause (count stays >= 3): signals at 02:00:00 and 03:30:00 both at half | | | | | | | | | | | | | |
| V10 | 1 | exit | 2026-12-14 01:10:00 | 20:10:00 | KO-FIB | 1 | 2026-12-13 | 30000.0 | 29970.0 |  |  | 1 |  |  |  |
| V10 | 2 | exit | 2026-12-14 01:20:00 | 20:20:00 | KO-RVWB | 1 | 2026-12-13 | 30000.0 | 29940.0 |  |  | 2 |  |  |  |
| V10 | 3 | exit | 2026-12-14 01:30:00 | 20:30:00 | AS-PNF | 1 | 2026-12-13 | 30000.0 | 29955.0 |  |  | 3 |  |  |  |
| V10 | 4 | signal | 2026-12-14 02:00:00 | 21:00:00 | AS-RSI |  |  |  |  | 8 | 0 | 3 | 0 | 4 | 4 |
| V10 | 5 | signal | 2026-12-14 03:30:00 | 22:30:00 | AS-FADE |  |  |  |  | 3 | 0 | 3 | 0 | 2 | 2 |
| **V11** | | a stop of the OLD session after the roll does not arm the new session, and the new session counts its own: 3 new-session stops arm it | | | | | | | | | | | | | |
| V11 | 1 | exit | 2026-12-14 23:05:00 | 18:05:00 | KO-FIB | 1 | 2026-12-13 | 30000.0 | 29970.0 |  |  | 1 |  |  |  |
| V11 | 2 | exit | 2026-12-15 00:10:00 | 19:10:00 | KO-FIB | 1 | 2026-12-14 | 30000.0 | 29970.0 |  |  | 1 |  |  |  |
| V11 | 3 | exit | 2026-12-15 00:20:00 | 19:20:00 | AS-PNF | 1 | 2026-12-14 | 30000.0 | 29955.0 |  |  | 2 |  |  |  |
| V11 | 4 | exit | 2026-12-15 00:30:00 | 19:30:00 | AS-RSI | 1 | 2026-12-14 | 30000.0 | 29940.0 |  |  | 3 |  |  |  |
| V11 | 5 | signal | 2026-12-15 00:45:00 | 19:45:00 | KO-FADE |  |  |  |  | 3 | 0 | 3 | 1 | 0 | 0 |
| V11 | 6 | signal | 2026-12-15 01:05:00 | 20:05:00 | KO-FADE |  |  |  |  | 3 | 0 | 3 | 0 | 2 | 2 |
| **V12** | | RESTART mid-pause (3rd stop 01:30:00Z, signal 01:50:00Z = 20 min after): WITH the state file the signal is BLOCKED (count 3 restored); WITHOUT it the count restarts at 0: not blocked, full lots, restart = yes (under-armed) | | | | | | | | | | | | | |
| V12 | 1 | signal | 2026-12-14 01:50:00 | 20:50:00 | KO-FIB |  |  |  |  | 16 |  | 3 | 1 | 0 | 0 |
| **V12** | | (same signal, NO state file) | | | | | | | | | | | | | |
| V12 | 2 | signal | 2026-12-14 01:50:00 | 20:50:00 | KO-FIB |  |  |  |  | 16 |  | 0 | 0 | 16 | 16 |
HAND CHECKS: V2: stop exit 01:30:00Z, pause end 02:00:00Z: a signal at 01:59:59Z is blocked, at 02:00:00Z and 02:00:01Z allowed at half (16 -> 8); V3: the stop in the same second as the signal does not count for it (count 2 at the signal: full lots 8), the count is 3 afterwards; V4: 4th stop at 01:45:00Z restarts the clock: pause end 02:15:00Z: 02:14:00Z blocked, 02:15:00Z allowed (3 lots -> 2); V5: a Cut at -0.75 R (45 points of 60) is not a strict stop; V6: -0.9 R exactly (54 of 60) counts, -0.89 R (53.4) does not; the exit counts once; V7 / V11: the old-session trade stopping at 23:05Z (18:05 ET) increments the OLD key 2026-12-13 only; V8: half of 1 -> 1, 3 -> 2, 5 -> 3, 11 -> 6, 16 -> 8; V9: with an older plain half the lots are 1, 1, 2, 3 (9), 4 (16), 3 (11), the same in both orders; V12: restart mid-pause with the state file the signal is blocked (count 3 restored), without it count 0 and the full 16 lots (restart = yes, under-armed).
