# Model Card: Dry Bean Classification

## 1. Model Overview

The final CT4101 model is scikit-learn's `HistGradientBoostingClassifier`, which predicts dry bean variety from sixteen morphological measurements. It combines decision trees through sequential boosting, using histogram-based splits and a log-loss objective.

Selected settings: `learning_rate=0.1`, `max_iter=200`, `max_leaf_nodes=31`, `early_stopping=False` and `random_state=42`.

Gradient Boosting achieved the highest observed mean training cross-validation macro F1 and accuracy, with low fold variability. This supported its selection over KNN, Decision Tree and Random Forest, without establishing statistically significant superiority.

## 2. Intended Use

The model is intended for academic and experimental classification of seven known dry bean varieties. It could inform future automated agricultural sorting, provided measurements are extracted consistently.

Its evaluated scope covers observations from the original dataset. Unseen varieties, different collection conditions and operational sorting are outside that scope. It accepts numerical measurements, not images, and does not implement image segmentation or feature extraction.

## 3. Dataset and Training

Source and citation: *Dry Bean* [Dataset] (2020). [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/602/dry+bean+dataset). DOI: [10.24432/C50S4B](https://doi.org/10.24432/C50S4B). Licence: CC BY 4.0.

The original spreadsheet contains 13,611 observations. Removing 68 exact duplicate rows within the notebook left 13,543. No missing values were identified, and the raw spreadsheet remains unchanged.

Inputs are `Area`, `Perimeter`, `MajorAxisLength`, `MinorAxisLength`, `AspectRation`, `Eccentricity`, `ConvexArea`, `EquivDiameter`, `Extent`, `Solidity`, `roundness`, `Compactness`, `ShapeFactor1`, `ShapeFactor2`, `ShapeFactor3` and `ShapeFactor4`. The target is `Class`; its seven labels appear in the per-class table below.

A stratified 80/20 split produced 10,834 training and 2,709 test observations. Five-fold stratified cross-validation and GridSearchCV used training data only, selecting settings by macro F1.

Duplicates were removed before splitting, the target was excluded from predictors, and candidate preprocessing was fitted within cross-validation pipelines. The final pipeline passes all sixteen numerical features through unchanged, without scaling, imputation or PCA. Its configuration was fixed before test evaluation, then fitted on the full training partition. Test results did not prompt changes.

## 4. Evaluation and Performance

Macro F1 was the primary metric because it gives each variety equal importance despite class imbalance.

The selected model's mean tuning CV macro F1 was **0.9415**, with a fold standard deviation of **0.0025** and mean accuracy of **92.94%**. These training-stage scores may be optimistic because the folds also guided hyperparameter selection.

Independent held-out test results were:

| Model | Test macro F1 | Test accuracy |
| --- | ---: | ---: |
| Gradient Boosting | 0.9306 | 91.88% |
| DummyClassifier (`most_frequent`) | 0.0593 | 26.17% |

The final model correctly classified 2,489 observations and misclassified 220. Its test macro F1 was slightly below its tuning CV mean. Other learned models were not evaluated on this test set.

Per-class results for Gradient Boosting on the independent test set:

| Variety | Precision | Recall | F1 | Support |
| --- | ---: | ---: | ---: | ---: |
| BARBUNYA | 0.9129 | 0.9094 | 0.9112 | 265 |
| BOMBAY | 1.0000 | 1.0000 | 1.0000 | 104 |
| CALI | 0.9157 | 0.9325 | 0.9240 | 326 |
| DERMASON | 0.9113 | 0.9126 | 0.9119 | 709 |
| HOROZ | 0.9640 | 0.9355 | 0.9495 | 372 |
| SEKER | 0.9552 | 0.9458 | 0.9505 | 406 |
| SIRA | 0.8601 | 0.8748 | 0.8674 | 527 |

SIRA had the lowest precision, recall and F1. DERMASON was predicted as SIRA 53 times, and SIRA as DERMASON 51 times: 104 errors, or 47.27% of all test errors.

Approximate individual 95% Wilson recall intervals were 84.38–90.03% for SIRA and 96.44–100% for BOMBAY. BOMBAY's perfect observed recall across 104 examples does not establish perfect future performance. These intervals assume binomial sampling with a fixed model; they exclude distribution shift and model-selection uncertainty.

## 5. Model Interpretability

Validation-fold permutation importance ranked ShapeFactor4, roundness and Compactness highest. Correlated features can share information, so low individual importance does not establish irrelevance. Shuffling can also create unrealistic measurement combinations.

One out-of-fold HOROZ observation was predicted as SIRA with probability 0.998837, approximately 99.88%. High model probability therefore does not guarantee correctness; calibration was not assessed.

Local sensitivity analysis replaced individual measurements with fold-training medians. It covered only two observations, depended on the reference values and did not capture all feature interactions. Independent replacements may produce unrealistic beans and do not provide causal explanations.

## 6. Limitations and Responsible Use

Observed limitations include class imbalance, recurring SIRA–DERMASON confusion and correlated measurements. Exploratory overlap suggests similar morphology contributes to errors, but this is not a confirmed causal explanation.

Training and test observations share one dataset. Generalisation to different growing conditions, imaging equipment or measurement procedures remains untested; distribution shift could reduce performance.

Incorrect operational sorting could mix varieties, reject acceptable beans or create financial losses. These are potential consequences, not outcomes measured here. External validation, probability calibration assessment and human oversight are needed before operational deployment. This remains an academic prototype.

## 7. Reproducibility

The notebook records Python 3.13.1. Dependencies are pinned in [requirements.txt](requirements.txt). Random seed 42 controls the split, shuffled cross-validation and final classifier.

Follow the [README execution instructions](README.md), restart the kernel and run all cells in order. Supporting materials are the [final notebook](notebooks/01_data_audit_and_baseline.ipynb), [dataset documentation](data/README.md) and [assistance declaration](ASSISTANCE.md).
