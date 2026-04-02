# UEFA Champions League Historical Dashboard

An Excel dashboard project focused on the historical performance of clubs in the UEFA Champions League, combining all-time club statistics with finals history to deliver an analytical view of the competition.

## Project Overview

This project was developed in Microsoft Excel using Power Query, PivotTables and PivotCharts to analyze UEFA Champions League history from two complementary perspectives:

- all-time club performance
- finals history and titles legacy

The goal was to build a portfolio-ready dashboard that demonstrates Excel-based data preparation, transformation, analysis and visualization.

## Objectives

The dashboard was designed to answer questions such as:

- Which clubs have accumulated the strongest all-time performance?
- Which clubs have won the most titles and reached the most finals?
- Which clubs were the most efficient, not just the most present?
- Which countries were the most successful in terms of titles?
- Which countries hosted the most UEFA Champions League finals?
- How many finals were decided after 90 minutes, in extra time, on penalties, or via replay?

## Data Sources

This project combines data from two sources:

1. **All-time club performance table**  
   Source: worldfootball.net  
   Used for historical club-level metrics such as matches, wins, draws, losses, goals, goal difference and points.

2. **European Cup / UEFA Champions League finals dataset**  
   Source: Kaggle  
   Dataset used: *European Cup and UEFA Champions League Finals*  
   File used in this repository: `data/UCL_Finals_1955-2023.csv`

## Data Consistency Note

The all-time club performance table reflects a more recent historical snapshot than the finals dataset originally used.

To ensure consistency across the dashboard, the finals file `data/UCL_Finals_1955-2023.csv` was manually updated by adding the **2023/24** and **2024/25** UEFA Champions League finals before the final ETL and dashboard build.

## Tools Used

- Microsoft Excel
- Power Query
- PivotTables
- PivotCharts

## Data Preparation

The data preparation process included:

- importing external files into Power Query
- correcting field types
- renaming and standardizing columns
- splitting composite fields such as `Score` and `Venue`
- creating derived metrics such as:
  - Win Rate
  - Points per Match
  - Goals For per Match
  - Goals Against per Match
  - Goal Difference per Match
- creating supporting tables for:
  - titles by club
  - final appearances
  - titles by country
  - finals hosted by country
- handling a replay case in the finals history to avoid duplication in title and appearance counts

## Dashboard Contents

### KPI cards
- Total Clubs
- Total Matches
- Top Club by Points
- Most Titles
- Most Final Appearances
- Best Win Rate

### Finals context block
- Finals decided after 90 minutes
- Extra Time Finals
- Penalty Shootouts
- Replay Finals

### Main visual analysis
- Top 10 Clubs by Points
- Top 10 Clubs by Titles
- Top 10 Clubs by Final Appearances
- Top 10 Clubs by Win Rate
- Top 10 Clubs by Goals For
- Top 10 Clubs by Goal Difference per Match
- Titles by Country
- Top Host Countries by Finals Hosted

## Key Design Choices

To improve analytical quality and reduce distortion caused by very small samples, some relative metrics such as **Win Rate** and **Goal Difference per Match** were filtered using a minimum match threshold.

This helped ensure that the dashboard highlights meaningful historical performance rather than short-run statistical outliers.

## Repository Structure

```text
ucl-historical-dashboard/
├─ UCL_Historical_Dashboard.xlsx
├─ README.md
├─ data/
│  ├─ Stats_teams.xlsx
│  └─ UCL_Finals_1955-2023.csv
└─ images/
   └─ ucl_dashboard_preview.png
```

## Preview

![Dashboard Preview](images/ucl_dashboard_preview.png)