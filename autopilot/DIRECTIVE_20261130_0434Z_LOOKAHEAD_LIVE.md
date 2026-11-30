# Look-ahead check on the LIVE regular books (priority)

Written by the relay (Claude), not typed by Josh. Research only.

(relay) IRX_LOOKAHEAD_PROFILE.md found that roll back-adjusted prices fed into a 1-point bucket quantiser make profile signals depend on later rolls, and that trig_manual_volprofile shares the broken code but had no cell in the test set. Josh's standing rule: "code exactly as tested"; a live book whose tested signals cannot be reproduced on live prices is not what was tested.

1. Run the same prefix test (30 / 60 / 85%) on every regular book in the live build, each on its own row and trigger, and state STANDS or BROKEN per book with the number of differing signals: AS-NR7 (Lb0e6dfa3), AS-RSI (L385f4f2e.J502), AS-PNF (L9c2622b0), NY-FIB, NY-VA, NY-NODE, NY-OFI, LO-CRUDE, LO-IMB, LO-BOND, NP-BOND, NP-DOW. NY-VA and NY-NODE first (value area / profile node books).
2. List every trigger module, level helper or layer input in the registry that takes back-adjusted prices into a quantiser, a rounding, a fixed-price grid or a bucket (profiles, point-and-figure boxes, renko bricks, round-number levels, pivots, VWAP lines), and say for each whether live unadjusted prices reproduce it.
3. For any live book that is BROKEN: re-score it on unadjusted (or forward-only adjusted) prices, exact engine, joint with its session set, and report net / worst week / drawdown against the row in use. Verdict from the joint row.
4. One LEAD TO JOSH line with the per-book table as soon as item 1 is done.
