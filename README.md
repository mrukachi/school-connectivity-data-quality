# School Connectivity & Data Quality Analysis

## Project Overview
This project simulates a dataset of school connectivity across 4 countries and demonstrates:
- Data cleaning
- Data validation
- Data quality scoring
- Basic visualizations

## Dataset Description
- 300 schools
- Columns: `school_id`, `country`, `students`, `connectivity_type`, `uptime_percent`, `avg_bandwidth_mbps`
- Some missing values introduced intentionally for practice

## Data Cleaning Steps
1. Clip `uptime_percent` between 0–100
2. Fill missing `uptime_percent` with median
3. Remove invalid `avg_bandwidth_mbps` values (<0)
4. Replace missing `connectivity_type` with `Unknown`

## Data Quality Scoring
- **Completeness**: proportion of non-missing cells  
- **Validity**: proportion of `uptime_percent` between 0–100  
- **Overall Quality**: average of completeness and validity

## Visualizations
- Histogram of uptime distribution
- Average uptime by country

## Tools Used
- Python, Pandas, NumPy
- Matplotlib, Seaborn
- Jupyter Notebook