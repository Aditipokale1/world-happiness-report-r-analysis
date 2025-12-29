# World Happiness Report (2024) — R / Quarto Analysis

This project analyzes the **2024 World Happiness Report** dataset (Gallup World Poll; 160+ countries) to explore factors associated with well-being.  
Work includes data cleaning, exploratory analysis, visualizations, correlation and factor analysis, and a custom R function implemented with S3 methods.

## Dataset
The dataset contains country/year measures including:
- Happiness score (Life Ladder), GDP per capita (log)
- Social support, healthy life expectancy, freedom to make life choices
- Generosity, perceptions of corruption
- Positive affect and negative affect

(Details and definitions are included in the report.) 

## What I did
### Part 1 — Analysis (EDA)
- Loaded and explored the dataset (2363 rows × 11 columns)
- Renamed columns, checked data types, and removed missing values (2097 rows remaining)
- Created a categorical label (`Happiness_Level`: High/Medium/Low) from Happiness Score
- Visualizations:
  - Average happiness score trend by year
  - Top 10 happiest vs least happy countries (for 2023)
  - Summary statistics for 2023

### Part 2 — Package demo (`psych`)
Demonstrated three key functions:
- `cor()` for correlation matrix
- `fa()` for exploratory factor analysis (varimax rotation)
- `pairs.panels()` for correlation visualization

### Part 3 — Custom R function (S3)
Implemented a custom correlation analysis function with S3 methods:
- `my_corr_analysis(var1, var2, data)` returns an object of class `corr_analysis`
- Custom `print()`, `summary()`, and `plot()` methods
- Demonstrated on variable pairs (e.g., GDP vs Happiness Score; Corruption vs Happiness Score)

## How to run
1. Open `report/r_final_project.qmd` in RStudio
2. Install packages:
   ```r
   install.packages(c("dplyr", "ggplot2", "tidyr", "knitr", "psych"))
