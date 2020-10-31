# Bias-Variance Tradeoff

Whenever we discuss model prediction, it’s important to understand the types of prediction errors (bias and variance).

## What is bias?

Bias is the difference between the average prediction of our model and the correct value which we are trying to predict. **Model with 
high bias pays very little attention to the training data and oversimplifies the model** to make the target function easier to learn. It always leads to **high error on training and test data**.

Generally, **parametric algorithms have a high bias** making them **fast to learn and easier to understand** but generally **less flexible**. In turn, they have lower predictive performance on complex problems that fail to meet the simplifying assumptions of the algorithms bias.

* Low Bias: Suggests less assumptions about the form of the target function.
* High Bias: Suggests more assumptions about the form of the target function.

Examples of machine learning algorithms with:

* Low Bias: *Decision Trees*, *k-Nearest Neighbors* and *Support Vector Machines*.

* High Bias: *Linear Regression*, *Linear Discriminant Analysis* and *Logistic Regression*.

## What is variance?


Variance is the amount that the estimation of the target function will change if different training data was used. **Model with high 
variance pays a lot of attention to training data and does not generalize well** on the data which it hasn’t seen before. As a result, 
such models **perform very well on training data but has high error rates on test data**.


Ideally, the results of a trained algorithm should not change too much from one training dataset to the next, meaning that the algorithm is good at picking out the hidden underlying mapping between the inputs and the output variables.

Algorithms that have a high variance are strongly influenced by the specifics of the training data. This means that the specifics of the training have influences the number and types of parameters used to characterize the mapping function.

* Low Variance: Suggests small changes to the estimate of the target function with changes to the training dataset.

* High Variance: Suggests large changes to the estimate of the target function with changes to the training dataset.

Generally, non-parametric machine learning algorithms that have a lot of flexibility have a high variance. For example, decision trees have a high variance, that is even higher if the trees are not pruned before use. Examples of machine learning algorithms with:

* Low Variance: Linear Regression, Linear Discriminant Analysis and Logistic Regression.

* High Variance: Decision Trees, k-Nearest Neighbors and Support Vector Machines.



## Mathematically

Let's assume that the variable we are trying to predict is *Y* and features of the model are denoted by *X*. Then we assume there is a relationship between the two such that:

        Y=f(X) + e
        
Where *e* is the error term and it’s normally distributed with a mean of 0. The Err(x) can be further decomposed as:

![Bias-Variance-Error](https://github.com/ignacio-alorre/Data-Science/blob/master/_img/concepts/EquationBiasVarian.jpg)


Irreducible error is the error that can’t be reduced by creating good models. It is a measure of the amount of noise in our data. Here it is important to understand that no matter how good we make our model, our data will have certain amount of noise or irreducible error that can not be removed.

**Bias and variance using bulls-eye diagram**

![Bias-Variance-Diagram](https://github.com/ignacio-alorre/Data-Science/blob/master/_img/concepts/EquationBiasVarian.jpg)

In the above diagram, center of the target is a model that perfectly predicts correct values. As we move away from the bulls-eye our predictions become get worse and worse. 

* **Underfitting**: It happens when the model is very simple and is unable to capture the underlying pattern of the data. These models usually have **high bias and low variance**. It happens when we have a little amount of data to build an accurate model or when we try to build a linear model with a nonlinear data.

* **Overfitting**: It happens when the model is very complex and captures the noise along with the underlying pattern in data. It happens when we train our model over noisy dataset. These models have **low bias and high variance**.

![OverfittingUnderfitting](https://github.com/ignacio-alorre/Data-Science/blob/master/_img/concepts/differentfittingmodels.png)

## Why is Bias Variance Tradeoff?

As a recap:

* If our **model is too simple** and has got very few parameters then it may have **high bias and low variance**. 

* If our **model is very complex** and has got large number of parameters, then it’s going to have **high variance and low bias**. 

So we need to find the right/good balance without overfitting and underfitting the data.

## Total Error

To build a good model, we need to find a good balance between bias and variance such that it minimizes the total error.

![OptimalVarianceBias](https://github.com/ignacio-alorre/Data-Science/blob/master/_img/concepts/OptimalBalanceVarianceBias.png)

### Sources:

* [towardsdatascience](https://towardsdatascience.com/understanding-the-bias-variance-tradeoff-165e6942b229)
* [machinelearningmastery](https://machinelearningmastery.com/gentle-introduction-to-the-bias-variance-trade-off-in-machine-learning/)
* [BiasVariance](http://scott.fortmann-roe.com/docs/BiasVariance.html) Still to complete