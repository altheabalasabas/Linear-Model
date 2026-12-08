# Formative Assessment 8: Regression Diagnostics and Multicollinearity

## Dataset

This assessment uses the Concrete Compressive Strength Dataset from the UCI Machine Learning Repository, which contains 1,030 observations.
The dataset includes eight quantitative explanatory variables and one continuous response variable.

Source: https://archive.ics.uci.edu/dataset/165/concrete+compressive+strength

## Research Objective

The objective is to evaluate the adequacy of the selected multiple linear regression model by investigating unusual and influential observations, examining violations of regression assumptions (non-normality, nonconstant error variance, and nonlinearity), and assessing multicollinearity among the explanatory variables.

## Variables

* Response Variable: Concrete Compressive Strength (MPa)
* Explanatory Variables: Cement, Blast Furnace Slag, Fly Ash, Water, Superplasticizer, Coarse Aggregate, Fine Aggregate, Age

## Analysis

The assessment includes:

1. Model specification and re-estimation of the selected model
2. Unusual and influential observations (hat-values, studentized residuals, Bonferroni outlier test, Cook's Distance, DFFITS, DFBETAS, COVRATIO) with a before-and-after sensitivity analysis
3. Diagnosing non-normality of errors (Q-Q plot, histogram and density plot, Shapiro-Wilk test)
4. Diagnosing nonconstant error variance (residuals versus fitted values, spread-level plot, Breusch-Pagan test) and corrective approaches (log transformation of the response, HC3 robust standard errors)
5. Diagnosing nonlinearity (Component-Plus-Residual plots, CERES plots, model modification and comparison)
6. Collinearity analysis (correlation matrix, VIF) and Principal Component Analysis, including principal component regression
7. Overall model evaluation and final recommendation

## Diagnostic Procedures and Thresholds

* Hat-values: greater than 2p/n (moderate) and 3p/n (strong)
* Studentized residuals: absolute value greater than 2, plus the Bonferroni-adjusted outlier test
* Cook's Distance: greater than 4/(n - p)
* DFFITS: absolute value greater than 2*sqrt(p/n)
* DFBETAS: absolute value greater than 2/sqrt(n)
* COVRATIO: |COVRATIO - 1| greater than 3p/n
* VIF: values above 5 to 10 (square-root VIF above about 2 to 3.2) indicate problematic collinearity

Flagged observations are investigated rather than automatically deleted.

## Files

* `APM1205-FA8.Rmd` - R Markdown source file
* `APM1205-FA8.html` - Rendered statistical report
* `Concrete_Data.xls` - Dataset

## Reproducing the Results

1. Install R and RStudio.
2. Clone or download this repository.
3. Open the `.Rmd` file in RStudio.
4. Install the required packages:

```
install.packages(c(
  "readxl",
  "car",
  "lmtest",
  "sandwich",
  "MASS",
  "corrplot",
  "knitr",
  "rmarkdown"
))
```

5. Make sure `Concrete_Data.xls` is in the same folder as the `.Rmd` file (the script will download it from UCI if it is missing).
6. Click Knit to generate the HTML report.
