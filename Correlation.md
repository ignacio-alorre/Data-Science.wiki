## What is Correlation?

* It is a statistical measure which tell us if two variables are related because they move together in some way
* It explains how one or more variables are related to each other
  * If two features are positively correlated with each other, when the value of one variable increases, then the value of the other variable also increases.
  * If two features are negatively correlated with each other, when the value of one variable increases, then the value of the other variable decreases.
  * If two features are no correlated when the value of one changes the value of the other is not impacted

<img src="/ignacio-alorre/DataScience/blob/master/_img/stat/stats1.png" alt="stats1" width="800"/>

Don't mistake the value of a correlation with the magnitude of the association between two variables. A coefficient of correlation close to 1 only signifies that the ```X``` and ```Y``` variables move in tandem: that ```Y``` can be expected to go up as ```X``` goes up, but not by how much ```Y``` goes up as ```X``` goes up. Increasing the slope of the line doesn't actually change the value of the correlation coefficient.

There are different measures for correlation, since variables can be related in numerous different ways. For example in the image below we can see ```X``` and ```Y``` are correlated, but not linearly, so Pearson's coefficient between them would be near 0. For this particular scenario would be better to calculate Distance Correlation.

<img src="/ignacio-alorre/DataScience/blob/master/_img/stat/stats2.png" alt="stats2" width="800"/>

In the real world, measurements of variables tend to be noisy — your measurement may be a little higher or lower depending on how or when you measure it. Relationships between variables can also be confounded, meaning that there is a third, unmeasured variable that independently affects one or both of the variables you are looking at. As a result, it won’t always be easy to tell if two variables are usefully related. A **useful relationship can be masked by statistical noise**. Much of machine learning is simply clever tools to try to tease out useable correlations even when it isn’t immediately clear what those relationships are.

### Low correlations can still be very meaningful 

It is better to don't focus on a single coefficient, since a low coefficient, as the case described above, doesn't mean by itself that there isn't something very meaningful going on. Low correlation coefficients can be associated with very meaningful effects. If some effect has numerous different, independent causes, the correlation coefficient between the effect and each individual variable might be low, despite the causal links. 

### Spurious correlations

Those cases wherein two variables that have nothing to do with each other appear correlated due to random change (particularly when the samples are small). For example:

<img src="/ignacio-alorre/DataScience/blob/master/_img/stat/stats3.png" alt="stats3" width="800"/>

### Causation

Knowing that two variables are linked in some way is not the same as knowing how they are linked. You can tell if X and Y are correlated by simply looking at the data, but there are numerous ways for X and Y to be related. X can influence Y or Y can influence X or some other variable can influence both. That said, it’s important to remember that you don’t need to know which way causality is flowing for a correlation to have predictive power.


## Let's understand how important correlation are in real world

Below there are 10 real world  cases used to illustrate how important correlation analysis is.

### Real World Scenario 1

* We lend money to a company named ABC
* In case ABC default, we buy an insurance from XYZ
* Let's imagine everybody who lend money to ABC also buy an insurance to XYZ
* Then if ABC default, XYZ may default as well
* If would have analyse this correlation upfront we would have bought insurance from another company
* **This concept of financial trade is known as CDS and the risk is known as WWR Correlation Risk**

### Real World Scenario 2

* We are trying to forecast a variable y (e.g stock price)
* We spend huge amount of time gathering data for feature x1(company sales) and x2(company revenue)
* However x1 and x2 are strongly correlated
* Just using one in our model is would enough
* **Therefore it is crucial to model the correlation between the features as it can save us from wasting time**

### Real World Scenario 3

* Bonds, interest rates, credit spreads, stock prices and their returns are all assumed to eventually revert back to their mean value. 
* All of these variables are known as mean-reverting variables. 
* Sometimes the variables are correlated to their past values. 
* Here, the correlation (auto-correlation) measures how strongly correlated the current and past values are to each other. * A number of models such as ARCH and GARCH have been implemented to estimate the autocorrelation. 
* These models specialise in finding auto-correlations and have been used extensively in the data science world.

## Techniques which can help us to calculate correlation coefficients

* **Pearson correlation measure**
* **Spearman rank correlation measure**
* **Kendall correlation measure**

## Multicollinearity

