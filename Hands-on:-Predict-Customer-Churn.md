## Introduction

According to the authors of “Leading on the Edge of Chaos”, a 2% increase in customer retention (or decreasing churn) is equivalent to 10% reduction in costs. Additionally as per the White House Office of Consumer Affairs, it is 6–7 times more expensive to acquire a new customer than to retain an old one.

One approach is the use of simple statistics model for retroactive churn management. With this method you can list high-propensity churners and addressing their needs through special services. However, this special treatment for churning customers is not a sustainable process and it is better a holistic churn management strategy that takes into account risk, the level and cost of retention intervention for different customer segments which is more systemic and continuous



==========================================================================

Found better article about the topic, read it and consolidate

==========================================================================

## Introduction

### What is Churn?

Churn quantifies the number of customers who have unsubscribe or cancelled their service contract. The main goal is to identify those customers with the intention to leave the company in the near future.

According to the authors of "Leading on the Edge of Chaos", reducing customer churn by 5% can increase profits 25-125%.

### Churn Analysis

Customer churn analysis refers to the customer attrition rate in a company. This analysis helps identifying the cause of the churn and implement effective strategies for retention.



### How will we predict Customer Churn?

The basic layer for predicting future customer churn is by analysing data from the past. We look at data from customers that already have churned (response) and their characteristics/behaviour (predictors) before the churn happened. By fitting a statistical model that relates the predictors to the response, we will try to predict the response for existing customers.

In practice we conduct the following steps to make these precise predictions:

**<u>1. Use Case / Business Case</u>**

Understanding the business or use case with the desired outcome. In this case the objective is reducing customer churn by identifying potential churn candidates beforehand, and take proactive actions to make them stay.

**<u>Data Collection & Cleaning</u>**

By understanding the context, it is possible to identify the right data sources, cleansing the data sets and preparing for feature selection or engineering.

**<u>Feature Selection & Engineering</u>**

Now we decide which features we want to include in our model and prepare the cleansed data to be used for the machine learning algorithm to predict customer churn.

**<u>Modeling</u>**

Once we have data prepared we are ready to feed our model. But to make good predictions we first find the right model, and second evaluate that the algorithm actually works.

**<u>Insights and Actions</u>**

Finally we need to evaluate and interpret the outcomes. Predicting customer churn is only half of the problem, the other half consist in avoid they actually leave.

### The technologies and Dataset

**Technologies to be used**

* Python
* Pandas (to build the dataframe)
* Scikit-learn (to split dataset and train our predictive)
* Plotly (to visualise some of the insights)

