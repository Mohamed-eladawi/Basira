# Reading the Liver Through Routine Blood Tests

DSAI 307 final project (Zewail City of Science and Technology, Fall 2026): a statistical analysis in R of the Indian Liver Patient Dataset.

**Question:** do routine liver blood tests separate patients with and without liver disease, and which test is the strongest?

## Team

| Name | ID | Part |
| --- | --- | --- |
| Sherif Awny | 202101356 | Own questions 3–5, hypothesis testing, CI simulation |
| Mohamed Mostafa Eladawi | 202201169 | Data cleaning, exploratory analysis |
| Yasser Mohamed | 202201077 | Given questions 1–5, own questions 1–2 |

## Key findings

- 570 patients after removing 13 duplicates; 71% have liver disease.
- Bilirubin, ALT, AST and ALP are higher, and albumin is lower, in liver disease.
- Disease rate rises from 60% to 100% across bilirubin bands (odds ratio 14.3 per 10-fold rise).
- No single marker is enough: best single-marker AUC 0.70, combined model 0.74 (5-fold CV).
- Both hypothesis tests reject H0 at α = 0.05 (bilirubin differs; albumin is lower in disease).
- 95% t-intervals cover the true mean about 95% of the time at any sample size; larger samples give narrower intervals.

## Files

| File | Contents |
| --- | --- |
| `DSAI307_Liver_Analysis.Rmd` | All code and commentary (R Markdown) |
| `DSAI307_Liver_Analysis.html` | Knitted notebook with code, results and figures |
| `DSAI307_Report.pdf` | Written report |
| `DSAI307_Presentation.pptx` | Presentation slides |
| `indian_liver_patient.csv` | Dataset |

## How to reproduce

1. Install R and RStudio.
2. Install the packages:

```r
install.packages(c("ggplot2", "dplyr", "tidyr", "scales", "patchwork", "corrplot", "cluster", "rmarkdown"))
```

3. Open `DSAI307_Liver_Analysis.Rmd` in RStudio, with `indian_liver_patient.csv` in the same folder, and click **Knit**. Every figure is also saved to a `figures/` folder. The random seed is fixed (`set.seed(307)`), so results are identical on every run.

## Data source

Indian Liver Patient Dataset (ILPD), UCI Machine Learning Repository: https://archive.ics.uci.edu/dataset/225/ilpd+indian+liver+patient+dataset
