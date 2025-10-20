# Task 1: Titanic Dataset Exploratory Data Analysis

## Overview
This project performs a comprehensive Exploratory Data Analysis (EDA) on the Titanic dataset from Kaggle. The analysis focuses on understanding passenger survival patterns through data cleaning, statistical analysis, and visualization techniques.

## Objective
The primary goal is to explore the Titanic dataset to uncover insights about passenger survival rates based on various factors such as gender, passenger class, and age. This analysis demonstrates fundamental data science skills including data preprocessing, handling missing values, and creating meaningful visualizations.

## Dataset
**Source**: Titanic: Machine Learning from Disaster (Kaggle)

The dataset contains passenger information from the Titanic disaster, including:
* Passenger demographics (age, gender)
* Travel class and ticket information
* Survival status
* Cabin and embarkation details

## Project Structure
```
New folder/
├── elevo task 1.ipynb    # Main analysis notebook
├── README.md             # Project documentation
└── requirements.txt      # Python dependencies
```

## Analysis Workflow

### 1. Data Loading and Initial Exploration
The notebook begins by importing necessary libraries and loading the Titanic dataset. Initial exploration includes examining the dataset structure, column names, and basic statistics.

### 2. Data Quality Assessment
* **Data Types**: Checking and verifying the data types of each column
* **Missing Values**: Identifying columns with missing data
* **Summary Statistics**: Generating descriptive statistics for all features

### 3. Data Cleaning
The cleaning process addresses missing values through strategic imputation:
* **Age**: Missing age values are filled with the median age to maintain the distribution
* **Embarked**: Missing embarkation ports are filled with the mode (most common value)
* **Cabin**: The cabin column is removed due to a high percentage of missing values

### 4. Data Type Conversion
Ensures that categorical variables like survival status and passenger class are properly formatted as integers for analysis.

### 5. Data Visualization

#### Missing Data Visualization
Heatmaps are used to visualize the pattern of missing values before and after data cleaning, making it easy to identify which features had incomplete data.

#### Survival Analysis
Multiple visualizations explore survival patterns:
* **Overall Survival Distribution**: Bar plots showing the count of survivors vs non survivors
* **Survival by Gender**: Comparative analysis revealing gender based survival rates
* **Survival by Passenger Class**: Analysis of how ticket class affected survival chances

#### Statistical Insights
Group based analysis calculates:
* Survival rates segmented by gender
* Survival rates segmented by passenger class

#### Correlation Analysis
* **Correlation Heatmap**: Displays relationships between numerical features
* **Multi factor Analysis**: Bar plots showing survival rates across combinations of gender and class

## Key Findings
The analysis reveals important patterns in the Titanic disaster:
* Gender played a significant role in survival rates
* Passenger class had a notable impact on survival chances
* Age and fare prices showed correlations with survival
* The "women and children first" protocol is evident in the data

## Technical Implementation
* **Data Manipulation**: Pandas library for data handling and transformation
* **Numerical Operations**: NumPy for efficient numerical computations
* **Visualization**: Matplotlib and Seaborn for creating informative plots
* **Statistical Analysis**: Built in Pandas functions for group aggregations

## How to Run

### Prerequisites
Ensure you have Python 3.7 or higher installed on your system.

### Installation
1. Clone or download this repository
2. Install required dependencies:
   ```
   pip install -r requirements.txt
   ```

### Execution
1. Ensure the Titanic dataset (train.csv.xls) is available
2. Update the file path in the notebook to point to your dataset location
3. Open the notebook using Jupyter:
   ```
   jupyter notebook "elevo task 1.ipynb"
   ```
4. Run all cells sequentially to reproduce the analysis

## Dataset Path Configuration
**Important**: Update the dataset path in the second cell of the notebook:
```python
df = pd.read_csv("your/path/to/train.csv.xls")
```

## Results
The notebook generates multiple visualizations and statistical summaries that provide comprehensive insights into the Titanic passenger data. All outputs are displayed inline within the notebook for easy review.

## Skills Demonstrated
* Data loading and initial exploration
* Handling missing values with appropriate imputation strategies
* Data type conversion and validation
* Statistical analysis and group based aggregations
* Data visualization using multiple plot types
* Correlation analysis
* Drawing insights from data patterns

## Future Enhancements
Potential areas for extending this analysis:
* Feature engineering to create new predictive variables
* Building machine learning models for survival prediction
* Advanced statistical testing for hypothesis validation
* Interactive visualizations using Plotly
* Deeper analysis of fare prices and family relationships

## Author
Internship Task 1 - Elevo
Date: October 2025

## License
This project is created for educational and internship purposes.

## Acknowledgments
* Kaggle for providing the Titanic dataset
* The data science community for EDA best practices
