### What is the trade-off between bias and variance?

* **Bias** (how well a model fits data) refers to errors due to inaccurate or simplistic assumptions in your ML algorithm, which leads to overfitting

* **Variance** (how much a model changes based on inputs) refers to errors due to complexity in your ML algorithm, which generates sensitivity to high levels of variation in training data and overfitting

Simple models are stable (low variance) but highly biased. Complex models are prone to overfitting but express the truth of the model (low bias). The optimal reduction of error requires a tradeoff of bias and variance to avoid both high variance and high bias.

### Explain the difference between supervised and unsupervised machine learning

* **Supervised learning**: Requires training labeled data. In other words, supervised learning uses a ground truth, meaning we have existing knowledge of our outputs and samples. The goal here is to learn a function that approximates a relationship between inputs and outputs

* **Unsupervised learning**: On the other hand, does no use labeled output. The goal here is to infer the natural structure in a dataset

### Explain the difference between KNN and k-means clustering

The main difference is that **KNN requires labeled points** (classification algorithm, supervised learning), but **k-means does not** (clustering algorithm, unsupervised learning)

To use K-Nearest Neighbors, you use labeled data that you want to classify into an unlabeled point. K-means clustering takes unlabeled points and learns how to group them using the mean of the distance between points

### What is the Bayes Theorem? Why do we use it?

Bayes' Theorem is how we find a probability when we know other probabilities. In other words, it provides the posterior probability of a prior knowledge event. This theorem is principled  way of calculating conditional probabilities

In ML, Bayes' theorem is used in a probability framework that fits a model to a training dataset and for building classification predictive modeling problems (i.e. Naive Bayes, Bayes Optimal Classifier)

### What are Naive Bayes classifiers? Why do we use them?

Naive Bayes classifiers are a collection of classification algorithm. These algorithms share a common principle. Naive Bayes classifiers assume that the occurrence or absence of a feature does not influence the presence or absence of another feature

In other words, we call this "naive", as it assumes that all dataset features are equally important and independent

Naive Bayes classifiers are used for classification. When the assumption of independence holds, they are easy to implement and yield better results than other sophisticated predictors. They are used in spam filtering, text analysis, and recommendation system

### Explain difference between Type I and Type II error

