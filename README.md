# 📊 Data Profiler – Data Preprocessing and Feature Engineering
# Customer Purchase Behaviour Analysis – Data Profiler

## Project Overview

This project focuses on analysing customer purchase data using Python. It includes data loading, data cleaning, preprocessing, exploratory data analysis (EDA), feature engineering, and automated data profiling.

The project uses a CSV dataset and a Jupyter Notebook to understand customer behaviour, identify patterns, and generate useful insights from the data.

## Objectives

- Load customer purchase data from a CSV file.
- Understand the structure and characteristics of the dataset.
- Identify and handle missing values.
- Detect and remove duplicate records.
- Perform data cleaning and preprocessing.
- Create new features using feature engineering.
- Perform exploratory data analysis.
- Visualise data using Matplotlib and Seaborn.
- Generate an automated data profiling report using YData Profiling.
- Export the cleaned dataset into a CSV file.

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- YData Profiling

## Project Structure

```text
Customer-Purchase-Data-Profiler/
│
├── Data Profiler.ipynb
├── customer_purchase_behavior_cleaned.csv
├── customer_data_profiling_report.html
├── requirements.txt
└── README.md
```

*Note: The HTML profiling report is generated automatically when the notebook is executed.*

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/your-repository-name.git
```

### 2. Navigate to the Project Folder

```bash
cd your-repository-name
```

### 3. Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn ydata-profiling jupyter
```

Alternatively, install dependencies using:

```bash
pip install -r requirements.txt
```

### 4. Run Jupyter Notebook

```bash
jupyter notebook
```

Open `Data Profiler.ipynb` and execute the cells sequentially.

## Project Workflow

### Part B – Data Acquisition

- Import the required Python libraries.
- Load the customer dataset using Pandas.
- Display the first few records.
- Check the number of rows and columns.

### Part C – Data Understanding and Cleaning

The dataset is analysed to understand its structure and quality.

The following preprocessing operations are performed:

- Checking column names and data types.
- Identifying missing values.
- Detecting duplicate records.
- Removing duplicate rows.
- Removing completely empty columns.
- Cleaning column names.
- Removing unnecessary spaces from text values.
- Filling missing numerical values using the median.
- Filling missing categorical values using the mode.

### Feature Engineering

A new feature called `age_group` is created using the customer's age.

Age categories include:

- 18–25
- 26–35
- 36–45
- 46–55
- 56–65
- 65+

### Part D – Exploratory Data Analysis (EDA)

Exploratory Data Analysis is performed to understand patterns and relationships in the dataset.

**1. Univariate Analysis**

- Age distribution
- Income distribution
- Purchase distribution

**2. Bivariate Analysis**

- Gender vs Purchases
- Income vs Churn

**3. Multivariate Analysis**

- Correlation heatmap
- Pair plot of numerical variables

Visualisations are created using Matplotlib and Seaborn.

### Part E – Automated Data Profiling

The project uses the YData Profiling library to automatically analyse the dataset.

The profiling report provides:

- Dataset overview
- Variable statistics
- Missing-value information
- Data distributions
- Correlation analysis
- Data-quality alerts

The generated report is saved as:

```text
customer_data_profiling_report.html
```

Open this HTML file in a web browser to explore the interactive report.

### Part F – Export Cleaned Dataset

After completing the preprocessing steps, the cleaned dataset is exported into a CSV file for future use.

## Dataset Information

The project works with customer purchase data.

The following columns are used in the analysis when available:

| Column Name | Description |
|---|---|
| age | Age of the customer |
| income | Customer income |
| purchases | Number of purchases |
| gender | Gender category |
| churn | Customer churn status |

The notebook checks whether the required columns are available before performing the corresponding analysis.

## Project Outputs

The project generates the following outputs:

1. Cleaned customer dataset in CSV format.
2. Data visualisations displayed in the Jupyter Notebook.
3. Interactive HTML profiling report.
4. Summary statistics and data-quality information.

## Key Learnings

Through this project, I learned:

- How to load and analyse CSV datasets using Pandas.
- How to identify and handle missing values.
- How to remove duplicate records.
- How to perform data preprocessing.
- How to create new features using feature engineering.
- How to perform univariate, bivariate and multivariate analysis.
- How to create meaningful data visualisations.
- How to generate automated profiling reports using YData Profiling.

## Future Improvements

- Perform more advanced data cleaning.
- Add outlier detection and treatment.
- Include additional visualisations.
- Perform deeper customer behaviour analysis.
- Build a machine-learning model for customer churn prediction.
- Evaluate the model using appropriate performance metrics.

## Limitations

- The project focuses on data preprocessing, exploratory analysis and automated profiling.
- It does not currently train or evaluate a machine-learning model.
- The analysis depends on the quality and structure of the input CSV dataset.
- The cleaning strategies may need modification for real-world customer datasets.

## Author

**Mansi Pawar**

---

⭐ If you find this project useful, feel free to explore the notebook and its outputs!