The dataset will be taken from Kaggle: Telcom Customer Churn Dataset (https://www.kaggle.com/lampubhutia/telecomcustomer-churn)

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
import warnings
warnings.filterwarnings("ignore")

from pylab import rcParams

%matplotlib inline

# Loading the CSV with pandas
data = pd.read_csv('Telco-Customer-Churn.csv')
```

### Exploration and Feature Selection

Having a general overview of a dataset

```python
data.head(5)
data.shape
```

**TODO: add the scripts of the notebook**

## Data Preparation and Feature Engineering

Some recommended steps to take for this particular case:

**1. Dropping irrelevant data**

There may be data in the data set which is not needed to improve our results. This irrelevant features can be identify by logic thinking or by creating a correlation matrix. In this data set we have the customerID for example, as it does not influence our predicted outcome, we drop the column as follows:

```python
data.drop(['customerID'], axis=1, inplace=True)
```

**2. Missing Values**

The missing values can be identified by the ".isnull()" function in pandas. After identifying the null values it depends on each case if it makes sense to fill the missing value with the mean, median or mode. In case you have plenty of data you can drop the row completely.

Actually in this data set there are no missing values.

**3. Converting Numerical Features From Object**

From the data exploration we can see that the columns MonthlyCharges and TotalCharges are numbers, but actually in the object format. Since most of the machine learning models can only work with actual numeric data it is required to transform the type of these fields.

```python
data['TotalCharges'] = pd.to_numeric(data['TotalCharges'])
```

**4. Categorical data into numerical data**

Since some algorithms only accept numerical values, it is required to transform categorical data into numerical data. For example a category named gender which contains two values, Male and Female, could be converted into one single category where male was 1 and female was 0. The problem is some algorithms interpret numerical categories as the values would follow an order. For example 0 better than 1, or the other way around.

For this reason it is better to expand a categorical feature into multiple binary categories, one per each possible value for the category. We can use [```get_dummies()```](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.get_dummies.html)

```python
dummy_cols = ["gender"]
data = pd.get_dummies(data, columns=dummy_cols)
```

**Splitting the dataset**

We need to split the original dataset into two, one for the testing and another one for training. It is quite common to do split the original data set as follow: 80 Training/ 20 Test. It is required also to extract the ```dependent variable```, in this case Churn, into a new dataset. 

```python
Y = data["Churn"].values
X = data.drop(labels = ["Churn"],axis = 1)

# Create Train & Test Data
# Get more information about train_test_split
from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = train_test_split(X, Y, test_size=0.2, random_state=101)
```

## Logistic Regression & Model training

### Importing and Training the model from sklearn

We are going to train a ```Logistic Regression``` model to predict if a customer churn or not. Steps:

* 1. Import the model we want to use from sci-kit learn
* 2. Making an instance of the Model
* 3. Training the model on the training data set and storing the information learned from the data

```python
# Training the model
from sklearn.linear_model import LogisticRegression
model = LogisticRegression()
result = model.fit(X_train, y_train)
```

### Using the test set for Predicting Churn and Evaluating the results

```python
# Start predicting if a customer will churn or not
from sklearn import metrics
prediction_test = model.predict(X_test)

# Print the prediction accuracy
print (metrics.accuracy_score(y_test, prediction_test))
```

### Check which Independent Variable influence our predicted outcome the most

We set the coefficients in our model to zero and look at the weights of each variable.

```python
# To get the weights of all the variables
weights = pd.Series(model.coef_[0], index=X.columns.values)
weights.sort_values(ascending = False)
```

Results

```
tenure_1                 2.233138
tenure_2                 1.395510
tenure_4                 1.246493
tenure_5                 1.045980
MonthlyCharges_106.1     1.020464
MonthlyCharges_85.35     1.013992
tenure_3                 0.990220
tenure_12                0.987464
TotalCharges_740.3       0.977890
MonthlyCharges_45.3      0.969148
customerID_6323-AYBRX    0.956978
TotalCharges_1099.6      0.956978
MonthlyCharges_55.15     0.954565
customerID_7359-SSBJK    0.951324
TotalCharges_4481.0      0.951324
MonthlyCharges_80.3      0.947923
MonthlyCharges_74.4      0.944366
customerID_3400-ESFUW    0.939001
TotalCharges_3046.4      0.939001
MonthlyCharges_57.55     0.939001
MonthlyCharges_70.0      0.922641
TotalCharges_6440.25     0.920769
customerID_8580-QVLOC    0.920769
MonthlyCharges_93.85     0.906746
TotalCharges_930.45      0.900263
customerID_3705-PSNGL    0.900263
TotalCharges_1052.35     0.892786
customerID_0607-DAAHE    0.892786
customerID_7951-QKZPL    0.889818
MonthlyCharges_24.1      0.883568
                           ...   
MonthlyCharges_95.3     -0.691855
MonthlyCharges_95.4     -0.698625
customerID_4912-PIGUY   -0.699351
customerID_1628-BIZYP   -0.701539
MonthlyCharges_24.7     -0.703267
MonthlyCharges_83.25    -0.710036
MonthlyCharges_90.35    -0.710749
MonthlyCharges_104.45   -0.716864
MonthlyCharges_74.45    -0.717846
MonthlyCharges_94.75    -0.723675
TotalCharges_151.75     -0.732359
TotalCharges_44.75      -0.734302
MonthlyCharges_19.2     -0.738676
MonthlyCharges_104.35   -0.749451
MonthlyCharges_49.8     -0.759175
tenure_71               -0.763779
MonthlyCharges_29.9     -0.774813
TotalCharges_44.0       -0.785193
MonthlyCharges_44.8     -0.786014
MonthlyCharges_44.0     -0.836972
MonthlyCharges_20.45    -0.842305
tenure_44               -0.885332
MonthlyCharges_70.05    -0.901964
TotalCharges_74.3       -0.934498
Contract_Two year       -0.971765
MonthlyCharges_70.35    -0.982087
tenure_63               -1.050472
MonthlyCharges_90.7     -1.136493
tenure_60               -1.142776
tenure_72               -1.262724
```

It can be observed that some variables have a positive relation to our predicted variable and some have a negative relation. 

**A positive value** has a positive impact on our predicted variable. The positive relation to churn means that **having this feature** also **increases the probability of a customer to churn**. On the other hand **negative relation to the predicted variable**, which means that **customers** with this type of contract are **very unlikely to churn**




**Sources**

* https://towardsdatascience.com/machine-learning-powered-churn-analysis-for-modern-day-business-leaders-ad2177e1cb0d
* https://towardsdatascience.com/hands-on-predict-customer-churn-5c2a42806266
