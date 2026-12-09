# Abrasive Water Jet Machining: Depth of Cut Prediction

A Python machine-learning workflow for predicting **depth of cut (DOC)**
in Abrasive Water Jet (AWJ) machining using process parameters and
comparing multiple tree-based ensemble regression models.

The script loads an AWJ experimental dataset, preprocesses the required
columns, splits the data into training and test sets, optionally tunes
model hyperparameters with randomized cross-validation, evaluates model
performance, and saves comparison tables and diagnostic plots.

## Features

-   Loads data from CSV or Excel.
-   Uses four AWJ process parameters as input features:
    -   `Pressure`
    -   `TR`
    -   `AFR`
    -   `SOD`
-   Predicts `DOC` (depth of cut).
-   Compares five regression approaches:
    1.  Random Forest Regressor
    2.  Extra Trees Regressor
    3.  Gradient Boosting Regressor
    4.  AdaBoost Regressor
    5.  Voting Regressor
-   Performs optional hyperparameter optimization using
    `RandomizedSearchCV`.
-   Evaluates models using:
    -   Mean Absolute Error (MAE)
    -   Coefficient of determination (R²)
-   Generates model-comparison, feature-importance, and
    actual-versus-predicted plots.
-   Uses XGBoost in the Voting Regressor when installed; otherwise, it
    falls back to `HistGradientBoostingRegressor`.

## Project structure

Place the script in the project root and arrange the data as follows:

``` text
project/
├── your_script.py
└── data/
    └── awj/
        ├── awj_data.csv       # Preferred input
        ├── awj_data.xlsx     # Used if the CSV is not present
        └── results/          # Created automatically
```

The script checks for `data/awj/awj_data.csv` first. If it does not
exist, it attempts to load `data/awj/awj_data.xlsx`.

## Dataset format

The input file must contain these five columns (column names are
case-sensitive after surrounding whitespace is stripped):

  Column       Role            Description
  ------------ --------------- --------------------
  `Pressure`   Input feature   AWJ water pressure
  `TR`         Input feature   Traverse rate
  `AFR`        Input feature   Abrasive flow rate
  `SOD`        Input feature   Stand-off distance
  `DOC`        Target          Depth of cut

The script expects numeric values. Rows containing missing or
non-numeric values in any of these columns are removed during loading.

**Note:** The code does not define the measurement units for the four
input parameters. Ensure that your dataset uses consistent units. The
output/plot labels express DOC in millimetres (`mm`).

## Installation

Python 3.10 or newer is recommended.

Install the required packages:

``` bash
pip install numpy pandas matplotlib scikit-learn openpyxl
```

For the XGBoost estimator in the Voting Regressor, install the optional
dependency:

``` bash
pip install xgboost
```

If XGBoost is unavailable, the script automatically uses scikit-learn's
`HistGradientBoostingRegressor` instead.

The AdaBoost configuration uses the `estimator` parameter, so use a
scikit-learn version that supports it (scikit-learn 1.2 or newer).

## Run the project

From the project root, run:

``` bash
python your_script.py
```

Replace `your_script.py` with the actual filename of the Python script.

The script logs data-loading and training progress to the terminal. With
tuning enabled, it runs randomized hyperparameter searches for the
configured models. This can take substantial time because each search
uses up to 100 parameter samples and 5-fold cross-validation.

## Workflow

1.  **Load data:** CSV is preferred; Excel is used as a fallback.
2.  **Validate and clean:** Required columns are checked, values are
    converted to numeric, and rows with missing values are dropped.
3.  **Prepare features and target:** `Pressure`, `TR`, `AFR`, and `SOD`
    are used to predict `DOC`.
4.  **Split data:** 70% training and 30% testing, using a fixed random
    seed.
5.  **Tune and train:** Each model is tuned with randomized search when
    tuning is enabled; otherwise, it is fitted using its configured
    defaults.
6.  **Evaluate:** Training and test MAE and R² are calculated.
7.  **Rank models:** Results are sorted by descending test R².
8.  **Save results and plots:** Tables and figures are written to
    `data/awj/results/`.

## Configuration

The main settings are defined near the top of the script:

  Setting                                        Default Purpose
  ----------------- ------------------------------------ -----------------------------------------
  `DATA_CSV`                     `data/awj/awj_data.csv` Preferred dataset path
  `DATA_XLSX`                   `data/awj/awj_data.xlsx` Excel fallback path
  `RESULTS_DIR`                       `data/awj/results` Output directory
  `FEATURE_COLS`      `["Pressure", "TR", "AFR", "SOD"]` Input features
  `TARGET_COL`                                     `DOC` Prediction target
  `RANDOM_STATE`                                    `42` Reproducibility seed
  `TEST_SIZE`                                     `0.30` Test-set fraction
  `ENABLE_TUNING`                                 `True` Enable/disable randomized tuning
  `N_ITER`                                         `100` Parameter samples per randomized search
  `CV_FOLDS`                                         `5` Cross-validation folds
  `FIGURE_DPI`                                     `150` Saved figure resolution

To perform a quicker baseline run, set `ENABLE_TUNING = False`. To
change the train/test split or search settings, edit the corresponding
constants.

## Generated outputs

The script creates `data/awj/results/` automatically and saves:

  -----------------------------------------------------------------------
  File                                Contents
  ----------------------------------- -----------------------------------
  `paper_comparative_metrics.csv`     Models ranked by test R², with
                                      train/test MAE and R²

  `best_hyperparameters.csv`          Best parameter values found for
                                      each tuned model (written when
                                      tuning is enabled)

  `r2_comparison.png`                 Train and test R² comparison across
                                      models

  `feature_importance.png`            Feature-importance chart for the
                                      first ranked fitted model that
                                      exposes `feature_importances_`

  `fitting_curves.png`                Actual-versus-predicted plots for
                                      all fitted models, including
                                      train/test metrics
  -----------------------------------------------------------------------

The terminal output also reports the top-ranked model and its test
metrics. The reported winner is the model with the highest test R².

## Evaluation metrics

-   **MAE:** Average absolute difference between actual and predicted
    DOC values. Lower is better.
-   **R²:** Indicates how well predictions explain the variation in the
    target. Higher is generally better; 1.0 represents a perfect fit.

Both training and test metrics are reported to help compare fit on the
training data with performance on held-out data.

## Reproducibility and interpretation

A fixed `RANDOM_STATE` is used for the train/test split, model
initialisation, and randomized searches. Results can still vary across
software versions or environments.

Feature importance is plotted only when the selected estimator exposes
`feature_importances_`. The chart uses the estimator's built-in
impurity-based importance values; these should be interpreted as
model-specific indicators, not as proof of causal influence.

## Notes

-   Keep the dataset in the expected `data/awj/` directory, or update
    the paths in the script.
-   The script does not create sample data; a valid experimental dataset
    must be supplied.
-   The test set is used for final model comparison. For rigorous model
    selection and unbiased performance estimation, consider reserving a
    separate final holdout set if the test results are used repeatedly
    to choose models.
-   The script suppresses Python warnings, so compatibility or data
    issues may require temporarily removing
    `warnings.filterwarnings("ignore")` while debugging.

## License

No license is specified in the supplied code. Add a license file and
update this section if you intend to distribute the project publicly.
