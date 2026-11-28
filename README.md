# Air Quality Analysis

## Project Overview

This project explores the Air Quality UCI dataset using Python. The goal is to understand air pollution patterns, investigate data quality, and identify relationships between different air-quality variables.

## Dataset

The project uses the Air Quality UCI dataset, containing hourly air-quality measurements and weather information.

The original CSV and Excel versions are included in this repository.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Exploratory Data Analysis (EDA)

The following steps were performed:

- **Data Loading:** Loaded and examined the CSV and Excel datasets.
- **Data Cleaning:** Investigated empty rows, unnecessary columns, missing values, and data types.
- **Missing Value Analysis:** Examined the special -200 values used to represent missing sensor readings.
- **Distribution Analysis:** Used histograms to understand variable distributions.
- **Outlier Detection:** Used boxplots to investigate unusual observations.
- **Correlation Analysis:** Created a correlation heatmap to study relationships between air-quality variables.
- **Time-Based Analysis:** Combined Date and Time into a DateTime column and extracted the hour.
- **Hourly Trend Analysis:** Analysed average CO readings across different hours of the day.

## Project Files

- `Air_Quality_Analysis.ipynb` – Jupyter Notebook containing the analysis.
- `AirQualityUCI 1.csv` – Original CSV dataset.
- `AirQualityUCI 1.xlsx` – Excel version of the dataset.

## Future Work

- Apply Machine Learning algorithms to the dataset.
- Build predictive models for air-quality measurements.
- Evaluate model performance using appropriate metrics.

## Author

Created as a learning project in Data Analytics and Machine Learning.
