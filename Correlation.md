## What is Correlation?

* It is a statistical measure which tell us if two variables are related because they move together in some way
* It explains how one or more variables are related to each other
  * If two features are positively correlated with each other, when the value of one variable increases, then the value of the other variable also increases.
  * If two features are negatively correlated with each other, when the value of one variable increases, then the value of the other variable decreases.
  * If two features are no correlated when the value of one changes the value of the other is not impacted

<img src="/ignacio-alorre/DataScience/blob/master/_img/stat/stats1.png" alt="stats1" width="800"/>

## Let's understand how important correlation are in real world

Below there are 10 real world  cases used to illustrate how important correlation analysis is.

### Real World Use Case 1

* We lend money to a company named ABC
* In case ABC default, we buy an insurance from XYZ
* Let's imagine everybody who lend money to ABC also buy an insurance to XYZ
* Then if ABC default, XYZ may default as well
* If would have analyse this correlation upfront we would have bought insurance from another company
* **This concept of financial trade is known as CDS and the risk is known as WWR Correlation Risk**

### Real World Use Case 2

* We are trying to forecast a variable y (e.g stock price)
* We spend huge amount of time gathering data for feature x1(company sales) and x2(company revenue)
* However x1 and x2 are strongly correlated
* Just using one in our model is would enough
* **Therefore it is crucial to model the correlation between the features as it can save us from wasting time**

### Real World Use Case 3

* During the 2007 financial crisis correlation across the global markets were extremely positive
* Assets across the world fell down together

### Real World Use Case 4

* As Euro was devalued in 2012, US exporters experienced losses
* When GDP of US was low, then Asian and European exporters suffered losses due to strong correlation between markets
 
### Real World Use Case 5

* Oil prices were high during the Middle East uprising
* Airline travel decreased and impacted tourism industry

### Real World Use Case 6

* Price of commodities such as previous metals is negatively correlated with the interest rates
* When the interest rates increase then commodity prices decrease

### Real World Use Case 7

* The theory of Harry Markowitz relies around the concept of calculating correlations to model the co-movements of the assets
* A number of correlation trading strategies (Quanto Strategy) have been invented by the traders

### Real World Use Case 8

* Risk management relies on the exercise of finding the covariance between the assets to model how the assets move with each other
* A large number of hedging strategies are dependent on finding the correlations between the trade and the hedged position.

### Real World Use Case 9

* VaR is one of the key risk management tool that helps us find the maximum loss over a holding period for a confidence level
* VaR can be calculated using the Delta-Normal approach
* Delta-normal approach is also known as variance-covariance approach as it relies on finding the variance-covariance of the assets.

### Real World Use Case 10

* Bonds, interest rates, credit spreads, stock prices and their returns are all assumed to eventually revert back to their mean value. 
* All of these variables are known as mean-reverting variables. 
* Sometimes the variables are correlated to their past values. 
* Here, the correlation (auto-correlation) measures how strongly correlated the current and past values are to each other. * A number of models such as ARCH and GARCH have been implemented to estimate the autocorrelation. 
* These models specialise in finding auto-correlations and have been used extensively in the data science world.

## Techniques which can help us to calculate correlation coefficients

* **Pearson correlation measure**
* **Spearman rank correlation measure**
* **Kendall correlation measure**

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

?? Things pending:
* spurious correlations: https://www.tylervigen.com/spurious-correlations || How to detect them?? Just knowledge domain I guess
* p values that go along with the correlation coefficients. That is important to ascertain whether your correlations are signigcant




**Sources**
* https://medium.com/fintechexplained/did-you-know-the-importance-of-finding-correlations-in-data-science-1fa3943debc2
* https://medium.com/@luminousmen/data-science-correlation-1fbff72db6b6
* https://towardsdatascience.com/statistical-thinking-understanding-correlation-5f7c63934699
