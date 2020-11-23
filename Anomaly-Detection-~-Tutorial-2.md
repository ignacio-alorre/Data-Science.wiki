Data exploration consists of many things, such as variable identification, treating missing values, feature engineering, etc. Detecting and treating outliers is also a major step in the data exploration stage. The quality of your inputs decide the quality of your outputs

### What is an Outlier?

An outlier is any data point which differs greatly from the rest of the observations in a dataset. For example:

* When one student averages over 90% while the rest of the class is at 70% - a clear outlier
* While analyzing a certain customer's purchase patterns, it turns out there's suddenly an entry for a very high value. 

There are several reasons why outliers exist. Could be an error in the data entry, or  machine threw up an error in measurement, or the outlier could be intentional. For example some people don't want to disclose their information and hence input false information in forms

Outliers are of two types: **Univariate** and **Multivariate**. A univariate outlier is a data point that consists of extreme values in one variable only, whereas a multivariate outlier is a combined unusual score on at least two variables.

### Why do we need to Detect Outliers?

Outliers can impact the results of our analysis and statistical modelling in a drastic way. Check out the below image to visualize what happens to a model when outliers are present versus when they have been dealt with:

img

However there is something to keep in mind: **Outliers aren't always a bad thing**. It's very important to understand this. Simply removing outliers from your data without considering how they'll impact the results is a recipe for disaster.

```
“Outliers are not necessarily a bad thing. These are just observations that are not following the same pattern as the other ones. But it can be the case that an outlier is very interesting. For example, if in a biological experiment, a rat is not dead whereas all others are, then it would be very interesting to understand why. This could lead to new scientific discoveries.  So, it is important to detect outliers.”
```

Our tendency is to use straightforward methods like box plots, histograms and scatter-plots to detect outliers. But dedicated outliers detection algorithm are extremely valuable in fields which process large amount of data and require a means to perform pattern recognition in larger datasets.

### PyOD for Outlier Detection

Features of PyOD

* Open Source with detailed documentation and examples across various algorithms
* Supports advanced models, including Neural Networks, Deep Learning and Outlier Ensembles
* Optimized performance with JIT and parallelization using numba and joblib
* Compatible with Python 2 & 3

## Outlier Detection Algorithms used in PyOD

### Angle-Based Outlier Detection (ABOD)

* It considers the relationship between each point and its neighbor(s). It does not consider the relationships among these neighbors. The variance of its weighted cosine scores to all neighbors could be viewed as the outlying score
* ABOD performs well on multi-dimensional data
* PyOD provides two different versions of ABOD:
  * **Fast ABOD**: Uses k-nearest neighbors to approximate
  * **Original ABOD**: Considers all training points with high-time complexity

### k-Nearest Neighbors Detector

* For any data point, the distance to its kth nearest neighbor could be viewed as the outlying score
* PyOD supports three kNN detectors:
  * **Largest**: Uses the distance of the kth neighbor as the outlier score
  * **Mean**: Uses the average of all k neighbors as the outlier score
  * **Median**: Uses the median of the distance to k neighbors as the outlier score

### Isolation Forest

* It uses the sk-learn library internally. In this method, data partitioning is done using a set of trees. Isolation Forest provides an anomaly score looking at how isolated the point is in the structure. The anomaly score is then used to identify outliers from normal observations
* Isolation Forest performs well on multi-dimensional data

### Histogram-based Outlier Detection

* It is an efficient unsupervised method which assumes the feature independence and calculates the outlier score by building histograms
* It is much faster than multivariate approaches, but at the cost of less precision

### Local Correlation Integral (LOCI)

* LOCI is very effective for detecting outliers and groups of outliers. It provides a LOCI plot for each point which summarizes a lot of the information about the data in the area around the point, determining clusters, micro-clusters, their diameters and their inter-cluster distances
* None of the existing outlier-detection methods can match this features because

















**Sources**
* https://www.analyticsvidhya.com/blog/2019/02/outlier-detection-python-pyod/