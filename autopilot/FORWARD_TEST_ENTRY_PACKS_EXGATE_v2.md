# FORWARD_TEST_ENTRY_PACKS_EXGATE_v2 (EX-GATE; v2 of the never-seen test of the SHIPPED Asia and NY AM entry packs, no refit; v1 stays; research only)
## What is new in v2
1. RANGE RATIOS BUILT where the box allows: rg_ratioU / rg_ratioB = the session's used range divided by a daily forecast; the forecast table (uw_range_forecast.parquet, an options-conditioned model output) ENDS 2026-11-12 on the box, so the ratios are built for 2026-11-05 to 11-12 only (used range from the replica's per-second high / low, the calibration carried from the feed's own rows) and are NaN after 2026-11-12 (they cannot be built from bars; they need the live system's forecast values). Validation on 2026-11-02..05 against the existing feed rows: the rebuilt ratio is within a median 0.0002 relative difference of the feed over 235,790 seconds; the used range equals on 95% of seconds. Ratios are finite for 68% of the 94 Asia entries and 100% of the 21 NY AM entries up to 11-12, and for none after (Asia 17% overall, NY AM 26%). The v1 numbers (range NaN for nearly all entries) and the v2 numbers are side by side below; the v1 figure of 7.3 flags per 100 came from stale 2026-11-05 range rows and is INVALID; ignore it.
2. THE HONEST KO-FIB COMPARISON (Asia): KO-FIB's own full-stop rate in the window is 47 of 63 = 0.746. Within KO-FIB, the model's flagged entries are full stops 0.822 (37 of 45) at dial 1 and 0.854 (35 of 41) at dial 2, against 0.556 (10 of 18) and 0.545 (12 of 22) for the KO-FIB entries it did not flag. The 3-minute rule's flagged KO-FIB entries are full stops 0.750 (9 of 12) against 0.745 (38 of 51) unflagged: no separation. So within the book the model does separate (about +0.27 on 18-22 unflagged entries), the rule does not. The sample is small: read it as a lead.
## Headline (unchanged in kind from v1)
- Asia (372 entries, 154 full stops): at the rule's count (73) the model's flagged are full stops 0.685 (range built) / 0.699 (range NaN) against the rule's 0.493; caught 0.325 / 0.331 against 0.234; target trades flagged 16 / 15 of 95 against 14. At dial 1 / 2: 14.2 / 12.9 flags per 100 (53 / 48 entries), right 0.774 / 0.812 (NaN version 14.2 / 12.6, 0.792 / 0.809); 85% KO-FIB.
- NY AM non-fade (81 entries, 21 full stops): identical in both versions: at the rule's count (23) the model is worse on (a) 0.304 against 0.348 and on (b) 0.333 against 0.381; the dial lines flag 6 / 5 / 4 entries (all NY-OFI, 7 NY-OFI entries in the window), right 3 of 6, 3 of 5, 2 of 4. Too small to say.
## Side-by-side: Asia, all new entries (the relay-relevant version is the one with the range ratios built where available: the live strategy has the forecast feed and these are the inputs it would see up to 11-12; after 11-12 both versions are NaN here)
| row | range ratios NaN (v1) | range ratios built to 11-12 (v2, relevant) |
|---|---|---|
| model at the rule's count (73): (a) / (b) / (c) | 0.699 / 0.331 / 15 of 95 | 0.685 / 0.325 / 16 of 95 |
| model at dial 1: flags per 100 (n), right, (b), (c) | 14.2 (53), 0.792, 0.273, 9 of 95 | 14.2 (53), 0.774, 0.266, 9 of 95 |
| model at dial 2: flags per 100 (n), right, (b), (c) | 12.6 (47), 0.809, 0.247, 7 of 95 | 12.9 (48), 0.812, 0.253, 7 of 95 |
| 3-minute rule (73 flags): (a) / (b) / (c) | 0.493 / 0.234 / 14 of 95 | same |
The flag rate does not depend on the range ratios (14.2 either way). It is higher than the 5.9-7.3 per 100 of the older history; a possible reason, not tested, is the window's mix: KO-FIB entries are 17% of the entries and 75% of them stop out.
## Tables (version v2: range ratios built to 11-12)
### ASIA (shipped bundle_entry_AS_v1r, all seven books): entries from 2026-10-30 to 2026-12-09
**all new entries: 372 entries (full stops 154 = 0.414, target trades 95)**
| row | flags | per 100 | (a) full-stop share of flagged | (b) share of all full stops caught | (c) target trades flagged | KO-FIB share of flagged |
| 3-minute rule | 73 | 19.6 | 0.493 | 0.234 | 0.147 (14 of 95) | 0.16 |
| MODEL at the rule count (73) | 73 | 19.6 | 0.685 | 0.325 | 0.168 (16 of 95) | 0.78 |
| MODEL at DIAL1 line 0.600 | 53 | 14.2 | 0.774 | 0.266 | 0.095 (9 of 95) | 0.85 |
| MODEL at DIAL2 line 0.686 | 48 | 12.9 | 0.812 | 0.253 | 0.074 (7 of 95) | 0.85 |

