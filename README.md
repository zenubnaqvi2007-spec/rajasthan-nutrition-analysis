# Rajasthan Nutrition & Malnutrition Analysis

Exploratory analysis of child malnutrition across Rajasthan's districts using NFHS-5 (2019-21) data.

## Objective
Identify the districts most affected by child malnutrition and explore how nutrition indicators relate to socioeconomic factors.

## Dataset
- **Source:** National Family Health Survey (NFHS-5), 2019-21
- **Published by:** Ministry of Health and Family Welfare / International Institute for Population Sciences (IIPS)
- **Document used:** NFHS-5 State and District Fact Sheet Compendium (Provisional), Rajasthan
- **Coverage:** 33 districts

## Indicators
Stunting, wasting, underweight, child anaemia (6-59 months), plus women's literacy, sanitation and institutional births.

## Methodology
1. Extracted district-level indicators from the fact sheet PDF into a CSV
2. Cleaned and validated the data with pandas
3. Ranked districts by stunting (Top 10)
4. Correlation analysis between nutrition and socioeconomic indicators
5. Combined nutrition burden score (min-max scaled 0-1). This is my own scoring method, not an official government index.

## Tools
Python 3.13, pandas, NumPy, Matplotlib, Seaborn, Jupyter, Git

## Project structure
- `data/raw/` original PDF
- `data/processed/` cleaned CSV
- `notebooks/` analysis notebooks
- `visuals/` charts

## Key findings
*To be added after the analysis is complete.*

## Note
Correlation does not imply causation. Findings describe associations only.