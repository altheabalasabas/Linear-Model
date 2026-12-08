# Formative Assessment 7: Model Selection, Averaging, and Validation

## Dataset

This assessment uses the Concrete Compressive Strength Dataset from the UCI Machine Learning Repository, which contains 1,030 observations.

The dataset includes eight quantitative explanatory variables and one continuous response variable.

Source: https://archive.ics.uci.edu/dataset/165/concrete+compressive+strength

## Research Objective

The objective is to identify an appropriate multiple linear regression model for concrete compressive strength by comparing model selection criteria, examining uncertainty among competing models using Bayesian Model Averaging (BMA), and evaluating the selected model using cross-validation and sample-splitting validation.

## Variables

* Response Variable: Concrete Compressive Strength (MPa)
* Explanatory Variables: Cement, Blast Furnace Slag, Fly Ash, Water, Superplasticizer, Coarse Aggregate, Fine Aggregate, Age

## Analysis

The assessment includes:

1. Dataset preparation and full model estimation
2. Comparison of model selection criteria (Adjusted RB2, Mallows' Cp, AIC, AICc, BIC)
3. All-subsets regression and BIC selection
4. Bayesian Model Averaging
5. Cross-validation and predictive model comparison
6. Sample-splitting model validation
7. Statistical interpretation and final recommendation

## Files

* `FA7_Model_Selection.Rmd` - R Markdown source file
* `FA7_Model_Selection.html` - Rendered statistical report
* `Concrete_Data.xls` - Dataset

## Reproducing the Results

1. Install R and RStudio.
2. Clone or download this repository.
3. Open the `.Rmd` file in RStudio.
4. Install the required packages:

```r
install.packages(c(
  "readxl",
  "leaps",
  "BMA",
  "caret",
  "ggplot2",
  "dplyr",
  "knitr"
))
```

5. Click Knit to generate the pdf report.
