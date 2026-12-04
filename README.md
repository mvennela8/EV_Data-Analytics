# EV_Data-Analytics
Electric Vehicle Data Analytics Using Python
# Electric Vehicle Data Analysis

## Project Overview
This project focuses on analyzing Electric Vehicle (EV) population data using Python. The objective is to understand EV registration trends, popular manufacturers and models, electric range, and Clean Alternative Fuel Vehicle (CAFV) eligibility.

## Dataset Information
- Dataset: Electric Vehicle Population Data
- Source: Data.gov
- Total Records: 304,258
- Total Columns: 16

## Tools and Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook (VS Code)

## Project Workflow

### 1. Data Loading and Cleaning
- Loaded the dataset using Pandas.
- Checked dataset structure and data types.
- Identified missing values and duplicate records.
- Handled missing values and prepared the cleaned dataset.

### 2. Exploratory Data Analysis (EDA)
- Identified the top 5 EV manufacturers.
- Analyzed the top 5 EV models.
- Explored EV registrations by county, city, and model year.
- Calculated average electric range.
- Analyzed CAFV eligibility.

### 3. Data Visualization
Created visualizations to understand:
- Top EV manufacturers and models.
- EV registrations by county.
- EV adoption by model year.
- CAFV eligibility distribution.
- Electric range patterns.

### 4. Machine Learning
- Developed a Linear Regression model to predict electric range.
- Used Model Year, Make, and Electric Vehicle Type as input features.
- Evaluated model performance using R² Score and Mean Absolute Error (MAE).

**Model Results:**
- R² Score: 0.353
- Mean Absolute Error: 42.17 miles

## Key Findings
- Tesla is the leading EV manufacturer in the dataset.
- Model Y is the most registered EV model.
- Model year 2023 has the highest number of registrations.
- Average electric range is 35.61 miles.
- CAFV eligible vehicles account for 26.04% of the dataset.

## Conclusion
This project provided practical experience in data cleaning, exploratory data analysis, data visualization, and machine learning using Python.

**Note:** The dataset does not contain a Base MSRP column, so price-based analysis was not performed.
