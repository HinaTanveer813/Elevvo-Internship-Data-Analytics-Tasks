# Task 4: Customer Segmentation Using RFM Analysis

## Overview
This project implements a comprehensive RFM (Recency, Frequency, Monetary) analysis system for customer segmentation using the Online Retail dataset from UCI. The implementation features an object oriented approach with a complete RFMSegmentation class that automates the entire segmentation process, from data preparation through strategic marketing recommendations. This task demonstrates advanced customer analytics capabilities essential for data driven marketing strategies.

## Objective
The primary goal is to segment customers into meaningful groups based on their purchasing behavior, enabling targeted marketing strategies. By analyzing how recently customers purchased (Recency), how often they purchase (Frequency), and how much they spend (Monetary), businesses can identify their most valuable customers, those at risk of churning, and opportunities for re engagement campaigns.

## Dataset
**Source**: Online Retail Dataset (UCI Machine Learning Repository)

The dataset contains transactional data from a UK based online retail company, including:
* Invoice numbers and dates for each transaction
* Product descriptions and stock codes
* Quantity purchased and unit prices
* Customer IDs for tracking individual purchasing patterns
* Geographic information (country)
* Transaction amounts calculated from quantity and price

This real world e-commerce dataset provides rich behavioral data ideal for customer segmentation analysis.

## Project Structure
```
New folder (4)/
├── elevo task 4.ipynb    # Main RFM analysis notebook
├── README.md             # Project documentation
└── requirements.txt      # Python dependencies
```

## RFM Analysis Methodology

### What is RFM Analysis?
RFM is a proven marketing analysis technique that segments customers based on three key behavioral dimensions:

**Recency (R)**: How recently did the customer make a purchase?
* Measured in days since last transaction
* Recent customers are more likely to respond to offers
* Lower recency values indicate more engaged customers

**Frequency (F)**: How often does the customer make purchases?
* Counted as number of unique transactions
* Higher frequency indicates loyalty and engagement
* Frequent buyers are typically more profitable

**Monetary (M)**: How much money has the customer spent?
* Total amount spent across all transactions
* Higher monetary value indicates high value customers
* Essential for identifying top revenue contributors

## Implementation Architecture

### RFMSegmentation Class
The notebook implements a comprehensive Python class with the following key components:

#### 1. Initialization and Configuration
* Flexible parameter setup for different dataset structures
* Configurable column names for customer ID, dates, and amounts
* Maintains state throughout the analysis pipeline

#### 2. Data Preparation
* **Data Cleaning**: Removes records with missing customer IDs
* **Date Parsing**: Converts date strings to proper datetime objects
* **Amount Validation**: Filters out negative or zero amounts (returns/cancellations)
* **Data Quality Reporting**: Provides summary of cleaned dataset

#### 3. RFM Calculation
* **Reference Date Selection**: Uses the latest transaction date plus one day as the analysis reference point
* **Recency Computation**: Calculates days since last purchase for each customer
* **Frequency Computation**: Counts unique transactions per customer
* **Monetary Computation**: Sums total spending per customer
* **Aggregation**: Groups data at customer level for analysis

#### 4. RFM Scoring System
* **Quantile Based Scoring**: Divides customers into quartiles (1 to 4 scale)
* **Recency Scoring**: Higher scores for recent purchases (inverted scale)
* **Frequency Scoring**: Higher scores for more frequent purchases
* **Monetary Scoring**: Higher scores for higher spending
* **Composite RFM Score**: Creates a three digit score combining all dimensions
* **Total Score**: Numerical sum for overall customer value ranking

#### 5. Customer Segmentation
Implements sophisticated segmentation logic creating 11 distinct customer segments:

**Champions**: High scores across all dimensions (R≥3, F≥3, M≥3)
* Your best customers who buy frequently and recently
* Highest lifetime value
* Most responsive to new products

**Loyal Customers**: High frequency and monetary, varying recency (F≥3, M≥3)
* Consistently purchase but may not be most recent
* Strong relationship with brand
* Reliable revenue source

**Potential Loyalists**: Good scores with room to grow (R≥3, F≥2, M≥2)
* Recent customers showing promising behavior
* Candidates for loyalty programs
* Can be nurtured into champions

**New Customers**: Recent but low frequency (R≥3, F≤2)
* Just started relationship with your brand
* Critical onboarding phase
* Need engagement to build loyalty

**Promising**: Recent with moderate activity (R≥3, F≥2)
* Showing positive signals
* Need encouragement to increase frequency
* Responsive to targeted offers

**Need Attention**: Moderate scores requiring engagement (R≥2, F≥2, M≥2)
* Previously active but showing signs of declining engagement
* Risk of slipping away
* Respond well to reactivation campaigns

