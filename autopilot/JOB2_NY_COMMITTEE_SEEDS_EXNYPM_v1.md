# JOB2_NY_COMMITTEE_SEEDS_EXNYPM_v1: NY committee cells, spread over seeds vs the live set (EX-NYPM, 15 Dec 2026)

Each row: one family on one cell (session x question), seeds 0, 1, 2 where run (seed 0 = the first queue pass; families: LightGBM all new inputs, extra trees, random forest, XGBoost, CatBoost on seeds 1-2; others seed 0 only). Right = right share at the live set's own first-fire rate (K = 5, once per trade, out-of-fold), exit counted; shrunk = k 25 around the live set's right; live = the stored out-of-fold committee scores of the live set at the same rate. Firing floor: fires per 100 trades shown (>= 5 needed).

| session | question | family | seeds | right per seed | mean right | shrunk (k 25) mean | live right | fires per 100 | AUC mean (live AUC) |
|---|---|---|---|---|---|---|---|---|---|
| NY PM | EARLY CUT | catboost | 3 | 0.726 / 0.717 / 0.731 | 0.725 | 0.724 | 0.710 | 15.3 | 0.924 (0.930) |
| NY PM | EARLY CUT | extra_trees | 2 | 0.778 / 0.785 | 0.782 | 0.778 | 0.710 | 15.3 | 0.930 (0.930) |
| NY PM | EARLY CUT | lgbm_all | 3 | 0.721 / 0.726 / 0.722 | 0.723 | 0.722 | 0.710 | 15.3 | 0.923 (0.930) |
| NY PM | EARLY CUT | random_forest | 2 | 0.773 / 0.771 | 0.772 | 0.768 | 0.710 | 15.3 | 0.926 (0.930) |
| NY PM | EARLY CUT | xgboost | 3 | 0.718 / 0.721 / 0.729 | 0.723 | 0.722 | 0.710 | 15.3 | 0.922 (0.930) |
| NY PM | GIVE-BACK | catboost | 3 | 0.600 / 0.583 / 0.586 | 0.590 | 0.600 | 0.679 | 11.3 | 0.603 (0.679) |
| NY PM | GIVE-BACK | extra_trees | 2 | 0.575 / 0.620 | 0.598 | 0.607 | 0.679 | 11.3 | 0.644 (0.679) |
| NY PM | GIVE-BACK | lgbm_all | 3 | 0.576 / 0.621 / 0.553 | 0.583 | 0.595 | 0.679 | 11.3 | 0.620 (0.679) |
| NY PM | GIVE-BACK | random_forest | 2 | 0.608 / 0.626 | 0.617 | 0.625 | 0.679 | 11.3 | 0.646 (0.679) |
| NY PM | GIVE-BACK | xgboost | 3 | 0.595 / 0.571 / 0.574 | 0.580 | 0.592 | 0.679 | 11.3 | 0.621 (0.679) |
| NY PM | STOP-TO-ENTRY | catboost | 3 | 0.492 / 0.534 / 0.565 | 0.530 | 0.505 | 0.444 | 10.0 | 0.854 (0.882) |
| NY PM | STOP-TO-ENTRY | extra_trees | 3 | 0.330 / 0.318 / 0.307 | 0.318 | 0.346 | 0.444 | 10.0 | 0.877 (0.882) |
| NY PM | STOP-TO-ENTRY | lgbm_G | 3 | 0.569 / 0.547 / 0.632 | 0.583 | 0.540 | 0.444 | 10.0 | 0.869 (0.882) |
| NY PM | STOP-TO-ENTRY | lgbm_all | 3 | 0.554 / 0.627 / 0.538 | 0.573 | 0.533 | 0.444 | 10.0 | 0.863 (0.882) |
| NY PM | STOP-TO-ENTRY | lgbm_ctrl | 3 | 0.623 / 0.640 / 0.636 | 0.633 | 0.572 | 0.444 | 10.0 | 0.877 (0.882) |
| NY PM | STOP-TO-ENTRY | random_forest | 3 | 0.507 / 0.562 / 0.532 | 0.534 | 0.510 | 0.444 | 10.0 | 0.876 (0.882) |
| NY PM | STOP-TO-ENTRY | xgboost | 3 | 0.508 / 0.542 / 0.611 | 0.554 | 0.520 | 0.444 | 10.0 | 0.862 (0.882) |
| NY PM | TAKE | catboost | 3 | 0.514 / 0.509 / 0.486 | 0.503 | 0.496 | 0.435 | 15.9 | 0.606 (0.610) |
| NY PM | TAKE | extra_trees | 2 | 0.449 / 0.475 | 0.462 | 0.460 | 0.435 | 15.9 | 0.645 (0.610) |
| NY PM | TAKE | lgbm_all | 3 | 0.450 / 0.471 / 0.449 | 0.457 | 0.454 | 0.435 | 15.9 | 0.603 (0.610) |
| NY PM | TAKE | random_forest | 2 | 0.451 / 0.433 | 0.442 | 0.442 | 0.435 | 15.9 | 0.643 (0.610) |
| NY PM | TAKE | xgboost | 3 | 0.438 / 0.431 / 0.457 | 0.442 | 0.441 | 0.435 | 15.9 | 0.597 (0.610) |
| NY AM | EARLY CUT | catboost | 3 | 0.841 / 0.863 / 0.848 | 0.851 | 0.849 | 0.812 | 10.1 | 0.917 (0.921) |
| NY AM | EARLY CUT | extra_trees | 2 | 0.879 / 0.880 | 0.879 | 0.876 | 0.812 | 10.1 | 0.918 (0.921) |
| NY AM | EARLY CUT | lgbm_all | 3 | 0.861 / 0.852 / 0.850 | 0.854 | 0.852 | 0.812 | 10.1 | 0.916 (0.921) |
| NY AM | EARLY CUT | random_forest | 2 | 0.882 / 0.884 | 0.883 | 0.879 | 0.812 | 10.1 | 0.916 (0.921) |
| NY AM | EARLY CUT | xgboost | 3 | 0.839 / 0.856 / 0.830 | 0.842 | 0.840 | 0.812 | 10.1 | 0.914 (0.921) |
| NY AM | GIVE-BACK | catboost | 3 | 0.550 / 0.540 / 0.513 | 0.534 | 0.540 | 0.627 | 10.0 | 0.704 (0.742) |
| NY AM | GIVE-BACK | extra_trees | 2 | 0.629 / 0.629 | 0.629 | 0.629 | 0.627 | 10.0 | 0.735 (0.742) |
| NY AM | GIVE-BACK | lgbm_all | 3 | 0.534 / 0.572 / 0.552 | 0.553 | 0.557 | 0.627 | 10.0 | 0.715 (0.742) |
| NY AM | GIVE-BACK | random_forest | 2 | 0.603 / 0.621 | 0.612 | 0.613 | 0.627 | 10.0 | 0.729 (0.742) |
| NY AM | GIVE-BACK | xgboost | 3 | 0.587 / 0.545 / 0.529 | 0.553 | 0.558 | 0.627 | 10.0 | 0.708 (0.742) |
| NY AM | STOP-TO-ENTRY | catboost | 3 | 0.570 / 0.635 / 0.587 | 0.597 | 0.559 | 0.398 | 10.0 | 0.898 (0.878) |
| NY AM | STOP-TO-ENTRY | extra_trees | 3 | 0.504 / 0.540 / 0.508 | 0.517 | 0.496 | 0.398 | 10.0 | 0.895 (0.878) |
| NY AM | STOP-TO-ENTRY | lgbm_G | 3 | 0.651 / 0.612 / 0.611 | 0.625 | 0.574 | 0.398 | 10.0 | 0.878 (0.878) |
| NY AM | STOP-TO-ENTRY | lgbm_all | 3 | 0.648 / 0.705 / 0.602 | 0.652 | 0.597 | 0.398 | 10.0 | 0.897 (0.878) |
| NY AM | STOP-TO-ENTRY | lgbm_ctrl | 3 | 0.586 / 0.595 / 0.564 | 0.582 | 0.541 | 0.398 | 10.0 | 0.871 (0.878) |
| NY AM | STOP-TO-ENTRY | random_forest | 3 | 0.545 / 0.509 / 0.562 | 0.539 | 0.513 | 0.398 | 10.0 | 0.892 (0.878) |
| NY AM | STOP-TO-ENTRY | xgboost | 3 | 0.687 / 0.695 / 0.659 | 0.680 | 0.616 | 0.398 | 10.0 | 0.899 (0.878) |
| NY AM | TAKE | catboost | 3 | 0.426 / 0.461 / 0.451 | 0.446 | 0.451 | 0.487 | 11.0 | 0.604 (0.617) |
| NY AM | TAKE | extra_trees | 2 | 0.534 / 0.541 | 0.538 | 0.531 | 0.487 | 11.0 | 0.627 (0.617) |
| NY AM | TAKE | lgbm_all | 3 | 0.466 / 0.470 / 0.512 | 0.483 | 0.483 | 0.487 | 11.0 | 0.606 (0.617) |
| NY AM | TAKE | random_forest | 2 | 0.460 / 0.485 | 0.473 | 0.475 | 0.487 | 11.0 | 0.628 (0.617) |
| NY AM | TAKE | xgboost | 3 | 0.430 / 0.459 / 0.469 | 0.452 | 0.456 | 0.487 | 11.0 | 0.602 (0.617) |

Families on the committee cells: 8; cells: 8.
**VERDICT:** cells where the seed-mean shrunk right beats the live right by > 0.03 with floor met and AUC not lower: [('NY AM', 'STOP-TO-ENTRY', 'catboost', 0.559, 0.398), ('NY AM', 'STOP-TO-ENTRY', 'extra_trees', 0.496, 0.398), ('NY AM', 'STOP-TO-ENTRY', 'lgbm_G', 0.574, 0.398), ('NY AM', 'STOP-TO-ENTRY', 'lgbm_all', 0.597, 0.398), ('NY AM', 'STOP-TO-ENTRY', 'random_forest', 0.513, 0.398), ('NY AM', 'STOP-TO-ENTRY', 'xgboost', 0.616, 0.398), ('NY AM', 'TAKE', 'extra_trees', 0.531, 0.487)]
