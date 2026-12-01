# Week 2 – Statistical Analysis & Trend Identification

## Project overview
This project applies descriptive statistics, data visualization, correlation analysis, hypothesis testing, and IQR-based potential outlier screening to the cleaned simulated HR dataset from Week 1.

## Files
- `Week_2_HR_Statistical_Analysis_Report.docx` – Written report with methodology, findings, charts, test results, limitations, and conclusion.
- `Week_2_HR_Statistical_Analysis.xlsx` – Statistical outputs, analysis dataset, group summaries, correlation results, hypothesis tests, and outlier checks.
- `Week_2_HR_Statistical_Analysis.ipynb` – Reproducible Python notebook.
- `Week_1_HR_Data_Collection_and_Preparation.xlsx` – Required input workbook from Week 1.

## Methods
- Descriptive statistics: mean, median, standard deviation, variance, quartiles, range, and skewness.
- Visualizations: histograms, scatter plot with fitted line, department bar chart, and salary box plot.
- Correlations: Pearson and Spearman.
- Hypothesis tests: Pearson/Spearman significance tests, one-way ANOVA across departments, and Welch's independent-samples t-test comparing attendance groups split at the median.
- Potential outlier screening: 1.5 × IQR rule.

## Run the notebook
Install dependencies:
```bash
pip install pandas numpy scipy matplotlib openpyxl jupyter
```
Keep the Week 1 Excel workbook in the same folder as the notebook, then run:
```bash
jupyter notebook
```
Open `Week_2_HR_Statistical_Analysis.ipynb` and run all cells. The notebook exports `Week_2_HR_Statistical_Analysis.xlsx`.

## Important limitations
The dataset is simulated and cross-sectional. Correlations do not prove causation. Performance ratings are ordinal. Statistical test assumptions and practical effect sizes should be considered before translating results into HR decisions.