**At Risk**: High value but declining recency (R≤2, F≥3, M≥3)
* Were once your best customers
* Haven't purchased recently
* Critical to win back before losing permanently

**Cannot Lose Them**: Top spenders who are becoming inactive (R≤1, F≥3, M≥3)
* Highest priority for retention
* Require personalized outreach
* Worth significant retention investment

**Hibernating**: Low recent activity (R≤2, F≤2)
* Dormant customers who purchased in the past
* May respond to special offers
* Cost benefit analysis needed for reactivation

**Lost**: Inactive customers with low engagement (R≤1, F≤2, M≤2)
* Haven't purchased in a long time
* Lowest priority for marketing spend
* Consider suppressing from campaigns

**Others**: Customers not fitting standard patterns
* Require individual analysis
* May have unique behaviors worth investigating

#### 6. Segment Analysis and Reporting
* **Summary Statistics**: Calculates average metrics for each segment
* **Customer Distribution**: Shows how many customers in each segment
* **Value Analysis**: Identifies which segments generate most revenue
* **Score Profiling**: Displays average RFM scores by segment

#### 7. Marketing Strategy Recommendations
Provides actionable marketing strategies tailored to each segment:
* Specific recommendations for engagement tactics
* Channel suggestions for communication
* Offer types most likely to resonate
* Priority levels for resource allocation

#### 8. Visualization Suite
Multiple visualization types for comprehensive understanding:

**RFM Distribution Histograms**:
* Individual histograms for Recency, Frequency, and Monetary
* Shows the overall distribution of customer behaviors
* Helps identify outliers and typical ranges

**Segment Size Bar Chart**:
* Horizontal bar chart showing customer count per segment
* Quick view of segment proportions
* Identifies largest and smallest groups

**Revenue by Segment**:
* Shows which segments contribute most to total revenue
* Critical for prioritizing marketing investments
* May reveal small segments with high value

**RFM Score Heatmap**:
* Color coded matrix showing average R, F, M scores by segment
* Visual confirmation of segmentation logic
* Easy identification of segment characteristics

**Normalized Metrics Comparison**:
* Bar chart comparing segments on normalized scale
* Enables fair comparison across different metric ranges
* Shows relative strengths of each segment

**Treemap Visualization** (optional with Plotly):
* Interactive visualization of segment sizes
* Color indicates revenue contribution
* Intuitive way to see segment importance

## Analysis Workflow

### Step 1: Data Loading
* Loads the Online Retail dataset (Excel or CSV format)
* If dataset unavailable, generates synthetic data for demonstration
* Creates Amount column from Quantity × UnitPrice if needed

### Step 2: RFM Calculation
* Initializes the RFMSegmentation class with dataset
* Prepares and cleans the data
* Calculates RFM metrics for each customer
* Displays sample results for verification

### Step 3: Score Assignment
* Applies quantile based scoring to RFM metrics
* Creates composite RFM scores for each customer
* Generates total scores for overall ranking
* Shows scored customers for review

### Step 4: Segmentation
* Applies segmentation logic to assign customers to groups
* Displays distribution of customers across segments
* Generates comprehensive segment summary with statistics

### Step 5: Strategy Development
* Outputs marketing strategies for each segment
* Provides specific, actionable recommendations
* Guides resource allocation decisions

### Step 6: Visualization
* Creates distribution plots for RFM metrics
* Generates segment comparison visualizations
* Produces heatmaps and normalized comparisons
* Optional treemap for interactive exploration

## Key Findings and Insights
The RFM analysis reveals critical customer insights:
* Identification of your most valuable customer segments
* Understanding of customer lifecycle stages
* Recognition of at risk customers before they churn
* Opportunities for upselling and cross selling
* Optimal timing for re engagement campaigns
* Resource allocation guidance for marketing spend

## Technical Implementation
* **Object Oriented Design**: Clean, reusable RFMSegmentation class
* **Data Manipulation**: Pandas for efficient data processing and aggregation
* **Numerical Computation**: NumPy for mathematical operations
* **Statistical Analysis**: Quantile based scoring for objective segmentation
* **Visualization**: Matplotlib and Seaborn for professional charts
* **Interactive Viz**: Optional Plotly support for dynamic treemaps
* **Datetime Handling**: Proper temporal calculations for recency metrics
* **Modular Architecture**: Separated methods for each analysis step

## How to Run

### Prerequisites
Ensure you have Python 3.7 or higher installed on your system.

### Installation
1. Clone or download this repository
2. Install required dependencies:
   ```
   pip install -r requirements.txt
   ```
3. (Optional) For interactive treemap visualization:
   ```
   pip install plotly
   ```

