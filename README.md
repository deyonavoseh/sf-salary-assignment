# SF Salary Assignment

## Description
This project processes San Francisco employee salary data using Python and R.

## Requirements
- Python 3
- Jupyter Notebook
- R 4.5.3
- Libraries: pandas, numpy, seaborn, matplotlib

## How to Run
1. Open Jupyter Notebook
2. Upload Total.csv to the same folder as the notebook
3. Run each cell from top to bottom using Shift + Enter
4. The notebook will:
   - Load the salary data
   - Look up employee details by name
   - Process data using a dictionary
   - Export an employee profile to CSV
   - Zip the CSV into Employee_Profile.zip

## R Script
Open RGui and run:
setwd("C:/Users/LENOVO")
unzip("Employee_Profile.zip", exdir="Employee_Profile")
data <- read.csv("Employee_Profile/NATHANIEL_FORD_profile.csv")
print(data)