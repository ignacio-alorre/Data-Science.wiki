Anomaly Detection is the process of identifying unexpected items or events in data sets, which differ from the norm. Anomaly detection is often applied on unlabeled data which is known as unsupervised anomaly detection. Anomaly detection has two basic assumptions:

* Anomalies only occur very rarely in the data
* Their features differ from the normal instances significantly

### Univariate Anomaly Detection

An example of Univariate anomaly detection method in which we detect outliers from a distribution of values in a single feature space.

TODO => Add here the examples

The Profit distribution has both a positive tail and a negative tail. However, the positive tail is longer than the negative tail. So the distribution is positive skewed, and the data are heavy tailed or profusion of outliers.

There are two regions where the data has low probability to appear: one on the right side of the distribution, another on the left

### Univariate Anomaly Detection on Sales

**Isolation Forest** is an algorithm to detect outliers that returns the anomaly score of each sample using the IsolationForest algorithm which is based on the fact that anomalies are data points that are few and different. Isolation Forest is a tree-based model. In these trees, partitions are created by first randomly selecting a feature and then selecting a random split value between the minimum and maximum value of the selected feature.

Following process shows how IsolationForest behaves in the case of the SuperStoreSales dataset:

* Trained IsolationForest using the Sales data
* Store the Sales in the NumPy array for using in our models later
* Computed the anomaly score for each observation. The anomaly score of an input sample is computed as the mean anomaly score of the trees in the forest
* Classified each observation as an outlier or non-outlier
* The visualization highlights the regions where the outliers fall

TODO - 

According to the above results and visualization, it seems that Sales which exceeds 1000 would be definitely considered as an outlier

### Visually investigate one anomaly


This purchase seems normal, except it was a larger amount of sales compared with the other orders in the data

### Univariate Anomaly Detection on Profit

* Trained IsolationForest using the Profit variable
* Store the Profit in the NumPy array for using in our models later
* Computed the anomaly score for each observation. The anomaly score of an input sample is computed as the mean anomaly score of the trees in the forest
* Classified each observation as an outlier or non-outlier
* The visualization highlights the regions where the outliers fall

### Visually investigate some of the anomalies

TODO

Our model determined that this order with a large profit is an anomaly. However, when we investigate this order, it could be just a product that has a relatively high margin.

The above two visualizations show the anomaly score and highlighted the regions where the outlier are. As expected, the anomaly score reflects the shape of the underlying distribution and the outlier regions correspond to low probability areas

However, Univariate analysis can only get us thus far. We may realize that some of these anomalies that determined by our models are not the anomalies we expected. When our data is multidimensional as opposed to univariate, the approach to anomaly detection become more computationally intensive and more mathematically complex.

### Multivariate Anomaly Detection

Most of the analysis that we end up doing are multivariate due to complexity of the world we are living in. In multivariate anomaly detection, outliers is a combined unusual score on at least two variables.

Using the Sales and Profit variables, we are going to build an unsupervised multivariate anomaly detection method based on several models.

[PyOD](https://pyod.readthedocs.io/en/latest/) is a python library for detecting anomalies in multivariate data

### Sales & Profit

When we are in business, we expect that Sales & Profit are positive correlated. If some of the Sales data points and Profit data points are not, they would be considered as outliers and need to be further investigated.

From the above correlation chart, we can see that some of the data points are obvious outliers such as extreme low and extreme high values

### Cluster-based Local Outlier Factor (CBLOF)

The **CBLOF** calculates the outlier score based on cluster-based local outlier factor. An anomaly score is computed by the distance of each instance to its cluster center multiplied by the instances belonging to its cluster.

Steps for CBLOF

* Scaling Sales and Profit to between zero and one
* Arbitrarily set outliers fraction as 1% based on trial and best guess
* Fit the data to the CBLOF model and predict the results
* Use threshold value to consider a data point is inlier or outlier
* Use decision function to calculate the anomaly score for every point

### Histogram-based Outlier Detection (HBOS)

**HBOS** assumes the feature independence and calculates the degree of anomalies by building histograms. In multivariate anomaly detection, a histogram for each single feature can be computed, scored individually and combined at the end.

### Isolation Forest

Isolation Forest is similar in principle to Randome Forest and is built on the basis of decision tree. Isolation Forest isolates observations by randomly selecting a feature and then randomly selecting a split value between the maximum and minimum values of that selected feature.

The PyOD Isolation Forest module is a wrapper of Scikit-learn Isolation Forest with more functionalities

### K-Nearest Neighbors (KNN)

KNN is one of the simplest methods in anomaly detection. For a data point, its distance to its kth nearest neighbor could be viewed as the outlier score

...







**Source**

* https://towardsdatascience.com/anomaly-detection-for-dummies-15f148e559c1
