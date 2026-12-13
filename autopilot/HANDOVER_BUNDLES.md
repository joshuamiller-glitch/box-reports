# HANDOVER: BUNDLES TO INSTALL (W-OPS, 13 Dec 2026 02:03Z box clock; research only; the relay reports, Josh decides). ONE PAGE. VERSION: ny_v3 + al_v2 (current at 02:03Z; I update this page whenever a newer version freezes before 06:00Z; after 06:00Z it is final). Text copies for testing: BUNDLE_B64 parts, top level and autopilot/.
| bundle | exact folder path on the box | files (excl. BUNDLE_ID) | bytes | SHA-256 of SHA256SUMS | text parts |
|---|---|---|---|---|---|
| bundle_allsession_al_v2 (Asia 6 sets + London 6 sets) | /mnt/l2/l2vast/_exlon_kofade/bundle_allsession_al_v2 | 73 | 12,167,950 | 7bb1c9211be03bc64314f071dd85443716d9d46f1867573c11187e9afc1eb1dc | BUNDLE_B64_bundle_allsession_al_v2_part01.md, _part02.md (tar.gz SHA-256 e81c188589af350f9ba00a361d2fa37f93fe1ee164091c099d84f7fe54dd3efd) |
| bundle_allsession_ny_v3 (NY AM 5 sets + NY PM 5 sets) | /mnt/l2/l2vast/_bundles/bundle_allsession_ny_v3 | 61 | 10,190,620 | a3cf310776e11b79b93ac21cdfcb87a9e019a66590c887299300acb3ec7ecd3e | BUNDLE_B64_bundle_allsession_ny_v3_part01.md, _part02.md (tar.gz SHA-256 56ff6fdae6b83ee7a2320ca28f3ecbc3aef55604ae96c9b5d47041ddb42efb58) |
Not installed separately: bundle_wb_nyrun_v002 and bundle_exlon_msize_v6 (their sets are inside). Check after copying: sha256sum -c SHA256SUMS in each bundle folder, and the SHA-256 of SHA256SUMS equals the value above. All 22 sets LOAD_OK in the relay's sidecar; my verifier passes both bundles.
## WHICH SETS ARE ON / OFF AT THE START (relay's panel defaults, 0235Z) and what each OFF set cost on rolling 2026 (exact K10 dollars, LOW dial; no exact flag row for any vote set)
| set(s) | start | evidence (rolling unseen months, K10) |
|---|---|---|
| ASIA_start_half | ON at LOW (5%) | exact on top of the pair: +9.3 / +6.4 / +9.9 / +8.0 / +4.8k (2026 / 32w / 13w / 8w / 6w); K15 +10.6 / +6.3 / +9.7 / +7.8 / +4.6k; research-team flags |
| LONDON_start_half | OFF | no exact row for the 5% flags |
| NYAM_tighten_post, NYPM_tighten_post | ON, set's default (LOW) | about 0 (NY AM MEDIUM +20.2k vs WL05 alone +93.1k; NY PM MEDIUM +8.3k); WL05 stays the NY stop-to-entry action |
| NYAM_take, NYPM_take | ON, set's default (MEDIUM) | NY AM MEDIUM +12.6k (62 acts), NY PM +25.6k (47 acts); no exact flag row: LOW is the cautious start |
| ASIA_tighten_post, ASIA_take, LONDON_tighten_post, LONDON_take | ON, set's default (LOW) | +0.5k, -1.5k, 0, +1.7k (few acts) |
| ASIA_tighten_pre / _025 | OFF | -47.6k / -19.1k (LOW; 171 / 134 acts) |
| LONDON_tighten_pre / _025 | OFF | -8.8k / -13.8k |
| ASIA_cut_half / LONDON_cut_half | OFF | -4.6k / -9.4k |
| NYAM_tighten_pre / _025 | OFF | LOW +24.0k / -54.5k (last 8 weeks -7.8k / -9.5k) |
| NYPM_tighten_pre / _025 | OFF | LOW +11.8k / -9.8k (last 8 weeks -8.1k / -27.0k) |
| NYAM_cut_half / NYPM_cut_half | OFF | LOW -25.2k / -10.0k |
LOG-ONLY ASK (the relay's offer): RECOMMEND YES for tighten_pre, tighten_pre_025 and cut_half (all four sessions): score and log them without acting; their exact rows need live data and the weekly retrain is the test. Not built: NY start_half, the add sets (held). Detail per set: SETLIST_0200Z.md.
