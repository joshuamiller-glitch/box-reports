# SET LIST (W-OPS, draft for 02:00Z, written 01:05Z box clock; research only; the relay reports, Josh decides). 22 built sets in two bundles + the sets not built. Evidence = exact-trained on EX-GATE K10 per-step tables, rolling unseen months (K10 dollars); 'no exact flag row' = EX-GATE has not replayed this set's flags in the exact engine. Exact row at K15: none except Asia start_half (K10 and K15 rows).
Bundles: bundle_allsession_ny_v4 (EX-NYPM; supersedes ny_v3; 61 files + ID, 10,192,345 B, SHA256SUMS 73962ea5ac9b4165f68a1d9624b71341b8aaa70528ffa40b16ccc82e4f72de85; BUNDLE_B64 2 parts), bundle_allsession_al_v3 (EX-LON; supersedes al_v2; 73 files + ID, 12,172,459 B, SHA256SUMS d2ca2ed7134a6f9cb51836905c2e6e9666b5691c47f5e44c53f92dd248683eb3; 2 parts). Both pass the verifier; manifest nit: the two start_half manifests inside al_v2 still carry bundle = bundle_exlon_msize_v6.
| folder | dial default | evidence | exact row | recommendation |
|---|---|---|---|---|
| NYAM_tighten_post | LOW | MEDIUM +20.2k over 23 months vs WL05 alone +93.1k; last 8w MEDIUM +2.4k | no exact flag row | ship LOW; WL05 stays the NY stop-to-entry action; one stop-to-entry set per stage |
| NYPM_tighten_post | LOW | MEDIUM +8.3k (86 acts); last 8w 0 | no exact flag row | ship LOW |
| NYAM_take | LOW (ny_v4) | EXACT take row (EX-GATE 02:03Z): K10 +17.7k history / +8.1k 32w (selection list) / +4.5k 13w / +0.6k 8w, K15 +19.3k; WL05 NODE+OFI alone +56.1k; combined cell pending | YES (take cell, K10 and K15) | ship at the set's default LOW |
| NYPM_take | MEDIUM (ny_v4) | EXACT take row: K10 +22.1k history / +7.1k 32w (selection list) / +3.3k 13w / -0.3k 8w, K15 +31.4k (DOW +19.3k); beats WL05 on DOW and on the session at K15 | YES (take cell, K10 and K15) | ship at the set's default MEDIUM |
| NYAM_tighten_pre / _025 | LOW | mixed or negative at every dial | no exact flag row | ship LOW (reads nothing) |
| NYPM_tighten_pre / _025 | LOW | mixed or negative at every dial | no exact flag row | ship LOW (reads nothing) |
| NYAM_cut_half / NYPM_cut_half | LOW | mixed or negative at every dial | no exact flag row | ship LOW or OFF (every dial loses on the path read) |
| ASIA_tighten_post | LOW | EXACT K15: LOW +2.1k / +1.3k / +1.1k / -1.3k, MEDIUM -2.8k; 15 worst days 1.4k-2.4k worse | YES (K15 cell) | LOW or OFF (about zero) |
| ASIA_take | LOW | EXACT K15: LOW -4.8k history / -4.1k 32w (selection list) / -3.1k 13w / -2.8k 8w, MEDIUM -11.1k | YES (K15 cell, negative) | OFF (exact negative) |
| ASIA_cut_half | LOW | LOW -4.6k 2026, 6 of 12 months, 177 acts, 8w -4.1k | none | ship LOW or OFF (small negative) |
| ASIA_tighten_pre | LOW | LOW -47.6k 2026, 171 acts | none | OMIT |
| ASIA_tighten_pre_025 | LOW | LOW -19.1k 2026, 134 acts | none | OMIT |
| ASIA_start_half | LOW (5%) | exact on top of the pair, research flags: +9.3 / +6.4 / +9.9 / +8.0 / +4.8k (K10), +10.6 / +6.3 / +9.7 / +7.8 / +4.6k (K15) | YES (K10 and K15; research-team flags, not the sidecar trio) | ship LOW (5%) |
| LONDON_tighten_post | LOW | EXACT K15: 0, no acts | YES (K15 cell) | ship LOW (nothing happens) |
| LONDON_take | LOW | EXACT K15: +1.7k, 1 act | YES (K15 cell) | ship LOW (one act) |
| LONDON_cut_half | LOW | -9.4k 2026, 39 acts | none | ship LOW or OFF (small negative) |
| LONDON_tighten_pre | LOW | -8.8k 2026, 26 acts | none | ship LOW or OFF (small negative) |
| LONDON_tighten_pre_025 | LOW | -13.8k 2026, 22 acts | none | OMIT |
| LONDON_start_half | OFF | no exact row for the 5% flags | none | OFF (default) |
NOT BUILT: NYAM_start_half, NYPM_start_half (trained path-scaled; NY AM 5% exact +9.7k, 10% -6.9k, 20% -37.1k on EX-GATE's start-half table), all four _add sets (EX-GATE add tables not landed), v002 NYAM/NYPM_run_stop_entry (built, path-trained, does not beat WL05; do not install together with a tighten_post set). OMIT list: ASIA_tighten_pre, ASIA_tighten_pre_025, LONDON_tighten_pre_025.
