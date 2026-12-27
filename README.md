# HAB_Phase2.1

Code and trained models for:

> **Predictability of the Microcystis Visual Index in California's Sacramento-San Joaquin Delta: A Data-Driven Assessment**
> Gourab Saha, Kevin He, Ellen Preece, Emily Richardson, Silvia Angles, Laura Twardochleb, Prabhjot Sandhu
> Manuscript submitted for publication.

The notebooks train and evaluate three machine learning models (Random Forest, XGBoost and an artificial neural network, ANN) that predict the class of the Microcystis Visual Index (MVI) as **Absent**, **Low** or **High** from water quality, flow and velocity. They also test whether adding synthetic High observations with SMOTE (Synthetic Minority Over-sampling Technique) changes performance.

## Quick start

The trained models are included, so the results can be checked without training.

1. **Download the repository.**

   ```bash
   git clone https://github.com/gourab-saha010/HAB_Phase2.1.git
   cd HAB_Phase2.1
   ```

2. **Create the environment.**

   ```bash
   conda env create -f ML_environment.yaml
   conda activate ML_2026
   ```

3. **Request the input file** (see [Data](#data)) and place it in the `inputs/` folder. Every notebook needs it.

4. **Start Jupyter from the repository folder** and open the notebooks. All paths are relative to this folder.

   ```bash
   jupyter notebook
   ```

5. **Run Notebooks 5, 2.1, 4 and 1.** None of them trains a model. Run Notebook 5 before 2.1, because it writes the metrics table that 2.1 checks.

> **Caution:** Notebooks 2 and 3 train the models. They take many hours and overwrite the files in `Outputs/models/`. To restore the original models afterwards, run `git checkout -- Outputs/models`.

## Notebooks

| Notebook | Purpose | Needs, besides the input file | Trains models |
|---|---|---|---|
| `1_Data_Analysis` | Class counts, scatter plots, box plots, correlations | – | No |
| `2_ML_Models_Simulation` | Tune, train and evaluate the three models | – | **Yes**, about 14.5 hours |
| `2.1_PerClass_Performance_Verification` | Recompute metrics from the saved models and compare them with the saved table | Notebook 2 models; metrics table from Notebook 2 or 5 | No |
| `3_SMOTE_ClassImbalance` | Repeat the training with SMOTE and compare with Notebook 2 | Notebook 2 models | **Yes**, about 20 hours per SMOTE target |
| `4_SMOTE_Fraction_Comparison` | Compare the models without SMOTE and with three SMOTE targets | Notebook 2 and 3 models | No |
| `5_HAB_Diagnostic_Analysis` | Feature importance, error patterns, errors by station, predicted probabilities | Notebook 2 models | No |

Training times are from the authors' computer. The Notebook 3 time is for the `half` target.

### Repeating the training

Run Notebook 2, then Notebook 3 three times with `HIGH_TARGET_FRACTION_OF_LOW` set to `1.0`, `0.5` and `1/3`, then Notebooks 4, 5 and 2.1. For a quick test, work in a copy of the repository and lower `RF_N_ITER`, `XGB_N_ITER` and `ANN_N_ITER`.

## Folder structure

```text
HAB_Phase2.1/
├── README.md
├── LICENSE
├── ML_environment.yaml
├── 1_Data_Analysis.ipynb
├── 2_ML_Models_Simulation.ipynb
├── 2.1_PerClass_Performance_Verification.ipynb
├── 3_SMOTE_ClassImbalance.ipynb
├── 4_SMOTE_Fraction_Comparison.ipynb
├── 5_HAB_Diagnostic_Analysis.ipynb
├── inputs/                       # sample data; place the requested input file here
└── Outputs/
    ├── models/
    │   ├── 2_RF_XGB_ANN/         # models without SMOTE
    │   └── 3_ClassImbalance/     # models with SMOTE: full/, half/, third/
    ├── csv/                      # tables, written by the notebooks
    └── figures/                  # figures in PNG and EPS, written by the notebooks
```

Each model folder contains `best_random_forest_model.joblib`, `best_xgboost_model.joblib` and `best_ann_model.keras`. The notebooks create the `csv/` and `figures/` folders if they do not exist.

## Data

The input file is available on request from Gourab Saha (gourab.saha@water.ca.gov). Keep its original name:

`Data_25samples_with_flow_and_velocity_Summar_Fall_subset2_2_1_update.csv`

It has 1,006 observations from 35 stations and 39 columns:

| Columns | Description |
|---|---|
| `Source`, `Station`, `Station_1`, `Latitude`, `Longitude`, `Date`, `concat` | Data source, station and sampling date |
| `Temperature`, `Conductivity`, `DissolvedOxygen`, `pH`, `TurbidityFNU` | Field water quality |
| `DissAmmonia`, `DissNitrateNitrite`, `DissOrthophos`, `TotPhos` | Nutrients |
| `Visual_Index` | Target class, grouped from the 1–5 MVI score: 1 = Absent (MVI 1; 475 rows), 2 = Low (MVI 2–3; 511 rows), 3 = High (MVI 4–5; 20 rows) |
| `Instant_flow`, `Instant_velocity` | Flow (cms) and velocity (m/s) for the sampling event, simulated with DSM2 |
| `<period>_avg_flow`, `<period>_avg_velocity` | Average flow and velocity |
| `<period>_avg_abs_flow`, `<period>_avg_abs_velocity` | Average of absolute flow and velocity |

`<period>` is `3_day`, `7_day`, `14_day`, `1_month` or `2_month`.

### Sample data

`inputs/Sample_Data_50rows.csv` contains 50 observations from the input file: 21 Absent, 21 Low and 8 High, with at least one from each of the 35 stations. It shows the format of the data and is not a random sample.

To check that Notebooks 5, 2.1 and 4 run before you receive the full file, copy the sample and give the copy the input file name shown above. The results will differ from those in the paper, and Notebook 2.1 will report mismatches.

## Method

- **Predictors (8):** temperature (°C), conductivity (µS/cm), turbidity (FNU), dissolved ammonia, nitrate + nitrite and orthophosphate (mg/L), 1-month average flow (cms, m³/s) and 1-month average velocity (m/s).
- **Data split:** stratified 80% training (804) and 20% test (202), with a fixed random state. The scaler is fitted on the training set only.
- **Tuning:** random search with stratified 5-fold cross-validation, testing 3,000 combinations each for Random Forest and XGBoost and 600 for the ANN. The score is accuracy with class-balanced weights.
- **Early stopping:** the final XGBoost and ANN fits use 15% of the training set as a validation set.
- **Class imbalance:** class-balanced sample weights for Random Forest and XGBoost; a penalty matrix that sets the cost of each type of error for XGBoost and the ANN; and SMOTE for the High class in Notebook 3.
- **Metrics:** accuracy, balanced accuracy, and macro-averaged precision, recall and F1, all unweighted.

## Notes for interpreting and reproducing the results

- The test set has only 4 High observations, so each one changes High recall by 0.25.
- In Notebook 3, SMOTE is applied before the cross-validation folds are drawn. The folds contain synthetic observations, which makes the cross-validation scores optimistic. The test set contains only real observations.
- During cross-validation of XGBoost and the ANN, the held-out fold is used for both early stopping and scoring.
- XGBoost training stops after 10 rounds without improvement in validation loss, and predictions use all fitted rounds, including those 10. During tuning, each cross-validation fold is scored with the rounds before the best one, or with all rounds when the best round is the first.
- TensorFlow is not seeded, so retraining gives a somewhat different ANN. The saved models reproduce the reported results.
- Package versions are not pinned. Loading the saved models with very different versions of scikit-learn, XGBoost or Keras may cause warnings or errors.

## License and contact

This repository is released under the MIT License; see the `LICENSE` file.

Questions and data requests: Gourab Saha, California Department of Water Resources, gourab.saha@water.ca.gov
