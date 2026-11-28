# Josh: inverted-R addendum 5 - stop-limit entries (what MaxAlgo used), compared with the other order types

Josh, 28 Nov 19:11Z, verbatim: "it was stop limit orders in max algo but might not have been best"

(relay) Written by the relay (Claude), not typed by Josh, from here down. Research order only; addendum to 1908Z-1917Z. Include in WAVE 1.

ENTRY ORDER TYPES, each scored on the same signals so they can be compared like with like:
 a. STOP-LIMIT (MaxAlgo's): stop trigger at the signal bar's extreme / next brick level (+0, +1, +2 ticks), limit offset 0, 1, 2, 4 ticks beyond the trigger; fills only if price trades within the limit after the trigger (and after the order-arrival delay); unfilled = missed (report the missed trades and what they would have made: in fast markets the stop-limit is skipped, which is exactly the fast-renko problem);
 b. passive LIMIT (pull-back entries of 1913Z);
 c. STOP-MARKET (always fills, with slippage from the tape);
 d. MARKET at bar close.
Per book and per market-speed bucket: fill rate, slippage, income, max DD, full stops per 100 trades, missed-trade value. Name the best order type per book; if it is not the stop-limit, say what the stop-limit costs or saves.
