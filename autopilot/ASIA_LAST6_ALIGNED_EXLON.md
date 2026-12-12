# ASIA LAST 6 WEEKS ALIGNED WITH EX-GATE'S WINDOW (EX-LON, 12 Dec 2026; description only)

EX-GATE's "6weeks" window in EXGATE_R25_ladder_rows_v4_all_sessions.csv has 25 Asia nights and 465 trades (AS scope, no clip, cap 8 / 10 / 12 / 15k: income -35,033 / -34,544 / -36,931 / -37,489); its per-night pair file (cap 10k + clip base) covers 69 nights 2026-09-01 to 2026-12-09. My 32-week tape covers 155 Asia nights 2024-07-01 to 2026-12-04 (12 recent weeks + 20 random weeks, NOT contiguous), so it contains only 22 of the 25 last exact nights (2026-11-05, 2026-11-06, 2026-11-09, 2026-11-10, 2026-11-11, 2026-11-12, 2026-11-13, 2026-11-16, 2026-11-17, 2026-11-18, 2026-11-19, 2026-11-20, 2026-11-23, 2026-11-24, 2026-11-25, 2026-11-26, 2026-11-27, 2026-11-30, 2026-12-01, 2026-12-02, 2026-12-03, 2026-12-04).

| window | nights | exact base (cap 10k + clip, EX-GATE) | exact + pair | my tape at cap lots (no clip, no pair) | my tape uncapped |
|---|---|---|---|---|---|
| last 25 exact nights (all, exact side only has them) | 25 | -34543 | +29193 | -24386 | -46742 |
| the 22 of the last 25 nights that are also in my tape | 22 | -23140 | +46693 | -24386 | -46742 |
| all 62 nights common to both sets | 62 | +109392 | +165512 | +148378 | +156707 |

NIGHT-BY-NIGHT AGREEMENT on the common nights: correlation of exact base (cap 10k + clip) with my tape cap-lot night result 0.98 over 62 nights; same sign on 62 of 62 nights.

## THE SIX TREND NIGHTS: WHAT CAP 10k + CLIP + PAIR DO AT EXACT (EX-GATE EXGATE_PAIR60_pernight_v1.csv: base = cap 10k + clip cell without the pair; pair = with it; the day label equals my engine day)
| engine day | my tape uncapped | my tape at cap lots (chain) | exact base: cap 10k + clip | exact with pair | pair delta | dropped (their result) | halved |
|---|---|---|---|---|---|---|---|
| 2026-11-09 | -67309 | -63325 | -42616 | -20538 | +22078 | 20 (-22487) | 4 (+1889) |
| 2026-11-10 | -45795 | -43743 | -30832 | -26799 | +4033 | 0 (+0) | 7 (+4033) |
| 2026-11-20 | -58288 | -54501 | -36720 | -23063 | +13657 | 13 (-14246) | 1 (+895) |
| 2026-10-28 | -34496 | -33478 | -26530 | -21312 | +5218 | 3 (-7598) | 0 (+0) |
| 2026-11-25 | -38837 | -22859 | -29119 | -19783 | +9336 | 7 (-5561) | 1 (+4779) |
| 2026-12-01 | -29430 | -19006 | -23908 | -22407 | +1502 | 1 (+3471) | 6 (+4972) |
Six nights: exact base -189725 -> with pair -133902 (pair delta +55824); my tape uncapped -274155, at cap lots -236911. The cap and the clip are inside the exact base (no per-night cap-only or clip-only exact rows on disk; EX-GATE can split them).
READING: THE MISMATCH WAS THE WINDOW, NOT THE BASIS. (1) EX-GATE's exact base for the cap-10k + clip cell over the last 25 nights (5 Nov - 9 Dec) is -34,543, equal to the ladder's cap-10k 6-week row (-34,544): the two exact files agree. (2) My tape at cap lots on the 22 of those 25 nights it contains is -24,386 against the exact -23,140 on the same 22 nights: same sign and size (the three missing nights are 3-9 Dec, outside my 32-week set, which ends 4 Dec and is not contiguous). (3) Over the 62 nights common to both sets the night results correlate 0.98 and have the same sign on all 62. (4) My earlier +10.6k used the last six weeks OF MY SET (27 non-contiguous-end nights ending 2 Dec, starting in late October), a different window that includes the big winning nights of 26 Nov and 2 Dec and the late-October nights; the loss concentrates in 5 Nov - 25 Nov. (5) The pair changes the exact window sum from -34.5k to +29.2k (25 nights), +55.8k of it on the six trend nights (the exact table above: -42.6k -> -20.5k on 9 Nov, -36.7k -> -23.1k on 20 Nov); the cap and clip are inside the base, no cap-only / clip-only per-night exact rows on disk. REFERENCES: corrected ratio file ASIA_LONDON_PREHALF_RATIO_CAPLOTS_EXLON_v2.md (cap ratio 1.20).
