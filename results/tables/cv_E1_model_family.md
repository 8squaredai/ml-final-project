| experiment | system | model | inputs | n | error_rate | error_rate_fold_sd | wrongly_excluded | wrongly_included | mae_bmi | auc | brier | mean_prob_minus_rate |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| baseline | B0_trust_self_report | B0_trust_self_report | self-report only | 8409 | 0.0788 | 0.0038 | 0.0649 | 0.0139 | 1.4801 | 0.9777 | 0.0586 | -0.0389 |
| baseline | B1_mean_correction | B1_mean_correction | self-report only | 8409 | 0.0722 | 0.0042 | 0.0389 | 0.0333 | 1.3770 | 0.9777 | 0.0546 | 0.0054 |
| E1 | linear|a_core | linear | a_core | 8409 | 0.0689 | 0.0029 | 0.0371 | 0.0318 | 1.3347 | 0.9792 | 0.0523 | 0.0039 |
| E1 | ridge|a_core | ridge | a_core | 8409 | 0.0689 | 0.0029 | 0.0371 | 0.0318 | 1.3345 | 0.9792 | 0.0523 | 0.0039 |
| E1 | logistic|a_core | logistic | a_core | 8409 | 0.0690 | 0.0030 | 0.0377 | 0.0313 |  | 0.9792 | 0.0511 | -0.0000 |
| E1 | boosting_reg|a_core | boosting_reg | a_core | 8409 | 0.0677 | 0.0042 | 0.0342 | 0.0334 | 1.3452 | 0.9794 | 0.0513 | 0.0050 |
| E1 | boosting_clf|a_core | boosting_clf | a_core | 8409 | 0.0692 | 0.0048 | 0.0383 | 0.0309 |  | 0.9783 | 0.0506 | 0.0003 |
