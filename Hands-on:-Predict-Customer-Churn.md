## Introduction

### What is Churn?

Churn quantifies the number of customers who have unsubscribe or cancelled their service contract. The main goal is to identify those customers with the intention to leave the company in the near future.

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

Steps to follow:

* 1. Import the model we want to use from sci-kit learn
* 2. Making an instance of the Model
* 3. Training the model on the training data set and storing the information learned from the data


