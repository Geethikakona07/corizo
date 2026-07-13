# NHANES Adult Body Measurement Analytics

## Project Overview

A comprehensive data science capstone project analyzing NHANES (National Health and Nutrition Examination Survey) body measurement data using Python, NumPy, and statistical analysis methods.

## Objectives

- Compare male and female body measurement distributions
- Analyze relationships between weight, height, BMI, and waist-based indicators
- Engineer and evaluate health risk indicators (BMI, waist-to-height ratio, waist-to-hip ratio)
- Perform rigorous statistical hypothesis testing
- Generate actionable health insights from anthropometric data

## Dataset

- `nhanes_adult_female_bmx_2020.csv` - Female body measurements (4,221 records)
- `nhanes_adult_male_bmx_2020.csv` - Male body measurements (4,081 records)

**Measurements included:**
1. Weight (kg)
2. Height (cm)
3. Upper arm length (cm)
4. Upper leg length (cm)
5. Arm circumference (cm)
6. Hip circumference (cm)
7. Waist circumference (cm)

## Analysis Performed

1. **Exploratory Data Analysis** - Histograms, boxplots, distribution analysis
2. **Descriptive Statistics** - Mean, median, mode, variance, skewness, kurtosis
3. **BMI Calculation** - Body Mass Index computation and categorization
4. **Standardization** - Z-score normalization for multivariate analysis
5. **Correlation Analysis** - Pearson and Spearman correlation matrices
6. **Health Indicator Engineering** - Waist-to-height and waist-to-hip ratios
7. **Statistical Testing** - t-tests, Mann-Whitney U tests
8. **Confidence Intervals** - 95% CI for key measurements
9. **Advanced Visualization** - Violin plots, density plots, dashboards

## Key Findings

- Males exhibit significantly higher mean weight (88 kg vs 77 kg, p < 0.001)
- Waist circumference shows strongest correlation with BMI (r ≈ 0.88)
- ~67% of female participants are overweight or obese
- Over 75% of males exceed the 0.5 WHtR risk threshold
- Both waist-to-height and waist-to-hip ratios provide valuable clinical information

## Installation

```bash
pip install numpy pandas matplotlib seaborn scipy jupyter
```

## Usage

```bash
jupyter notebook Capstone_Project_Professional_KonaGeethika.ipynb
```

## Technologies

- Python 3.x
- NumPy
- Pandas
- Matplotlib
- Seaborn
- SciPy

## Author

**Kona Geethika Sai RamaLakshmi**  
Data Science Capstone Project  
July 2026
