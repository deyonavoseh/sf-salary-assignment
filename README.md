# SF Salary Assignment

## Description
This project processes San Francisco employee salary data using Python and R.

## Requirements
- Python 3
- Jupyter Notebook
- R (latest version)
- Libraries: pandas, numpy, seaborn, matplotlib

## Installation
Install the required Python libraries by running:
pip install pandas numpy seaborn matplotlib

## How to Run
1. Download Total.csv from Kaggle: https://www.kaggle.com/datasets/kaggle/sf-salaries
2. Open Jupyter Notebook
3. Upload Total.csv to the same folder as the notebook
4. Run each cell from top to bottom using Shift + Enter
5. The notebook will:
   - Load the salary data
   - Look up employee details by name
   - Process data using a dictionary
   - Handle errors gracefully
   - Export an employee profile to CSV
   - Zip the CSV into Employee_Profile.zip

## R Script
Open RGui or any R console and run:
setwd("path/to/your/folder")
unzip("Employee_Profile.zip", exdir="Employee_Profile")
data <- read.csv("Employee_Profile/NATHANIEL_FORD_profile.csv")
print(data)

## Notes
- Replace "path/to/your/folder" with the actual path where your files are saved
- Total.csv is not included due to file size limits
