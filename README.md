# 🚗 Cars Exploratory Data Analysis (EDA)

## 📌 Project Overview

This project focuses on performing Exploratory Data Analysis (EDA) on a used car price dataset using Python.

The main objective is to understand the factors and patterns associated with used car selling prices through data cleaning, statistical analysis, and data visualization.

This analysis explores car brands, fuel types, transmission types, manufacturing years, kilometres driven, and selling prices.

## 🎯 Project Objectives

- Understand the structure and characteristics of the dataset.
- Identify and handle duplicate records.
- Perform descriptive statistical analysis.
- Analyze categorical variables.
- Explore relationships between numerical variables.
- Identify potential price outliers.
- Generate meaningful insights through visualizations.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Google Colab | Development environment |

## 📂 Dataset Information

The dataset contains information about used cars, including:

- Brand
- Model
- Year
- Selling Price
- Kilometres Driven
- Fuel Type
- Seller Type
- Transmission
- Owner

**Dataset Summary:**

| Description | Value |
|---|---:|
| Original records | 4,340 |
| Total columns | 9 |
| Duplicate records removed | 763 |
| Records after cleaning | 3,577 |
| Missing values | 0 |

## 🔍 Analysis Performed

### 1. Data Loading and Inspection
- Imported the dataset using Pandas.
- Examined the first and last five records.
- Checked dataset dimensions and column data types.

### 2. Data Cleaning
- Checked for missing values.
- Identified duplicate records.
- Removed duplicate records.

### 3. Statistical Analysis
- Calculated descriptive statistics.
- Analyzed numerical and categorical variables.
- Examined average selling prices by brand and transmission.

### 4. Data Visualization

The project includes six visualizations:

1. Selling Price Distribution – Histogram
2. Top 10 Car Brands – Bar Chart
3. Car Price Outliers – Box Plot
4. Manufacturing Year vs Selling Price – Scatter Plot
5. Fuel Type vs Selling Price – Box Plot
6. Correlation Heatmap – Correlation Analysis

## 📊 Key Findings

- Maruti is the most frequently occurring car brand.
- Diesel is the most common fuel type.
- Manual transmission cars are more common than automatic cars.
- The average selling price is approximately 473,912.54.
- Manufacturing year has a positive correlation with selling price.
- Kilometres driven has a negative correlation with selling price.
- Automatic cars have a higher average selling price than manual cars in this dataset.

## 📁 Project Structure

```text
Cars-EDA-Project/
│
├── cars_eda_project.py
├── Car Price.csv
├── Cars_EDA_Project_Report.pdf
└── README.md
```

## ▶️ How to Run the Project

1. Clone this repository:

```bash
git clone https://github.com/YOUR-USERNAME/Cars-EDA-Project.git
```

2. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn
```

3. Open the Python file in Google Colab or a compatible environment.

4. Upload the `Car Price.csv` dataset when prompted by the notebook workflow.

5. Run the cells to perform the analysis and generate visualizations.

**Note:** The supplied script uses Google Colab's file-upload functionality.

## 📄 Project Report

The complete project report is available in `Cars_EDA_Project_Report.pdf`.

It contains the dataset overview, data preparation, visualizations, findings, and conclusion.

## 🏁 Conclusion

This project provided practical experience in Exploratory Data Analysis using Python. It helped in understanding how data cleaning, statistical analysis, and visualization can be used to discover meaningful patterns in real-world datasets.

The project strengthened my understanding of Pandas, NumPy, Matplotlib, and Seaborn, along with the overall EDA workflow.

---

**Project Category:** Data Analytics | Exploratory Data Analysis

**Developed using:** Python