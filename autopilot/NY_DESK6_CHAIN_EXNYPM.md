# NYPM before the half with the 6 desk-state inputs only (no range inputs; EX-NYPM, 13 Dec 2026): chain table (K10, exact per-step tables, three fixed training ends 2025-12 / 2026-03 / 2026-06, test months after each end; LOW / MEDIUM gain) against the full 13-input version
| action | 13 inputs LOW | 6 desk inputs LOW | 13 inputs MEDIUM | 6 desk inputs MEDIUM |
|---|---|---|---|---|
| cut two thirds | +20.8k / +25.3k / +29.1k | +5.4k / -1.2k / +15.0k | +17.9k / +8.0k / 0.0k | +30.8k / +17.7k / -2.1k |
| cut a third | +13.5k / +13.0k / +15.0k | +4.1k / +1.2k / +7.8k | +16.6k / +7.5k / +1.7k | +24.0k / +13.5k / -1.1k |
| cut half | +12.9k / +20.7k / +24.7k | +0.4k / +1.6k / +11.4k | +7.7k / +2.1k / -4.8k | +17.1k / +11.4k / -6.1k |
Reading: with the desk inputs only, the LOW effect largely disappears (the range inputs carried most of it); MEDIUM is positive in the first two ends but negative in the last, and MEDIUM was negative over the recent windows in every earlier replay. Flag files (3 actions x 3 ends) go to EX-GATE for the exact K15 replay (worst day first).
Causality of the 6 inputs: each uses only trades that entered before this entry and only the outcomes of trades already exited at the entry; recomputed from truncated data on 199 rows: max difference 0.0 (DS_pnl 6.7e-16).
