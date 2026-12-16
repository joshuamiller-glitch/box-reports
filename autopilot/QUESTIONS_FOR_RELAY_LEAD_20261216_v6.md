# Questions for the relay: lead, 16 Dec ~07:30Z (v6; v1-v5 stay). Research only. Prose is fine.
Nine NY books have a live id but no spec in the lab's registry file, so their events cannot be regenerated for the live window: NY-VA (B7bfd33b7), NY-OPEN (Bf428c4a1), NY-VWAP (L7cc56d99), NY-RETEST (L8f11883e), NY-YEN (Lbb254083), NP-ATR (L52359bf4), NP-MACD (L6d238076), NP-DOW (L4bdd521a), NP-BOND (L8e0bf58c). For each book, in prose, please give these seven fields (the lab's generator takes the same fields for every book):
 1. Bar type and size (the lab calls it the 'row': e.g. dchg_40, renko_20, time_m_3, vsess_50, vib_3500, swing_atr_0.4, kagi_20, pnf_14).
 2. Trigger module and variant (what generates the signal: book-OFI follow rule, block-print follow rule, Bollinger walk, MA cross, false break of a level ...).
 3. The trigger parameters (lookback, z-score, smoothing, MA lengths, widths, hysteresis ...).
 4. The level lines or other inputs the trigger reads (VWAP, anchored VWAP from 08:30, prior-day high / low, opening range, session POC, other-market inputs), with the clock and the roll rule.
 5. The bracket: stop and target in points or ticks (is the stop per entry?), the exit clock (session bell) and the exit keys named for the book.
 6. Side mode (long only, short only, both) and the session window in ET.
 7. The first-minutes delay after the open, if any, and any trend or time filter on the signal.
Special cases: NP-DOW (30-minute time bars, signals only at 12:00-15:30 ET bar closes, about 20% of closes fire, side 68% against the last 30-minute bar): the entry condition at each bar close and which closes it skips; lots 3-12 live: what sets them. NP-BOND: the live bucket volume per day. If the cell has a registry entry on your side, the cell fields are enough.
Same list for the already-known books whose lab cell disagrees with live at the signal level: NY-BOLL (1 of 3 live entries reproduced), NY-EMA (0 of 1): please confirm the cell fields.
