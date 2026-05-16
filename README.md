# Bellabeat Smart Device Usage Analysis

## Project Overview

This project analyzes smart device usage data to identify trends in user activity, sleep behavior, and calorie consumption.  
The goal is to provide insights that can help Bellabeat improve its marketing strategy and better understand customer behavior.

The analysis was conducted using Python (Pandas) for data cleaning and exploration and Tableau Public for interactive dashboard visualization.

---

## Business Task

Bellabeat wants to understand how consumers use non-Bellabeat smart devices.

The main objectives of this analysis are:

- Identify trends in smart device usage
- Understand user activity and sleep behavior
- Apply these insights to Bellabeat customers
- Provide high-level marketing recommendations

---

## Dataset

Dataset used:

- Fitbit Fitness Tracker Data (Kaggle)

Relevant CSV files used:

- `dailyActivity_merged.csv`
- `sleepDay_merged.csv`
- `hourlySteps_merged.csv`

The datasets were merged and cleaned using Python.

---

## Tools & Technologies

- Python
- Pandas
- Jupyter Notebook
- Tableau Public
- GitHub

---

## Data Cleaning & Preparation

The following steps were performed:

- Imported CSV datasets using Pandas
- Converted date columns to datetime format
- Merged activity and sleep datasets
- Removed unnecessary columns
- Created calculated fields
- Generated aggregated metrics
- Exported cleaned dataset for Tableau visualization

Example merge operation:

```python
merged_data = pd.merge(
    daily_activity,
    sleep_day,
    on=["Id", "Date"]
)
```

---

## Exploratory Data Analysis

Several analyses were performed to better understand user behavior:

### Average Daily Steps

Users walked an average of approximately:

- 8,541 daily steps

### Average Sleep Duration

Users slept approximately:

- 7.0 hours per night

### Calories Burned

Average calories burned:

- 2.4K calories

### Activity Segmentation

Users were grouped into:

- Low Active
- Moderately Active
- Highly Active

based on their daily step count.

---

## Key Insights

### 1. Higher Activity Leads to Higher Calorie Burn

The scatterplot analysis shows a strong positive correlation between daily steps and calories burned.

### 2. Most Users Are Moderately or Highly Active

The majority of users fall into the moderately active or highly active category.

### 3. Average Sleep Duration is Around 7 Hours

Users sleep approximately 7 hours on average, which aligns with general health recommendations.

### 4. Daily Activity Fluctuates Over Time

The activity trend analysis shows fluctuations in user activity levels across the month.

---

## Dashboard Features

The Tableau dashboard includes:

- Average Daily Steps KPI
- Average Sleep Hours KPI
- Average Calories Burned KPI
- Steps vs Calories Scatterplot
- Activity Level Distribution
- Average Daily Steps Trend Over Time

---

## Dashboard Preview

![Bellabeat Dashboard](docs/Bellabeat_Smart_Device_Usage_Analysis.png)

---

## Tableau Dashboard

View the interactive Tableau dashboard here:

(https://public.tableau.com/app/profile/niklas.rineisen/viz/BellabeatSmartDeviceUsageAnalysis_17789372787770/BellabeatSmartDeviceUsageAnalysis#1)

---

## Project Structure

```text
bellabeat-smart-device-analysis/
│
├── data/
│   ├── dailyActivity_merged.csv
│   ├── sleepDay_merged.csv
│   ├── hourlySteps_merged.csv
│   └── bellabeat_cleaned.csv
│
├── docs/
│   └── Bellabeat_Smart_Device_Usage_Analysis.png
│
├── notebooks/
│   └── bellabeat_analysis.ipynb
│
├── README.md
├── requirements.txt
└── .gitignore
```

---

## Recommendations for Bellabeat

### 1. Promote Activity Tracking Features

Users with higher activity levels burn significantly more calories.  
Bellabeat should emphasize fitness and movement tracking features in marketing campaigns.

### 2. Encourage Better Sleep Habits

Sleep tracking insights can be used to promote wellness-focused features and personalized recommendations.

### 3. Target Less Active Users

A significant portion of users are still categorized as low active.  
Bellabeat could create engagement campaigns and activity challenges for this segment.

---

## Skills Demonstrated

This project demonstrates skills in:

- Data Cleaning
- Data Analysis
- Data Visualization
- Exploratory Data Analysis (EDA)
- Tableau Dashboard Design
- Python Programming
- Business Insight Generation

---

## Author

Niklas Ringeisen

---

## License

This project is for educational and portfolio purposes.
