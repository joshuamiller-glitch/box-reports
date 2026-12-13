# ADD classifier retrained on the K15 labels (EX-NYPM, 13 Dec 2026): EXGATE_ADD_STEPS_K15_v1 (2024-07..2026-12), exact K15 per-step table sums (standalone deltas vs never, no stack interaction), 3 fixed ends + rolling + last 8 weeks; chain; script addmodel15.py
Label check first: K10 and K15 labels agree in sign on 96.7% (NY AM, 7,227 matched rows) and 97.4% (NY PM, 4,712) of rows; K15 deltas are about 1.4x (NY PM) to 1.6x (NY AM) larger because K15 holds more lots (mean full lots NY PM 5.4 vs 3.7, NY AM 4.3 vs 3.2). So K10 against K15 label disagreement is NOT the reason the exact replay was negative: the sign of the label barely moves.
Classifier (HGB, history 2024-07 on), ends 2025-12 / 2026-03 / 2026-06, then last 8 weeks:
| book | dial | 2025-12 | 2026-03 | 2026-06 | last 8w |
|---|---|---|---|---|---|
| NY PM | LOW | +13.2k | +13.3k | -5.1k | +8.5k |
| NY PM | MEDIUM | +16.7k | +22.6k | -2.5k | +15.9k |
| NY PM | HIGH | +79.1k | +33.8k | +23.8k | +26.8k |
| NY AM | LOW | -0.3k | +7.1k | +16.9k | -8.8k |
| NY AM | MEDIUM | +28.9k | +16.6k | +18.1k | -4.5k |
| NY AM | HIGH | +47.3k | +22.4k | +34.7k | -12.8k |
No-model rule (add at first eligible step): NY PM +101.6k / +117.4k / +154.4k (last 8w +40.7k); NY AM +81.2k / +39.0k / +11.5k (last 8w -11.6k). Regressor: NY AM negative in 2 of 3 ends at LOW/MEDIUM.
Reading: in standalone table sums the ADD sign is unchanged from the K10 three-year read: positive in 3 of 3 ends for NY PM (HIGH) and NY AM (MEDIUM/HIGH), and the last 8 weeks are negative for NY AM at every dial (-4.5k to -12.8k, the no-model rule also -11.6k). The classifier sits below the no-model rule on NY PM, so the model does not add to the plain rule there. The exact replay is whole-stack (locks, lot caps, interaction with other books), which the per-step table does not see; that, not the label, is the likely reason for the earlier negative exact read. No seat is claimed; flag files add15_flags_{NP,NY}.csv are in code/ex_nypm_bundle for EX-GATE if the lead wants a K15 replay (NY PM HIGH, NY AM MEDIUM).
