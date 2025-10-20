# Task 3: Walmart Sales Time Series Analysis and Forecasting

## Overview
This project performs comprehensive time series analysis and sales forecasting using the Walmart Sales dataset from Kaggle. The analysis explores temporal patterns, seasonality, and trends in retail sales data, culminating in predictive forecasting using statistical models. This task demonstrates advanced analytical capabilities in handling time dependent data and extracting meaningful business insights.

## Objective
The primary goal is to analyze retail sales data over time to identify patterns, trends, and seasonal behaviors. By applying time series decomposition and forecasting techniques, this project aims to predict future sales and provide actionable insights for business planning and inventory management.

## Dataset
**Source**: Walmart Sales Forecasting (Kaggle)

The dataset contains historical sales data from multiple Walmart stores, including:
* Weekly sales figures across different departments
* Store information (type, size)
* Temporal data (dates spanning multiple years)
* Department level granularity
* Store type classifications (A, B, C)

This rich dataset enables analysis of sales patterns across time, departments, and store categories.

## Project Structure
```
New folder (3)/
├── elevo task 3.ipynb    # Main time series analysis notebook
├── README.md             # Project documentation
└── requirements.txt      # Python dependencies
```

## Analysis Workflow

### 1. Data Loading and Preparation
The analysis begins with importing essential libraries for time series analysis and loading two datasets:
* **train.csv**: Historical sales data with weekly sales figures
* **stores.csv**: Store metadata including type and size information

These datasets are merged to create a comprehensive view combining sales performance with store characteristics.

### 2. Temporal Feature Engineering
Creates time based features to enable temporal analysis:
* **Date Parsing**: Converts date strings to datetime objects for proper time series handling
* **Year Extraction**: Isolates the year component for yearly comparisons
* **Month Extraction**: Extracts month information for seasonal analysis
* **Year Month Period**: Creates period based groupings for monthly aggregation
* **Datetime Conversion**: Transforms periods to timestamps for visualization compatibility

### 3. Monthly Sales Aggregation
Aggregates weekly sales data to monthly level:
* Groups sales by year and month
* Sums weekly sales within each month
* Creates a time series suitable for trend analysis and forecasting
* Provides a clearer view of long term patterns

### 4. Trend Analysis with Rolling Mean
Implements moving average analysis to identify underlying trends:
* **12 Month Rolling Mean**: Calculates a smoothed trend line removing short term fluctuations
* **Visualization**: Plots actual sales alongside the rolling mean to highlight the overall trajectory
* **Insight Generation**: Helps distinguish between random variations and genuine trends
* This technique is crucial for understanding whether sales are growing, declining, or stable

### 5. Time Series Decomposition
Applies statistical decomposition to break down the time series into components:
* **Observed**: The original sales data as recorded
* **Trend Component**: Long term progression showing overall direction
* **Seasonal Component**: Recurring patterns that repeat over fixed periods (12 months)
* **Residual Component**: Random variations after removing trend and seasonality

This decomposition reveals:
* Whether sales have consistent seasonal peaks (e.g., holiday seasons)
* The strength of the underlying trend
* The predictability of the time series

### 6. Department Level Analysis
Examines sales performance across different departments:
* **Top 10 Departments**: Identifies highest revenue generating departments
* **Bar Chart Visualization**: Displays comparative performance using color coded bars
* **Business Insights**: Helps prioritize inventory and marketing efforts
* Understanding which departments drive the most revenue

### 7. Store Type Analysis
Analyzes sales patterns across different store types:
* **Type A, B, C Comparison**: Evaluates performance by store category
* **Aggregated Metrics**: Calculates total sales for each store type
* **Visual Comparison**: Uses bar plots to illustrate differences
* Insights into which store formats perform better

### 8. Sales Forecasting
Implements two forecasting methods for future sales prediction:

#### Rolling Mean Forecast
* Uses the most recent 12 month rolling average
* Provides a simple baseline forecast for the next month
* Quick calculation suitable for short term planning

#### Exponential Smoothing Forecast
* Applies Holt Winters Exponential Smoothing model
* Incorporates both trend and seasonal components (additive model)
* Uses 12 month seasonal period to capture yearly patterns
* Forecasts the next 3 months with greater sophistication
* Displays both historical data and predicted values on a single chart

