

# California Housing Market Intelligence

## Course
ITCS 3162 - Introduction to Data Mining  
University of North Carolina at Charlotte  
Fall 2026

## Project Overview

For this project, our team analyzed California housing data to identify patterns and factors that influence housing prices. We applied data mining techniques to explore the dataset, prepare data, build predictive models, and evaluate our findings.

The primary objective was to predict median house values and investigate the economic and geographic factors associated with variations in California housing prices.

## Team Members

- Sri Bommuluri
- Andrew Garcia
- Ismael Urias
- Angelina Dobbins

## Tools

- KNIME Analytics Platform
- Python
- GitHub for collaboration and version control

## Communication

- Primary communication: Google Messages
- Weekly meetings: Fridays, 3:00 PM - 4:00 PM

## Project Timeline

- Week 1: Team formation and GitHub setup
- Week 2: Data exploration and analysis
- Week 3: Data cleaning and preparation
- Week 4: Data mining and modeling
- Week 5: Model evaluation and improvements
- Weeks 6-7: Final presentation and submission

## Dataset

The California housing dataset contains 20,640 observations and 10 original variables describing geographic location, housing characteristics, population, income, and median house values.

| Variable | Description |
| --- | --- |
| longitude | Geographic longitude |
| latitude | Geographic latitude |
| housing_median_age | Median age of housing |
| total_rooms | Total number of rooms |
| total_bedrooms | Total number of bedrooms |
| population | Population of the area |
| households | Number of households |
| median_income | Median household income |
| median_house_value | Median house value |
| ocean_proximity | Proximity to the ocean |

Initial data exploration identified 207 missing values in the total_bedrooms column.

The primary regression target was median_house_value.

## Methodology

The project followed the Cross-Industry Standard Process for Data Mining (CRISP-DM).

### 1. Data Understanding

Exploratory data analysis was conducted to examine:

- Dataset dimensions and missing values
- Distribution of housing values
- Distribution of ocean proximity categories
- Relationships between geographic location and housing prices
- Capped and uncapped housing values
- Skewness within numerical variables

The exploratory analysis showed that inland areas generally had lower median housing values than areas closer to the ocean.

### 2. Data Preparation

Data preparation techniques included:

- Missing value handling
- Row and column filtering
- Categorical variable encoding
- Numerical feature normalization
- Logarithmic transformations
- Training and testing data partitioning

Logarithmic transformations were applied to total_rooms and population to reduce the influence of extreme values and improve the shape of their distributions.

The population transformation preserved all 20,640 observations.

### 3. Predictive Modeling

Two regression approaches were investigated:

#### Linear Regression

Linear Regression provided a baseline for evaluating relationships between housing characteristics and median house values.

#### Random Forest Regression

Random Forest Regression was investigated as an alternative capable of modeling nonlinear relationships and interactions between features.

Both approaches were examined to better understand their applicability to housing value prediction.

### 4. Model Evaluation

Model performance was evaluated using regression error metrics. The following mean absolute errors were reported in the final project presentation:

| Model | Mean Absolute Error |
| --- | ---: |
| Linear Regression | $32,740 |
| Random Forest Regression | $62,998 |

Linear Regression achieved the lower reported mean absolute error.

Although Random Forest offers flexibility for modeling nonlinear relationships, further controlled comparisons and hyperparameter tuning would be necessary to establish whether it could outperform the linear model.

## High-Value Housing Bias Analysis

An additional evaluation was conducted to investigate model performance on housing observations valued above $400,000.

| Evaluation Metric | Result |
| --- | ---: |
| Observations analyzed | 1,744 |
| Mean prediction error | -$144,711 |
| Median prediction error | -$149,687 |
| First quartile of prediction errors | -$203,376 |
| Third quartile of prediction errors | -$92,228 |

The model consistently underestimated higher-value housing observations.

A likely contributor to this systematic underprediction was the restriction of the training dataset to housing values below $400,001.

This analysis demonstrated the importance of evaluating model performance across different segments of a dataset rather than relying exclusively on aggregate performance metrics.

## Key Findings

- Geographic location and ocean proximity were associated with variations in housing prices.
- Inland areas generally exhibited lower median housing values.
- Logarithmic transformations reduced the right-skewness of total rooms and population.
- Linear Regression achieved the lower reported mean absolute error in the model comparison.
- Restrictions on training data contributed to potential generalization problems for higher-value properties.
- Segment-specific error analysis revealed limitations that aggregate model evaluation alone could overlook.

## Limitations

- Housing values in the dataset are capped at approximately $500,000.
- Restrictions on the training dataset limited the model's ability to generalize to more expensive housing observations.
- Linear Regression may not fully capture nonlinear relationships between variables.
- Random Forest hyperparameters were not fully optimized.
- The reported model comparison requires further verification under consistent evaluation conditions.
- The findings describe the supplied dataset and should not be interpreted as current California housing market valuations.

## Future Improvements

- Expand the range of housing values included in model training.
- Optimize Random Forest parameters, including the number of trees and maximum tree depth.
- Compare models using consistent training and testing partitions.
- Fit preprocessing transformations using training data only.
- Perform cross-validation to assess model stability.
- Further investigate prediction errors across geographic and economic segments.

## Conclusion

This project demonstrated the application of data mining techniques to a real-world housing dataset through exploratory data analysis, preprocessing, predictive modeling, and model evaluation.

The analysis identified geographic patterns associated with housing prices and demonstrated how data preparation and training dataset restrictions can affect predictive performance.

The high-value housing bias analysis further emphasized the importance of model generalization, representative training data, and the evaluation of prediction errors across different market segments.
