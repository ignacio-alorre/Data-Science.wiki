# Regularization L1 vs L2 in Regression

Regularization is the process of making the prediction function fit the training data a little bit worse, in the hope that it generalises new data better. In regression it is possible to use one of these two regularization techniques:

* L1 Regularization (Lasso Regression)
* L2 Regularization (Ridge Regression)

The key difference between these two is the penalty term.

## L1 - Lasso Regression
Lasso (Least Absolute Shrinkage and Selection Operator) regression adds the “absolute value of magnitude” of coefficient as 
penalty term to the loss function.

![CostFunctionLasso](https://github.com/ignacio-alorre/Data-Science/blob/master/_img/concepts/CostFunctionLasso.png)

Limits of Lambda:
  * If lambda = 0 then there is no regularization.
  * If lambda is very large then it will add too much weight and it will lead to under-fit the model.

**When to use Lasso Regression**

One of the things that Ridge can’t be used is variable selection since it retains all the predictors. Lasso on the other hand overcomes this problem by forcing some of the predictors to zero.

## L2 - Ridge regression
Ridge regression adds “squared magnitude” of coefficient as penalty term to the loss function. Here the highlighted part 
represents L2 regularization element.

![CostFunctionRidge](https://github.com/ignacio-alorre/Data-Science/blob/master/_img/concepts/CostFunctionRidge.png)

Limits of Lambda:
  * If lambda = 0 then there is no regularization.
  * If lambda is very large then it will add too much weight and it will lead to under-fit the model.

It seeks to reduce the MSE by adding some bias and, at the same time, reducing the variance. It is impportant to highlight that high variance correlates to a over-fitting model.

**When to use Ridge Regression**

When there are many predictors (with some column-linearity among them) in the dataset and not all of them have the same predicting power, L2 regression can be used to estimate the predictor importance and penalize predictors that are not important. 

One issue with co-linearity is that the variance of the parameter estimate is huge. In cases where the number of features are greater than the number of observations, the matrix used in the OLS may not be invertible but Ridge Regression enables this matrix to be inverted.

## Lasso Regression vs. Rige Regression
  
The key difference between these techniques is that **Lasso shrinks the less important feature’s coefficient to zero thus, removing some feature altogether**. So, this works well for **feature selection** in case we have a huge number of features.

* **Solution uniqueness** L2-norm has unique solutions while L1-norm does not.

* **Built-in feature selection** Is frequently mentioned as a useful property of the L1-norm, which the L2-norm does not. This is actually a result of the L1-norm, which tends to produces sparse coefficients. Suppose the model have 100 coefficients but only 10 of them have non-zero coefficients, this is effectively saying that “the other 90 predictors are useless in predicting the target values”. 

* **Sparse outputs** L2-norm produces non-sparse coefficients, so does not have this property. Sparsity refers to that only very few entries in a matrix (or vector) is non-zero. L1-norm has the property of producing many coefficients with zero values or very small values with few large coefficients.


* **Computational efficiency**  L1-norm does not have an analytical solution, but L2-norm does. This allows the L2-norm solutions to be calculated computationally efficiently. However, L1-norm solutions does have the sparsity properties which allows it to be used along with sparse algorithms, which makes the calculation more computationally efficient.

These difference between their properties can be promptly summarized as follows:

**L1 - Lasso Regression**
 * Computational inefficient on non-sparse cases
 * Sparse outputs
 * Built-in feature selection
 
**L2 - Ridge regression**
 * Computational efficient due to having analytical solutions
 * Non-sparse outputs
 * No feature selection

## Sources:

* [towardsdatascience](https://towardsdatascience.com/l1-and-l2-regularization-methods-ce25e7fc831c)
* [chioka](http://www.chioka.in/differences-between-l1-and-l2-as-loss-function-and-regularization/)
* [linkedin](https://www.linkedin.com/pulse/l1-l2-regularization-why-neededwhat-doeshow-helps-ravi-shankar/)

For further readings:

*Why lasso regression gives sparse solutions?*
* [medium](https://medium.com/@manasmahanta10/intuition-behind-l1-l2-regularisation-2ac1e6a1bd81)
