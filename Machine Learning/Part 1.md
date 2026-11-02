Steps involved in making of  a machine learning model
1) Problem Definition
2) Data Collection
3) Exploratory Data Analysis
4) Data preprocessing / cleaning
5) Feature selection & engineering
6) Split the dataset
7) Model selection
8) Model training
9) Model evaluation
10) Hyperparameter Tuning
11) Model Testing / evaluation

## EDA
Explore the data, understand it, spot anomalies, discover patterns,  generate insights.

#### 1) Viewing the data
- head(), tail(), shape(), info()
- what columns do I have, what types of data
#### 2) Summary statistics
View the mean, median, mode of the data provided

#### 3) Value Counts
- How many unique values in a column
- Great for categorical data
#### 4) Missing Value Analysis
Where are the gaps? What percent of the data is missing?

#### 5) Visualization
histograms, bar plots etc.

#### 6) Target Variable Exploration
how does your output depend on the data provided.


## Strategies to handle NULL values
- Drop missing rows/columns (only if very few)
- Impute with
	- Mean / Median -> for numerical data
	- Mode -> for categorical data
	- Advanced -> linear regression, KNN, or interpolation (for future learning)


Detect and drop exact duplicate rows.
Fix data types for numerical / date data type
Handle inconsistent data format 
	Male / male / M / MALE -> change all to "male"

Detect and handle outliers
- Use boxplots, IQR, Z - score
- Handle by:
	- removing (if clearly wrong)
	- Capping (e.g., to the 95th percentile)

Fix logic or domain errors (age must be >= 0)


## One Hot Encoding
![[Pasted image 20261018185322.png]]

Since the original region would have required 0, 1, 2, 3 to encode but now with the one hot encoding, it is better and simple for the machine learning models.

Feature transformation to fix the skewed data.

#### Feature Scaling
Bring the numerical values of the data to the same scale - especially used for the distance based algorithms.
- Normalization (Min max scaling)
- Standardization (z score)

#### Feature Engineering
Creating new features or transforming old ones to expose useful patterns that ML models can learn from.

#### Feature Selection
1) Filter Methods (Pure Statistics)
	- Correlation Matrix -> Remove highly correlated features
	- Chi -square Test (categorical vs non categorical data)
	- ANOVA F - Test (numerical vs categorical data)
