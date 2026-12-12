# EXGATE label manifest (v8 spot the loser, v7H/v8H history) 2026-12-12
Lead path: /mnt/l2/l2vast/_exgate_v157_lead/pm7/ ; serverC full per-second v8 and v7: /mnt/l2/l2vast/_exgate_v157/pm7/
- WEEKS_<Monday>_LABELS_v8G_<AS|NY|NP|LO>.parquet : v8, 53 weeks 2025-12-01..2026-12-07 (+1 extra week file), 5-second grid rows from the fill to the live exit (t_since_fill_s%5==0), float32, zstd. Columns = v7 + label_kind (cut_loser/take_runner/none), label_set.
- WEEKS_<Monday>_LABELS_v7H_<SES>.parquet and _v8H_ : history, 74 Mondays 2024-07-01..2025-11-24, same grid form.
- UPDATE 20:10Z: the four weeks 2025-11-03..11-24 are now BUILT for AS, NY, NP (202511 K10/KC10 runs done): history is complete, 74 Mondays x 4 sessions, no skips. (Nov 2025 trades come from the K10 cells run today; the other months from the cells as before.)
- Rule v8: full stop (final loss >= 0.9 x stop) -> exit_all at the last 5-s row within 0.25 stop of entry; runner that reached 0.5 T then returned to entry and finished < 0.5 T -> tighten at arm row, exit_all at last row before return; else hold.
