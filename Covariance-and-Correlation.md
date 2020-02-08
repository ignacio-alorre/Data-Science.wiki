## Definition

**Covariance** is a measure for how two variables vary with each other. A covariance of 0 indicates that two variables are totally unrelated. If the covariance is positive, the variables increase in the same direction and if the covariance is negative the variables change in the opposite directions.

**Correlation** is a normalized version of the **Covariance**. The value of correlation coefficient is always between -1 and 1. It gives us the idea about the degree of the relationship of the two variables. For example:

* Correlation = 1: When ```varA``` doubles its value, ```varB``` doubles its value as well
* Correlation = 0 : There is not correlation at all between ```varA``` and ```varB```
* Correlation = -1: When ```varA``` doubles its value, ```varB``` value becomes half

<img src="/ignacio-alorre/DataScience/blob/master/_img/inter/covcor.png" alt="covcor" width="500"/>


## Why Correlation is useful?

**1.** If two variables are closely correlated, then we can predict one variable from the other

**2.** Correlation plays a vital role in locating the important variables on which other variables depend

**3.** It's used as the foundation for various modelling techniques

**4.** Correlation contributes towards the understanding of causal relationship (if any)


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

<img src="/ignacio-alorre/DataScience/blob/master/_img/inter/case1.png" alt="case1" width="300"/>

2. If one variable increases with the other variable but not with the consistent rate then Pearson coefficient would be positive but less than 1. In this case Spearman coefficient would be still 1.

<img src="/ignacio-alorre/DataScience/blob/master/_img/inter/case2.png" alt="case2" width="300"/>

3. If the relationship is random then both the coefficients would be near 0.

<img src="/ignacio-alorre/DataScience/blob/master/_img/inter/case3.png" alt="case3" width="300"/>

4. If the relationship between the variables is a perfect line but with a decreasing relationship then both the coefficients would be -1.

<img src="/ignacio-alorre/DataScience/blob/master/_img/inter/case4.png" alt="case4" width="300"/>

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

## Key Differences Between Covariance and Correlation

1. A measure used to indicate the extent to which two random variables change in tandem is known as covariance. A measure used to represent how strongly two random variables are related known as correlation.

2. Covariance is nothing but a measure of correlation. On the contrary, correlation refers to the scaled form of covariance.

3. The value of correlation takes place between -1 and +1. Conversely, the value of covariance lies between -∞ and +∞.

4. Covariance is affected by the change in scale, i.e. if all the value of one variable is multiplied by a constant and all the value of another variable are multiplied, by a similar or different constant, then the covariance is changed. As against this, correlation is not influenced by the change in scale.

5. Correlation is dimensionless, i.e. it is a unit-free measure of the relationship between variables. Unlike covariance, where the value is obtained by the product of the units of the two variables.


## Applications of Correlation Analysis in Machine Learning

**<u>In Supervised Learning</u>**

Correlated features will not always worsen your model, but they will not always improve it either. There are three main reasons why you would remove correlated features:

**1- To make the learning algorithm faster**

Due to the curse of dimensionality, less features usually mean high improvement in terms of speed. If speed is not an issue, perhaps don't remove these features right away (see next point)

**2- Decrease harmful bias**

If you have correlated features but they are also correlated to the target, you want to keep them. You can view features as hints to make a good guess, if you have two hints that are essentially the same, but they are good hints, it may be wise to keep them.

Some algorithms like Naive Bayes actually directly benefit from "positive" correlated features. And others like random forest may indirectly benefit from them.

Imagine having 3 features A, B, and C. A and B are highly correlated to the target and to each other, and C isn't at all. If you sample out of the 3 features, you have 2/3 chance to get a "good" feature, whereas if you remove B for instance, this chance drops to 1/2

Of course, if the features that are correlated are not super informative in the first place, the algorithm may not suffer much.

So moral of the story, **removing** these **features might be necessary due to speed**, but remember that **you might make your algorithm worse in the process**. Also, some algorithms like decision trees have feature selection embedded in them.

A good way to deal with this is to use a wrapper method for feature selection. It will remove redundant features only if they do not contribute directly to the performance. If they are useful like in naive bayes, they will be kept. (Though remember that wrapper methods are expensive and may lead to overfitting)

**3- Interpretability of your model**

If your model needs to be interpretable, you might be forced to make it simpler. Make sure to also remember Occam's razor. If your model is not "that much" worse with less features, then you should probably use less features.


## Solution **Needs to be developed more**

In the context of machine learning we usually use PCA to reduce the dimension of input patterns. This approach considers removing correlated features by someway (using SVD) and is an unsupervised approach. 

**This should be analyzed in a different post**


**Note** Algorithms which are affected by correlation, algorithms which doesn't care
**Note** Correlation does not imply causation!! => https://towardsdatascience.com/why-correlation-does-not-imply-causation-5b99790df07e [use incog]
**Note** Missing: When to use Correlation or Covariance => Almost addressed



**Sources**

* https://www.linkedin.com/pulse/covariance-vs-correlation-kumar-p
* https://towardsdatascience.com/getting-the-basics-of-correlation-covariance-c8fc110b90b4
* https://www.edureka.co/blog/interview-questions/data-science-interview-questions/
* https://acadgild.com/blog/covariance-and-correlation
* https://datascience.stackexchange.com/q/24452/54534
* https://www.kaggle.com/reisel/how-to-handle-correlated-features