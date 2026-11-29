
# Formative Assessment 6: Analysis of Covariance and Linear Contrasts

## Dataset

This assessment uses Fisher's Iris Dataset, which contains 150 observations from three species: Setosa, Versicolor, and Virginica.

The dataset is built into R and includes sepal length, sepal width, petal length, and petal width.

## Research Objective

The objective is to investigate whether mean sepal width differs among the three Iris species after controlling for sepal length using Analysis of Covariance (ANCOVA).

Orthogonal linear contrasts are also used to examine specific differences among the species.

## Variables

- Response Variable: Sepal.Width
- Categorical Factor: Species
- Covariate: Sepal.Length

Species order: Setosa, Versicolor, Virginica.

## Analysis

The assessment includes:

1. Data exploration and descriptive statistics
2. Data visualization
3. ANCOVA assumption testing
4. Homogeneity of regression slopes test
5. Interaction ANCOVA
6. Orthogonal linear contrasts
7. Statistical interpretation and conclusion

## Files

- `FA6_ANCOVA_Linear_Contrasts.Rmd` - R Markdown source file
- `FA6_ANCOVA_Linear_Contrasts.html` - Rendered statistical report

## Reproducing the Results

1. Install R and RStudio.
2. Clone or download this repository.
3. Open the `.Rmd` file in RStudio.
4. Install the required packages:

```r
install.packages(c(
  "ggplot2",
  "dplyr",
  "car",
  "emmeans",
  "knitr"
))
```

5. Click Knit to generate the HTML report.

The analysis uses only the built-in Iris dataset and does not generate or simulate additional observations.
