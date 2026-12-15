# NY odds v3 packs: what the packs DO, per trade, on wall-second counters (EX-NYPM, 15 Dec 2026)

Description from out-of-fold odds, carried forward to every wall second (carry-forward), run counters reset on gaps, K = 5 wall seconds. Odds above the state baseline; no income claim; no engine replay. Pooled thresholds apply (EX-GATE per-fold files not yet used).

## NY PM odds v3 (stop side only; keep side disabled because no member beats the state on m_rest)

TOP LINE: on NY PM the stop side acts on EVERY trade at second 5 (the first second the K run can complete): 29.4% get stop_entry, 42.5% tighten_2, 28.0% tighten_1 (2,608 trades). It is a state-driven opening posture, not a per-trade warning. The members add little over the state at this horizon.

| first stop order per trade | share of trades | median second | median open R at the order | before the fixed half level |
|---|---|---|---|---|
| stop_entry | 29.4% | 5 | +0.04 | 99.1% |
| tighten_2 (-0.25 R) | 42.5% | 5 | 0.00 | 100% |
| tighten_1 (-0.5 R) | 28.0% | 5 | -0.03 | 100% |

OPPOSITE-RISK row (what the order costs): of the trades with a stop_entry order (stop_entry is offered only while the open result is above entry),

- 91.9% returned to entry afterwards (the order would be hit); 8.1% never returned.
- Of those, 54.7% of the ordered trades would otherwise have reached the half level; 31.5% would have reached the Target (bare trades overall: 25.9% reach the Target, 26.7% end at the stop).
- 34.8% were protected (the bare trade ended at its stop).
- tighten_2: 64.1% returned to -0.25 R; 17.8% of the ordered trades would have reached the half level, 7.9% the Target, 15.6% protected (bare ended at stop).
- tighten_1: 56.7% returned to -0.5 R; 11.7% would have reached the half level, 8.1% the Target, 30.6% protected.

Reading: stop_entry is the expensive one (it would scratch about 55% of trades that otherwise reach the half level for 35% protection). The orders land before the fixed half level on 99 to 100% of trades because they land at second 5.
Stop-outs reduced or closed first: not separable here (the order is at second 5 on every trade); see the ladder pages for per-rung timing before the stop.
Target trades: touched by an order on all of them (the stop moves on every trade); the Target is lost only where the tightened stop is hit first (rows above).
Source: /tmp/rb/wb/beh_stop_NP.json (full numbers); pack /tmp/rb/bundles/bundle_every_second_NP_manage_odds_v3b/.

## SANITY LINE (order 0155Z): firings per 100 TRADES (first order per trade, wall-second counters, K = 5)

| pack | action | per 100 trades |
|---|---|---|
| NY PM odds v3 (stop side) | stop_entry / tighten_2 / tighten_1 | 29 / 42 / 28 = 100 of 100 trades get a stop order, at second 5 |
| NY AM odds v3 (stop side, keep ignored) | stop_entry / tighten_2 / tighten_1 | 2 / 65 / 33 = 100 of 100 trades, at second 5 |
| NY AM odds v3b (keep ACTING, formula mode) LOW | any reduction / CLOSE | 100 / 96 per 100 trades; first close at median second 3 |
| NY AM odds v3b MEDIUM | any reduction / CLOSE | 100 / 98 per 100 trades |
| NY AM odds v3b HIGH | any reduction / CLOSE | 100 / 99 per 100 trades |

Verdict: the NY AM formula keep acts on nearly every trade (closes 96 to 99 per 100 at median second 3, including 92 to 99% of Target trades before the Target): it is the broken-pack signature. It is the formula CANDIDATE only and stays OUT of the ship list. The stop-side orders in both sessions are a state-driven opening posture on every trade (a stop tighter than the original from second 5); that is how the stop side works in these packs, not a per-trade warning, and the live record will show whether it earns its place.
Recent six months (966 trades) read the same as pooled (4,245). NY AM stop side, opposite risk (information, not extended): stop_entry 2.2% of trades (65% returned to entry); tighten_2 64.6% (62% returned to -0.25 R; 26.5% of ordered would have reached half); tighten_1 33.1% (57% returned; 18% would have reached half).
Source: /tmp/rb/wb/beh_stop_NP.json, beh_stop_NY.json, beh_keep_NY.json.
