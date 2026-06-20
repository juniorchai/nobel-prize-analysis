# 🏅 Nobel Prize Winners — Exploratory Data Analysis

![Python](https://img.shields.io/badge/Python-3.9-blue?logo=python) ![Pandas](https://img.shields.io/badge/Pandas-EDA-lightblue) ![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-orange) ![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

## Overview
Exploratory data analysis of **1,000 Nobel Prize laureate records (1901–2023)** across 6 categories.  
The project uncovers patterns in gender, nationality, category trends, and tracks how representation has evolved over 120+ years.

## Research Questions
| # | Question |
|---|----------|
| 1 | What is the most commonly awarded gender and birth country? |
| 2 | Which decade had the highest ratio of US-born winners? |
| 3 | Which decade + category had the highest proportion of female laureates? |
| 4 | Who was the first woman to receive a Nobel Prize, and in what category? |
| 5 | Which individuals or organizations have won more than once? |
| 6 | How has female representation changed over time? |
| 7 | Which categories have the highest female representation? |
| 8 | How has prize output changed per decade? |

## Key Findings
- 👨 **93.5% of winners are Male**; 🇺🇸 USA leads with 291 winners
- 🏆 The **2000s** had the highest US ratio at **42.3%** of all prizes
- 👩 **Marie Curie** (Physics, 1903) was the first female laureate — and won again in Chemistry (1911)
- 🔁 **6 repeat winners**: 4 individuals + 2 organizations (Red Cross x3, UNHCR x2)
- 📈 Female representation grew from near-zero to ~20%+ in the 2020s
- ⚖️ Peace & Literature have the highest female %; Economics the lowest

## Visualizations
| Chart | Insight |
|-------|---------|
| Gender pie + Country bar | Male dominance; US leads by wide margin |
| US ratio by decade (bar) | 2000s peak at 42.3% |
| Female % heatmap (decade × category) | 2020s Literature tops |
| Female % trend over time | Steady rise since 1970s |
| Female % by category (bar) | Peace leads; Economics lags |
| Prizes per decade (bar+line) | Output doubled over 120 years |

## Tools & Libraries
- **Python 3.9** · **Pandas** · **NumPy** · **Matplotlib**

## Dataset
`nobel.csv` — 1,000 records, 18 columns (1901–2023)  
*(DataCamp Project — extended with additional analysis)*

## How to Run
```bash
git clone https://github.com/junior-wong/nobel-prize-analysis
cd nobel-prize-analysis
pip install pandas numpy matplotlib
jupyter notebook nobel_extended.ipynb
```

---
*Part of my Data Analytics Portfolio — [github.com/junior-wong](https://github.com/junior-wong)*