A Type I error is a **false positive** (claiming something has happened when it hasn't), and Type II error is a **false negative** (claiming nothing has happened when it actually has)

### What is the difference between a discriminative and a generative model?

A discriminative model learns **distinctions between different categories** of data. A generative model learns **categories of data**. Discriminative models generally perform better on classification tasks.

### What are parametric models? Provide an example

Parametric models have a **finite number of parameters**. You only need to know the parameters of the model to make a data prediction. Common examples are as follows: linear SVMs, linear regression, and logistic regression

Non-parametric models have an **unbounded number of parameters** to offer flexibility. For data predictions, you need the parameter of the model and the state of the observed data. Common examples are as follows: k-nearest neighbours, decision trees and topic models.

### Which is more important: model performance or accuracy? Why?
### What’s the F1 score? How is it used?
### What is the Curse of Dimensionality?
### When should we use classification rather than regression?
### Explain Deep Learning. How does it differ from other techniques?
### Explain the difference between likelihood and probability.

## Intermediate Questions

### Which cross-validation technique would you choose for a time series dataset?

A time series is not randomly distributed but has a chronological ordering. You want to use something like **forward chaining** so you can model based on past data before looking at future data. For example:

* Fold 1 : training [1], test [2]
* Fold 2 : training [1 2], test [3]
* Fold 3 : training [1 2 3], test [4]
* Fold 4 : training [1 2 3 4], test [5]
* Fold 5 : training [1 2 3 4 5], test [6]

### How do you choose a classifier based on a training set size?

For a small training set, a model with high bias and low variance is better, as it is less likely to overfit. An example is *Naive Bayes*

For a large training set, a model with low bias and high variance models is better as it expresses more complex relationships. An example is *Logistic Regression*

### Explain the ROC Curve and AUC

The ROC curve is a graphical representation of the performance of a classification model at all thresholds. It has two thresholds: true positive rate and false positive rate.

AUD (Area Under the ROC Curve) is, simply, the area under the ROC curve. AUC measures the two-dimensional area underneath the ROC curve from (0,0) to (1,1). It is used as a performance metric for evaluation binary classifications models

**NOTE**: Missing information about how it is interpreted

### Explain LDA for unsupervised learning

Latent Dirichlet Allocation (LDA) is a common method for topic modeling. It is a generative model for representing document as a combination of topics, each with their own probability distribution.

LDA aims to project the features of higher dimensional space onto a lower-dimensional space. This helps to avoid the curse of dimensionality

### How do you ensure you are not overfitting a model?

There are three methods we can use to prevent overfitting:
1. Use **cross-validation** techniques (like k-fold cross-validation)
2. Keep the model **simple** (i.e. take in fewer variables) to reduce variance
3. Use **regularization techniques** (like LASSO) that penalize model parameters likely to cause overfitting

### What evaluation approaches would you use to gauge the effectiveness of an ML model?

You would split the dataset into training and test set. You could also use a cross-validation technique to segment the dataset. Then, you would select and implement performance metrics. For example, you could use the confusion matrix, the F1 score and accuracy

### Explain how to handle missing or corrupted data in a dataset

You need to identify corrupted data and drop the rows/columns, or replace them with other values

Pandas provides useful methods for doing this: ``` isnull()``` and ```dropna()```. These allow you to identify and drop corrupted data. The ```fillna()``` method can be used to fill invalid values with placeholders

### How do you fix high variance in a model?

If a model has low variance and high bias, we use a bagging algorithm, which divides a data set into subsets using randomized sampling. We use those samples to generate a set of models with a single learning algorithm

Additionally, we can use the regularization technique, in which higher model coefficients are penalized to lower the complexity overall

### What are hyperparameters? How do they differ from model parameters?

A model parameter is a variable that is **internal to the model**. The value of a parameter is estimated from training data

A hyperparameter is a variable that is **external to the model**. The value cannot be estimated from data, and they are commonly used to estimate model parameter

### You are working on a dataset. How do you select important variables?

* Remove correlated variables before selecting important variables
* Use Random Forest and a plot variable importance chart
* Use Lasso Regression
* Use Linear Regression to select variables based on p values
* Use Forward Selection, Stepwise Selection and Backward Selection

### What are the advantages and disadvantages of using neural networks?

**Advantages**
* Store data on the entire network rather than a database
* Parallel processing
* Distributed memory
* Provides great accuracy even with limited information

**Disadvantages**
* Requires complex processors
* Duration of a network is somewhat unknown
* We rely on error value too heavily
* Black-box nature

## Advance Questions

### When using scikit-learn, is it true that we need to scale our feature values when they vary greatly?

Yes. Most of the ML algorithms use Euclidean distance as the metrics to measure the distance between two data points. If the range of values is different greatly, the result of the same change in the different features will be very different

### You are told that your regression model is suffering from multicollinearity. How to verify this is true and build a better model?

You should create a correlation matrix to identify and remove variables with a correlation above 75%. Keep in mind that our threshold here is subjective.

You could also calculate **VIF (variance inflation factor)** to check for the presence of multicollinearity.

### You are given a data set with missing values that spread along 1 standard deviation from the median. What percentage of data would remain unaffected?

The data is spread across median, so we can assume we'are working with **normal distribution**. This means that approximately 68% of the data lies at 1 standard deviation from the mean. So, around 32% of the data is unaffected.









**Sources**
* https://www.educative.io/blog/top-machine-learning-interview-questions?utm_source=Google%20AdWords&aid=5082902844932096&utm_source=google&utm_medium=cpc&utm_campaign=blog-dynamic&gclid=Cj0KCQiAqdP9BRDVARIsAGSZ8AmKNMsg4Ptj4OXLj4BH6nn7YFzwDZO3VTcL9vlr_-PaCvXOAcDGpL8aAtpxEALw_wcB