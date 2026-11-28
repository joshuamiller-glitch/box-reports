# Josh: the live build has L2 (depth), not L3 (order by order) - re-score the book-based pieces on L2-only inputs

Josh, 28 Nov 23:06Z, verbatim: "we have L2 - just not l3 is that ok? i can get databento l3"

(relay) Written by the relay (Claude), not typed by Josh, from here down. Research order only. Nothing is bought by this order.

The live strategy (NinjaTrader) receives trades, top of book and price-level depth (L2: size per price level, add / update / remove per level). It does NOT receive order-by-order messages. So:
1. For every inverted-R candidate and every management key that uses the book (IR_NY07 trig_book_cancel on bmsg bars, IR_NY10 on t3_bmsgq bars, any bmsg / bmsgq / book-cancel / refill / sweep / queue input; keys sup3, swp, abs3): state per book and key: NEEDS L3 or L2 IS ENOUGH.
2. For those that need L3: build the nearest L2-only version (bars counted on price-level depth updates instead of order messages; cancel ratio = level size reductions not explained by trades at that level; sweeps from trades + level depletion) and re-score it with the same gates. Report the L3 result, the L2-only result and the gap, slippage in its own column.
3. Name the books and keys whose edge survives on L2 only (these can go into the build) and those that truly need L3, with what the L3 version adds in $ and drawdown: that is the number Josh needs to decide whether a live order-by-order feed is worth adding. Put the feed question (what data, live not historical) in QUESTIONS_FOR_JOSH.md; buy nothing.
4. Until this is answered the relay will not code a book that needs L3.
