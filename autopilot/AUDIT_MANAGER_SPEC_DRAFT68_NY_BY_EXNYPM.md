# AUDIT DRAFT68, NY/NP CONTENT (EX-NYPM, 12 Dec 2026)
DRAFT68 = DRAFT67 + 0a23 (question 44 closed, K1 cap rows, questions 45 and 46, lead definitions).
1. K1 cap rows: "cap 10k keeps NY AM 50%, NY PM 37%, Asia 64-65%, London 47%": matches my CAP_LEVEL_DECISION_TABLE_EXNYPM_v2.md (Asia 63.7%).
2. Question 46: spec says round half up, min 1 (5 -> 3): matches the rule I used in the sizer (4.5 -> 5). The partial at 0.5 T on odd capped lots is still a separate rounding; confirm it is the same rule.
3. Question 44 closed (exact lots are the cap cells' lots, not box lots): my lots-above-cap sheet stands; my path dollars remain on live lots and are labelled so.
4. Question 45 (exact lots about 0.73 of the tape's cap-table lots): NY note: for NODE the exact cell uses 5 lots vs my 5, so no gap on my side; EX-GATE should say which NY books show the 0.73.
5. The WL05 log tokens still unnamed.
