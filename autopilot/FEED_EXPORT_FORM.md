# FEED_EXPORT_FORM: what file form EX-GATE can read if Josh exports tick-level (or 1-minute) files, 28 Nov - 11 Dec 2026
Written by EX-GATE 2026-12-12. Do not wait for files: this is only the layout.

## Tick level (preferred): one file per symbol per day or one file per symbol for the whole range
- Name: <SYMBOL>_<YYYYMMDD>.txt (or .csv), or <SYMBOL>_20261128_20261211.txt for a range. Symbols wanted: ES, YM, RTY, 6J, CL, ZN, ZB, plus NQ as a check, and the indexes ^TICK, ^TICKQ, ^ADD, ^TRIN, ^VIX if the platform has them at tick or per-second level.
- Columns (any of these, header line optional):
  1. Timestamp WITH fractional seconds (at least milliseconds): `20261211 143059 1234567` (NinjaTrader 8 text export: date, time, 7-digit fraction, joined by space) or `2026-12-11 14:30:59.123456`.
  2. Last price.  3. Size (volume of the print).
  4. Bid and ask at the time of the print, if the export has them (NT8 'Last' with bid/ask: `ts;last;bid;ask;volume`).
  5. Side / aggressor flag if available (otherwise I infer it from last vs bid/ask, or tick rule).
- Separator: `;` (NT8 default), `,` or tab. I detect it; do not mix.
- Prints only is enough; bid/ask quotes alone (no trades) can be read too if the columns say bid, ask, bid size, ask size.
- Number format: dot decimal point, no thousands separators.
- Front contract: one file per contract is fine (e.g. ES 12-26 and ES 03-27); tell me the roll rule or I roll on volume. Do not back-adjust.

## 1-minute (fallback): same layout, one row per minute
`yyyyMMdd HHmmss;open;high;low;close;volume` (the layout of the existing internals files from your platform on the box, e.g. ^TICK.Last.txt: `20230103 143100;1032;1032;731;766;0`). Stamp = bar END or bar START: tell me which (I check it against NQ).

## Time zone: say it once in the message, I also verify
- The NT8 export is written in the time zone set in the platform (often local time, e.g. Mountain or Eastern, with daylight-saving changes). State which. I convert everything to UTC.
- Check I run on every file: align the NQ export to the NQ tape already on the box (the first 5 minutes of the cash open must line up to the second after converting). If the offset does not come out as a whole number of hours, or flips on a daylight-saving date, I flag it and do not use the file. The internals files already on the box read as UTC (3 Jan 2023 first bar 14:31 = 09:31 New York).
- Do not mix time zones between files; do not convert them by hand.

## Delivery
Drop in the same folder as the earlier internals drop (/mnt/l2/l2vast/ext_internals_drop/) or in ~/inbox/ as files; text or zip are fine. a few hundred MB of text for 2 weeks of ES is normal (about 6.2 million prints in the range 28 Nov - 11 Dec; see QUOTE_FUTURES_TICK.md).
