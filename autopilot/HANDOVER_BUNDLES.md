# HANDOVER: BUNDLES TO INSTALL (W-OPS, 13 Dec 2026 02:03Z box clock; research only; the relay reports, Josh decides). ONE PAGE. VERSION: ny_v4 + al_v3 (current at 03:40Z; I update this page whenever a newer version freezes before 06:00Z; after 06:00Z it is final). Text copies for testing: BUNDLE_B64 parts, top level and autopilot/.
| bundle | exact folder path on the box | files (excl. BUNDLE_ID) | bytes | SHA-256 of SHA256SUMS | text parts |
|---|---|---|---|---|---|
| bundle_allsession_al_v3 (Asia 6 sets + London 6 sets) INSTALL THIS, NOT al_v2 | /mnt/l2/l2vast/_exlon_kofade/bundle_allsession_al_v3 | 73 | 12,172,459 | d2ca2ed7134a6f9cb51836905c2e6e9666b5691c47f5e44c53f92dd248683eb3 | BUNDLE_B64_bundle_allsession_al_v3_part01.md, _part02.md (tar.gz SHA-256 e22fbd7dde30224df115ff8f8e05365161e53aa0c6082d642e2807958391f094) |
| bundle_allsession_al_v2: SUPERSEDED by al_v3 (identical models and test vectors; manifests only: bundle name, dial_default per the exact K15 rows, dial_default_reason, refit_note); do not install | /mnt/l2/l2vast/_exlon_kofade/bundle_allsession_al_v2 | 73 | 12,167,950 | 7bb1c9211be03bc64314f071dd85443716d9d46f1867573c11187e9afc1eb1dc | BUNDLE_B64_bundle_allsession_al_v2_part01.md, _part02.md |
| bundle_allsession_ny_v4 (NY AM 5 sets + NY PM 5 sets) INSTALL THIS, NOT ny_v3 | /mnt/l2/l2vast/_bundles/bundle_allsession_ny_v4 | 61 | 10,192,345 | 73962ea5ac9b4165f68a1d9624b71341b8aaa70528ffa40b16ccc82e4f72de85 | BUNDLE_B64_bundle_allsession_ny_v4_part01.md, _part02.md (tar.gz SHA-256 366db784869511f1760d9bc32f40df45c048713342d049971c85fa730079d57d) |
| bundle_allsession_ny_v3: SUPERSEDED by ny_v4 (same models to 1e-17; dial_default and evidence differ); do not install | /mnt/l2/l2vast/_bundles/bundle_allsession_ny_v3 | 61 | 10,190,620 | a3cf310776e11b79b93ac21cdfcb87a9e019a66590c887299300acb3ec7ecd3e | BUNDLE_B64_bundle_allsession_ny_v3_part01.md, _part02.md |
Not installed separately: ny_v3, bundle_wb_nyrun_v002 and bundle_exlon_msize_v6 (their sets are inside). Check after copying: sha256sum -c SHA256SUMS in each bundle folder, and the SHA-256 of SHA256SUMS equals the value above. All 22 sets LOAD_OK in the relay's sidecar; my verifier passes both bundles.
## WHICH SETS ARE ON / OFF AT THE START (relay's panel defaults, 0235Z) and what each OFF set cost on rolling 2026 (exact K10 dollars, LOW dial; exact row only for ASIA_start_half and the two NY take sets)
| set(s) | start | evidence (rolling unseen months, K10) |
|---|---|---|
| ASIA_start_half | ON at LOW (5%) | exact on top of the pair: +9.3 / +6.4 / +9.9 / +8.0 / +4.8k (2026 / 32w / 13w / 8w / 6w); K15 +10.6 / +6.3 / +9.7 / +7.8 / +4.6k; research-team flags |
| LONDON_start_half | OFF | no exact row for the 5% flags |
| NYAM_tighten_post, NYPM_tighten_post | ON, set's default (LOW) | about 0 (NY AM MEDIUM +20.2k vs WL05 alone +93.1k; NY PM MEDIUM +8.3k); WL05 stays the NY stop-to-entry action |
| NYAM_take (default LOW), NYPM_take (default MEDIUM) | ON, set's default: KEEP; NY AM combined cell WL05 NODE+OFI + take adds +0.3k to +2.5k on top of WL05 (EX-GATE; not recomputed by W-OPS) | EXACT take rows (EX-GATE 02:03Z): NY AM K10 +17.7k history / +8.1k 32w / +4.5k 13w / +0.6k 8w, K15 +19.3k; NY PM K10 +22.1k / +7.1k / +3.3k / -0.3k, K15 +31.4k (DOW +19.3k); worst day and largest loss unchanged; combined cell WL05 + take pending |
| ASIA_take | OFF (al_v3 dial_default OFF, scored and logged) | EXACT K15 (EX-GATE; W-OPS recomputed): LOW -4.8k history, -4.1k 32w, -3.1k 13w, -2.8k 8w; MEDIUM -11.1k |
| ASIA_tighten_post | LOW or OFF (about zero) | EXACT K15: LOW +2.1k history, +1.3k 32w, +1.1k 13w, -1.3k 8w; MEDIUM -2.8k; 15 worst days 1.4k-2.4k worse |
| LONDON_tighten_post, LONDON_take | ON, set's default (LOW), 1 act each | EXACT K15: take +1.7k (1 act), tighten_post 0 |
| ASIA_tighten_pre / _025 | OFF | -47.6k / -19.1k (LOW; 171 / 134 acts) |
| LONDON_tighten_pre / _025 | OFF | -8.8k / -13.8k |
| ASIA_cut_half / LONDON_cut_half | OFF | -4.6k / -9.4k |
| NYAM_tighten_pre / _025 | OFF | LOW +24.0k / -54.5k (last 8 weeks -7.8k / -9.5k) |
| NYPM_tighten_pre / _025 | OFF | LOW +11.8k / -9.8k (last 8 weeks -8.1k / -27.0k) |
| NYAM_cut_half / NYPM_cut_half | OFF | LOW -25.2k / -10.0k |
LOG-ONLY ASK (the relay's offer): RECOMMEND YES for tighten_pre, tighten_pre_025 and cut_half (all four sessions): score and log them without acting; their exact rows need live data and the weekly retrain is the test. Not built: NY start_half, the add sets (held). Detail per set: SETLIST_0200Z.md.
## K15 EXACT ROWS FOR WHAT IS LIVE (EX-GATE, exact engine; K10 in brackets; history / 32w / 13w / 8w / 6w unless stated)
ASIA_start_half LOW (research-team flags, on top of the pair): +10.6 / +6.3 / +9.7 / +7.8 / +4.6k (K10 +9.3 / +6.4 / +9.9 / +8.0 / +4.8k). Asia pair alone: +73.3k history, +183.4k 2026, worst day -61.5k -> -54.1k. WL05 NODE + OFI: +112.4k history, +71.9k 32w, +44.4k 13w, +17.0k 8w, worst day unchanged. NYAM_take: K15 +19.3k history (K10 +17.7k / +8.1k / +4.5k / +0.6k); NYPM_take: K15 +31.4k (K10 +22.1k / +7.1k / +3.3k / -0.3k); worst day and largest loss unchanged. tighten_post K15 exact rows: Asia and London DONE (above); NY AM and NY PM STILL MISSING (K10 only: NY AM MEDIUM +20.2k vs WL05 alone +93.1k; NY PM MEDIUM +8.3k).
