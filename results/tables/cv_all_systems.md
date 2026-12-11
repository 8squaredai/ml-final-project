| experiment | system | model | inputs | n | error_rate | error_rate_fold_sd | wrongly_excluded | wrongly_included | mae_bmi | auc | brier | mean_prob_minus_rate |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| baseline | B0_trust_self_report | B0_trust_self_report | self-report only | 8409 | 0.0788 | 0.0038 | 0.0649 | 0.0139 | 1.4801 | 0.9777 | 0.0586 | -0.0389 |
| baseline | B1_mean_correction | B1_mean_correction | self-report only | 8409 | 0.0722 | 0.0042 | 0.0389 | 0.0333 | 1.3770 | 0.9777 | 0.0546 | 0.0054 |
| E1 | linear|a_core | linear | a_core | 8409 | 0.0689 | 0.0029 | 0.0371 | 0.0318 | 1.3347 | 0.9792 | 0.0523 | 0.0039 |
| E1 | ridge|a_core | ridge | a_core | 8409 | 0.0689 | 0.0029 | 0.0371 | 0.0318 | 1.3345 | 0.9792 | 0.0523 | 0.0039 |
| E1 | logistic|a_core | logistic | a_core | 8409 | 0.0690 | 0.0030 | 0.0377 | 0.0313 |  | 0.9792 | 0.0511 | -0.0000 |
| E1 | boosting_reg|a_core | boosting_reg | a_core | 8409 | 0.0677 | 0.0042 | 0.0342 | 0.0334 | 1.3452 | 0.9794 | 0.0513 | 0.0050 |
| E1 | boosting_clf|a_core | boosting_clf | a_core | 8409 | 0.0692 | 0.0048 | 0.0383 | 0.0309 |  | 0.9783 | 0.0506 | 0.0003 |
| E2 | linear|b_core_ses | linear | b_core_ses | 8409 | 0.0692 | 0.0030 | 0.0370 | 0.0322 | 1.3342 | 0.9792 | 0.0524 | 0.0038 |
| E2 | ridge|b_core_ses | ridge | b_core_ses | 8409 | 0.0691 | 0.0032 | 0.0369 | 0.0322 | 1.3338 | 0.9792 | 0.0524 | 0.0038 |
| E2 | logistic|b_core_ses | logistic | b_core_ses | 8409 | 0.0696 | 0.0026 | 0.0381 | 0.0315 |  | 0.9790 | 0.0513 | -0.0002 |
| E2 | boosting_reg|b_core_ses | boosting_reg | b_core_ses | 8409 | 0.0672 | 0.0046 | 0.0342 | 0.0329 | 1.3377 | 0.9793 | 0.0512 | 0.0047 |
| E2 | boosting_clf|b_core_ses | boosting_clf | b_core_ses | 8409 | 0.0689 | 0.0034 | 0.0382 | 0.0307 |  | 0.9788 | 0.0513 | 0.0001 |
| E2 | linear|c_core_hist | linear | c_core_hist | 8409 | 0.0684 | 0.0032 | 0.0366 | 0.0318 | 1.3344 | 0.9793 | 0.0525 | 0.0038 |
| E2 | ridge|c_core_hist | ridge | c_core_hist | 8409 | 0.0683 | 0.0034 | 0.0365 | 0.0318 | 1.3341 | 0.9793 | 0.0525 | 0.0038 |
| E2 | logistic|c_core_hist | logistic | c_core_hist | 8409 | 0.0684 | 0.0018 | 0.0378 | 0.0306 |  | 0.9792 | 0.0513 | 0.0000 |
| E2 | boosting_reg|c_core_hist | boosting_reg | c_core_hist | 8409 | 0.0677 | 0.0044 | 0.0351 | 0.0326 | 1.3402 | 0.9796 | 0.0514 | 0.0048 |
| E2 | boosting_clf|c_core_hist | boosting_clf | c_core_hist | 8409 | 0.0704 | 0.0057 | 0.0400 | 0.0304 |  | 0.9784 | 0.0515 | 0.0005 |
| E2 | linear|c2_core_ses_hist | linear | c2_core_ses_hist | 8409 | 0.0691 | 0.0038 | 0.0370 | 0.0321 | 1.3334 | 0.9792 | 0.0525 | 0.0037 |
| E2 | ridge|c2_core_ses_hist | ridge | c2_core_ses_hist | 8409 | 0.0691 | 0.0038 | 0.0370 | 0.0321 | 1.3330 | 0.9792 | 0.0525 | 0.0037 |
| E2 | logistic|c2_core_ses_hist | logistic | c2_core_ses_hist | 8409 | 0.0684 | 0.0013 | 0.0373 | 0.0310 |  | 0.9790 | 0.0515 | -0.0002 |
| E2 | boosting_reg|c2_core_ses_hist | boosting_reg | c2_core_ses_hist | 8409 | 0.0677 | 0.0061 | 0.0344 | 0.0333 | 1.3343 | 0.9797 | 0.0510 | 0.0045 |
| E2 | boosting_clf|c2_core_ses_hist | boosting_clf | c2_core_ses_hist | 8409 | 0.0690 | 0.0055 | 0.0383 | 0.0307 |  | 0.9788 | 0.0519 | 0.0001 |
| E2 | linear|c3_full_history_devonly | linear | c3_full_history_devonly | 8409 | 0.0691 | 0.0035 | 0.0316 | 0.0375 | 1.3206 | 0.9807 | 0.0518 | 0.0122 |
| E2 | ridge|c3_full_history_devonly | ridge | c3_full_history_devonly | 8409 | 0.0690 | 0.0037 | 0.0316 | 0.0373 | 1.3191 | 0.9807 | 0.0518 | 0.0122 |
| E2 | logistic|c3_full_history_devonly | logistic | c3_full_history_devonly | 8409 | 0.0686 | 0.0027 | 0.0366 | 0.0320 |  | 0.9805 | 0.0508 | -0.0001 |
| E2 | boosting_reg|c3_full_history_devonly | boosting_reg | c3_full_history_devonly | 8409 | 0.0671 | 0.0040 | 0.0332 | 0.0339 | 1.3100 | 0.9809 | 0.0503 | 0.0050 |
| E2 | boosting_clf|c3_full_history_devonly | boosting_clf | c3_full_history_devonly | 8409 | 0.0665 | 0.0039 | 0.0375 | 0.0290 |  | 0.9818 | 0.0499 | -0.0004 |
| E2 | linear|d_core_race | linear | d_core_race | 8409 | 0.0680 | 0.0026 | 0.0364 | 0.0316 | 1.3322 | 0.9793 | 0.0523 | 0.0042 |
| E2 | ridge|d_core_race | ridge | d_core_race | 8409 | 0.0678 | 0.0029 | 0.0363 | 0.0315 | 1.3318 | 0.9793 | 0.0523 | 0.0042 |
| E2 | logistic|d_core_race | logistic | d_core_race | 8409 | 0.0675 | 0.0032 | 0.0373 | 0.0302 |  | 0.9792 | 0.0511 | -0.0001 |
| E2 | boosting_reg|d_core_race | boosting_reg | d_core_race | 8409 | 0.0668 | 0.0049 | 0.0342 | 0.0326 | 1.3314 | 0.9795 | 0.0512 | 0.0047 |
| E2 | boosting_clf|d_core_race | boosting_clf | d_core_race | 8409 | 0.0664 | 0.0041 | 0.0373 | 0.0290 |  | 0.9788 | 0.0505 | -0.0002 |
