# 📊 Data Profiler – Data Preprocessing and Feature Engineering

## 📌 Project Overview

Data Profiler is a Python-based data analysis project that focuses on **Data Preprocessing, Data Cleaning, Feature Engineering, Exploratory Data Analysis (EDA), and Automated Data Profiling**.

The project uses a customer purchase behaviour dataset to understand customer information, identify data quality issues, clean and transform raw data, and extract meaningful insights through statistical analysis and visualizations.

The project also introduces NumPy tensors and prepares the cleaned dataset for a Machine Learning classification problem: **Customer Churn Prediction**.

## 🎯 Project Objectives

The main objectives of this project are:

- Understand the fundamentals of Data Analysis and Data Science.
- Learn about tensors and their implementation using NumPy.
- Load and explore a real-world-style dataset using Pandas.
- Identify and handle missing values and duplicate records.
- Correct inconsistent data types.
- Perform data cleaning and transformation.
- Apply Feature Engineering to create meaningful features.
- Perform Univariate, Bivariate, and Multivariate Analysis.
- Generate visualizations to identify patterns and relationships.
- Create an automated Pandas Profiling Report.
- Prepare a clean dataset for Machine Learning.

## 📝 Problem Statement

You have been hired as a **Junior Data Analyst** by a consumer insights company.

The company wants to understand customer purchase behaviour and identify customers who may stop purchasing from the business.

The objective is to analyse customer data, perform preprocessing and data profiling, and prepare the dataset for a Machine Learning problem.

**Machine Learning Problem:** Predict whether a customer will churn based on their purchase behaviour.

This is a **Supervised Binary Classification Problem**, where:

- `1` represents a churned customer.
- `0` represents a retained customer.

The analysis helps demonstrate how customer data can be prepared for further predictive analysis.

## 📂 Dataset Description

The project uses a single CSV dataset named:

`customer_purchase_behavior.csv`

The dataset contains **1,005 rows and 12 columns**, including 1,000 customer records and 5 intentionally added duplicate records.

Some missing values and duplicate records are also included to demonstrate data cleaning techniques.

### Dataset Features

| Column Name | Description |
|---|---|
| customer_id | Unique customer identification |
| age | Age of the customer |
| gender | Gender of the customer |
| annual_income | Annual income of the customer |
| total_purchases | Total number of purchases |
| total_spend | Total amount spent |
| website_visits | Number of website visits |
| days_since_last_purchase | Days since the last purchase |
| region | Customer's geographical region |
| membership | Customer membership category |
| signup_date | Customer registration date |
| churn | Customer churn status (0 or 1) |

**Note:** The dataset is synthetically generated for educational and project demonstration purposes. It does not contain actual customer records.

## 🛠️ Technologies and Libraries Used

The project is implemented using Python and the following libraries:

| Library | Purpose |
|---|---|
| Python | Main programming language |
| NumPy | Numerical operations and tensor implementation |
| Pandas | Data loading, cleaning and manipulation |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| YData Profiling | Automated data profiling and reporting |
| OS | File path handling |
| Warnings | Managing unnecessary warning messages |

## ⚙️ Project Implementation

The project is divided into five main parts according to the assignment requirements.

### Part A: Fundamentals

This section covers the theoretical concepts and practical implementation of:

**1. What is Data Analysis?**

Understanding the process of collecting, cleaning, transforming and analysing data to extract useful information.

**2. Steps to Plan a Data Science Project**

Understanding the complete workflow, from defining the problem and collecting data to analysing results and communicating findings.

**3. Machine Learning Problem Statement**

Defining customer churn prediction as a supervised binary classification problem.

**4. Tensors Using NumPy**

An in-depth introduction to tensors with simple NumPy examples:

- 0-D Tensor – Scalar
- 1-D Tensor – Vector
- 2-D Tensor – Matrix
- 3-D Tensor – Three-dimensional array

Tensor dimensions, shapes, addition, indexing and reshaping operations are also demonstrated.

### Part B: Data Acquisition

The project loads the customer purchase behaviour dataset from a CSV file using Pandas.

The following operations are performed:

- Loading the CSV dataset using `pd.read_csv()`.
- Displaying the first five records.
- Checking the dataset shape.
- Understanding the structure of the dataset.

**Data source:** CSV file only.

### Part C: Data Understanding and Cleaning

This section focuses on understanding the dataset and improving its quality.

**1. Initial Data Exploration**

The following Pandas functions are used:

- `head()` – Displays the first five records.
- `info()` – Provides information about columns and data types.
- `describe()` – Generates descriptive statistical summaries.
- `isnull().sum()` – Identifies missing values.
- `duplicated().sum()` – Identifies duplicate records.

**2. Data Cleaning**

The following cleaning operations are performed:

- Removing duplicate records.
- Handling missing numerical values using median imputation.
- Handling missing categorical values using mode imputation.
- Correcting numerical data types.
- Converting the signup date into datetime format.
- Removing records with missing essential customer IDs or churn values.

