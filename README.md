#  Air Quality Analysis
## Project Overview

This project focuses on Exploratory Data Analysis (EDA) of the Air Quality UCI Dataset using Python. The main objective is to analyse air pollution patterns, investigate data quality, and explore relationships between different air-quality variables and weather conditions.

The project involves data cleaning, missing value analysis, data visualisation, outlier detection, correlation analysis, and time-based trend analysis.

## Dataset

This project uses the Air Quality UCI Dataset, which contains hourly air-quality measurements and weather information collected from an air-quality monitoring system.

The original dataset is available in both CSV and Excel formats in this repository.

## Tools and Technologies

The following tools and libraries were used:

Python – Programming language
Pandas – Data manipulation and analysis
NumPy – Numerical computations
Matplotlib – Data visualisation
Seaborn – Statistical data visualisation
Jupyter Notebook – Development and analysis environment
- Exploratory Data Analysis (EDA)

The following analysis steps were performed:

1. Data Loading and Inspection
Loaded the CSV and Excel datasets.
Examined the dataset structure, shape, columns, and data types.
2. Data Cleaning
Identified empty rows and unnecessary columns.
Checked for missing values.
Inspected and handled data type inconsistencies.
3. Missing Value Analysis
Identified the special -200 values used in the dataset to represent missing sensor readings.
Investigated the distribution of missing values across different variables.
4. Distribution Analysis
Created histograms to understand the distribution of air-quality variables.
Examined the frequency and spread of different measurements.
5. Outlier Detection
Used boxplots to identify unusual observations and potential outliers.
Investigated variations in air-quality measurements.
6. Correlation Analysis
Created a correlation heatmap to examine relationships between different air-quality variables.
Identified variables with positive and negative correlations.
7. Time-Based Analysis
Combined the Date and Time columns into a single DateTime column.
Extracted the hour from the DateTime column for time-based analysis.
8. Hourly Trend Analysis
Analysed average Carbon Monoxide (CO) levels across different hours of the day.
Explored how air pollution levels vary over time.
- Project Structure
text
Air-Quality-Analysis/
│
├── Air_Quality_Analysis.ipynb
├── AirQualityUCI 1.csv
├── AirQualityUCI 1.xlsx
└── README.md

## Future Improvements

The following improvements can be explored in the future:

Apply Machine Learning algorithms to the dataset.
Build predictive models for air-quality measurements.
Predict pollution levels using historical data.
Evaluate model performance using appropriate evaluation metrics.
Develop interactive dashboards for better visualisation.
- Project Objective

The objective of this project is to gain practical experience in Data Analytics and Exploratory Data Analysis while understanding air pollution patterns through data-driven techniques.

## Author

Created as a learning project in Data Analytics and Machine Learning.
