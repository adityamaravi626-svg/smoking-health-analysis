# Smoking & Health Analytics Dashboard

**Tool Used:** Microsoft Power BI  
**Domain:** Healthcare Data Analytics  
**Dataset:** Smoking_Health_Analysis.csv  
**Total Records:** 10,000

## 1. Project Overview

The Smoking & Health Analytics project focuses on analyzing the relationship between smoking patterns, patient demographics, diagnosed health conditions, and important health indicators.

The main objective is to transform raw healthcare data into meaningful insights through an interactive Power BI dashboard. The dashboard helps users explore smoking behavior, understand the distribution of health conditions, compare organ-wise diagnoses, and examine health indicators across different patient groups.

## 2. Dataset Description

The project uses a dataset containing 10,000 patient records and 15 columns.

### Dataset Columns

| Category | Fields |
|---|---|
| Patient Information | Patient_ID, Age, Gender, Region |
| Diagnosis Information | Diagnosis_Date, Diagnosed_Organ, Health_Condition |
| Smoking Information | Smoking_Status, Cigarettes_Per_Day, Years_Smoking |
| Health Indicators | Total_Cholesterol_mg_dL, Systolic_BP_mmHg, Diastolic_BP_mmHg, BMI, Resting_Heart_Rate_bpm |

**Dataset Period:** January 2021 to September 2026.

## 3. Data Cleaning and Preparation

Data preparation was performed using Power Query in Power BI.

The following checks were performed:

- Checked missing and null values.
- Checked duplicate records.
- Verified column names and data types.
- Checked patient identifiers for uniqueness.
- Reviewed smoking-related numerical fields.
- Examined categorical values in smoking status, diagnosed organs, and health conditions.
- Prepared the data for dashboard visualization.

### Data Quality Summary

| Check | Result |
|---|---:|
| Total Records | 10,000 |
| Total Columns | 15 |
| Missing Values | 0 |
| Duplicate Rows | 0 |
| Unique Patient IDs | 10,000 |

The original dataset was preserved without modification.

## 4. Dashboard KPIs and Visualizations

The Power BI dashboard includes the following KPIs and visualizations.

### Key Performance Indicators (KPIs)

1. **Total Patients:** Total number of unique patients.
2. **Current Smokers:** Number of patients classified as current smokers.
3. **Patients with Recorded Organ:** Number of patients with a recorded organ condition.
4. **Patients with Health Condition:** Number of patients with a diagnosed health condition.

### Dashboard Visualizations

1. **Average Cigarettes Consumed Per Day by Smoking Status:** Compares average daily cigarette consumption across smoking categories.

2. **Smoking Status Distribution Among Patients:** Shows the percentage distribution of current smokers, former smokers, and never-smokers.

3. **Current Smokers Across Different Age Groups:** Compares the number of current smokers across different age categories.

4. **Health Condition Distribution Across Smoking Exposure Levels:** Examines how health conditions are distributed across estimated smoking exposure levels.

5. **Organ-wise Health Condition Distribution:** Displays the distribution of health conditions across different diagnosed organs.

6. **Average Cholesterol Across BP Risk Categories:** Compares average cholesterol levels across blood pressure risk categories.

## 5. Key Findings

Based on the original dataset:

1. **Smoking Status:** Out of 10,000 patients, 3,015 (30.15%) are current smokers, 2,722 (27.22%) are former smokers, and 4,263 (42.63%) have never smoked.

2. **Cigarette Consumption:** Current smokers consume an average of approximately 17.11 cigarettes per day. Former smokers and never-smokers have zero current daily cigarette consumption recorded.

3. **Smoking Duration:** Current smokers have an average smoking history of approximately 17.67 years, while former smokers have an average history of 16.18 years.

4. **Age Group Analysis:** The 60+ age group has the highest number of current smokers (1,124), followed by 45–59 (715), 30–44 (668), and 18–29 (508).

5. **Organ-wise Distribution:** Lungs have the highest number of recorded organ categories (2,792), followed by patients with no recorded organ condition (2,773), heart (2,197), liver (1,231), and kidneys (1,007).

## 6. Recommendations

1. **Smoking Awareness Programs:** Healthcare organizations can focus on smoking prevention and awareness programs, particularly for age groups with higher numbers of current smokers.

2. **Regular Health Monitoring:** Encourage regular monitoring of cholesterol, blood pressure, BMI, and other health indicators to support early identification of potential health concerns.

3. **Targeted Healthcare Analysis:** Further investigate the distribution of lung, heart, liver, and kidney conditions across smoking categories to help identify groups that may benefit from additional health screening.

## 7. Dashboard Filters and Interactivity

The dashboard includes interactive slicers that allow users to explore patient information dynamically.

Available filters include:

- Age Group
- Smoking Status
- Age Group and BP Risk Category

These filters help users compare different patient groups and explore changes in the dashboard visualizations.

## 8. Tools and Technologies

- **Microsoft Power BI:** Dashboard development and data visualization.
- **Power Query:** Data cleaning and transformation.
- **DAX (Data Analysis Expressions):** KPI calculations and analytical measures.
- **CSV:** Source dataset format.

## 9. Limitations

- The analysis is based on the available dataset and its recorded patient information.
- The dataset does not establish that smoking directly causes a particular health condition.
- Some dashboard categories, such as estimated smoking exposure levels and BP risk categories, depend on derived classification logic.
- The findings should be interpreted as descriptive analysis rather than clinical conclusions.
- The analysis does not replace professional medical diagnosis or advice.

## Conclusion

The Smoking & Health Analytics Dashboard provides an interactive overview of smoking patterns, patient demographics, diagnosed organ conditions, and important health indicators.

By combining data preparation, DAX calculations, and Power BI visualizations, this project demonstrates how healthcare data can be transformed into meaningful analytical insights to support better understanding and exploration of patient health patterns.

