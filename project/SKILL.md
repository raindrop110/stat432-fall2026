---
name: linear-svm-classification
description: Fit, evaluate, and audit a linear support vector classifier on labeled binary datasets with numeric, categorical, or text predictors.
---

# Linear SVM classification

## Define the task and prepare the data

- State the unit of observation, prediction question, positive label, and predictor availability at prediction time. Check counts, missingness, repeated records, and label validity. Exclude IDs and outcome-derived fields from predictors.
- Choose splits that match the intended use. Use chronological splits for future prediction, group-aware splits for repeated entities or duplicate records, and stratified random splits for independent observations. Reuse prescribed splits for comparisons. Record the seed, software versions, and exact split membership using stable row IDs. Also verify group disjointness and class counts. For a reproduction, compare split membership before comparing model scores. Reserve the test set before selecting features, settings, or thresholds.
- Build a pipeline. Impute and scale numeric predictors, encode categorical predictors with unknown-category handling, and use sparse TF-IDF for text. Document missing-text handling and grouping rules. Learn vocabulary, encoding, imputation, and scaling from each fitting fold. Keep row-wise cleanup reproducible.

## Fit and evaluate

1. Fit a linear SVM (for example, scikit-learn's LinearSVC). Tune C on shared training folds using a small logarithmic grid. For imbalanced data, consider class weights and justify the choice. Record convergence warnings and resolve them using training data.
2. Select the ranking metric before fitting. For rare positive labels, use average precision (AP) and report positive prevalence as the constant-score baseline. For feature-set comparisons, reuse the same folds and holdout.
3. If binary flags are needed, pick a cutoff on out-of-fold training decision scores using a stated criterion, such as maximum positive-class F1 or a required precision. SVM decision scores are margins. Use calibration fitted on training data if probabilities are required.
4. Lock the setup, refit on all training rows, and evaluate once on the holdout. Report AP, precision, recall, and TP/FP/FN/TN. Interpret the threshold trade-off and dataset limitations. Describe any differences from a reference run before comparing scores.

## Review the run

- Return row and class counts, split or fold evidence, predictor sets, candidate and selected settings, threshold criterion, and package versions. Report only results produced by executed code.
- Confirm that TP + FN equals the holdout positive count and that all four confusion cells sum to the holdout size. Recalculate precision and recall from the counts and verify AP uses continuous scores.
- Record what the agent did correctly, any issues found, and the changes made to the workflow. Keep original inputs unchanged.