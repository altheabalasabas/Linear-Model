# Predicting Concrete Compressive Strength Using Linear Models

## Project overview

This project analyzes the **Concrete Compressive Strength** dataset
compiled by I-Cheng Yeh and hosted by the UCI Machine Learning
Repository. The goal is to examine how concrete mixture ingredients and
curing age are associated with compressive strength, and to assess
whether adding selected nonlinear terms improves the model.

The main report is an R Markdown document:

-   `Linear_Models_SA2_fixed_v2.Rmd`

The document is configured to produce a PDF report with a table of
contents and numbered sections.

## Dataset

The R Markdown file downloads the original dataset from the UCI Machine
Learning Repository when it is knitted. An internet connection is
therefore required for the initial data download.

-   Dataset: [Concrete Compressive
    Strength](https://archive.ics.uci.edu/dataset/165/concrete-compressive-strength)
-   Original dataset reference: Yeh (1998)
-   Observations: 1,030
-   Explanatory variables: 8 quantitative variables
-   Response: concrete compressive strength (MPa)

### Variables

  Variable             Description                                Unit
  -------------------- ------------------------------------------ -------
  `Cement`             Cement quantity in the mixture             kg/m³
  `Slag`               Blast furnace slag quantity                kg/m³
  `FlyAsh`             Fly ash quantity                           kg/m³
  `Water`              Water quantity                             kg/m³
  `Superplasticizer`   Superplasticizer quantity                  kg/m³
  `CoarseAgg`          Coarse aggregate quantity                  kg/m³
  `FineAgg`            Fine aggregate quantity                    kg/m³
  `Age`                Age of concrete                            days
  `Strength`           Concrete compressive strength (response)   MPa

## Analysis workflow

The report carries out the following steps:

1.  **Import and prepare the data**
    -   Downloads and extracts the UCI Excel dataset.
    -   Renames the nine columns to consistent variable names.
    -   Creates a reproducible 50/50 training and validation split using
        `set.seed(1205)`.
    -   Checks missing values, distinct values, distributions, and
        correlations.
2.  **Fit the initial multiple linear regression**
    -   Fits an OLS model using all eight explanatory variables.
    -   Reports coefficient estimates and overall model-fit statistics.
3.  **Check unusual and influential observations**
    -   Examines studentized residuals, leverage, Cook's distance, and
        DFFITS.
    -   Performs a sensitivity comparison without automatically removing
        flagged observations.
4.  **Assess regression assumptions**
    -   Uses residual diagnostic plots and a spread-level plot.
    -   Runs the Breusch-Pagan test and Ramsey RESET test.
    -   Examines component-plus-residual plots.
    -   Reports HC3 heteroscedasticity-consistent standard errors.
5.  **Assess collinearity**
    -   Calculates variance inflation factors (VIF).
    -   Calculates a condition number.
    -   Reviews correlations among explanatory variables.
6.  **Compare candidate models**
    -   Evaluates all possible subsets of the eight predictors (256
        candidate models, including the intercept-only model).
    -   Compares adjusted R-squared, Mallows' Cp, AIC, BIC, and LOOCV
        RMSE.
    -   Uses the BIC-selected formula as the locked model for the
        subsequent validation analysis.
7.  **Perform Bayesian model averaging**
    -   Calculates approximate BIC-based model weights.
    -   Applies symmetric Occam's Window with `Delta_BIC <= 6`.
    -   Calculates posterior inclusion probabilities and compares
        averaged predictions with the best-BIC model.
8.  **Evaluate validation performance**
    -   Evaluates the locked training-sample model on the held-out
        validation sample.
    -   Reports RMSE, MAE, and validation R-squared.
    -   Displays observed-versus-predicted values.
    -   Fits the same pre-specified formula separately to the validation
        sample as a confirmatory parameter-estimation exercise.
9.  **Investigate polynomial and interaction effects**
    -   Compares the full linear model with a second-order model.
    -   Adds squared terms for `Cement` and `Age`, and their
        interaction.
    -   Calculates conditional partial slopes and plots a
        predicted-strength surface while holding the other mixture
        variables at their training-sample means.

## Requirements

-   R
-   RStudio (recommended)
-   An internet connection for downloading the dataset and installing
    packages
-   A LaTeX distribution with `xelatex` available to generate the PDF
    (for example, TinyTeX)

The R Markdown document checks for and installs the following R packages
if they are not already installed:

-   `readxl`
-   `ggplot2`
-   `dplyr`
-   `tidyr`
-   `knitr`
-   `car`
-   `lmtest`
-   `sandwich`
-   `MASS`

## How to run

1.  Download or open `Linear_Models_SA2_fixed_v2.Rmd` in RStudio.
2.  Make sure R and a LaTeX distribution with `xelatex` are installed.
3.  Connect to the internet so the report can download the UCI dataset
    and any missing R packages.
4.  Open the `.Rmd` file in RStudio.
5.  Click **Knit** and choose the PDF output if prompted.
6.  Review the generated PDF, including the tables, diagnostic plots,
    model comparisons, and validation results.

You can also render the report from the R console:

``` r
rmarkdown::render(
  "Linear_Models_SA2_fixed_v2.Rmd",
  output_format = "pdf_document"
)
```

If `rmarkdown` is not installed, install it first:

``` r
install.packages("rmarkdown")
```

## Reproducibility

The training/validation partition is reproducible because the script
sets the random seed to `1205` before sampling. The report also prints
`sessionInfo()` at the end so the R version and package environment used
for the analysis can be recorded.

For a reproducible run, use the same R Markdown file and retain the seed
value unless you intentionally want a different partition.

## Important interpretation notes

-   The validation sample is held out from the training-sample
    model-selection process and is used to assess predictive
    performance.
-   The report does not automatically delete observations flagged by
    influence diagnostics. The reduced-data fit is presented as a
    sensitivity check only.
-   HC3 standard errors change the estimated uncertainty used for
    inference; they do not change the OLS coefficient estimates or fix
    an incorrectly specified mean relationship.
-   The polynomial surface is a model-based visualization, not evidence
    of causation. It holds the other six mixture predictors at their
    training-sample means.
-   The report's conclusion is intentionally left for completion after
    reviewing the knitted numerical results and plots. Claims about
    model performance, assumption violations, or the usefulness of
    polynomial terms should be based on those results.

## Reference

Yeh, I.-C. (1998). *Concrete Compressive Strength* [Dataset](#dataset).
UCI Machine Learning Repository. https://doi.org/10.24432/C5PK67

UCI Machine Learning Repository. (n.d.). *Concrete Compressive
Strength*.
https://archive.ics.uci.edu/dataset/165/concrete-compressive-strength
