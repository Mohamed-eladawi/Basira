# Basira (بصيرة)

**Turn any CSV or Excel file into a dashboard, right in your browser.**

**Live site: [https://mohamed-eladawi.github.io/basira/](https://mohamed-eladawi.github.io/Basira/)**

*Basira* is Arabic for insight. Upload a spreadsheet and get charts, statistical tests, predictions and the main findings written in plain language, in seconds. It is free, needs no sign-up, and works in English and Arabic. Your file is analysed inside your browser and is never uploaded.

![Basira dashboard](screenshot.png)

## Features

**Reading your data**
- CSV with comma, semicolon, tab or pipe separators, Arabic Windows encoding and Arabic digits.
- Excel `.xlsx`, including files with several sheets (you choose the sheet).
- Large files: big CSVs are parsed in the background, and correlations are estimated from a random sample of 8,000 rows when a file has more than 20,000 rows.

**Understanding and cleaning**
- Detects number, category, date, ID and text columns; any type can be corrected by hand.
- Removes duplicate rows, fills or drops empty cells, and downloads the cleaned file.
- Filters by category and by number range.

**Analysis**
- Picks the charts that suit the data and explains why: averages by group, category shares, distributions, box plots, scatter plots, correlation grids and trends over time.
- Welch t-tests, ANOVA, chi-square with Cramér's V, Spearman correlations and 95% confidence intervals, summarised as plain-language findings.
- Prediction: logistic or linear regression with 5-fold cross-validation and the most important factors.
- Natural groups (k-means with silhouette), unusual values (robust z-score), and comparison of two files.

**Basira Assistant**
- Data health check with a quality score and what to fix.
- Chat: questions about your columns are computed exactly from the file; other questions go to an AI model (Google Gemini) through a small Cloudflare Worker, when it is switched on.
- One-click AI summary of the file with suggested follow-up questions.
- Exact calculations from plain questions: ask “total revenue per city” or “profit per month if cost is 60% of price”. The AI only writes a calculation plan (new columns, filters, groups, totals); Basira runs it on every row in the browser and shows the table, chart and the formulas it used. The rows are never sent.

**Everything else**
- Any chart as PNG, the whole dashboard as a PDF report.
- English and Arabic (chosen automatically from the browser language), dark mode, mobile layout, animated interface that respects "reduce motion".
- "How it works" and "Privacy" pages inside the site.

## Privacy

Files never leave the browser. Only when someone asks the AI a question, the question, the last few chat messages and a summary of the open file (column names, statistics and the most common values, not the rows) are sent to the Basira Worker and on to Google Gemini. See the Privacy page on the site for details.

## Files

| File | Contents |
| --- | --- |
| `index.html` | The whole website in one file |
| `config.js` | Address of the AI Worker; leave it empty to switch the AI off |
| `worker.js` | Code of the Cloudflare Worker that keeps the Gemini API key secret |
| `sitemap.xml` | For search engines |
| `preview.png`, `screenshot.png` | Link preview and README image |
| `DSAI307_*`, `(SI) Reading the Liver…pptx`, `indian_liver_patient.csv` | The original R project behind the liver example |

## Switching the AI on

1. Create a Gemini API key in Google AI Studio.
2. Create a Cloudflare Worker, paste `worker.js`, and add the variables `GEMINI_API_KEY` (secret) and `ALLOWED_ORIGIN` (`https://mohamed-eladawi.github.io`).
3. Put the Worker address in `config.js`.

Never put the API key in this repository.

## The liver example

The home page includes a full analysis of the [Indian Liver Patient Dataset](https://archive.ics.uci.edu/dataset/225/ilpd+indian+liver+patient+dataset) (583 patients), originally done in R for the DSAI 307 course at Zewail City of Science and Technology. To reproduce it, open `DSAI307_Liver_Analysis.Rmd` in RStudio with the CSV in the same folder and click **Knit** (packages: ggplot2, dplyr, tidyr, scales, patchwork, corrplot, cluster, rmarkdown).

## Team

| Name | Role |
| --- | --- |
| Mohamed Mostafa El-Adawy | Founder and CEO: project idea, vision and development |
| Sherif Awny | AI and data science lead |
| Yasser Zaher | Software engineering lead |

## Notes

All statistics are implemented in plain JavaScript and computed in the browser. Charts use [Chart.js](https://www.chartjs.org/) (MIT licence). Results are statistical associations, not proof of cause, and not medical or financial advice.

## Licence

[MIT](LICENSE)