**2026-11-06 onward (replica-built tape and book inputs): 358 entries (full stops 147 = 0.411, target trades 91)**
| row | flags | per 100 | (a) full-stop share of flagged | (b) share of all full stops caught | (c) target trades flagged | KO-FIB share of flagged |
| 3-minute rule | 65 | 18.2 | 0.492 | 0.218 | 0.121 (11 of 91) | 0.17 |
| MODEL at the rule count (65) | 65 | 18.2 | 0.723 | 0.320 | 0.143 (13 of 91) | 0.91 |
| MODEL at DIAL1 line 0.600 | 45 | 12.6 | 0.822 | 0.252 | 0.077 (7 of 91) | 0.98 |
| MODEL at DIAL2 line 0.686 | 40 | 11.2 | 0.875 | 0.238 | 0.055 (5 of 91) | 1.00 |

**2026-12 only: 91 entries (full stops 35 = 0.385, target trades 22)**
| row | flags | per 100 | (a) full-stop share of flagged | (b) share of all full stops caught | (c) target trades flagged | KO-FIB share of flagged |
| 3-minute rule | 9 | 9.9 | 0.333 | 0.086 | 0.045 (1 of 22) | 0.11 |
| MODEL at the rule count (9) | 9 | 9.9 | 0.778 | 0.200 | 0.091 (2 of 22) | 1.00 |
| MODEL at DIAL1 line 0.600 | 7 | 7.7 | 0.857 | 0.171 | 0.045 (1 of 22) | 1.00 |
| MODEL at DIAL2 line 0.686 | 6 | 6.6 | 1.000 | 0.171 | 0.000 (0 of 22) | 1.00 |

**Within KO-FIB (n = 63, full stops 47 = book base 0.746): full-stop share of flagged vs unflagged KO-FIB entries**
| split | flagged n | flagged full-stop share | unflagged n | unflagged full-stop share |
|---|---|---|---|---|
| 3-minute rule | 12 | 0.750 (9 of 12) | 51 | 0.745 (38 of 51) |
| MODEL DIAL1 line 0.600 | 45 | 0.822 (37 of 45) | 18 | 0.556 (10 of 18) |
| MODEL DIAL2 line 0.686 | 41 | 0.854 (35 of 41) | 22 | 0.545 (12 of 22) |


### NY AM non-fade books (shipped bundle_entry_NYAM_v1r): entries from 2026-11-05 to 2026-12-08
**all new entries: 81 entries (full stops 21 = 0.259, target trades 55)**
| row | flags | per 100 | (a) full-stop share of flagged | (b) share of all full stops caught | (c) target trades flagged | NY-OFI share of flagged |
| 3-minute rule | 23 | 28.4 | 0.348 | 0.381 | 0.236 (13 of 55) | 0.22 |
| MODEL at the rule count (23) | 23 | 28.4 | 0.304 | 0.333 | 0.236 (13 of 55) | 0.30 |
| MODEL at LOW line 0.458 | 6 | 7.4 | 0.500 | 0.143 | 0.000 (0 of 55) | 1.00 |
| MODEL at MEDIUM line 0.533 | 5 | 6.2 | 0.600 | 0.143 | 0.000 (0 of 55) | 1.00 |
| MODEL at HIGH line 0.630 | 4 | 4.9 | 0.500 | 0.095 | 0.000 (0 of 55) | 1.00 |

**2026-11-06 onward (replica-built tape and book inputs): 80 entries (full stops 21 = 0.263, target trades 55)**
| row | flags | per 100 | (a) full-stop share of flagged | (b) share of all full stops caught | (c) target trades flagged | NY-OFI share of flagged |
| 3-minute rule | 22 | 27.5 | 0.364 | 0.381 | 0.236 (13 of 55) | 0.18 |
| MODEL at the rule count (22) | 22 | 27.5 | 0.318 | 0.333 | 0.236 (13 of 55) | 0.27 |
| MODEL at LOW line 0.458 | 5 | 6.2 | 0.600 | 0.143 | 0.000 (0 of 55) | 1.00 |
| MODEL at MEDIUM line 0.533 | 5 | 6.2 | 0.600 | 0.143 | 0.000 (0 of 55) | 1.00 |
| MODEL at HIGH line 0.630 | 4 | 5.0 | 0.500 | 0.095 | 0.000 (0 of 55) | 1.00 |

**2026-12 only: 18 entries (full stops 6 = 0.333, target trades 12)**
| row | flags | per 100 | (a) full-stop share of flagged | (b) share of all full stops caught | (c) target trades flagged | NY-OFI share of flagged |
| 3-minute rule | 4 | 22.2 | 0.500 | 0.333 | 0.167 (2 of 12) | 0.00 |
| MODEL at the rule count (4) | 4 | 22.2 | 0.500 | 0.333 | 0.167 (2 of 12) | 0.00 |
| MODEL at LOW line 0.458 | 0 | 0.0 | - | 0.000 | 0.000 (0 of 12) |  |
| MODEL at MEDIUM line 0.533 | 0 | 0.0 | - | 0.000 | 0.000 (0 of 12) |  |
| MODEL at HIGH line 0.630 | 0 | 0.0 | - | 0.000 | 0.000 (0 of 12) |  |


## Limits
Unchanged from v1 (see FORWARD_TEST_ENTRY_PACKS_EXGATE_v1.md): five weeks; replica-built tape and book inputs after 2026-11-05 (validated, not identical); ES / RTY NaN for all new entries; sweep counts 0; S6 to S9 'as trained'; range ratios NaN after 2026-11-12 for want of the forecast; money not measured; the packs are the shipped final fits on entries to 2026-10-30.
