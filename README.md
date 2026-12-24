# Used Car Market Analysis (India)

Devixo Solutions AI/ML Internship Program - Task 01: Python Programming, Data Analysis and Visualization

Author: Fatima Haya (AI/ML Intern)

## Project Objective

The objective of this project is to carry out a complete data analysis workflow on a real-world dataset: load raw data, understand its structure, find and fix data quality problems, explore it with statistics, create clear visualizations, and write down useful insights about the used car market in India.

## Dataset Description

The dataset contains 37,814 used car listings and 140 columns in its raw form. Each row is one car that was for sale. It records the brand, model, year, body type, fuel type, transmission, engine size, power, mileage, kilometres driven, number of owners, seller type, state, city and the listed price in Indian rupees.

Many of the 140 columns are website tracking fields that do not describe the cars, so 23 useful columns were selected for the analysis. After cleaning, the dataset has 37,621 rows and 23 columns.

## Dataset Source

CarDekho Used Cars Dataset on Kaggle, uploaded by Sukrit Chatterjee:
https://www.kaggle.com/datasets/sukritchatterjee/used-cars-dataset-cardekho

The raw file used is cars_details_merges.csv (122 MB). This is larger than GitHub's 100 MB file limit, so it is not stored in this repository. The cleaned dataset (dataset/cars_cleaned.csv, about 6.7 MB) is included.

## Technologies Used

- Python 3
- Jupyter Notebook (or Google Colab)

## Libraries Used

- Pandas: loading, cleaning and analysing the data
- NumPy: numerical calculations
- Matplotlib: creating and saving charts
- Seaborn: statistical charts

## Project Workflow

1. Dataset selection and loading
2. Data understanding (shape, types, sample records, missing values)
3. Data cleaning: fixing data types, renaming columns, standardising text, removing impossible values, handling missing values, removing duplicates
4. Exploratory data analysis
5. Statistical analysis: mean, median, mode, standard deviation, variance and correlation
6. Data visualization: 12 charts saved in the images folder
7. Insights and findings: 14 insights based on the results
8. Final conclusion and report

## Data Cleaning Summary

- Converted price, kilometres, mileage, power and weight from text to numbers
- Made inconsistent labels uniform (for example Yes, YES and yes in the turbo charger column)
- Removed 16 rows with impossible values (one car priced near 55 crore and 15 cars with more than 500,000 km)
- Dropped two columns with more than 30 percent missing values (top speed and kerb weight)
- Filled small gaps with the median (engine size, mileage, power) or the mode (seats)
- Removed 19 rows with no body type and 158 duplicate listings
- Added two columns: Car_Age and Price_Lakh

## Major Findings

- The median used car costs 5.25 lakh INR. The mean is 7.82 lakh because a small number of luxury cars raise it.
- Engine power has the strongest link with price (correlation 0.65), stronger than car age (-0.33) and kilometres driven (-0.19).
- Brand sets very different price levels: Land Rover averages 41.3 lakh and Chevrolet 1.91 lakh.
- The market is concentrated: the top five brands account for 67.3 percent of listings, petrol and diesel for 96.3 percent, first owners for 70.2 percent and dealers for 84.6 percent.
- After the first two to three years, the median price falls by about 1 lakh for each year of age.
- Automatic cars have a median price about 2.5 times that of manual cars, but they are also newer and more powerful.

The full list of insights is in the notebook and in the PDF report.

## Project Structure

```
Task_01_AI_ML/
    dataset/
        cars_cleaned.csv
    notebook/
        Task_01_Data_Analysis.ipynb
    images/
        visualization_01.png ... visualization_12.png
    report/
        Task_01_Report.pdf
    README.md
    requirements.txt
```

## How to Run the Project

1. Clone or download this repository.
2. Install the libraries: `pip install -r requirements.txt`
3. Download cars_details_merges.csv from the Kaggle link above and place it in the dataset folder.
4. Open notebook/Task_01_Data_Analysis.ipynb in Jupyter Notebook or Google Colab and run all cells from top to bottom.
5. The notebook rebuilds dataset/cars_cleaned.csv and the chart images in the images folder.

In Google Colab, upload the CSV file and keep the same folder layout, or change the DATA_PATH in the first loading cell.

## Student / Author

Fatima Haya
AI/ML Intern, Devixo Solutions
