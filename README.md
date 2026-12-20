# CSV Insight: turn any CSV or Excel file into a dashboard

**Live site: https://mohamed-eladawi.github.io/liver-disease-analysis-R/**

Upload a spreadsheet and get charts, statistical tests, predictions and the main findings written in plain language, in seconds. It is free, needs no sign-up, works in English and Arabic, and runs entirely in your browser, so your file is never uploaded anywhere.

![CSV Insight dashboard](screenshot.png)

## What it does

- **Reads your file**: CSV with comma, semicolon, tab or pipe separators, Excel `.xlsx`, Arabic Windows encoding and Arabic digits.
- **Understands the columns**: works out which are numbers, categories, dates, IDs or free text. You can correct any column type by hand.
- **Cleans the data**: removes duplicate rows, fills or drops empty cells, and lets you download the cleaned file.
- **Picks the right charts**: averages by group, category shares, distributions, box plots, scatter plots, correlation grids and trends over time. It only shows the charts that suit your data and explains why.
- **Finds what matters**: Welch t-tests, ANOVA, chi-square with Cramér's V, Spearman correlations and 95% confidence intervals, summarised as plain-language findings.
- **Predicts a column**: logistic or linear regression on all the other columns, tested with 5-fold cross-validation, with the most important factors explained.
- **Finds natural groups and odd values**: k-means clustering with automatic choice of the number of groups (silhouette), and robust z-score outlier detection.
- **Compares two files**, for example this year against last year.
- **Answers quick questions** such as "Which city has the highest average price?" (rule-based, no AI).
- **Exports**: any chart as PNG, and the whole dashboard as a PDF report.
- **Filters**, **dark mode**, **mobile layout**, and a **How it works** page that documents every method.

## How to use

1. Open the [live site](https://mohamed-eladawi.github.io/liver-disease-analysis-R/).
2. Click **Upload CSV or Excel**, drag a file onto the page, or try one of the sample files.
3. Explore the dashboard. Use **Compare groups by** and the filters at the top to focus the analysis.

The first row of the file must hold the column names. Files up to 25 MB work well.

## Example analysis: liver disease in routine blood tests

The site opens on a full analysis of the Indian Liver Patient Dataset (583 patients), originally done in R for the DSAI 307 course at Zewail City of Science and Technology:

- 570 patients after removing 13 duplicates; 71% have liver disease.
- Bilirubin, ALT, AST and ALP are higher, and albumin is lower, in liver disease.
- Disease rate rises from 60% to 100% across bilirubin bands (odds ratio 14.3 per 10-fold rise).
- No single marker is enough: best single-marker AUC 0.70, combined model 0.73–0.74 (5-fold CV).

### Team behind the R analysis

| Name | ID |
| --- | --- |
| Sherif Awny | 202101356 |
| Mohamed Mostafa Eladawi | 202201169 |
| Yasser Mohamed | 202201077 |

### Files

| File | Contents |
| --- | --- |
| `index.html` | The CSV Insight website (a single self-contained file) |
| `DSAI307_Liver_Analysis.Rmd` | R Markdown source of the liver analysis |
| `DSAI307_Liver_Analysis.html` | Knitted notebook with code, results and figures |
| `DSAI307_Report (1).pdf` | Written report |
| `(SI) Reading the Liver Through Blood Tests.pptx` | Presentation slides |
| `indian_liver_patient.csv` | Dataset |
| `preview.png`, `screenshot.png` | Images for link previews and this page |

### Reproduce the R analysis

```r
install.packages(c("ggplot2", "dplyr", "tidyr", "scales", "patchwork", "corrplot", "cluster", "rmarkdown"))
```

Open `DSAI307_Liver_Analysis.Rmd` in RStudio, keep `indian_liver_patient.csv` in the same folder, and click **Knit**. The random seed is fixed (`set.seed(307)`), so the results are the same on every run.

## Technical notes

- One HTML file with no server and no build step. Charts use [Chart.js](https://www.chartjs.org/) (MIT licence), included in the file.
- All statistics are implemented in plain JavaScript and recomputed in the browser, so the last decimal can differ slightly from R.
- Results are statistical associations in the uploaded data, not proof of cause, and not medical or financial advice.

## Data source

Indian Liver Patient Dataset (ILPD), UCI Machine Learning Repository: https://archive.ics.uci.edu/dataset/225/ilpd+indian+liver+patient+dataset
