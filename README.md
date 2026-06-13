# NYC 311 Service Request Data Analysis

This project analyzes the NYC 311 Service Request Dataset using Python-based data analytics techniques to uncover patterns in citizen complaints, response times, complaint categories, and geographical distributions across New York City.

The project demonstrates the complete data analytics workflow, including data cleaning, preprocessing, exploratory data analysis (EDA), statistical analysis, visualization, and hypothesis testing.

## Project Highlights

- Data cleaning and preprocessing of NYC 311 Service Request data.
- Conversion and manipulation of date-time variables.
- Handling missing values and removing irrelevant features.
- Creation of a new feature: `Request_Closing_Time`.
- Exploratory Data Analysis (EDA) to identify complaint trends and service response patterns.
- Statistical analysis including:
  - Mean
  - Sum
  - Standard Deviation
  - Skewness
  - Kurtosis
  - Correlation Analysis
- Visualization of key insights through charts and graphs.
- Hypothesis testing to evaluate relationships between complaint types, locations, and response times.

## Repository Contents

- `nyc311_service_request_analysis.ipynb` – Main Jupyter Notebook containing the complete analysis.
- `nyc311_service_request_analysis.html` – Exported notebook in HTML format.
- `311_Service_Requests.csv` – Dataset used for analysis.
- Generated visualizations and charts.

## Key Insights Generated

### Insight 1: Complaint Type Distribution
Analyzes the most frequently reported complaint categories and their proportions.

### Insight 2: Complaint Distribution by ZIP Code
Identifies locations with the highest volume of service requests.

### Insight 3: Average Request Closing Time
Examines how response times vary across different complaint categories.

### Insight 4: Monthly Complaint Trends
Visualizes changes in complaint volume over time to identify seasonal patterns.

## Statistical Testing

### Test 1
Determines whether average response times differ significantly among complaint types.

### Test 2
Examines relationships between complaint categories and geographical locations.

Both tests include:

- Null and Alternative Hypotheses
- Statistical calculations
- P-value interpretation
- Decision to accept or reject the null hypothesis

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook
- Anaconda

## What The Notebook Does

1. Loads and inspects the NYC 311 Service Request dataset.
2. Performs data cleaning and preprocessing.
3. Converts date columns into datetime format.
4. Creates response-time related features.
5. Removes missing values and unnecessary columns.
6. Generates summary statistics.
7. Performs correlation analysis and heatmap visualization.
8. Creates multiple visualizations to identify trends and patterns.
9. Conducts statistical hypothesis testing.
10. Presents findings and conclusions.

## Requirements

- Python 3.10+
- Jupyter Notebook

### Python Packages

```bash
pip install pandas numpy matplotlib scipy jupyter
```

## How To Run

1. Clone the repository.

```bash
git clone https://github.com/yourusername/nyc311-service-request-analysis.git
```

2. Navigate to the project directory.

```bash
cd nyc311-service-request-analysis
```

3. Install required packages.

```bash
pip install pandas numpy matplotlib scipy jupyter
```

4. Launch Jupyter Notebook.

```bash
jupyter notebook
```

5. Open the notebook and run all cells.

## Dataset Information

The dataset contains New York City's 311 service requests, including:

- Complaint Types
- Creation and Closing Dates
- Borough Information
- Location Data
- Resolution Status
- Agency Information

The data is used to analyze service efficiency and identify common citizen concerns.

## Conclusion

This project demonstrates practical data analytics skills including data preparation, exploratory analysis, statistical testing, visualization, and interpretation of real-world public service data. The findings provide insights into complaint patterns, response efficiency, and service performance across New York City.

## Recruiter-Friendly Summary

This project showcases end-to-end data analysis skills using Python, including data cleaning, feature engineering, exploratory data analysis, statistical testing, data visualization, and interpretation of real-world public datasets. It highlights the ability to transform raw service request data into actionable insights using industry-standard analytical tools and techniques.
