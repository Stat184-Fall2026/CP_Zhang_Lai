# Seasonal Weather Patterns in Philadelphia, 2016–2025

We are Team 6 in STAT 184. We want to see how temperature, precipitation, and relative humidity change with the seasons in Philadelphia.

## Overview

Our data come from Philadelphia International Airport (PHL) and cover January 2016 through December 2025. We will compare the four seasons and see which patterns show up again from year to year.

## Data Sources and Acknowledgements

We got the data from the [PHL Monthly Summaries page](https://mesonet.agron.iastate.edu/sites/monthlysum.php?station=PHL&network=PA_ASOS), run by the Iowa Environmental Mesonet (IEM) at Iowa State University. We copied the 2016–2025 rows from three tables into `DATE.xlsx`. Each table has its own worksheet.

- Precipitation Totals (inches) — total precipitation for each month.
- Average Daily Temperature (F) — average temperature for each month, based on the daily highs and lows.
- Average Relative Humidity (%) — average relative humidity for each month.

## Current Plan

First, we will check the three worksheets for missing months and values. Then we will group the months by season and make a separate graph in R for temperature, precipitation, and humidity. We will use the graphs to describe how the four seasons differ. The steps and team roles are in [PLAN.md](PLAN.md).

## Repo Structure

- `README.md` introduces the project and explains where the data came from.
- [PLAN.md](PLAN.md) lists our goals, project steps, and team roles.
- `DATE.xlsx` contains the three monthly weather worksheets.
- `Project_Checklist.md` contains the course project checklist.
- `WiP_Presentation/` holds our work-in-progress presentation materials.

## Authors

STAT 184 – Team 6

- Esther Zhang
- Hao-Yuan Lai

If you have questions about the project, please open an issue in this repository.
