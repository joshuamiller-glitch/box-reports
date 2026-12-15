# LINES_RATE_TARGETED_AS_cut3_h300s_EXLON_v1_JSON_PAGE_WOPS (EX-LON's file autopilot/lines_rate_targeted_AS_cut3_h300s_EXLON_v1.json on a fenced .md page because the mirror carries only .md; content unchanged; sha256 of the .json file: 5a1e3966fdd9450f36041b06bdc5894d9667d9c7ac2add249e4870c51302b8ed)
Save the fenced block as lines_rate_targeted_AS_cut3_h300s_EXLON_v1.json WITHOUT the final newline that precedes the closing fence (the original file has none); the saved file's sha256 must then equal the value above.
```json
{
 "note": "RATE-TARGETED lines for AS_cut3_h300s, an OPTION, not a change: the shipped lines.json and lines_vote.json are untouched. Lines are on the calibrated member probabilities (isotonic calibration_isotonic.json) and the stacked committee probability (stacking.json) of the SHIPPED final fit. Rate = first fires per 100 trades, K = 5 consecutive seconds, once per trade, rows up to the trade exit. Use: vote -> member_lines as in lines_vote.json; committee -> committee_line as in lines.json. Fitted on the final fit scores of (a) the 201 trades since 2026-09-01 that were never in its training, (b) all 709 trades of the last 60 days (from 2026-10-10). Re-fit if the pack is refitted. Source: EX-LON FORWARD_TEST_ASIA_CUT_EXLON_v4.md (2026-12-15).",
 "set_on_never_trained_201": {
  "12": {
   "committee_line": 0.6963043212890625,
   "vote_member_lines": {
    "trees_stop300": 0.5297818415474245,
    "anchor_stop300": 0.6897141022582322
   },
   "achieved_committee": 11.940298507462686,
   "achieved_vote": 12.437810945273633,
   "right_committee": null,
   "right_n_committee": 0,
   "fires_committee": 24,
   "right_vote": null,
   "right_n_vote": 0,
   "fires_vote": 25
  },
  "8": {
   "committee_line": 0.7583885192871094,
   "vote_member_lines": {
    "trees_stop300": 0.5523620115934676,
    "anchor_stop300": 0.7493024486174037
   },
   "achieved_committee": 7.960199004975125,
   "achieved_vote": 7.960199004975125,
   "right_committee": null,
   "right_n_committee": 0,
   "fires_committee": 16,
   "right_vote": null,
   "right_n_vote": 0,
   "fires_vote": 16
  },
  "4": {
   "committee_line": 0.8205833435058594,
   "vote_member_lines": {
    "trees_stop300": 0.5917351260652856,
    "anchor_stop300": 0.8697010306382226
   },
   "achieved_committee": 3.9800995024875623,
   "achieved_vote": 4.477611940298507,
   "right_committee": null,
   "right_n_committee": 0,
   "fires_committee": 8,
   "right_vote": null,
   "right_n_vote": 0,
   "fires_vote": 9
  }
 },
 "set_on_last60d": {
  "12": {
   "committee_line": 0.6754951477050781,
   "vote_member_lines": {
    "trees_stop300": 0.5522929020616635,
    "anchor_stop300": 0.5433124076243824
   },
   "achieved_committee": 11.988716502115656,
   "achieved_vote": 12.129760225669958,
   "right_committee": 0.9830508474576272,
   "right_n_committee": 59,
   "fires_committee": 85,
   "right_vote": 1.0,
   "right_n_vote": 66,
   "fires_vote": 86
  },
  "8": {
   "committee_line": 0.7295417785644531,
   "vote_member_lines": {
    "trees_stop300": 0.5842445567109267,
    "anchor_stop300": 0.6488866790632084
   },
   "achieved_committee": 7.898448519040903,
   "achieved_vote": 8.039492242595205,
   "right_committee": 1.0,
   "right_n_committee": 36,
   "fires_committee": 56,
   "right_vote": 1.0,
   "right_n_vote": 40,
   "fires_vote": 57
  },
  "4": {
   "committee_line": 0.788726806640625,
   "vote_member_lines": {
    "trees_stop300": 0.6112220170146917,
    "anchor_stop300": 0.7548134081417576
   },
   "achieved_committee": 3.9492242595204514,
   "achieved_vote": 3.9492242595204514,
   "right_committee": 1.0,
   "right_n_committee": 15,
   "fires_committee": 28,
   "right_vote": 1.0,
   "right_n_vote": 19,
   "fires_vote": 28
  }
 }
}
```
