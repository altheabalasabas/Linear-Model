# APM1205 – Linear Models: Concrete Compressive Strength

## Contents
- `FA7_...` – Formative Assessment 7 (model selection) — *link/describe your FA7 files here*
- `FA8_Regression_Diagnostics.Rmd` – FA8 analysis (regression diagnostics and multicollinearity)
- `FA8_Regression_Diagnostics.html` – rendered output
- `Concrete_Data.xls` – dataset (optional local copy)

## Dataset
Concrete Compressive Strength, UCI Machine Learning Repository
https://archive.ics.uci.edu/dataset/165/concrete+compressive+strength
(Yeh, I-C., 1998). 1,030 observations; response = compressive strength (MPa); 8 predictors: Cement, Blast Furnace Slag, Fly Ash, Water, Superplasticizer, Coarse Aggregate, Fine Aggregate, Age.

## FA7 model (continuity)
Final model selected in FA7: `Strength ~ <paste exact formula here>`
(see FA7 files for the all-subsets / BMA selection; not repeated in FA8).

## FA8 methodology
1. Refit the FA7 model on the full data.
2. Unusual/influential observations: hat-values (2p/n, 3p/n), studentized residuals, Bonferroni outlier test, Cook's D (4/(n−p)), DFFITS (2√(p/n)), DFBETAS (2/√n), COVRATIO (|·−1| > 3p/n); sensitivity analysis before/after.
3. Non-normality (Q-Q, histogram/density, Shapiro–Wilk) and heteroscedasticity (residual vs fitted, spread-level plot, Breusch–Pagan); remedies: log response, HC3 SEs.
4. Nonlinearity: CR plots with LOWESS, CERES plots, log(Age)/polynomial modification.
5. Collinearity: correlation matrix, VIF, PCA on standardized predictors, principal component regression.

## Reproducing the results
1. Install R and RStudio.
2. Install packages: `install.packages(c("car","lmtest","sandwich","MASS","corrplot","readxl","knitr","rmarkdown"))`
3. Place `Concrete_Data.xls` next to the `.Rmd` (or let the script download it from UCI).
4. Open `FA8_Regression_Diagnostics.Rmd` and click **Knit**, or run
   `rmarkdown::render("FA8_Regression_Diagnostics.Rmd")`.