If your dataset has perfectly positive or negative attributes then there is a high chance that the performance of the model will be impacted by a problem called “Multicollinearity”.

Multicollinearity happens when **one predictor variable** in **a multiple regression model** can be **linearly predicted from the others** with a **high degree of accuracy**. This can lead to skewed or misleading results. 

Luckily, **decision trees and boosted trees** algorithms are **immune to multicollinearity** by nature. When they decide to **split**, the **tree will choose only** one of the **perfectly correlated features**. However, other algorithms like **Logistic Regression** or **Linear Regression** are not immune to that problem and you should fix it before training the model.

### How Can I Deal With This Problem?

There are multiple ways to deal with this problem. The easiest way is to delete or eliminate one of the perfectly correlated features. Another way is to use a dimension reduction algorithm such as Principle Component Analysis (PCA).

### Pearson Correlation

Pearson correlation measures the **linear relationship between the variables**. It **assumes** that the **variables are normally distributed**.

The Pearson correlation is calculated by dividing the covariance of the two variables by the product of their standard deviations. 

Covariance measures how the two variables move with each other over time

As we divide the covariance by the standard deviations, we make the Pearson correlation unit-less and hence it is always between the values -1 and 1.

* The biggest **limitation** of Pearson correlation is that it **assumes** that the **variables have linear relationship between them**. Most of the variables do not have linear relationships. As an instance, the financial assets have a non linear relationship between them.

* When the value of Pearson **correlation is 0**, it means that there is **no linear relationship between** the two **variables**. However, there **could be a non-linear relationship** between the variables. Hence the value 0 **does not imply** that the **two variables are completely independent** of each other.

* The **variance of** the **variables** is **expected to be finit**e. This is **not the case most of the times**, as an instance when the distribution is Student-t.

* The **Pearson correlation** is **changed** once we **transform the data**. Often, in the data science projects, we calculate the log of a variable to transform it into a linear variable. The side effect of it is that the Pearson correlation will also change.

```python
scipy.stats.pearsonr(variable1, variable2)

# Or

df.corr(‘pearson’)
```

### Spearman Ranking Correlation

Sometimes the **elements in** our **data sets have orders**. This is particular common **in time series data**. In those instances, we can **calculate** the **Spearman ranking correlation** measure to find the **relationship** of the **ranked variables**.

There are three steps to calculate the Spearman rank correlation:

If there are two variables X and Y

1. Order the set pairs of variables X and Y with respect to the set X.
2. Determine the ranks for each time period i.
3. Compute the difference of the ranks and square the difference.

The variables are not required to have normal distribution.

```python
scipy.stats.spearmanr(variable1, variable2)

# Or

df.corr(‘spearman’)
```

### Kendall Correlation Measure

It is a nonparametric measure that does not require any assumptions regarding the joint probability distributions of variables.

```python
scipy.stats.kendalltau(variable1, variable2)

# Or

df.corr(‘kendall’)
```

[TODO] Things pending:

* Add more code to all this, for example, that heatmap below:

```ptyhon

import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns

train = read_csv("./train.csv")

def correlation_heatmap(train):
    correlations = train.corr()

    fig, ax = plt.subplots(figsize=(10,10))
    sns.heatmap(correlations, vmax=1.0, center=0, fmt='.2f',
                square=True, linewidths=.5, annot=True, cbar_kws={"shrink": .70})
    plt.show();
    
correlation_heatmap(train)
```


* spurious correlations: https://www.tylervigen.com/spurious-correlations || How to detect them?? Just knowledge domain I guess
* p values that go along with the correlation coefficients. That is important to ascertain whether your correlations are signigcant
* Correlation with categorical variables
* https://en.wikipedia.org/wiki/Distance_correlation
* clustering or ordering based on correlation

**Sources**
* https://medium.com/fintechexplained/did-you-know-the-importance-of-finding-correlations-in-data-science-1fa3943debc2
* https://medium.com/@luminousmen/data-science-correlation-1fbff72db6b6
* https://towardsdatascience.com/statistical-thinking-understanding-correlation-5f7c63934699
* https://www.tylervigen.com/spurious-correlations
* https://towardsdatascience.com/why-feature-correlation-matters-a-lot-847e8ba439c4