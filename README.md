# CT4101 ML Project
## Dry Bean Classification

This project investigates whether measurements of dry beans
can be used to classify beans into one of seven varieties using
machine learning.

The dataset being used is the Dry Bean Dataset from the UCI Machine Learning Repository.

## Prediction Task

Given 16 numerical measurements of a dry bean, predict its
bean variety.

Target variable:
- Class

Classes:
- Seker
- Barbunya
- Bombay
- Cali
- Dermason
- Horoz
- Sira

## Dataset

Source: UCI Machine Learning Repository  
Dataset: Dry Bean Dataset  
Original records: 13,611  
Duplicate observations removed: 68  
Cleaned records: 13,543  
Features: 16 numerical input features  
DOI: 10.24432/C50S4B  
Licence: CC BY 4.0

No missing values were identified. The original spreadsheet remains unchanged; cleaning is performed within the notebook.

The original data are available from the [UCI Dry Bean Dataset page](https://archive.ics.uci.edu/dataset/602/dry+bean+dataset). Further dataset provenance and licence information are in [data/README.md](data/README.md).

## Models

- Milestone 2: DummyClassifier baseline (`most_frequent`).
- Milestone 3: K-Nearest Neighbours, Decision Tree and Random Forest.
- Milestone 4: Histogram-based Gradient Boosting (`HistGradientBoostingClassifier`).

All four learned models were compared against the baseline. GridSearchCV was used to test different model settings, with macro F1 used to select the best settings.

The table shows mean five-fold cross-validation scores from the training stage. The learned models use their selected tuned settings; the baseline was not tuned. These are not independent test results, and the tuning scores may be slightly optimistic because the same folds were used to select settings.

| Model | Mean training CV macro F1 |
| --- | ---: |
| DummyClassifier baseline | 0.0593 |
| Decision Tree | 0.9237 |
| Random Forest | 0.9375 |
| K-Nearest Neighbours | 0.9374 |
| Gradient Boosting | 0.9415 |

Gradient Boosting was selected as the final model because it achieved the highest observed mean macro F1 and accuracy, along with low variability across folds. The small differences between the leading models do not establish statistically significant superiority.

The selected Gradient Boosting settings were `learning_rate=0.1`, `max_iter=200`, `max_leaf_nodes=31`, `early_stopping=False` and `random_state=42`. The final model retains all sixteen original features.

## Evaluation

Primary metric:
- Macro F1 score

Additional evaluation:
- Accuracy
- Per-class precision and recall
- Confusion matrix

The cleaned dataset was divided using a stratified 80/20 train/test split, giving 10,834 training observations and 2,709 test observations.

The models were evaluated using five-fold stratified cross-validation on the training data. The results were compared before and after hyperparameter tuning. Preprocessing was fitted within the cross-validation pipelines, including standardisation for KNN. Macro F1 was the primary metric for training-stage model selection and tuning.

The tuned Random Forest and selected Gradient Boosting model were used for out-of-fold training error analysis. SIRA had the lowest recall, with the most frequent errors occurring between SIRA and DERMASON.

Only the gradient boosting model and DummyClassifier baseline were fitted on the full training partition and evaluated on the independent held-out test set. The final model configuration was selected before evaluating the test set and was not changed based on the test results.

## Final Results

The following results are from the independent test set of 2,709 observations.

| Model | Test macro F1 | Test accuracy |
| --- | ---: | ---: |
| Gradient Boosting | 0.9306 | 91.88% |
| DummyClassifier baseline | 0.0593 | 26.17% |

Gradient Boosting correctly classified 2,489 of the 2,709 test observations, with 220 incorrect classifications. Its test macro F1 was slightly lower than the mean tuning CV macro F1 of 0.9415. The other learned models were not evaluated on the test set.

## Key Findings

- **Model complexity:** KNN performed best with eleven neighbours among the tested settings. Increasing Decision Tree depth beyond ten did not improve validation performance in the controlled capacity experiment.
- **Computational performance:** KNN was the quickest to fit and Decision Tree had the fastest prediction time in the notebook's timing experiment. Gradient Boosting had the strongest observed training-stage classification performance but the slowest predictions. Timings depend on the hardware and execution conditions.
- **PCA:** Seven principal components retained approximately 99.61% of the standardised training variance. PCA-KNN at the 99% variance threshold achieved a mean training CV macro F1 of 0.9357, compared with 0.9374 using all sixteen original features. This showed that retaining most of the variance doesn't necessarily preserve all of the information needed for classification. Since PCA didn't improve KNN's performance with the settings tested, and the original dataset only contains sixteen features, the original features were retained for the final model.
- **Error analysis:** SIRA was the most difficult variety to classify on the test set. Confusion between SIRA and DERMASON accounted for 104 of the 220 test errors, approximately 47.27%.
- **Global interpretability:** ShapeFactor4, roundness and Compactness had the highest measured permutation importance across the training validation folds.
- **Local interpretability:** An out-of-fold HOROZ observation was incorrectly classified as SIRA with a predicted probability of approximately 99.88%. Raw model probabilities should therefore not be treated as guarantees of correctness.

## Limitations

Training and test observations come from the same original dataset. Performance on beans collected under different conditions, including different imaging equipment or measurement procedures, has not been established. The model only represents seven known varieties, and SIRA and DERMASON remain difficult to distinguish.

Predicted probabilities have not been independently calibrated. Correlated measurements also complicate the interpretation of feature importance. The model is an academic prototype rather than a validated commercial classification system.

## Repository Structure

```text
dry-bean-ml-classification/
├── README.md
├── ASSISTANCE.md
├── requirements.txt
├── .gitignore
├── data/
│   ├── README.md
│   └── raw/
│       └── Dry_Bean_Dataset.xlsx
└── notebooks/
    └── 01_data_audit_and_baseline.ipynb
```

The local `.venv/` is excluded from version control. Dataset provenance and licence information are in `data/README.md`; assistance is declared in `ASSISTANCE.md`.

## Windows Setup and Running the Notebook

Python version used: **Python 3.13.1**.

From the project root in PowerShell, create and activate the virtual environment, then install dependencies:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

Start JupyterLab from the same activated environment:

```powershell
python -m jupyterlab
```

Open `notebooks/01_data_audit_and_baseline.ipynb` using the project virtual environment as the notebook kernel. Restart the kernel and run all cells from top to bottom. In VS Code, select `.venv` as the notebook kernel, restart it and use **Run All**. Keep the raw spreadsheet at `data/raw/Dry_Bean_Dataset.xlsx`.

The notebook performs several cross-validation, hyperparameter tuning and interpretability experiments, so a complete run may take some time.

If the spreadsheet is missing, download it from the [UCI Dry Bean Dataset page](https://archive.ics.uci.edu/dataset/602/dry+bean+dataset), extract the archive and place `Dry_Bean_Dataset.xlsx` in `data/raw/`.

## Current Project Progress

Milestone 2 included:

- Dataset loading and initial dataset inspection.
- Data quality audit of missing values, duplicates, target distribution and numerical summaries.
- Duplicate removal into a separate cleaned DataFrame and separation of predictors and target.
- Stratified train/test split and training-data exploration.
- Pass-through preprocessing setup inside a pipeline.
- Five-fold stratified cross-validation.
- Baseline model evaluation with per-fold scores, means and standard deviations for accuracy and macro F1.

Milestone 3 included:

- Comparison of KNN, Decision Tree and Random Forest.
- Hyperparameter tuning using GridSearchCV.
- Initial and tuned model performance comparison.
- Confusion matrices and per-class error analysis.
- Draft discussion and conclusion.

### Milestone 4

- Gradient Boosting and expanded model comparison.
- Model complexity and computational performance analysis.
- Feature correlation and PCA.
- Final model selection using the original sixteen features.
- Global permutation importance.
- Local feature sensitivity analysis.
- Independent test evaluation of the selected model and baseline.
- Per-class recall confidence intervals.
- Extended error analysis and final conclusions.

The machine learning investigation is complete.
