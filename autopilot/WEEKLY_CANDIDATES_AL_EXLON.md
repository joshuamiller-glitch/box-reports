# WEEKLY CANDIDATES, ASIA AND LONDON IN-TRADE SETS (EX-LON, 13 Dec 2026; for the first weekly retrain; none ships before the 06:00Z freeze; al_v3 stays frozen)

Source: WIDENING_TABLES_AL_EXLON.md (exact K10 per-step tables, three-year training, rolling 2026; London on 2026-04..12). Rule: not worse than al_v3 at LOW, more months positive at LOW, MEDIUM positive or flat. Exact flag replay: only ASIA_cut_half three-year (done, K15: LOW +9.6k 2026, -7.6k 32w, -5.2k 8w; keep OFF).

| set | variant | LOW exact (months positive, acts) | MEDIUM exact (months positive) | al_v3 LOW / MEDIUM | exact flag replay |
|---|---|---|---|---|---|
| ASIA_take | GBM_all | +11235 (4, 70 acts) | +13760 (6) | -1500 (3) / -5020 (5) | requested |
| ASIA_take | GBM_deep_all | +11525 (8, 77 acts) | +4565 (8) | -1500 (3) / -5020 (5) | requested |
| ASIA_take | GBM_mono_small | +9980 (7, 56 acts) | +2845 (7) | -1500 (3) / -5020 (5) | no |
| LONDON_tighten_post | GBM3seed_all | +3545 (5, 32 acts) | +3795 (4) | +0 (0) / +0 (0) | no |
| LONDON_tighten_post | GBM3seed_path | +1530 (3, 36 acts) | +5605 (5) | +0 (0) / +0 (0) | no |
| LONDON_tighten_post | GBM_all | +5415 (3, 25 acts) | +915 (5) | +0 (0) / +0 (0) | requested |
| LONDON_tighten_post | GBM_shallow_all | +2315 (4, 30 acts) | +4995 (5) | +0 (0) / +0 (0) | no |
| LONDON_tighten_post | LOGIT_small | +5020 (4, 22 acts) | +7920 (6) | +0 (0) / +0 (0) | no |
| LONDON_take | GBM_all | +3170 (5, 30 acts) | +8690 (6) | +1710 (1) / +1710 (1) | no |
| LONDON_take | GBM_shallow_all | +4935 (4, 41 acts) | +2240 (5) | +1710 (1) / +1710 (1) | no |

Not candidates: every Asia and London cut_half variant (LOW or MEDIUM negative on the matched months), London take at LOW (+7.7k at best on 12 months, flat on 2026-04..12), all Asia tighten_pre variants (earlier pass: -47.6k to -54.6k at LOW). Exact flag files for replay are requested per candidate with LOW >= +10k: autopilot/WIDEN_FLAGS_{ASIA,LONDON}_<action>_<variant>_EXLON.csv (new names).
