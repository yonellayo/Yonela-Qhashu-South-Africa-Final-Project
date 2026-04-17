# Yonela Qhashu South Africa Final Project: World Happiness Analysis

**Author:** Yonela Qhashu, South Africa  
**Date:** December 2024

## Project Overview

This project analyzes the World Happiness dataset to understand the key factors that contribute to happiness scores across different countries. Using data science techniques including exploratory data analysis, statistical modeling, and predictive analytics, this analysis identifies the most important predictors of happiness and provides insights for policymakers and researchers.

## Dataset

The analysis uses the World Happiness dataset (`HappinessData.csv`), which contains happiness scores and various socioeconomic indicators for countries worldwide. The dataset includes the following key variables:

- **Happiness Score**: Overall happiness rating (dependent variable)
- **Economy (GDP per Capita)**: Economic well-being indicator
- **Social Support**: Quality of social relationships and support systems
- **Health (Life Expectancy)**: Life expectancy and health outcomes
- **Freedom**: Personal freedom and life choices
- **Trust (Government Corruption)**: Perception of government corruption
- **Generosity**: Charitable giving and generosity levels

## Analysis Components

### 1. Data Loading and Exploration
- Loading and initial examination of the dataset
- Data quality assessment (missing values, data types)
- Basic statistical summaries

### 2. Exploratory Data Analysis
- Correlation analysis between happiness and various factors
- Distribution analysis of happiness scores
- Identification of top-performing countries
- Data visualization including correlation heatmaps and histograms

### 3. Statistical Analysis
- Multiple linear regression using statsmodels
- Hypothesis testing and significance analysis
- Interpretation of regression coefficients

### 4. Predictive Modeling
- Train/test split for model validation
- Linear regression model training and evaluation
- Feature importance analysis
- Model performance metrics (R², MSE)

### 5. Key Findings and Conclusions
- Summary of most important happiness factors
- Policy recommendations
- Limitations and future research directions

## Key Findings

1. **Economic Factors**: GDP per capita is the strongest predictor of happiness
2. **Social Support**: Strong social connections are crucial for well-being
3. **Health**: Life expectancy significantly impacts happiness levels
4. **Freedom**: Personal freedom contributes positively to happiness
5. **Model Performance**: The predictive model explains ~78% of happiness variance

## Technologies Used

- **Python**: Primary programming language
- **pandas**: Data manipulation and analysis
- **numpy**: Numerical computing
- **matplotlib**: Data visualization
- **seaborn**: Statistical visualization
- **scikit-learn**: Machine learning algorithms
- **statsmodels**: Statistical modeling

## Installation and Setup

1. Clone this repository
2. Install required packages:
   ```bash
   pip install -r requirements.txt
   ```
3. Run the Jupyter notebook:
   ```bash
   jupyter notebook yonela_qhashu_south_africa_final_project.ipynb
   ```

## File Structure

```
├── yonela_qhashu_south_africa_final_project.ipynb  # Main analysis notebook
├── HappinessData.csv                              # Dataset
├── README.md                                      # Project documentation
├── requirements.txt                               # Python dependencies
├── correlation_heatmap.png                        # Generated visualizations
├── happiness_distribution.png
└── actual_vs_predicted.png
```

## Results and Visualizations

The analysis generates several key visualizations:
- Correlation heatmap showing relationships between variables
- Distribution plot of happiness scores
- Actual vs. predicted happiness scores scatter plot

## Policy Implications

The findings suggest that governments should prioritize:
- Economic development and poverty reduction
- Strengthening social support systems
- Improving healthcare access and outcomes
- Promoting democratic freedoms and governance

## Limitations

- Self-reported happiness measures may have cultural biases
- Cross-sectional data limits causal inferences
- Some variables (corruption, generosity) may be difficult to measure accurately

## Future Research

- Longitudinal analysis of happiness trends
- Cultural differences in happiness perceptions
- Impact of global events on happiness
- Regional and city-level analyses

## Contact

For questions or feedback about this analysis, please contact Yonela Qhashu.