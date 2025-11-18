# US Accidents EDA (2016–2023)

## Project Overview
This project analyzes over 300,000 traffic accidents in the United States to uncover patterns and extract insights related to accident frequency, severity, day of the week, hour of the day, month, and weather conditions.

The main objective is to perform **Exploratory Data Analysis (EDA)** and answer questions such as:
- When do accidents occur most frequently?
- Which day of the week is the most dangerous?
- How does accident severity vary?
- How do month and weather conditions affect accident counts?

## Data Source
The dataset used in this project is from [US Accidents Dataset on Kaggle](https://www.kaggle.com/datasets/sobhanmoosavi/us-accidents).

## Tools & Libraries
- Python 3
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Project Structure
US_Accidents_EDA/
│
├── data/
│ └── accidents_cleaned.csv
├── notebooks/
│ └── 01_EDA.ipynb
├── images/
│ ├── accidents_by_day.png
│ ├── accidents_severity.png
│ ├── accidents_by_hour.png
│ └── accidents_clear_by_month.png
├── README.md
└── requirements.txt

## Exploratory Data Analysis (EDA)

### 1. Accidents by Day of the Week
- **Friday** has the highest accident rate (17.7%), while **Sunday** has the lowest (7%).
- Peak accident times occur during **morning (6–7 AM)** and **afternoon rush hours (3–6 PM)**.

### 2. Accident Severity
- Most accidents are **Medium severity (2)**.
- Severe accidents (Severity 4) are rare (~0.4%).

### 3. Accidents by Month
- **December** has the highest total number of accidents, likely due to increased traffic during the holiday season.

### 4. Weather Conditions
- Surprisingly, **Clear/Fair weather** in November and December has the highest number of accidents.
- Indicates that **traffic volume and exposure** play a bigger role than adverse weather in some months.

### 5. Hourly Analysis
- Accidents tend to peak during **commuting hours**, highlighting the impact of rush hour on accident frequency.

### 6. Insights Visualization
- **Barplots** for accidents by day, month, and severity.
- **Lineplot** for accident rate by hour.
- **Heatmaps** for day × hour and month × weather conditions.

## How to Run
1. Clone the repository:
2. Install required libraries:
3. Open `notebooks/01_EDA.ipynb` in Jupyter Notebook.
4. Run the cells sequentially to reproduce the analysis and visualizations.

## Conclusion
This project demonstrates essential **data analysis skills**:
- Data cleaning and feature engineering
- Exploratory data analysis (EDA)
- Visualizations using Matplotlib and Seaborn
- Deriving actionable insights from data

The analysis provides a clear understanding of **accident patterns in the US** and highlights how both traffic volume and environmental factors like weather contribute to accident rates.