### 9. Summary Reporting
Generates comprehensive summary tables:
* **Department Summary**: Top 10 departments with sum, mean, and count of sales
* **Store Type Summary**: Aggregated statistics by store type
* Provides quantitative insights for decision making

## Key Findings
The analysis reveals critical business insights:
* Identification of seasonal sales patterns (holiday peaks, slow periods)
* Long term trend direction indicating business growth or decline
* Top performing departments that drive revenue
* Store type performance comparisons for strategic planning
* Predictive forecasts for inventory and staffing decisions

## Technical Implementation
* **Data Manipulation**: Pandas for time series data handling and aggregation
* **Numerical Computation**: NumPy for efficient mathematical operations
* **Visualization**: Matplotlib and Seaborn for professional time series plots
* **Statistical Modeling**: Statsmodels for decomposition and forecasting
* **Time Series Decomposition**: Seasonal decompose function for component analysis
* **Forecasting**: Exponential Smoothing (Holt Winters method) for predictions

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
1. Ensure you have both dataset files:
   * train.csv (sales data)
   * stores.csv (store information)
2. Update the file paths in the notebook to point to your dataset locations
3. Open the notebook using Jupyter:
   ```
   jupyter notebook "elevo task 3.ipynb"
   ```
4. Run all cells sequentially to reproduce the entire analysis

## Dataset Path Configuration
**Important**: Update the dataset paths in the notebook:
```python
train = pd.read_csv('your/path/to/train.csv')
stores = pd.read_csv('your/path/to/stores.csv')
```

## Results
The notebook produces:
* Time series visualizations showing sales trends over multiple years
* Decomposition plots revealing trend, seasonality, and residuals
* Department and store type performance comparisons
* Sales forecasts for the next 3 months with confidence visualization
* Summary tables quantifying key performance metrics

## Skills Demonstrated
* **Time Series Analysis**: Understanding temporal data patterns and structures
* **Feature Engineering**: Creating meaningful time based features
* **Data Aggregation**: Grouping and summarizing data at appropriate time scales
* **Trend Analysis**: Applying rolling statistics to identify underlying patterns
* **Seasonal Decomposition**: Breaking down complex time series into interpretable components
* **Statistical Forecasting**: Implementing Exponential Smoothing models
* **Business Analytics**: Analyzing performance by department and store type
* **Data Visualization**: Creating informative time series plots
* **Predictive Modeling**: Forecasting future sales with quantitative methods

## Time Series Concepts Applied
* **Stationarity**: Understanding data behavior over time
* **Trend**: Long term increase or decrease in the data
* **Seasonality**: Regular patterns repeating at fixed intervals
* **Moving Averages**: Smoothing techniques to reveal underlying patterns
* **Decomposition**: Separating time series into trend, seasonal, and residual components
* **Forecasting Horizon**: Predicting multiple periods ahead
* **Model Selection**: Choosing appropriate forecasting methods

## Business Applications
This analysis provides value for:
* **Inventory Management**: Planning stock levels based on predicted demand
* **Staff Scheduling**: Aligning workforce with anticipated busy periods
* **Marketing Planning**: Timing promotions to capitalize on seasonal trends
* **Budget Forecasting**: Projecting future revenue for financial planning
* **Performance Monitoring**: Tracking whether sales meet historical patterns
* **Strategic Planning**: Identifying growth opportunities and potential concerns

## Future Enhancements
Potential extensions to deepen the analysis:
* ARIMA or SARIMA models for more sophisticated forecasting
* Prophet (by Facebook) for handling multiple seasonalities
* External factors integration (holidays, promotions, economic indicators)
* Store level forecasting for granular predictions
* Confidence intervals and prediction uncertainty quantification
* Model performance evaluation using historical backtesting
* Interactive dashboards using Plotly or Dash
* Anomaly detection to identify unusual sales patterns
* Comparison of multiple forecasting methods

## Real World Impact
Skills demonstrated here are directly applicable to:
* Retail demand forecasting and planning
* Supply chain optimization
* Financial services time series modeling
* Energy demand prediction
* Website traffic forecasting
* Economic indicator analysis
* Any business with temporal data patterns

## Author
Internship Task 3 - Elevo  
Date: October 2025

## License
This project is created for educational and internship purposes.

## Acknowledgments
* Kaggle for providing the Walmart Sales dataset
* Statsmodels development team for excellent time series tools
* The data science community for time series analysis best practices
* Walmart for releasing anonymized sales data for research purposes
