# InsightHub: Interactive Data Intelligence & ML Dashboard
## Week 1 – Titanic Dataset Exploration

### 1. Project Overview
This project is part of my SkillMe Data Science Internship. The objective of Week 1 is to explore the Titanic dataset using Python and Pandas, understand its structure, identify missing values, analyze passenger survival patterns and create meaningful visualizations.

### 2. Objectives
- Load and explore the Titanic dataset.
- Understand dataset columns and data types.
- Identify missing values.
- Calculate survival rates based on passenger class and sex.
- Visualize passenger age distribution and survival rates.

### 3. Dataset Information
- **Dataset:** Titanic Dataset
- **Source:** Seaborn built-in dataset (`sns.load_dataset('titanic')`)
- **Total Records:** 891 passengers
- **Target Column:** `survived`
- **Target Values:**
  - 0 – Did not survive
  - 1 – Survived

### 4. Technologies and Libraries Used
- Python
- Pandas – Data manipulation and analysis
- NumPy – Numerical operations
- Matplotlib – Data visualization
- Seaborn – Dataset loading and visualization

### 5. Exploratory Data Analysis
The following Pandas functions were used:
- `df.head()` – Display the first five records.
- `df.info()` – Understand columns and data types.
- `df.describe()` – Generate descriptive statistics.
- `df.isnull().sum()` – Identify missing values.
- `groupby()` – Compare survival rates by passenger class and sex.

### 6. Key Findings
1. First-class passengers had the highest survival rate of approximately 62.96%, followed by second class (47.28%) and third class (24.24%).
2. Female passengers had a survival rate of 74.20%, compared to 18.89% among male passengers.
3. The average passenger age was approximately 29.7 years.
4. Passenger class and sex were associated with different survival rates.

### 7. Visualizations
The project includes the following charts:
- Survival Rate by Passenger Class – Bar Chart.
- Passenger Age Distribution – Histogram.

### 8. Project Structure
```text
InsightHub/
│
├── InsightHub_Week1_Titanic_Analysis.ipynb
├── README.md
│
└── charts/
    ├── survival_by_class.png
    └── passenger_age_distribution.png
```

### 9. How to Run the Project

Download or clone the project repository.

Open Google Colab at https://colab.research.google.com/.

Upload InsightHub_Week1_Titanic_Analysis.ipynb.

Ensure the required libraries are installed:

!pip install pandas numpy matplotlib seaborn

Run all notebook cells from top to bottom.

View the analysis results and generated visualizations.

### 10. Conclusion

This project provided practical experience in Exploratory Data Analysis (EDA) using Python. I learned how to inspect datasets, identify missing values, perform grouping operations and create visualizations. The analysis helped me understand the relationship between passenger characteristics and survival rates on the Titanic.

### 11. Future Scope

The project will be extended in the upcoming internship weeks by:

Cleaning missing values and engineering new features.

Building and evaluating machine learning prediction models.

Developing an interactive dashboard using Streamlit.


# SkillMe Data Science Internship – Week 2

## Project: Titanic Data Cleaning and Feature Engineering

### Tasks Completed
- Handled missing values using median and mode imputation.
- Removed the deck column due to excessive missing values.
- Created family_size and is_alone features.
- Applied one-hot encoding to categorical variables.
- Detected fare outliers using the IQR method.
- Repeated survival analysis on cleaned data.

### Final Dataset
- Rows: 891
- Columns: 19
- Missing values: 0
- Fare outliers detected: 116 (retained)

### Tools Used
Python, Pandas, Matplotlib, Seaborn, Google Colab.

