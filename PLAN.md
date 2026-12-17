# Final Course Project Plan
STAT 184 - Team 6
Seasonal Weather Patterns in Philadelphia, 2016 - 2025
Esther Zhang & Hao Yuan
Completed (Final Report PDF generated & submitted)

##Goals
1. The temperature in Philadelphia in past ten years (2016 - 2025) with 12 months in each year.
2. The precipitation in Philadelphia in past ten years with 12 months in each year.
3. The humidity in Philadelphia in past ten years with 12 months in each year.
   Make a data about three different properties above and interpret the relationship between them. Visualize the consistency and the changes in each month or season.

##Needs
We need a dataset that covers date in years, average temperature, precipitation, and humidity from 2016 to 2025 (past ten years) with 12 months in each year. The x-axis is the ten years and y-axis is the digit. Therefore, we need three datasets in total.

##Steps
1. Confirm the reasearch question and the study period (2016 - 2025).
2. Open the Philadelphia climate dataset with temperature, precipitation, and humidity.
3. Confirm that the downloaded data cover the selected dates and identify any gaps in the record.
4. Record the dataset name, station, source, date range, variable definitions, and units.
5. Imported the downloaded file into R and inspect its rows, columns, and data types.
6. Check for missing dates, missing measurements, unusual values, and inconsistent units.
7. Decide how to handle missing or unusual observations and record those decisions.
8. Create monthly and yearly summaries for average, maximum, and minimum temperature.
9. Create monthly and yearly summaries for average, maximum, and minimum humidity.
10. Make time-series graphs to compare the yearly summaries for all three measures.
11. Make seasonal comparisons using the same seasons for each years.
12. Draft a short description of the main temperature patterns.
13. Draft a short description of the precipitation and humidity patterns.
14. Compare the findings, check that the graphs and summaries support our descriptions, and note any limitations.
15. Review the final project plan, source information, analysis, and presentation before submission.

##Data
The temperature, precipitation, and the humidity in Philadelphia in past ten years (2016 - 2025).

##Packages
We plan to use the website Iowa Environmental Mesonet to find the data, and use its Philadelphia (KPHL Monthly Summaries, which includes precipitation totals in inch, average daily temperature and an average relative humidity in each month from 2016 to 2025.


## Completed Tasks
1. Confirm research question and 10-year study period (2016–2025)
2. Collect and import Philadelphia climate dataset (`DATE.xlsx`) into R
3. Clean data and inspect missing values / variable units
4. Generate seasonal summary tables and visualizations (temperature, precipitation, humidity)
5. Write EDA interpretations and knit `Course Project.qmd`
6. Compile Final Report and export `Final_Report.pdf`

## Team Roles & Division of Labor
- **Hao Yuan Lai (`howard-dev`):**
  - Developed and uploaded `Course Project.qmd` analysis code
  - Created relative humidity and precipitation visualizations & EDA interpretations
  - Updated `PLAN.md` with final progress, team roles, and task completion
- **Esther Zhang:**
  - Compiled the Final Report and generated `Final_Report.pdf`
  - Updated `README.md` with project overview
  - Created project tracking Issue (#1) and reviewed Pull Requests
 
## Final Deliverables
- `Final_Report.pdf` — Final compiled report
- `Course Project.qmd` — Reproducible Quarto analysis document
- `DATE.xlsx` — Source dataset (2016–2025 Philadelphia climate records)
- `README.md` — Repository overview and documentation
- `PLAN.md` — Updated final project plan and task tracking
- [x] Update repository `README.md` and complete GitHub collaboration workflow
