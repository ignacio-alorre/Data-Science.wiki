## Definition

**Covariance** is a measure for how two variables vary with each other. A covariance of 0 indicates that two variables are totally unrelated. If the covariance is positive, the variables increase in the same direction and if the covariance is negative the variables change in the opposite directions.

**Correlation** is a normalized version of the **Covariance**. The value of correlation coefficient is always between -1 and 1. It gives us the idea about the degree of the relationship of the two variables. For example:

* Correlation = 1: When ```varA``` doubles its value, ```varB``` doubles its value as well
* Correlation = 0 : There is not correlation at all between ```varA``` and ```varB```
* Correlation = -1: When ```varA``` doubles its value, ```varB``` value becomes half

<img src="/ignacio-alorre/DataScience/blob/master/_img/inter/covcor.png" alt="covcor" width="500"/>

## Why Correlation is useful?

* **1** If two variables are closely correlated, then we can predict one variable from the other

* **2** Correlation plays a vital role in locating the important variables on which other variables depend

* **3** It's used as the foundation for various modelling techniques

* **4** Correlation contributes towards the understanding of causal relationship (if any)

## Types of Correlation

**Pearson Correlation**

It captures the strength and direction of the linear association between two continuous variables. It tries to draw the line of best fit through the data points of two variables. Pearson correlation coefficient indicates how far these data points are away from the line of best fit. The relationship is linear only when the change in one variable is proportional to the change in another variable.

**Spearman’s Correlation Coefficient**

It tries to determine the strength and the direction of the monotonic relationship which exists between two ordinal or continuous variables. In a monotonic relationship two variables tend to change together but not with the constant rate. It’s calculated on the ranked values of the variables rather than on the raw data.

Monotonic and non- monotonic relationships are shown below:

<img src="/ignacio-alorre/DataScience/blob/master/_img/inter/monot.png" alt="monot" width="500"/>

**Comparison: Pearson and Spearman correlation coefficient**

Pearson and Spearman correlation coefficient can take values from -1 to 1.

1. If one variable increases with the other variable at the consistent rate then Pearson coefficient would be 1, which results in a perfect line. In this case Spearman coefficient would also be 1.

<img src="/ignacio-alorre/DataScience/blob/master/_img/inter/case1.png" alt="case1" width="500"/>

2. If one variable increases with the other variable but not with the consistent rate then Pearson coefficient would be positive but less than 1. In this case Spearman coefficient would be still 1.

<img src="/ignacio-alorre/DataScience/blob/master/_img/inter/case2.png" alt="case2" width="500"/>

3. If the relationship is random then both the coefficients would be near 0.

<img src="/ignacio-alorre/DataScience/blob/master/_img/inter/case3.png" alt="case3" width="500"/>

4. If the relationship between the variables is a perfect line but with a decreasing relationship then both the coefficients would be -1.

<img src="/ignacio-alorre/DataScience/blob/master/_img/inter/case4.png" alt="case4" width="500"/>

5. If the relationship between two variables is such that one variable decreases when the other increases but not with the consistent rate, then Pearson coefficient would be negative but greater than -1. Spearman coefficient would be -1 in this case.

When to use what?
* **Pearson** correlation describes linear relationships 
* **Spearman** correlation describes monotonic relationships. 

A scatter plot would be helpful to visualize the data and understand which correlation coefficient should be used. Other way of doing is to apply both the methods and check which is performing well. For instance if results show **Spearman** correlation **coefficient** is **greater** than **Pearson coefficient**, it means our **data has monotonic relationships and not linear**.

**Note** Check later if this is the best approach
```python
import pandas as pd
import numpy as np

np.random.seed(50)

a = pd.DataFrame({'A':np.random.randn(10),
                  'B':np.random.randn(10),
                  'C':np.random.randn(10),
                  'D':np.random.randn(10),
                  'E':np.random.randn(10)})
b = pd.DataFrame({'A':np.random.randn(10)})

from scipy.stats import spearmanr, pearsonr

#Pearson and spearman correlation coeficient
pr_corr = a.apply(lambda col: pearsonr(col, b.iloc[:,0])[0], axis=0)

spr_corr = a.apply(lambda col: spearmanr(col, b.iloc[:,0])[0], axis=0)

print('Pearson corr', pr_corr,'\n','spearman corr',spr_corr)
```