### Execution
1. Place your Online Retail dataset in the project directory
   * Supported formats: Excel (.xlsx, .xls) or CSV
   * Expected columns: InvoiceNo, InvoiceDate, CustomerID, Quantity, UnitPrice
2. Open the notebook:
   ```
   jupyter notebook "elevo task 4.ipynb"
   ```
3. Run all cells to execute the complete analysis
4. Review the outputs, visualizations, and recommendations

### Using Your Own Data
To adapt the analysis for your dataset:
```python
rfm_analyzer = RFMSegmentation(
    df,
    customer_id='YourCustomerIDColumn',
    invoice_date='YourDateColumn',
    amount='YourAmountColumn',
    invoice_id='YourTransactionIDColumn'
)
```

## Results
The notebook produces:
* Complete RFM metrics table for all customers
* Customer scores and segment assignments
* Statistical summary of each segment
* Tailored marketing strategies for each group
* Comprehensive visualizations for presentation
* Actionable insights for immediate implementation

## Skills Demonstrated
* **Customer Analytics**: Deep understanding of customer behavior analysis
* **Feature Engineering**: Creating meaningful business metrics from transactional data
* **Segmentation Logic**: Implementing sophisticated rule based segmentation
* **Object Oriented Programming**: Building reusable, maintainable analysis classes
* **Data Preprocessing**: Cleaning and preparing real world messy data
* **Statistical Analysis**: Applying quantile based methods for objective scoring
* **Business Intelligence**: Translating analytical findings into business strategies
* **Data Visualization**: Creating multiple chart types for different insights
* **Marketing Analytics**: Understanding customer lifetime value and retention
* **Report Generation**: Producing executive ready summaries and recommendations

## Business Impact
This RFM analysis provides immediate value through:

**Revenue Optimization**:
* Focus marketing spend on high value segments
* Reduce waste on unresponsive customers
* Maximize ROI of marketing campaigns

**Customer Retention**:
* Identify at risk customers before they churn
* Implement proactive retention strategies
* Reduce customer acquisition costs

**Personalization**:
* Tailor messaging to customer segment characteristics
* Improve relevance of communications
* Increase engagement and conversion rates

**Strategic Planning**:
* Understand customer base composition
* Plan inventory based on customer segments
* Align product development with customer needs

## RFM Best Practices Applied
* **Appropriate time windows**: Using meaningful recency periods
* **Quantile based scoring**: Objective, data driven score assignment
* **Business logic segmentation**: Practical, interpretable customer groups
* **Actionable recommendations**: Specific strategies not generic advice
* **Visual communication**: Charts designed for stakeholder presentation
* **Reproducible process**: Automated pipeline for regular analysis

## Future Enhancements
Potential extensions to deepen the analysis:
* Machine learning based clustering (K-Means, hierarchical clustering)
* Customer lifetime value (CLV) prediction models
* Churn probability scoring using classification algorithms
* A/B testing framework for marketing strategies
* Automated email campaign triggers based on segments
* Real time segmentation with streaming data
* Integration with CRM systems for operational use
* Cohort analysis to track segment migration over time
* Predictive RFM scores forecasting future behavior
* Multi dimensional segmentation adding behavioral attributes

## Real World Applications
RFM analysis is widely used across industries:
* **E-commerce**: Online retailer customer segmentation
* **Subscription Services**: Identifying upgrade and retention opportunities
* **Financial Services**: Credit card usage patterns and offers
* **Telecommunications**: Mobile plan optimization and retention
* **Hospitality**: Hotel loyalty program tier management
* **Healthcare**: Patient engagement and appointment reminders
* **Non-profit**: Donor segmentation and fundraising campaigns
* **B2B Sales**: Account prioritization and relationship management

## Marketing Strategy Examples

### For Champions
* Early access to new product launches
* VIP treatment and exclusive events
* Request referrals and testimonials
* Premium support channels

### For At Risk Customers
* "We miss you" personalized email campaigns
* Special win back discounts
* Survey to understand pain points
* Highlight new features or products they might like

### For New Customers
* Welcome series onboarding emails
* Educational content about product benefits
* First purchase incentives for second purchase
* Build relationship through engaging content

## Author
Internship Task 4 - Elevo  
Date: October 2025

## License
This project is created for educational and internship purposes.

## Acknowledgments
* UCI Machine Learning Repository for the Online Retail dataset
* The marketing analytics community for RFM methodology development
* Data science practitioners who have refined segmentation approaches
* E-commerce researchers for insights into customer behavior patterns

## References
* RFM Analysis: A proven framework for customer segmentation
* Customer Lifetime Value concepts and calculations
* Marketing automation and personalization strategies
* Quantile based statistical methods for scoring
