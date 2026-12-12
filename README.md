# Data Mining --- Obesity Dataset

**Module:** CMI3507/7507 --- Assessment 2 (Obesity option)\
**Project type:** Executable Python learning and reference notebook

## Overview

This project is a Jupyter Notebook-based data mining workflow for
exploring an MSOA-level health and wellbeing dataset, with a focus on
obesity prevalence. It covers data loading, quality checks, descriptive
statistics, exploratory data analysis (EDA), and an illustrative
regression workflow for predicting `OB_Perc`.

The notebook is intended as a working reference. Example research
questions, feature choices, model results, and interpretations must be
reviewed and completed independently before being used in assessed work.

## Project contents

-   `Talha_WorkBook_Final.ipynb` --- main executable notebook.
-   `Health_Wellbeing_PopN_Stats_MSOA_-462988376208509794.csv` --- input
    dataset required by the notebook.
-   `obesity_outputs/` --- generated output directory, created when the
    notebook runs:
    -   `figures/` --- charts and visual outputs.
    -   `tables/` --- exported CSV tables and model results.

Keep the notebook and source CSV together, or place the CSV in a `data/`
subfolder.

## Requirements

-   Python 3.9 or newer (use a version supported by your installed
    scientific Python packages).
-   Jupyter Notebook or JupyterLab.
-   The Python packages listed below.

### Install dependencies

It is recommended to create and activate a virtual environment first.

**macOS / Linux**

``` bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

**Windows (PowerShell)**

``` powershell
py -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

## Dataset setup

The notebook expects this exact CSV filename:

``` text
Health_Wellbeing_PopN_Stats_MSOA_-462988376208509794.csv
```

It searches for the file in these locations:

1.  The current working directory (normally the notebook's folder).
2.  A `data/` folder inside the current working directory.
3.  `/mnt/data/` (an environment-specific fallback).

If the file is not found, move or copy the CSV to the notebook folder or
its `data/` folder. Do not rename it unless you also update
`DATA_FILENAME` in the notebook.

The source dataset is expected to contain the fields used by the
notebook, including `OB_Perc`, demographic/geographic fields, and the
listed wellbeing and amenity measures. The notebook includes checks for
expected columns; review the source data dictionary and metadata before
interpreting the fields.

## Run the notebook

1.  Open a terminal in the project folder.

2.  Activate the virtual environment.

3.  Start Jupyter:

    ``` bash
    jupyter notebook
    ```

    Or use JupyterLab:

    ``` bash
    jupyter lab
    ```

4.  Open `Talha_WorkBook_Final.ipynb`.

5.  Run the cells from top to bottom using **Run All**.

If Jupyter reports a missing module, install the missing package in the
same environment used to launch Jupyter. For example:

``` bash
python -m pip install jupyter
```

## Notebook workflow

The notebook is organized into these main stages:

1.  **Environment and reproducibility** --- imports, random seed,
    display configuration, and output folders.
2.  **Data loading** --- reads the source CSV into pandas.
3.  **Data quality** --- inspects data types, missing values,
    duplicates, and percentage ranges.
4.  **Descriptive statistics** --- summarizes selected obesity,
    diabetes, green-space, activity, and population variables.
5.  **Research questions** --- provides examples to replace with two
    independently formulated and justified questions.
6.  **Obesity-focused EDA** --- examines regional patterns,
    higher/lower-obesity areas, correlations, and feature comparisons.
7.  **Prediction demonstration** --- uses `OB_Perc` as a continuous
    regression target and compares a mean baseline, Ridge regression,
    and Random Forest.
8.  **Validation and interpretation** --- includes hold-out evaluation,
    cross-validation, permutation importance, and an optional
    geography-held-out robustness check.
9.  **Exports and final checks** --- writes selected tables and figures
    to the output directory.

## Generated outputs

The notebook creates the following folders automatically:

``` text
obesity_outputs/
├── figures/
└── tables/
```

CSV tables include variable-quality profiling, descriptive statistics,
regional obesity summaries, high/low obesity MSOA examples, Spearman
correlations, quartile comparisons, hold-out model metrics,
cross-validation metrics, and permutation importance. Exact outputs
depend on the notebook cells and the data available when it is run.

## Important modelling and interpretation notes

-   The prediction target is `OB_Perc`.
-   Do not use `OB_Perc`, `OB_EstNum`, `OB_Sc`, `OB_TotSc`, or
    target-derived composite scores such as `TOTALSCORE` / `TOT_SCORE`
    as predictors. These can introduce target leakage.
-   The notebook's model and feature choices are demonstrations, not
    automatically validated final methodology.
-   A random MSOA train/test split does not establish generalisation to
    unseen geographic regions. Review the optional region-held-out
    evaluation as a separate robustness check.
-   Results describe area-level patterns. They do not establish
    individual-level risk or causality.
-   The CSV alone does not provide verified public investment levels.
    The optional investment section illustrates a join structure only; a
    real analysis requires independently sourced, compatible investment
    data.

## Before using results in a report

-   Replace the example research questions with your own two justified
    questions.
-   Check the dataset's source metadata, geography, measurement dates,
    and definitions.
-   Explain missingness and justify any cleaning or transformations.
-   Justify predictors, exclusions, model selection, and validation
    strategy.
-   Review uncertainty, data limitations, leakage, and geographic
    generalisation.
-   Discuss ethical concerns such as ecological fallacy, geographical
    stigmatisation, and proxy discrimination.
-   Verify all figures, tables, metrics, and interpretations yourself.
-   Follow the assessment brief for report length, literature review,
    APA 7th referencing, figures/tables, and code appendix.
-   Disclose AI use accurately in accordance with your university's
    policy.

## Reproducibility

The notebook sets `RANDOM_STATE = 42` and seeds NumPy for reproducible
operations where supported. Results may still vary across software
versions or execution environments. Record your Python and package
versions when preparing a final analysis.

## Disclaimer

This repository is an educational data analysis workbook, not a clinical
or public-health decision tool. Its area-level findings should not be
interpreted as diagnoses, individual predictions, causal evidence, or
policy recommendations without further validation and appropriate domain
expertise.
