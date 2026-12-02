# Bread and Wages in England (1565–1820)

[[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MahaAbood/wheat-and-wages-analysis/blob/main/notebooks/analysis.ipynb)](https://colab.research.google.com/github/MahaAbood/wheat-and-wages-analysis/blob/main/notebooks/Lab_14-15_Analysis.ipynb)

**Course:** 2323 CIS —  · King Khalid University · **Section:** 2969
**Lab:** 14–15 — Lab Project Development, GitHub Publishing and Presentation

**Team members:**
- Maha Abood
- Shahad Fahad
- Rehab Saeed
- Sarah Saud
- Yara Aldosari

## 1. Objective

**Data question:** Could workers afford more wheat over the centuries? How did wheat prices and wages change in England between 1565 and 1820?

Bread was the main food of working families, so comparing the price of wheat with wages shows whether ordinary workers became better or worse off over 250 years.

## 2. Data source

| Item | Details |
| --- | --- |
| Dataset | Wheat prices and weekly wages in England (52 observations, 1565–1820, every 5 years) |
| Original source | William Playfair, *A Letter on Our Agricultural Distresses* (1821) |
| Copy used | `vega_datasets` Python package (`data.wheat()`) |
| How it is loaded | Inside the notebook with `from vega_datasets import data` (no manual entry) |
| Licence / access | Public historical data; no confidential or personal data |

More detail: [`data/README.md`](data/README.md).

## 3. Repository structure

```
wheat-and-wages-analysis/
├── README.md                 ← this file
├── .gitignore
├── notebooks/
│   └── analysis.ipynb        ← full analysis, runs top to bottom
├── data/
│   └── README.md             ← data source and column notes
└── outputs/
    ├── wheat_clean.csv       ← final analysis-ready dataset (created by the notebook)
    ├── century_summary.csv   ← averages per century (created by the notebook)
    └── figures/              ← charts saved by the notebook
```

## 4. How to run

1. Open `notebooks/analysis.ipynb` in Google Colab (File → Open notebook → GitHub tab → paste this repo link).
2. Click **Runtime → Run all**.
3. The notebook loads the data, prepares it, draws the charts and saves results to `outputs/`.

Requirements: Python 3, pandas, numpy, seaborn, matplotlib and `vega_datasets` (the notebook installs `vega_datasets` automatically if it is missing).

## 5. Steps

1. **Data understanding:** shape, columns, data types, missing values, descriptive statistics, time spacing and duplicates, plus a data-quality diagnosis.
2. **Data preparation:**
   - *Cleaning:* the missing wages at the end of the series are **not** filled (any value would be invented); those rows are kept for wheat prices and flagged with `has_wages`. Time spacing is checked: every step is 5 years.
   - *Transformation:* new affordability measures — weeks of wages needed to buy one quarter of wheat, and kilograms of wheat one week's wage could buy — plus a century column.
   - *Time-series manipulation:* a 3-observation rolling average to show the long-term trend.
   - *Reshaping:* wheat and wages melted from wide to long form to plot them on one chart.
   - *Aggregation:* averages per century.
3. **Visualizations:** (saved in `outputs/figures/`)
   1. Wheat price and weekly wages over time.
   2. Weeks of work needed to buy one quarter of wheat, with a rolling average.
   3. Kilograms of wheat one week's wage could buy, by century.
4. **Final dataset:** `outputs/wheat_clean.csv` (52 rows, 10 columns) and `outputs/century_summary.csv`.

## 6. Results

1. **Wages rose about 6×, wheat about 2.4×:** the weekly wage went from 5 shillings (1565) to 30 shillings (1810), while the wheat price went from 41 to 99 shillings per quarter.
2. **Wheat became much more affordable:** a worker needed **8.2 weeks** of wages to buy one quarter of wheat in 1565, but only **3.3 weeks** in 1810. The most affordable year was **1785 (1.8 weeks)**; the least affordable was **1595 (11.6 weeks)**.
3. **By century,** one week's wage bought on average **24 kg** of wheat in the 1500s, **39 kg** in the 1600s, **93 kg** in the 1700s and **75 kg** in the early 1800s.
4. **The improvement reversed slightly after 1790,** when wheat prices jumped (peak 99 shillings in 1810) faster than wages.

![Wheat price and wages](outputs/figures/1_wheat_and_wages.png)
![Weeks of work per quarter of wheat](outputs/figures/2_weeks_per_quarter.png)
![Kilograms of wheat per week's wage by century](outputs/figures/3_kg_per_week_by_century.png)

## 7. Limitations

- **Historical estimates:** Playfair's 1821 figures for England, not modern official statistics.
- **One occupation:** wages are for "a good mechanic", a skilled worker.
- **Snapshots:** most values are 5 years apart, so short-term changes are not visible.
- **Missing wages:** the last years have no wage data, so the most recent affordability values cannot be calculated.
- **Small dataset, no causation:** the data shows trends but cannot prove their causes.

## 8. Team contribution

| Member | Contribution |
| --- | --- |
| Maha Abood | Group leader: created the GitHub repository, uploaded the notebook and data notes,  and assigned the team tasks (Issues #1–#4). |
| Shahad Fahad | Issue #1: ran the analysis in Colab, reviewed the data documentation against the notebook and added the dataset size. |
| Rehab Saeed | Issue #2: checked that the notebook runs from top to bottom in Colab and added the "Open in Colab" button. |
| Sarah Saud | Issue #4: re-ran the notebook to correct the chart title , published the outputs, replaced the chart in the outputs folder. |
| Yara Aldosari | Issue #3: reviewed the README results against the notebook outputs and confirmed all four results match. |
## 9. Course learning outcomes (CLOs)

This project was completed for Labs 14–15 of 2323 CIS. The labs list CLOs **2.1, 2.2, 2.3, 2.4, 2.5 and 3.1** (Lab 14) and **2.3, 2.5 and 3.1** (Lab 15).

| Lab requirement | Evidence in this project |
| --- | --- |
| Apply the lab workflow to a team dataset | Wheat dataset loaded in code; data question in notebook section 1 |
| Data understanding | Shape, columns, types, missing values, statistics and time spacing (notebook section 3) |
| Document data-preparation decisions | Cleaning, transformation, rolling average, reshaping and aggregation, each with a written justification (notebook section 4) |
| Purposeful visualizations with interpretation | Three titled, labelled charts with written interpretations (notebook section 5, `outputs/figures/`) |
| Reproducible project repository | Notebook runs top to bottom; README, `data/README.md`, outputs saved in `outputs/` |
| Present clearly; reflect on limitations and teamwork | Presentation; limitations in section 7; team contribution in section 8 |
