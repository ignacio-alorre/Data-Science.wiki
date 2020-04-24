For this post it is used as reference Microsoft Azure [Still to refine and enhance, since it was used the MA documentation as a reference...]

### Different ways of evaluating a Model

There are three different ways:

* Generate **scores over** your **training data**, and evaluate the model based on these scores
* Generate **scores** on the model, but **compare** those scores to scores **on a reserved testing set**
* Compare **scores** for **two different** but related **models**, using the **same set of data**

## Metrics 

### Metrics for Classification Models

* **Accuracy**: Measures the goodness of a classification model as the proportion of true results to total cases.

* **Precision**: The proportion of true results over all positive results.

* **Recall**: The fraction of all correct results returned by the model.

* **F-score**: Computed as the weighted average of precision and recall between 0 and 1, where the ideal F-score value is 1.

* **AUC**: Measures the area under the curve plotted with true positives on the ```y axis``` and false positives on the ```x axis```. This metric is useful because it provides a single number that lets you compare models of different types.

* **Average Log Loss**: It is a single score used to express the penalty for wrong results. It is calculated as the difference between two probability distributions – the true one, and the one in the model.

* **Training log loss**: It is a single score that represents the advantage of the classifier over a random prediction. The log loss measures the uncertainty of your model by comparing the probabilities it outputs to the known values (ground truth) in the labels. You want to minimize log loss for the model as a whole.

### Metrics for Regression Models

The metrics returned for regression models are generally designed to estimate the amount of error. A model is considered to fit the data well if the difference between observed and predicted values is small. However, looking at the pattern of the residuals (the difference between any one predicted point and its corresponding actual value) can tell you a lot about potential bias in the model.

The following metrics are reported for evaluating regression models. When you compare models, they are ranked by the metric you select for evaluation.

* **Mean absolute error (MAE)** Measures how close the predictions are to the actual outcomes; thus, a lower score is better.

* **Root mean squared error (RMSE)** Creates a single value that summarizes the error in the model. By squaring the difference, the metric disregards the difference between over-prediction and under-prediction.

* **Relative absolute error (RAE)** The relative absolute difference between expected and actual values; relative because the mean difference is divided by the arithmetic mean.

* **Relative squared error (RSE)** Similarly normalizes the total squared error of the predicted values by dividing by the total squared error of the actual values.

* **Mean Zero One Error (MZOE)** Indicates whether the prediction was correct or not. In other words: ```ZeroOneLoss(x,y) = 1 when x!=y; otherwise 0```.

* **Coefficient of determination** Often referred to as ```R2```, represents the predictive power of the model as a value between ```0``` and ```1```. Zero means the model is random (explains nothing); 1 means there is a perfect fit. However, caution should be used in interpreting R2 values, as low values can be entirely normal and high values can be suspect.

### Metrics for clustering models

The statistics returned for a clustering model describe how many data points were assigned to each cluster, the amount of separation between clusters, and how tightly the data points are bunched within each cluster.

The statistics for the clustering model are averaged over the entire dataset, with additional rows containing the statistics per cluster.

From these results, you get the following information:

* The **Sweep Clustering** module: Creates multiple clustering models, listed in order of accuracy. 

* The **Combined Evaluation** score at the top of the each section of results lists the averaged scores for the clusters created in that particular model.

* The scores in the column, **Average Distance to Cluster Center**, represent the closeness of all points in a cluster to the centroid of that cluster.

* The scores in the column, **Average Distance to Other Center**, represent how close, on average, each point in the cluster is to the centroids of all other clusters.

You can choose any one of four metrics to measure this distance, but all measurements must use the same metric.

* The **Number of Points** column shows how many data points were assigned to each cluster, along with the total overall number of data points in any cluster.

If the number of data points assigned to clusters is less than the total number of data points available, it means that the data points could not be assigned to a cluster.

* The scores in the column, **Maximal Distance to Cluster Center**, represent the sum of the distances between each point and the centroid of that point’s cluster.

If this number is high, it can mean that the cluster is widely dispersed. You should review this statistic together with the **Average Distance to Cluster Center** to determine the cluster’s spread.





**Source**

* https://docs.microsoft.com/en-us/azure/machine-learning/studio-module-reference/evaluate-model