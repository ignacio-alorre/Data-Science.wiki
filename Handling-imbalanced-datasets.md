To understand better the problem of unbalanced data, let's use as an example a model which accuracy is the 98%, but once you check the confusion matrix you realize that majority class is 98% of the total data and all examples are classified as majority class.

This scenarios are rather typical in:

* **Fraud detection**: Where number of fraud cases could be much smaller tahn non-fraudulent transactions.
* **Prediction of dispute / delayed invoices**: Where the problem is to predict default / disputed invoices.
* **Predictive maintenance** data sets, etc.

In those examples the cost of mis-classifying minority class could be very high. Which means, if I am not able to identify the fraud cases correctly, the model won't be useful.

There are multiple ways of handling unbalanced data sets. Some of them are:

* Using ML Algorithms more resistant to unbalanced data sets
* Modifying class weights
* Penalizing the models
* Using anomaly detection techniques
* Oversampling
* Under sampling

About the possible approaches take into account that class weights or too much parameter tuning can lead to overfitting. Undersampling technique can lead to loss of important information. [TODO: problems of oversampling]

<img src="/ignacio-alorre/BioInformatics/blob/master/_Img/Course2/Block1/imb1.png" alt="imb1" width="700"/>

### Over Sampling Algorithms based on SMOTE

**1-SMOTE**: Synthetic Minority Over sampling Technique (SMOTE) algorithm applies KNN approach where it selects K nearest neighbours, joins them and creates the synthetic samples in the space. The algorithm takes the feature vectors and its nearest neighbours, computes the distance between these vectors. The difference is multiplied by random number between (0, 1) and it is added back to feature. SMOTE algorithm is a pioneer algorithm and many other algorithms are derived from SMOTE.

<img src="/ignacio-alorre/BioInformatics/blob/master/_Img/Course2/Block1/imb2.png" alt="imb2" width="700"/>

Implementation:

```python
from collections import Counter
from sklearn.datasets import make_classification
from imblearn.over_sampling import SMOTE # doctest: +NORMALIZE_WHITESPACE

X, y = make_classification(n_classes=2, class_sep=2, weights=[0.1, 0.9], n_informative=3, n_redundant=1, flip_y=0,
n_features=20, n_clusters_per_class=1, n_samples=1000, random_state=10)

print('Original dataset shape %s' % Counter(y))
# Original dataset shape Counter({1: 900, 0: 100})

sm = SMOTE(random_state=42)
X_res, y_res = sm.fit_resample(X, y)

print('Resampled dataset shape %s' % Counter(y_res))
#Resampled dataset shape Counter({0: 900, 1: 900})
```
[Doc](https://imbalanced-learn.readthedocs.io/en/stable/generated/imblearn.over_sampling.SMOTE.html)












**Sources**

* https://www.datasciencecentral.com/profiles/blogs/handling-imbalanced-data-sets-in-supervised-learning-using-family
