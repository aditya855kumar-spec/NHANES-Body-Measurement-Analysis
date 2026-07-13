# NHANES Body Measurement Analysis

## Capstone Project 1: Working with NumPy Matrices (Multidimensional Data)

This project analyzes the NHANES adult body measurement dataset using Python and NumPy. The analysis focuses on statistical measures, data visualization, standardization, correlation analysis, BMI, and comparison of male and female body measurements.

## Objective

The objective of this project is to apply NumPy matrix operations and statistical analysis techniques to real-world multidimensional body measurement data.

## Dataset

The project uses NHANES adult body measurement datasets for male and female participants.

Files used:

- `nhanes_adult_male_bmx_2020.csv`
- `nhanes_adult_female_bmx_2020.csv`

The datasets contain body measurements such as weight, height, arm length, leg length, hip circumference, and waist circumference.

## Project Tasks

1. Environment setup and required library imports
2. Load male and female datasets and create NumPy matrices
3. Compare male and female weight distributions using histograms
4. Compare weight distributions using boxplots
5. Calculate basic statistical measures including mean, median, variance, standard deviation, quartiles, IQR, and skewness
6. Calculate BMI and add it as a new column to the female matrix
7. Standardize female body measurements using Z-scores
8. Create a pairplot and perform Pearson and Spearman correlation analysis
9. Calculate Waist-to-Height Ratio (WHtR) and Waist-to-Hip Ratio (WHR)
10. Compare body ratios of male and female participants using boxplots
11. Analyze BMI and standardized body measurements
12. Display standardized measurements for participants with the lowest and highest BMI values

## Technologies and Libraries

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- SciPy
- Jupyter Notebook

## Statistical Techniques

The project applies the following statistical and data analysis techniques:

- Descriptive Statistics
- Histogram Analysis
- Boxplot Analysis
- Body Mass Index (BMI)
- Z-score Standardization
- Pearson Correlation
- Spearman Correlation
- Waist-to-Height Ratio
- Waist-to-Hip Ratio
- Outlier Analysis

## Key Analysis

The analysis compares male and female body weight distributions and evaluates relationships between different body measurements.

BMI is calculated using weight and height measurements and added to the female dataset for further analysis.

Z-score standardization is applied to make body measurements comparable across different scales.

Pearson and Spearman correlation coefficients are used to study relationships between height, weight, waist circumference, hip circumference, and BMI.

Waist-to-Height and Waist-to-Hip ratios are calculated and compared between male and female participants.

## Project Structure

    NHANES-Body-Measurement-Analysis/
    |
    |-- Task_01.ipynb
    |-- nhanes_adult_female_bmx_2020.csv
    |-- nhanes_adult_male_bmx_2020.csv
    |-- README.md

## Author

**Aditya Kumar**

MS Computer Science and Data Analytics  
Indian Institute of Technology Patna