**3. Feature Engineering**

New meaningful features are created from existing dataset columns:

- `customer_tenure_days` – Calculates the number of days since customer registration.
- `average_spend_per_purchase` – Calculates the average spending per purchase.
- `purchase_frequency` – Calculates the purchase frequency based on customer tenure.
- `churn_label` – Converts numerical churn values into readable labels (Retained and Churned).

### Part D: Exploratory Data Analysis (EDA)

EDA is performed to understand customer behaviour, distributions and relationships between variables.

**1. Univariate Analysis**

Univariate Analysis examines individual variables independently.

Visualizations include:

- Distribution of Customer Age.
- Distribution of Annual Income.
- Distribution of Total Purchases.

Histograms and distribution plots are used to understand the spread and frequency of values.

**2. Bivariate Analysis**

Bivariate Analysis examines the relationship between two variables.

Visualizations include:

- Gender vs Total Purchases.
- Annual Income vs Churn.

Box plots are used to compare distributions across different customer groups.

**3. Multivariate Analysis**

Multivariate Analysis examines relationships among multiple numerical variables.

Visualizations include:

- Correlation Heatmap of Numerical Variables.
- Pair Plot to identify Feature Interactions.

The correlation heatmap helps identify relationships between numerical variables, while pair plots provide a visual comparison of multiple features.

### Part E: Data Profiling

An automated profiling report is generated using the **YData Profiling** library.

The report provides information about:

- Missing values.
- Descriptive statistics.
- Variable distributions.
- Correlations.
- Duplicate observations.
- Potential data quality issues and warnings.

The generated report is saved as:

`customer_data_profiling_report.html`

This report provides an overall understanding of the dataset and helps identify potential data quality problems.

## 📈 Project Outputs

After successfully executing the Jupyter Notebook, the following outputs are generated:

| Output File | Description |
|---|---|
| customer_purchase_behavior_cleaned.csv | Cleaned and processed dataset |
| customer_data_profiling_report.html | Automated data profiling report |

The notebook also displays the EDA visualizations and final machine-learning feature matrix.

## 📁 Project Folder Structure

```text
Data-Profiler/
│
├── Data_Profiler_Project.ipynb
│
├── customer_purchase_behavior.csv
│
├── customer_purchase_behavior_cleaned.csv
│
├── customer_data_profiling_report.html
│
└── README.md
```

The original CSV dataset should be kept in the same folder as the Jupyter Notebook.

The cleaned CSV and HTML report are generated automatically when the notebook is executed successfully.

## ▶️ How to Run the Project

Follow these steps to execute the project:

**Step 1: Clone the Repository**

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

**Step 2: Open the Project Folder**

```bash
cd Data-Profiler
```

**Step 3: Install Required Libraries**

Open a Jupyter Notebook cell and execute:

```python
%pip install numpy pandas matplotlib seaborn ydata-profiling
```

**Step 4: Open Jupyter Notebook**

```bash
jupyter notebook
```

**Step 5: Run the Notebook**

1. Open `Data_Profiler_Project.ipynb`.
2. Make sure `customer_purchase_behavior.csv` is in the same folder.
3. Execute all cells from beginning to end.
4. Observe the data cleaning results and visualizations.
5. Check the generated cleaned CSV and profiling HTML report.

## 🎯 Expected Learning Outcomes

By completing this project, the following skills and concepts are demonstrated:

- Understanding the fundamentals of Data Analysis.
- Understanding tensors and NumPy operations.
- Working with CSV datasets using Pandas.
- Performing initial data exploration.
- Identifying and handling missing values.
- Removing duplicate records.
- Correcting data types.
- Performing data cleaning and preprocessing.
- Creating new features using Feature Engineering.
- Performing Univariate, Bivariate and Multivariate EDA.
- Creating statistical visualizations using Matplotlib and Seaborn.
- Generating automated data profiling reports.
- Preparing datasets for Machine Learning applications.

## 🔮 Future Scope

The project can be extended further by:

- Applying Machine Learning classification algorithms.
- Training a customer churn prediction model.
- Evaluating model performance using classification metrics.
- Identifying important customer churn factors.
- Developing an interactive customer analytics dashboard.

## 📌 Conclusion

The Data Profiler project demonstrates the complete process of data understanding, preprocessing, feature engineering, exploratory data analysis and automated data profiling using Python.

By working with a customer purchase behaviour dataset, the project demonstrates how raw data can be transformed into a structured and analysis-ready format.

The final cleaned dataset is prepared for further Machine Learning applications, particularly customer churn prediction.

**This project provides practical experience in Python programming, Pandas, NumPy, Data Cleaning, Feature Engineering and Exploratory Data Analysis.**

---

**Project Name:** Data Profiler – Data Preprocessing and Feature Engineering  
**Domain:** Data Analytics  
**Tools:** Python, Jupyter Notebook, Pandas, NumPy, Matplotlib, Seaborn and YData Profiling  
**Project Type:** Academic / Practical Project
