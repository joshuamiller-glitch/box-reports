# JOB C NY: sequence nets (GRU and TCN) on the ladder questions (EX-NYPM, 15 Dec 2026)

Run with torch 2.4.1 CPU from EX-LON's venv_seq (read only, nothing installed) on serverC. Each prediction reads the previous 24 steps of the 42 NY inputs, 5 decision rows (about 10 s) apart (about 4 minutes of path); GRU(64) or TCN (3 dilated conv layers, 48 channels) plus the last step fed straight to the head; ONE multi-task net per fold with three heads (this is the high, back before a new best, new best in 300 s), masked binary cross-entropy, Adam 2e-3, batch 512, 4 epochs, every 25th row of the training folds, same folds (month index mod 5), scored on every 5th row of the held-out fold; "current members" = the stored out-of-fold scores of the stride-5 path trees on the same rows. No tuning beyond this one setting. 2 sequence families tried (GRU, TCN); with the first pass (7) and the feature test (4 sets) the NY Job C tried 9 families and 4 input sets.

### NY PM

| question | family | AUC last six months | AUC out-of-fold | AUC within state bins | current members: last six months / out-of-fold / within bins | agreement (rank corr) |
|---|---|---|---|---|---|---|
| p_is_high | GRU | 0.604 | 0.621 | 0.594 | 0.741 / 0.741 / 0.690 | 0.40 |
| p_back (reversal, halved before a new best) | GRU | 0.691 | 0.720 | 0.705 | 0.794 / 0.800 / 0.778 | 0.74 |
| p_new_best_300 | GRU | 0.828 | 0.848 | 0.827 | 0.861 / 0.876 / 0.858 | 0.88 |
| p_is_high | TCN | 0.624 | 0.632 | 0.599 | 0.741 / 0.741 / 0.690 | 0.44 |
| p_back (reversal, halved before a new best) | TCN | 0.710 | 0.739 | 0.721 | 0.794 / 0.800 / 0.778 | 0.77 |
| p_new_best_300 | TCN | 0.830 | 0.855 | 0.834 | 0.861 / 0.876 / 0.858 | 0.90 |

### NY AM

| question | family | AUC last six months | AUC out-of-fold | AUC within state bins | current members: last six months / out-of-fold / within bins | agreement (rank corr) |
|---|---|---|---|---|---|---|
| p_is_high | GRU | 0.696 | 0.711 | 0.669 | 0.775 / 0.784 / 0.737 | 0.57 |
| p_back (reversal, halved before a new best) | GRU | 0.735 | 0.752 | 0.720 | 0.793 / 0.807 / 0.771 | 0.77 |
| p_new_best_300 | GRU | 0.858 | 0.857 | 0.828 | 0.876 / 0.875 / 0.850 | 0.90 |
| p_is_high | TCN | 0.693 | 0.710 | 0.670 | 0.775 / 0.784 / 0.737 | 0.57 |
| p_back (reversal, halved before a new best) | TCN | 0.741 | 0.755 | 0.724 | 0.793 / 0.807 / 0.771 | 0.78 |
| p_new_best_300 | TCN | 0.860 | 0.860 | 0.831 | 0.876 / 0.875 / 0.850 | 0.91 |

## Reading (2 sequence families tried; neither beats the current members on any question or session)
- Both nets are BELOW the current members everywhere: this is the high 0.10 to 0.15 AUC below (NY PM GRU 0.604 / TCN 0.624 against 0.741 in the last six months; NY AM 0.696 / 0.693 against 0.775); back-before-a-new-best 0.05 to 0.10 below; new-best-in-300-s 0.01 to 0.03 below (NY AM TCN 0.860 against 0.876). The TCN is slightly ahead of the GRU on all six rows. Agreement with the current members is 0.40 to 0.91 (lowest on this-is-the-high): they are not copies, they are weaker.
- The nets read only the 42 inputs over a four-minute window, trained on a quarter of the usual rows for 4 epochs with no tuning; a longer, tuned run could close part of the gap, but the one-setting rule of 1700Z was kept. No sequence net wins; nothing to name as a winner. The relay expected this family to matter for job C: on these three NY ladder questions with these inputs it does not.
Source: /tmp/rb/wb/job_c_seq.py (venv_seq), jobc_seq_NP.json, jobc_seq_NY.json.
