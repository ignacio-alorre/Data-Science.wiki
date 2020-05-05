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

<img src="/ignacio-alorre/BioInformatics/blob/master/_img/imbalanced/imb1.png" alt="imb1" width="700"/>

## Over Sampling Algorithms based on SMOTE

###1- SMOTE 

Synthetic Minority Over sampling Technique (SMOTE) algorithm applies KNN approach where it selects K nearest neighbours, joins them and creates the synthetic samples in the space. The algorithm takes the feature vectors and its nearest neighbours, computes the distance between these vectors. The difference is multiplied by random number between (0, 1) and it is added back to feature. SMOTE algorithm is a pioneer algorithm and many other algorithms are derived from SMOTE.

<img src="/ignacio-alorre/BioInformatics/blob/master/_img/imbalanced/imb2.png" alt="imb2" width="700"/>

**Implementation**:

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
[SMOTE Doc](https://imbalanced-learn.readthedocs.io/en/stable/generated/imblearn.over_sampling.SMOTE.html)


### 2- ADASYN  

ADAptive SYNthetic (ADASYN) is based on the idea of adaptively generating minority data samples according to their distributions using K nearest neighbor. The algorithm adaptively updates the distribution and there are no assumptions made for the underlying distribution of the data.  The algorithm uses Euclidean distance for KNN Algorithm. 

<img src="/ignacio-alorre/BioInformatics/blob/master/_img/imbalanced/imb3.png" alt="imb3" width="700"/>

**Implementation**

```python
from collections import Counter
from sklearn.datasets import make_classification
from imblearn.over_sampling import ADASYN # doctest: +NORMALIZE_WHITESPACE

X, y = make_classification(n_classes=2, class_sep=2,
weights=[0.1, 0.9], n_informative=3, n_redundant=1, flip_y=0, n_features=20, n_clusters_per_class=1, n_samples=1000,
random_state=10)

print('Original dataset shape %s' % Counter(y))
# Original dataset shape Counter({1: 900, 0: 100})

ada = ADASYN(random_state=42)
X_res, y_res = ada.fit_resample(X, y)

print('Resampled dataset shape %s' % Counter(y_res))
# Resampled dataset shape Counter({0: 904, 1: 900})
```
[ADASYN Doc](https://imbalanced-learn.readthedocs.io/en/stable/generated/imblearn.over_sampling.ADASYN.html)

**<u>difference between ADASYN and SMOTE<.u>**

* **ADASYN**: **uses a density distribution**, as a criterion to automatically **decide** the **number of synthetic samples** that must be generated for each minority sample by adaptively **changing the weights** of the **different minority samples** to **compensate** for the **skewed distributions**. 

* **SMOTE**: **Generates** the **same number** of **synthetic samples** for **each original minority sample**.

### 3- Border SMOTE

Borderline-SMOTE generates the synthetic sample along the borderline of minority and majority classes. This also helps in separating out the minority and majority classes.

[TODO... Continue with this one]


### 4- ANS 

Adaptive Neighbor Synthetic (ANS) dynamically adapts the number of neighbors needed for oversampling around different minority regions. This algorithm eliminates the parameter K of SMOTE for a dataset and assign different number of neighbors for each positive instance. Every parameter for this technique is automatically set within the algorithm making it become parameter free.





[TODO: Interview questions related with this topic]

* Different approaches to tackle imbalanced datasets
* Different algorithms for oversampling techniques 
* Differences between SMOTE and ADASYN


**Sources**

* https://www.datasciencecentral.com/profiles/blogs/handling-imbalanced-data-sets-in-supervised-learning-using-family
* https://www.researchgate.net/figure/The-process-of-our-KernelADASYN-approach-in-comparison-to-SMOTE-and-ADASYN-A-The_fig1_283214945
