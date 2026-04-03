#Atmospheric Time-Series ADA

## Overview
Exploratory data analysis pipeline applied to hourly temperature readings 
across 30 US and Canadian cities from 2012 to 2017. Built to practice 
data quality checking and statistical characterization of time-series data.

## Tools
- Python, pandas, numpy, matplotlib, scipy

## Dataset
Historical Hourly Weather Data — Kaggle  
45,253 hourly observations across 36 cities (trimmed to 30 US/Canadian cities)

## What the Notebook Does
**Section 1 — Data Loading**  
Load raw CSV, parse datetime index, convert Kelvin to Celsius

**Section 2 — Data Quality Checks**  
Missing value analysis, duplicate detection, physical range validation, 
timestamp continuity check

**Section 3 — Statistical Summary**  
Descriptive stats, 24-hour and 7-day rolling averages, skewness and 
kurtosis, monthly resampling

**Section 4 — Visualizations**  
Hourly temperature + rolling average overlay, distribution vs normal curve, 
monthly seasonal pattern

**Section 5 — Summary of Findings**  
Consolidated interpretation of all QC results and statistical observations

## Key Finding
Two distinct tiers of missingness identified — systematic ~1.76% gap in 
four cities vs negligible under 0.03% in all others — suggesting an 
early-period data collection issue rather than random sensor failures.
