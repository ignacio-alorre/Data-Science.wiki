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




