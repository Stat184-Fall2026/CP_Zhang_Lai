# Seasonal Weather Patterns in Philadelphia, 2016–2025

We are Team 6 in STAT 184. We studied how temperature, precipitation, and relative humidity change with the seasons in Philadelphia.

## Overview

Our data come from Philadelphia International Airport (PHL) and cover January 2016 through December 2025. We compared the four seasons, checked whether seasonal patterns repeat each year, and explored the relationships between the three weather measurements.

## Data Sources and Acknowledgements

We got the data from the [PHL Monthly Summaries page](https://mesonet.agron.iastate.edu/sites/monthlysum.php?station=PHL&network=PA_ASOS), run by the Iowa Environmental Mesonet (IEM) at Iowa State University. 

We copied the 2016–2025 rows from three tables into `DATE.xlsx`. Each table has its own worksheet.

- Precipitation Totals (inches) — total precipitation for each month.
- Average Daily Temperature (F) — average temperature for each month, based on the daily highs and lows.
- Average Relative Humidity (%) — average relative humidity for each month.

## Current Progress

We completed the data preparation, analysis, presentation, and final report.
We checked for missing values and duplicate months. We combined the three Excel worksheets in R and grouped the months by season.
We created tables, boxplots, line graphs, and scatterplots. We also compared nine complete seasonal cycles.
Temperature showed the clearest seasonal pattern. In all nine complete seasonal cycles, Summer was the warmest season, and Winter was the coldest. Precipitation varied more from year to year. Summer and Fall generally had higher relative humidity than Spring.

## Repo Structure

- `README.md` introduces our project.
- `PLAN.md` contains our project goals, steps, and team roles.
- `DATE.xlsx` contains the three monthly weather worksheets.
- `Project_Checklist.md` contains the course project checklist.
- `WiP_Presentation/` contains our presentation materials.
- `WiP_Presentation.html` is our work-in-progress presentation.
- `R_Presentation.qmd` contains our presentation code.
- `Final_Report.qmd` is the source file for our final report.
- `Final_Report.pdf` is our rendered final report.
- `apa7.csl` is the citation style file.

To reproduce the final report, keep `Final_Report.qmd`, `DATE.xlsx`, and `apa7.csl` in the same folder. Render the QMD file using Quarto and R with tidyverse, openxlsx, and knitr.

## Authors

STAT 184 – Team 6

- Esther Zhang
- Hao-Yuan Lai

If you have questions about the project, please open an issue in this repository.
